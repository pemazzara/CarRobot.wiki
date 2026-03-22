Construcción de SlaveFSM como una clase

Sí, es conveniente implementar SlaveFSM como una clase C++ en el Slave (ESP32 Slave). Esto encapsula la lógica de estado, las transiciones y los datos asociados, facilitando el mantenimiento y la extensión.

📁 Estructura de archivos

```
slave_fsm.h          // Definición de la clase
slave_fsm.cpp        // Implementación
```

🧩 slave_fsm.h

```cpp
#ifndef SLAVE_FSM_H
#define SLAVE_FSM_H

#include <Arduino.h>
#include "spi_protocol.h"   // Para las constantes de estado (SLAVE_IDLE, etc.)

// Estados del Slave
typedef enum {
    SLAVE_STATE_IDLE = 0,
    SLAVE_STATE_CALIBRATION,
    SLAVE_STATE_READY,
    SLAVE_STATE_EMERGENCY
} SlaveState_t;

// Estructura para parámetros de calibración
struct CalibrationParams {
    float K;          // Ganancia estática
    float tau;        // Constante de tiempo
    bool valid;
};

class SlaveFSM {
public:
    // Singleton (opcional) o instancia única
    static SlaveFSM& getInstance();

    // Inicialización
    void begin();

    // Actualización periódica (llamar cada 20-50ms)
    void update();

    // Getters
    SlaveState_t getCurrentState() const;
    uint8_t getProgress() const;          // 0-100 durante calibración
    uint8_t getStatusFlags() const;       // Bits de estado actuales
    CalibrationParams getCalibrationParams() const;

    // Getters para valores específicos (usados por prepareResponse)
    uint16_t getDistance() const;
    bool isEmergency() const;
    bool isMoving() const;

    // Comandos desde el Master (llamar cuando se recibe un comando SPI)
    void handleCommand(uint8_t commandType, int16_t speed = 0, int16_t angle = 0);

    // Eventos internos (pueden ser llamados por otras tareas)
    void onSonarEmergency();              // Distancia peligrosa detectada
    void onMotorTimeout();                // Timeout de seguridad

private:
    // Constructor privado (singleton)
    SlaveFSM() = default;
    ~SlaveFSM() = default;

    // Prohibir copia
    SlaveFSM(const SlaveFSM&) = delete;
    SlaveFSM& operator=(const SlaveFSM&) = delete;

    // Transición de estado (con callbacks opcionales)
    void transitionTo(SlaveState_t newState);

    // Callbacks de entrada/salida de estados
    void onEnterIdle();
    void onExitIdle();
    void onEnterCalibration();
    void onExitCalibration();
    void onEnterReady();
    void onExitReady();
    void onEnterEmergency();
    void onExitEmergency();

    // Sub-máquina de calibración
    void updateCalibration();

    // Variables de estado
    SlaveState_t currentState;
    SlaveState_t previousState;
    uint32_t stateStartTime;

    // Calibración
    bool calibrationRunning;
    uint8_t calibrationProgress;
    uint32_t calibrationStepStart;
    float calibrationMeasurements[100];
    uint8_t calibrationIndex;
    CalibrationParams calibParams;

    // Datos de sensores (pueden venir de otra clase)
    uint16_t lastDistance;
    bool emergencyFlag;
    bool movingFlag;

    // Para flags de estado
    uint8_t statusFlags;

    // Mutex para acceso thread-safe
    SemaphoreHandle_t fsmMutex;

    // Helper para calcular K y τ al finalizar calibración
    void calculateCalibrationParams();
};

#endif // SLAVE_FSM_H
```

🔧 slave_fsm.cpp

