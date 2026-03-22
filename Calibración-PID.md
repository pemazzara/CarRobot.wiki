Yo
/* Tenemos dos Esp32 que se comunican por SPI. La idea es que el Slave arranque en un estado STATE_IDLE con los motores apagados, donde Espera que el Master le envie comandos por SPI. Los mensajes por SPI pueden ser comandos o pedidos de datos del sonar o de la calibracion.
Cuando el Master envia el comando START_CALIBRATE, la FSM del Slave pasaria al estado STATE_CALIBRATE. En este estado debe correr la tarea de calibacion:
*/
typedef enum {
    STATE_IDLE = 0,
    STATE_CALIBRATE = 1,
    STATE_READY = 2,
    STATE_EMERGENCY = 3
} SlaveState_t;

SlaveState_t cñurrentState = STATE_IDLE;  //Arranca en idle
void calibrationTask(void *pvParameters) {
    Serial.println("🔧 Iniciando calibración...");
    
    // Asegurar que motorTask no mueve el robot
    currentState = STATE_CALIBRATE;
    
    // Buffer para almacenar mediciones
    const int NUM_SAMPLES = 100;
    float measurements[NUM_SAMPLES];
    
    // 1. Aplicar PWM fijo
    const int PWM_TEST 00;
    motorController.setPWM(PWM_TEST, 90, true);  // immediate = totores
    motorController.setPWM(0, 90, true);
    
    // 4. Analizar datos para encontrar K y τ
    float avel_final = 0;
    for(int i = 90; i < NUM_SAMPLES; i++) {  // Promediar últimas 10 muestras
        avel_final += measurements[i];
    }
    avel_final /= 10;
    
    float K_calc = avel_final / PWM_TEST;
    
    // Buscar τ: tiempo para alcanzar 0.63 * avel_final
    float target = 0.63 * avel_final;
    int tau_samples = 0;
    while(tau_samples < NUM_SAMPLES && measurements[tau_samples] < target) {
        tau_samples++;
    }
    float tau_calc = tau_samples * 0.02;  // 20ms por muestra
    
    // 5. Guardar resultados (EEPROM, SPIFFS o BLE)
    saveCalibrationData(K_calc, tau_calc);
    
    Serial.printf("✅ Calibración completa: K = %f, τ = %f s\n", K_calc, tau_calc);
    
    // 6. Pasar a estado READY
    currentState = STATE_READY;
    
    // Opcional: auto-destruir la tarea
    vTaskDelete(NULL);
}

// Guardar datos
#include <EEPROM.h>

void saveCalibrationData(float K, float tau) {
    EEPROM.begin(32);
    EEPROM.put(0, K);
    EEPROM.put(4, tau);
    EEPROM.commit();
}

void loadCalibrationData(float &K, float &tau) {
    EEPROM.begin(32);
    EEPROM.get(0, K);
    EEPROM.get(4, tau);
}
void motorTask(void *pvParameters) {
    // ... inicializaciones ...
    
    while(1) {
        esp_task_wdt_reset();
        uint32_t now = millis();
        
        // SOLO ejecutar control si NO estamos en calibración
        if (currentState != STATE_CALIBRATE) {
            // Verificar comando del Master (solo si no estamos calibrando)
            if (SPISlave::isCommandReady()) {
                ControlCommand_t cmd = SPISlave::getLastCommand();
                controller.setTargetFromMaster(cmd);
                last_valid_command_ms = now;
            }
            
            // Actualizar control PID
            controller.updateControl();
            
            // Watchdog de seguridad SPI
            if (now - last_valid_command_ms > 500) {
                motorController.setPWM(0, 0, true);
            }
        }
        
        // Las rampas SIEMPRE se actualizan (seguridad)
        // pero en calibración no harán nada porque PWM = 0
        motorController.updateRamping();
        
        vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(20));
    }
}

Otra posibilidad sería arrancar en un estado de calibración donde corra calibrateRobot(), y luego pasa al estado READY. sin embargo, por algunos cambios, actualmente los motores no arrancan. Actualmente, la motorTask corre controller.updateControl(); y cada 50 Hz motorController.updateRamping(); controller.updateControl() corre motorController.setPWM(current_pwm, base_angle, false); En el Estado inicial CALIBRATE, deberíamos bloquear la motorTask.
.
✅ Solución: Estado de Calibración con motorTask Bloqueada

Tienes razón, la forma más limpia es tener un estado de calibración que bloquee la motorTask para que no interfiera con las mediciones. Aquí tienes la implementación completa:

📋 Estructura de Estados

```cpp
// En tu archivo de configuración o main
typedef enum {
    STATE_CALIBRATE = 0,
    STATE_READY = 1,
    STATE_AUTONOMOUS = 2
} SystemState_t;

SystemState_t currentState = STATE_CALIBRATE;  // Arranca en calibración
```

🔧 Modificación de motorTask

```cpp
void motorTask(void *pvParameters) {
    // ... inicializaciones ...
    
    while(1) {
        esp_task_wdt_reset();
        uint32_t now = millis();
        
        // SOLO ejecutar control si NO estamos en calibración
        if (currentState != STATE_CALIBRATE) {
            // Verificar comando del Master (solo si no estamos calibrando)
            if (SPISlave::isCommandReady()) {
                ControlCommand_t cmd = SPISlave::getLastCommand();
                controller.setTargetFromMaster(cmd);
                last_valid_command_ms = now;
            }
            
            // Actualizar control PID
            controller.updateControl();
            
            // Watchdog de seguridad SPI
            if (now - last_valid_command_ms > 500) {
                motorController.setPWM(0, 0, true);
            }
        }
        
        // Las rampas SIEMPRE se actualizan (seguridad)
        // pero en calibración no harán nada porque PWM = 0
        motorController.updateRamping();
        
        vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(20));
    }
}
```

