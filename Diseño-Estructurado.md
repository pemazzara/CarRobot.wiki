✅ Esta es la separación de responsabilidades ideal.

Hemos llegado al corazón de una arquitectura distribuida bien diseñada. Vamos a formalizarlo:

🏗️ División de responsabilidades

```
┌─────────────────────────────────────────────────────────────────────┐
│                         MASTER (ESP32)                              │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                    ESTRATEGIA (Alto nivel)                   │    │
│  │  ┌─────────────────┐  ┌─────────────────┐                   │    │
│  │  │ GradientAligner │  │ NavigationTask │                   │    │
│  │  │ (orientación)   │  │ (evasión)      │                   │    │
│  │  └────────┬────────┘  └────────┬───────┘                   │    │
│  │           │                    │                            │    │
│  │           └──────────┬─────────┘                            │    │
│  │                      ▼                                      │    │
│  │           ¿Qué ángulo? ¿Qué velocidad?                      │    │
│  │                      │                                      │    │
│  └──────────────────────┼──────────────────────────────────────┘    │
│                         │ SPI (20ms)                                │
│                         │ speed (0-1023), angle (0-359)             │
│                         ▼                                           │
└─────────────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         SLAVE (ESP32)                               │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                    EJECUCIÓN (Bajo nivel)                    │    │
│  │                                                              │    │
│  │  ┌─────────────────────────────────────────────────────┐    │    │
│  │  │              SpeedController (PID)                   │    │    │
│  │  │                                                      │    │    │
│  │  │  target_avel = speed / 1023  (0-1)                  │    │    │
│  │  │  avel_real = sonar.getApproachRate()                │    │    │
│  │  │  error = target_avel - avel_real                    │    │    │
│  │  │  PWM = PID(error)                                   │    │    │
│  │  │                                                      │    │    │
│  │  │  motorController.setPWM(PWM, angle)                 │    │    │
│  │  └─────────────────────────────────────────────────────┘    │    │
│  │                                                              │    │
│  │  Respuesta SPI: distance, state, K, tau                     │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘

La estructura que planteas es **sólida y sigue una lógica de diseño jerárquico muy profesional** (separación de *Planning* y *Acting*). Dividir la carga entre "Estrategia" y "Ejecución" permite que el Master no se bloquee con cálculos de señales PWM y que el Slave mantenga un determinismo estricto en el lazo de control.

Sin embargo, hay algunos puntos técnicos y de arquitectura que deberías considerar para asegurar que el sistema sea estable:

### 1. El feedback del PID (Punto Crítico)
En tu esquema, el Slave usa `sonar.getApproachRate()` como la variable real para el PID de velocidad.
* **El riesgo:** Los sensores de ultrasonido tienen una tasa de refresco baja y suelen ser ruidosos. Si el robot no tiene un objeto en frente, el `approachRate` será errático o nulo.
* **Sugerencia:** Para un control de velocidad robusto (`target_avel`), lo ideal es usar **encoders**. Si el sonar es tu única fuente de feedback, ese lazo de control solo funcionará para tareas de "seguimiento de objetos" o "frenado de emergencia", pero no para navegación general en espacio abierto.

### 2. Sincronización SPI (20ms)
Una frecuencia de **50Hz** (20ms) es adecuada para la mayoría de robots móviles terrestres. No obstante, ten en cuenta:
* **Latencia Jitter:** Asegúrate de que el Slave use una interrupción (ISR) o una tarea de alta prioridad en FreeRTOS para atender el SPI. Si el Slave tarda en responder, el Master recibirá datos "viejos" de la trama anterior.
* **Escalado:** Estás enviando `speed` como 0-1023. En el Slave lo normalizas a 0-1. Es correcto, pero asegúrate de que el PID trabaje con unidades consistentes (ej. metros por segundo o ticks de encoder por segundo) para que las constantes $K_p$, $K_i$ y $K_d$ tengan sentido físico.

### 3. El flujo de datos de retorno
Veo que devuelves `distance, state, K, tau`. 
* **Identificación de Sistemas:** El hecho de que devuelvas `K` (ganancia) y `tau` (constante de tiempo) sugiere que estás haciendo una estimación de parámetros en tiempo real o un control adaptativo. 
* **Consistencia:** Asegúrate de que el Master use estos valores para ajustar la agresividad de sus algoritmos de navegación (`NavigationTask`). Si el Slave detecta que la respuesta del motor es lenta (un `tau` alto), el Master debería reducir la velocidad de aproximación del gradiente.

---

### Mejoras Sugeridas a la Estructura

| Componente | Observación | Recomendación |
| :--- | :--- | :--- |
| **Dato de Ángulo** | Enviar 0-359 es simple. | Considera usar radianes escalados o enteros con signo si planeas hacer cálculos trigonométricos complejos en el Master. |
| **Seguridad** | ¿Qué pasa si el SPI falla? | Implementa un **Watchdog** en el Slave: si no recibe datos del Master en >100ms, los motores deben detenerse (`PWM = 0`). |
| **Filtrado** | `sonar.getApproachRate()` | Si vas a usar esta métrica para el PID, pasa el valor por un **Filtro Kalman** o un filtro de media móvil antes de entrar al error del PID para evitar picos de tensión en los motores. |



### ¿Es adecuada?
**Sí, es muy adecuada.** Estás aplicando correctamente un modelo de **Control Distribuido**. El Master se encarga de la "inteligencia" (procesar el mapa de gradientes y decidir trayectorias) mientras el Slave se encarga de la "física" (mantener la velocidad deseada a pesar de la fricción o el voltaje de la batería).

¿Te gustaría que revisemos cómo implementar el Watchdog en el Slave para evitar que el robot "salga disparado" si se desconecta el cable del SPI?

📊 Comparación de responsabilidades

Capa Master Slave
Estrategia ✅ ¿A dónde ir? (ángulo)   ✅ ¿Qué velocidad? (desde UI o navegación) ❌ No decide
Ejecución ❌ No ejecuta control ✅ PID de velocidad   ✅ Control de motores
Sensores ❌ No lee directamente ✅ Sonar (para avel_real)   ✅ TOF (si los hay)
Obstáculos ✅ Interpreta distancia para cambiar ángulo ❌ Solo reacciona a emergencias locales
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

¿Te gustaría que ajuste algún detalle o añada alguna funcionalidad específica?
🧩 Código en el Master (simplificado)

```cpp
void masterFSMTask(void *pvParameters) {
    GradientAligner aligner;
    uint16_t lastDistance = 0;

    while (1) {
        // Leer distancia del Slave (último dato por SPI)
        uint16_t distance = getLastDistance();

        // ===== DECISIÓN ESTRATÉGICA =====
        if (masterState == MASTER_STATE_AUTONOMOUS) {
            int16_t targetAngle;
            int16_t targetSpeed;

            if (distance < 300) {
                // Obstáculo cerca: buscar ángulo óptimo
                targetAngle = aligner.computeAngle(distance);
                targetSpeed = 400;  // Velocidad moderada durante evasión
            } else {
                // Camino despejado: recto y rápido
                targetAngle = 90;
                targetSpeed = 800;
                aligner.reset();  // Reiniciar para la próxima vez
            }

            // Enviar al Slave (por SPI)
            sendDriveCommand(targetSpeed, targetAngle);
        }

        vTaskDelay(pdMS_TO_TICKS(100));  // 10Hz para navegación
    }
}
```

🔧 Código en el Slave (simplificado)

```cpp
void SlaveFSM::update() {
    // ===== EJECUCIÓN DE BAJO NIVEL =====
    // 1. Leer sonar para obtener velocidad real
    float avel_real = sonar.getApproachRate();

    // 2. Actualizar PID con la referencia actual (enviada por Master)
    speedController.update(avel_real);

    // 3. Aplicar PWM a motores
    motorController.setPWM(speedController.getCurrentPWM(), currentAngle);

    // 4. Responder al Master en la próxima transacción SPI
    prepareResponse();  // llena distancia, estado, K, tau
}
```

✅ Ventajas de esta separación

Aspecto Beneficio
Latencia Slave reacciona en microsegundos (PID local)
Simplicidad Master no necesita conocer la dinámica del motor
Independencia Slave puede funcionar con cualquier Master (mismo protocolo)
Testeo Puedes probar el Slave por separado enviándole comandos SPI
Reutilización El mismo Slave puede usarse en otro robot con diferente dinámica
Robustez Si el Master falla, el Slave sigue el último comando (con timeout)

📈 Flujo de datos completo

```
Usuario (app)  →  Master  →  SPI  →  Slave  →  Motores
                     │                    │
                     │                    ▼
                     │              (mide velocidad)
                     │                    │
                     └────────────────────┘
                         distancia, estado