```cpp
#include "slave_fsm.h"
#include "motor_controller.h"   // Para control de motores
#include "sonar_integration.h"  // Para leer distancia

// Singleton instance
SlaveFSM& SlaveFSM::getInstance() {
    static SlaveFSM instance;
    return instance;
}

void SlaveFSM::begin() {
    fsmMutex = xSemaphoreCreateMutex();
    currentState = SLAVE_STATE_IDLE;
    previousState = SLAVE_STATE_IDLE;
    stateStartTime = millis();
    calibrationRunning = false;
    calibParams.valid = false;
    lastDistance = 0;
    emergencyFlag = false;
    movingFlag = false;
    statusFlags = 0;

    Serial.println("🔧 SlaveFSM inicializada en IDLE");
}

void SlaveFSM::update() {
    if (xSemaphoreTake(fsmMutex, pdMS_TO_TICKS(10)) != pdTRUE) return;

    // Leer sensores (simplificado)
    lastDistance = sonar.getDistance();

    // Actualizar flags de estado
    statusFlags = 0;
    if (emergencyFlag) statusFlags |= 0x01;
    if (movingFlag)    statusFlags |= 0x02;
    if (safetyTimeout) statusFlags |= 0x04;  // definido externamente

    // Máquina de estados
    switch (currentState) {
        case SLAVE_STATE_IDLE:
            // No hacer nada, esperar comandos
            break;

        case SLAVE_STATE_CALIBRATION:
            updateCalibration();
            break;

        case SLAVE_STATE_READY:
            // En READY, solo monitorear emergencias
            if (lastDistance < DISTANCIA_CRITICA) {
                transitionTo(SLAVE_STATE_EMERGENCY);
            }
            break;

        case SLAVE_STATE_EMERGENCY:
            // En emergencia, asegurar motores parados
            motorController.emergencyStop();
            break;
    }

    xSemaphoreGive(fsmMutex);
}

void SlaveFSM::handleCommand(uint8_t commandType, int16_t speed, int16_t angle) {
    if (xSemaphoreTake(fsmMutex, pdMS_TO_TICKS(10)) != pdTRUE) return;

    switch (commandType) {
        case CMD_START_CALIB:
            if (currentState == SLAVE_STATE_IDLE) {
                transitionTo(SLAVE_STATE_CALIBRATION);
            }
            break;

        case CMD_ACTIVE:
            if (currentState == SLAVE_STATE_READY && calibParams.valid) {
                // Ya está en READY, no necesita transición
            } else if (currentState == SLAVE_STATE_IDLE && calibParams.valid) {
                transitionTo(SLAVE_STATE_READY);
            }
            break;

        case CMD_IDLE:
            if (currentState == SLAVE_STATE_READY) {
                transitionTo(SLAVE_STATE_IDLE);
            }
            break;

        case CMD_EMERGENCY:
            transitionTo(SLAVE_STATE_EMERGENCY);
            break;

        case CMD_DRIVE:
            if (currentState == SLAVE_STATE_READY) {
                // Aplicar movimiento (sin cambiar estado)
                motorController.setTarget(speed, angle);
                movingFlag = (speed != 0);
            }
            break;

        case CMD_STOP:
            if (currentState == SLAVE_STATE_READY) {
                motorController.emergencyStop();
                movingFlag = false;
            }
            break;
    }

    xSemaphoreGive(fsmMutex);
}

void SlaveFSM::transitionTo(SlaveState_t newState) {
    if (currentState == newState) return;

    // Llamar callbacks de salida del estado actual
    switch (currentState) {
        case SLAVE_STATE_IDLE:       onExitIdle(); break;
        case SLAVE_STATE_CALIBRATION: onExitCalibration(); break;
        case SLAVE_STATE_READY:      onExitReady(); break;
        case SLAVE_STATE_EMERGENCY:  onExitEmergency(); break;
    }

    // Cambiar estado
    previousState = currentState;
    currentState = newState;
    stateStartTime = millis();

    // Llamar callbacks de entrada al nuevo estado
    switch (newState) {
        case SLAVE_STATE_IDLE:       onEnterIdle(); break;
        case SLAVE_STATE_CALIBRATION: onEnterCalibration(); break;
        case SLAVE_STATE_READY:      onEnterReady(); break;
        case SLAVE_STATE_EMERGENCY:  onEnterEmergency(); break;
    }

    Serial.printf("🔄 SlaveFSM: %d → %d\n", previousState, currentState);
}

void SlaveFSM::onEnterIdle() {
    motorController.emergencyStop();
    movingFlag = false;
    emergencyFlag = false;
    Serial.println("Slave: IDLE");
}

void SlaveFSM::onEnterCalibration() {
    calibrationRunning = true;
    calibrationProgress = 0;
    calibrationIndex = 0;
    calibrationStepStart = millis();
    motorController.setPWM(400, 90, false);  // PWM fijo para calibración
    Serial.println("Slave: Iniciando CALIBRACIÓN");
}

void SlaveFSM::updateCalibration() {
    static enum { MOVING, ANALYZING, DONE } step = MOVING;

    switch (step) {
        case MOVING:
            if (millis() - calibrationStepStart < 2000) {
                if (calibrationIndex < 100) {
                    calibrationMeasurements[calibrationIndex++] = sonar.getApproachRate();
                    calibrationProgress = 10 + (calibrationIndex * 40 / 100);
                }
            } else {
                motorController.emergencyStop();
                step = ANALYZING;
                calibrationStepStart = millis();
            }
            break;

        case ANALYZING:
            if (millis() - calibrationStepStart > 500) {
                calculateCalibrationParams();
                step = DONE;
                calibrationProgress = 90;
                calibrationStepStart = millis();
            }
            break;

        case DONE:
            if (millis() - calibrationStepStart > 1000) {
                transitionTo(SLAVE_STATE_READY);
                step = MOVING;
            }
            break;
    }
}

void SlaveFSM::calculateCalibrationParams() {
    // Calcular K y τ a partir de las mediciones
    float avel_final = calibrationMeasurements[99];
    calibParams.K = avel_final / 400.0f;  // 400 fue el PWM usado
    calibParams.valid = true;

    // Buscar τ: tiempo para alcanzar 63% de avel_final
    float target = 0.63f * avel_final;
    int tau_samples = 0;
    for (int i = 0; i < 100; i++) {
        if (calibrationMeasurements[i] >= target) {
            tau_samples = i;
            break;
        }
    }
    calibParams.tau = tau_samples * 0.02f;  // 20ms por muestra
}

void SlaveFSM::onExitCalibration() {
    calibrationRunning = false;
    Serial.println("Slave: Fin CALIBRACIÓN");
}

void SlaveFSM::onEnterReady() {
    motorController.emergencyStop();  // Asegurar parada inicial
    movingFlag = false;
    Serial.println("Slave: READY (listo para recibir comandos)");
}

void SlaveFSM::onEnterEmergency() {
    motorController.emergencyStop();
    emergencyFlag = true;
    movingFlag = false;
    Serial.println("🚨 Slave: EMERGENCIA activada");
}

// Getters (thread-safe)
SlaveState_t SlaveFSM::getCurrentState() const {
    SlaveState_t state;
    if (xSemaphoreTake(fsmMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
        state = currentState;
        xSemaphoreGive(fsmMutex);
    } else {
        state = SLAVE_STATE_EMERGENCY;  // Valor por defecto en caso de error
    }
    return state;
}

uint8_t SlaveFSM::getProgress() const {
    uint8_t prog = 0;
    if (xSemaphoreTake(fsmMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
        prog = calibrationProgress;
        xSemaphoreGive(fsmMutex);
    }
    return prog;
}

uint8_t SlaveFSM::getStatusFlags() const {
    uint8_t flags = 0;
    if (xSemaphoreTake(fsmMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
        flags = statusFlags;
        xSemaphoreGive(fsmMutex);
    }
    return flags;
}

CalibrationParams SlaveFSM::getCalibrationParams() const {
    CalibrationParams params = {0, 0, false};
    if (xSemaphoreTake(fsmMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
        params = calibParams;
        xSemaphoreGive(fsmMutex);
    }
    return params;
}

uint16_t SlaveFSM::getDistance() const {
    return lastDistance;  // Asumiendo que lastDistance se actualiza en update()
}

bool SlaveFSM::isEmergency() const {
    return (currentState == SLAVE_STATE_EMERGENCY) || emergencyFlag;
}

bool SlaveFSM::isMoving() const {
    return movingFlag;
}
```