📊 Tarea de Calibración

```cpp
void calibrationTask(void *pvParameters) {
    Serial.println("🔧 Iniciando calibración...");
    
    // Asegurar que motorTask no mueve el robot
    currentState = STATE_CALIBRATE;
    
    // Buffer para almacenar mediciones
    const int NUM_SAMPLES = 100;
    float measurements[NUM_SAMPLES];
    
    // 1. Aplicar PWM fijo
    const int PWM_TEST = 400;
    motorController.setPWM(PWM_TEST, 90, true);  // immediate = true para respuesta rápida
    
    // 2. Registrar avel durante 2 segundos (50Hz → 100 muestras)
    for(int i = 0; i < NUM_SAMPLES; i++) {
        measurements[i] = sonar.getApproachRate();
        vTaskDelay(pdMS_TO_TICKS(20));  // 20ms entre muestras
    }
    
    // 3. Detener motores
    motorController.setPWM(0, 90, true);
    
    // 4. Analizar datos para encontrar K y τ
    float avel_final = 0;
    for(int i = 90; i < NUM_SAMPLES; i++) {  // Promediar últimas 10 muestras
        avel_final += measurements[i];
    }
    avel_final /= 10;
    
    float K_calc = avel_final / PWM_TEST;
    
    // Buscar τ: tiempo para alcanzar 0.63 * avel_final
    float target = 0.63 * avel_final;
    int tau_samples = 0;
    while(tau_samples < NUM_SAMPLES && measurements[tau_samples] < target) {
        tau_samples++;
    }
    float tau_calc = tau_samples * 0.02;  // 20ms por muestra
    
    // 5. Guardar resultados (EEPROM, SPIFFS o BLE)
    saveCalibrationData(K_calc, tau_calc);
    
    Serial.printf("✅ Calibración completa: K = %f, τ = %f s\n", K_calc, tau_calc);
    
    // 6. Pasar a estado READY
    currentState = STATE_READY;
    
    // Opcional: auto-destruir la tarea
    vTaskDelete(NULL);
}
```

💾 Guardado de Datos (sin USB)

Tienes varias opciones:

Opción 1: EEPROM (simple y permanente)

```cpp
#include <EEPROM.h>

void saveCalibrationData(float K, float tau) {
    EEPROM.begin(32);
    EEPROM.put(0, K);
    EEPROM.put(4, tau);
    EEPROM.commit();
}

void loadCalibrationData(float &K, float &tau) {
    EEPROM.begin(32);
    EEPROM.get(0, K);
    EEPROM.get(4, tau);
}
```

Opción 2: SPIFFS (sistema de archivos)

```cpp
#include <SPIFFS.h>

void saveCalibrationData(float K, float tau) {
    File file = SPIFFS.open("/calib.txt", FILE_WRITE);
    file.printf("%f %f\n", K, tau);
    file.close();
}
```

Opción 3: Enviar por BLE al celular

```cpp
void sendCalibrationData(float K, float tau) {
    char buffer[64];
    snprintf(buffer, sizeof(buffer), "CALIB:%f,%f", K, tau);
    bleServer.notifyAll(buffer);  // tu función de notificación BLE
}
```

🚀 Arranque del Sistema

```cpp
void setup() {
    // ... inicializaciones ...
    
    // Cargar calibración previa si existe
    float K, tau;
    if (loadCalibrationData(K, tau)) {
        // Ya calibrado, pasar a READY
        currentState = STATE_READY;
        SpeedController::setCalibration(K, tau);
    } else {
        // Primera vez: crear tarea de calibración
        currentState = STATE_CALIBRATE;
        xTaskCreatePinnedToCore(
            calibrationTask,
            "Calibration",
            4096,
            NULL,
            1,
            NULL,
            0  // Mismo core que motorTask
        );
    }
    
    // Crear motorTask (siempre activa)
    xTaskCreatePinnedToCore(
        motorTask,
        "MotorControl",
        4096,
        NULL,
        2,  // Prioridad más alta que calibración
        NULL,
        0
    );
}
```

📌 Puntos Clave

1. currentState como variable global (o compartida) controla el comportamiento
2. motorTask NO ejecuta PID en calibración, pero mantiene updateRamping() por seguridad
3. calibrationTask tiene prioridad baja y solo se ejecuta una vez
4. Los datos se guardan permanentemente para usarlos en futuros reinicios

✅ Ventajas de este enfoque

Aspecto Beneficio
Sin USB Calibración autónoma, guarda en memoria interna
Seguro Motores solo se mueven durante la calibración controlada
Persistente No necesita recalibrar cada vez
Extensible Puedes añadir más modos (AUTONOMOUS, MANUAL, etc.)

¿Te gustaría que ajustemos algún detalle de la tarea de calibración, como la cantidad de muestras o el PWM de prueba?
// En tu archivo de configuración o main
typedef enum {
    STATE_CALIBRATE = 0,
    STATE_READY = 1,
    STATE_AUTONOMOUS = 2
} SystemState_t;

SystemState_t currentState = STATE_CALIBRATE;  // Arranca en calibración