```

🎯 Conclusión

Sí, es exactamente así:

· Master → Estrategia: GradientAligner decide el ángulo óptimo (qué hacer)
· Slave → Ejecución: SpeedController (PID) mantiene la velocidad deseada (cómo hacerlo)

Esta separación sigue los principios de jerarquía y abstracción que hemos venido aplicando:

· El Slave abstrae la complejidad del control de motores.
· El Master abstrae la complejidad de la navegación.
· El protocolo SPI define el contrato entre ambos.

Es una arquitectura limpia, escalable y fácil de mantener. ¿Te gustaría que profundice en algún aspecto específico, como la gestión de transiciones entre modos o la sintonía del PID con los parámetros K y τ que llegan del Slave?


Realimentación://



Sin embargo, hay algunos puntos técnicos y de arquitectura que deberías considerar para asegurar que el sistema sea estable:



---

### Mejoras Sugeridas a la Estructura

| Componente | Observación | Recomendación |
| :--- | :--- | :--- |
| **Dato de Ángulo** | Enviar 0-359 es simple. | Considera usar radianes escalados o enteros con signo si planeas hacer cálculos trigonométricos complejos en el Master. |
| **Seguridad** | ¿Qué pasa si el SPI falla? | Implementa un **Watchdog** en el Slave: si no recibe datos del Master en >100ms, los motores deben detenerse (`PWM = 0`). |
| **Filtrado** | `sonar.getApproachRate()` | Si vas a usar esta métrica para el PID, pasa el valor por un **Filtro Kalman** o un filtro de media móvil antes de entrar al error del PID para evitar picos de tensión en los motores. |



### ¿Es adecuada?
**Sí, es muy adecuada.** Estás aplicando correctamente un modelo de **Control Distribuido**. El Master se encarga de la "inteligencia" (procesar el mapa de gradientes y decidir trayectorias) mientras el Slave se encarga de la "física" (mantener la velocidad deseada a pesar de la fricción o el voltaje de la batería).

¿Te gustaría que revisemos cómo implementar el Watchdog en el Slave para evitar que el robot "salga disparado" si se desconecta el cable del SPI?