🚀 Uso en SPISlave::prepareResponse

```cpp
void SPISlave::prepareResponse(SPIFrame_t &txFrame) {
    memset(&txFrame, 0, sizeof(SPIFrame_t));
    
    // ... validaciones y mutex ...

    SlaveFSM& fsm = SlaveFSM::getInstance();
    txFrame.slaveState = fsm.getCurrentState();
    
    if (fsm.getCurrentState() == SLAVE_STATE_CALIBRATION) {
        txFrame.progress_or_flags = fsm.getProgress();
    } else {
        txFrame.progress_or_flags = fsm.getStatusFlags();
    }
    
    txFrame.distance = fsm.getDistance();
    
    CalibrationParams params = fsm.getCalibrationParams();
    if (params.valid) {
        txFrame.K_fixed = (uint16_t)(params.K * 1000);
        txFrame.tau_fixed = (uint16_t)(params.tau * 100);
    } else {
        txFrame.K_fixed = 0;
        txFrame.tau_fixed = 0;
    }

    // ... CRC y copia a buffer DMA ...
}
```

✅ Ventajas de este diseño

· Encapsulación: La lógica de estados está contenida en la clase.
· Thread-safe: Usa mutex para acceder a variables compartidas.
· Extensible: Fácil añadir nuevos estados o comportamientos.
· Singleton: Una única instancia accesible desde cualquier parte del código.
· Callbacks: Permite ejecutar acciones al entrar/salir de estados (útil para depuración y control de hardware).

¿Te gustaría que ajuste algún detalle o añada alguna funcionalidad específica?slave_fsm.h          // Definición de la clase
slave_fsm.cpp        // Implementación





QueueHandle_t xMasterCommandQueue;  // frames recibidos del Master
QueueHandle_t xSlaveFeedbackQueue;   // frames a enviar al Master

void slaveCommunicationTask(void *pvParameters) {
    SystemSyncFrame_t txFrame, rxFrame;
    while(1) {
        // Recibir comando del Master por SPI (hardware)
        spiReceive(&rxFrame);
        
        // Validar CRC y encolar para procesamiento
        if (crcValid(rxFrame)) {
            xQueueOverwrite(xMasterCommandQueue, &rxFrame);
        }
        
        // Tomar el último feedback preparado por la lógica
        xQueuePeek(xSlaveFeedbackQueue, &txFrame, 0);
        
        // Enviar respuesta
        spiSend(&txFrame);
        
        vTaskDelay(pdMS_TO_TICKS(20));
    }
}

void slaveLogicTask(void *pvParameters) {
    SystemSyncFrame_t cmdFrame, feedbackFrame;
    SystemBaseState_t currentState = SYSTEM_STATE_BOOT;
    
    while(1) {
        // Leer último comando del Master
        if (xQueuePeek(xMasterCommandQueue, &cmdFrame, 0) == pdTRUE) {
            // Actualizar estado global (si no hay alerta local)
            if (!(feedbackFrame.slaveAlerts & 0x01)) { // sin alerta de obstáculo
                currentState = (SystemBaseState_t)cmdFrame.globalState;
                // Aplicar subestado, velocidades, etc.
                motorController.setTarget(cmdFrame.targetSpeed, cmdFrame.targetAngle);
            }
        }
        
        // Leer sensores locales
        uint16_t distance = sonar.read();
        int16_t currentSpeed = motorController.getCurrentSpeed();
        
        // Evaluar condiciones de emergencia LOCAL
        uint8_t alerts = 0;
        if (distance < 100) alerts |= 0x01; // obstáculo
        
        if (alerts & 0x01) {
            motorController.emergencyStop(); // acción inmediata
        }
        
        // Preparar feedback
        feedbackFrame.sonarDistance = distance;
        feedbackFrame.currentSpeed = currentSpeed;
        feedbackFrame.slaveAlerts = alerts;
        feedbackFrame.slaveStatus = motorController.getStatus();
        
        // Enviar a la tarea de comunicación
        xQueueOverwrite(xSlaveFeedbackQueue, &feedbackFrame);
        
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}



// Aplicar subestado, velocidades, etc.
                motorController.setTarget(cmdFrame.targetSpeed, cmdFrame.targetAngle);
            }
        }
        
        // Leer sensores locales
        uint16_t distance = sonar.read();
        int16_t currentSpeed = motorController.getCurrentSpeed();
        
        // Evaluar condiciones de emergencia LOCAL
        uint8_t alerts = 0;
        if (distance < 100) alerts |= 0x01; // obstáculo
        
        if (alerts & 0x01) {
            motorController.emergencyStop(); // acción inmediata
        }
        
        // Preparar feedback
        feedbackFrame.sonarDistance = distance;
        feedbackFrame.currentSpeed = currentSpeed;
        feedbackFrame.slaveAlerts = alerts;
        feedbackFrame.slaveStatus = motorController.getStatus();
        
        // Enviar a la tarea de comunicación
        xQueueOverwrite(xSlaveFeedbackQueue, &feedbackFrame);
        
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}

Es una implementación muy bien estructurada 🛠️. Has separado claramente la **comunicación** (el "transporte") de la **lógica** (el "cerebro" local).

Para responder a tu pregunta sobre la latencia ⏱️, miremos el camino que recorre un dato desde que el **Sonar** detecta algo hasta que el **Máster** lo procesa. 

### El camino de la alerta 🛣️

1.  **Detección:** La `slaveLogicTask` lee el sonar y detecta el obstáculo.
2.  **Encolado:** La lógica escribe en `xSlaveFeedbackQueue`.
3.  **Preparación:** La `slaveCommunicationTask` hace un `xQueuePeek` para cargar los datos en el buffer de salida del hardware SPI.
4.  **Transferencia:** El Máster inicia el reloj SPI y los datos viajan.



Debido a que el SPI es **full-duplex** y síncrono, hay un detalle clave: cuando el Máster empieza a recibir los bits de la alerta, el Slave ya ha tenido que "preparar" ese paquete *antes* de que el primer bit saliera. 

Si el Sonar detecta el obstáculo justo en el milisegundo en que el SPI está transmitiendo, esa alerta no llegará al Máster en **esta** transacción, sino en la **siguiente**. Esto genera un retraso de al menos un ciclo de comunicación (en tu caso, ~20ms).

### Un detalle en tu código de comunicación 🔍

En el Slave, la función `slaveCommunicationTask` tiene un `vTaskDelay(20)`. En un sistema SPI, el Slave suele ser "esclavo" del reloj del Máster. 

* ¿Qué crees que pasaría si el **Máster** intenta comunicarse cada 10ms pero tu tarea de comunicación en el **Slave** solo despierta cada 20ms? 🧐

---

### Consistencia de estados (El "Espejo") 🪞

Hay algo muy interesante en tu lógica de emergencia:

```cpp
if (alerts & 0x01) {
    motorController.emergencyStop(); // acción inmediata
}
```

Aquí el Slave ha tomado una decisión de forma autónoma. Sin embargo, el Máster todavía cree que el sistema está en `SYSTEM_STATE_READY` y sigue enviando `targetSpeed`. 

¿Cómo debería el Slave informar al Máster que "ha tomado el control" por seguridad para que el estado global de la FSM en el Máster también cambie a `EMERGENCY`? 🚨