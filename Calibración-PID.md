
Tenemos dos Esp32 que se comunican por SPI. La idea es que el Slave arranque en un estado STATE_IDLE con los motores apagados, donde Espera que el Master le envie comandos por SPI. Los mensajes por SPI pueden ser comandos o pedidos de datos del sonar o de la calibracion.
Cuando el Master envia el comando START_CALIBRATE, la FSM del Slave pasaria al estado STATE_CALIBRATE. En este estado la tarea slaveFSMTask ejecuta un update() y dentro de este último updateCalibration()


typedef enum {
    STATE_IDLE = 0,
    STATE_CALIBRATE = 1,
    STATE_READY = 2,
    STATE_EMERGENCY = 3
} SlaveState_t;


Es decir, updateCalibration() se ejecuta dentro de la tarea slaveFSMTask porque es llamada desde SlaveFSM::update(), y ésta a su vez se invoca en el bucle principal de esa tarea:

```cpp
// slaveFSMTask
while (1) {
    // ... recibir comando opcional ...
    fsm.update(cmdPtr);   // <-- aquí se ejecuta todo, incluido updateCalibration()
    // ... sincronizar slaveState ...
    vTaskDelayUntil(...);
}
```

Y dentro de SlaveFSM::update():

```cpp
switch (currentState) {
    case SLAVE_STATE_CALIBRATION:
        updateCalibration();
        break;
    ...
}
```

✅ Implicaciones importantes

· No bloqueante: tu implementación actual de updateCalibration() usa millis() para controlar tiempos, sin usar delay(). Esto es correcto y seguro dentro de una tarea de FreeRTOS, porque permite que la tarea ceda el procesador en cada iteración (vTaskDelayUntil al final del bucle).
· Frecuencia de ejecución: se llama una vez cada ~20 ms (o la frecuencia que hayas configurado). Por lo tanto, la recolección de muestras en la fase MOVING ocurre a esa cadencia, lo que es suficiente para capturar datos del sonar.
· Cuidado con largas operaciones: si en el futuro añadieras cálculos muy pesados (p.ej., procesar muchas muestras), deberías partirlos en varios ciclos o moverlos a otra tarea para no ralentizar la respuesta SPI. Por ahora, calculateCalibrationParams() parece ligero.
· Acceso a recursos compartidos: al correr dentro de update(), ya estás protegido por fsmMutex, así que no hay conflictos con otras tareas.

Resumiendo: sí, corre dentro de slaveFSMTask, y está perfectamente diseñado para ello mientras mantengas la lógica no bloqueante.

En el Estado inicial CALIBRATE, deberíamos bloquear la motorTask.
.
✅ Solución: Estado de Calibración con motorTask Bloqueada

Tienes razón, la forma más limpia es tener un estado de calibración que bloquee la motorTask para que no interfiera con las mediciones. Aquí tienes la implementación completa:
Sí, debes evitar que la motorTask interfiera durante la calibración. La calibración necesita control exclusivo de los motores (p. ej., para moverlos a una velocidad fija y luego detenerlos). Si la motorTask está ejecutando su propio lazo de control en paralelo, se producirán conflictos (órdenes contradictorias, lecturas de posición inconsistentes, etc.).

Opciones para evitar interferencias

Opción 1 – Bandera de estado (recomendada, simple y segura)

Haz que la motorTask lea el estado del esclavo desde la estructura compartida (protegida por mutex) y salte su lazo de control cuando el sistema esté en calibración.

En la motorTask:

```cpp
void motorTask(void* pvParameters) {
    while (1) {
        // Leer estado actual del esclavo
        xSemaphoreTake(state_mutex, portMAX_DELAY);
        SlaveState_t currentState = slaveState.state;
        xSemaphoreGive(state_mutex);

        if (currentState == SLAVE_STATE_CALIBRATION || currentState == SLAVE_STATE_EMERGENCY) {
            // Durante calibración/emergencia, la FSM controla los motores.
            // Aquí solo aseguramos que el motorController no reciba órdenes
            vTaskDelay(pdMS_TO_TICKS(5));
            continue;
        }

        // Lazo normal de control de motores (solo en IDLE/READY)
        motorController->updateSpeedControl(); // o lo que corresponda
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}
```

En updateCalibration() (FSM):

La FSM setea directamente los comandos de motor (ej. motorController->setTargetSpeed(...)) durante la fase MOVING y los detiene con emergencyStop(). Como la motorTask está inactiva en ese momento, no hay conflicto.

Opción 2 – Suspender la motorTask

Menos elegante, pero válida si no quieres modificar el código de la tarea.

```cpp
// Al entrar en calibración
vTaskSuspend(motorTaskHandle);
...
// Al salir de calibración
vTaskResume(motorTaskHandle);
```

Desventaja: la tarea suspendida no puede reaccionar ante emergencias (aunque éstas se manejan en la FSM). Además, si olvidas reanudarla, los motores quedan inactivos.

Opción 3 – Usar un mutex común sobre motorController

Sincronizar todos los accesos al motorController con un mutex compartido entre la motorTask y la slaveFSMTask. Esto evitaría colisiones, pero no evita que ambas envíen comandos contradictorios; solo las serializa. Podrías combinarlo con la bandera de estado.

Recomendación final

La Opción 1 es la más limpia y alineada con tu arquitectura actual (FSM centralizada, estado compartido). Implementa la lectura del estado en la motorTask y deja que ésta simplemente no actúe durante la calibración. La calibración en sí se ejecuta íntegramente en la slaveFSMTask, que tiene control exclusivo de los motores durante ese tiempo.

Con este ajuste, updateCalibration() correrá sin interferencias y el sistema será seguro y predecible.
📋 Estructura de Estados
void motorTask(void* pvParameters) {
    while (1) {
        // Leer estado del sistema (con mutex)
        xSemaphoreTake(state_mutex, portMAX_DELAY);
        SlaveState_t state = slaveState.state;
        xSemaphoreGive(state_mutex);

        if (state == SLAVE_STATE_CALIBRATION || state == SLAVE_STATE_EMERGENCY) {
            // Cruzar de brazos: no hacemos nada, la FSM tiene el control total.
            vTaskDelay(pdMS_TO_TICKS(10));
            continue;
        }

        // --- Lazo normal (IDLE, READY) ---
        if (SPISlave::isCommandReady()) {
            ControlCommand_t cmd = SPISlave::getLastCommand();
            controller.setTargetFromMaster(cmd);
        }
        controller.updateControl();   // PID o lo que uses
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}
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

El problema es que las variables static dentro de updateCalibration() conservan su valor entre diferentes ciclos de calibración, pero no se reinician al iniciar una nueva calibración. Esto provoca comportamientos extraños, como que la máquina de estados se salte pasos o no haga nada visible.

🔍 Diagnóstico

1. Primera llamada
      calibrationStepStart (static) se inicializa a 0.
      Como millis() ya vale varios segundos, la condición millis() - calibrationStepStart < 2000 es falsa de inmediato.
      → Se ejecuta el else:
   ```cpp
   motorController->emergencyStop();
   step = ANALYZING;
   calibrationStepStart = millis();
   ```
   El paso MOVING no recoge ninguna muestra. Luego pasa a ANALYZING, espera 500 ms, calcula parámetros (posiblemente con datos vacíos), llega a DONE, y finalmente transiciona a READY.
   Resultado: el proceso completo ocurre en menos de 2 segundos, sin recoger datos reales, por lo que parece que “no hace nada”.
2. Sucesivas calibraciones
      Al final de DONE se hace step = MOVING, pero no se reinician calibrationStepStart ni calibrationIndex.
      En la siguiente ejecución, calibrationStepStart tiene el valor guardado de la transición a DONE.
      Al ser mayor que 0, y probablemente hace más de 2 segundos, otra vez el else salta inmediatamente y no recolecta datos.

✅ Solución

Hay que reiniciar explícitamente las variables de estado cada vez que se entra en el modo CALIBRATION. Para ello, lo más limpio es usar variables miembro de la clase SlaveFSM (no estáticas) que se inicializan en transitionTo(SLAVE_STATE_CALIBRATION).

1. Añadir atributos a la clase SlaveFSM

```cpp
private:
    enum CalStep { MOVING, ANALYZING, DONE };
    CalStep calStep;
    unsigned long calStepStart;
    int calIndex;
    float calMeasurements[100];   // o el tamaño que uses
```

2. Reiniciar en la transición a CALIBRATION

En el método transitionTo() (o justo después de cambiar el estado), cuando el nuevo estado sea CALIBRATION:

```cpp
void SlaveFSM::transitionTo(SlaveState_t newState) {
    if (newState == SLAVE_STATE_CALIBRATION) {
        calStep = MOVING;               // empezar desde el principio
        calStepStart = millis();        // ¡importante!
        calIndex = 0;
        calibrationProgress = 0;        // progreso inicial
        // Opcional: limpiar mediciones anteriores
        memset(calMeasurements, 0, sizeof(calMeasurements));
    }
    previousState = currentState;
    currentState = newState;
}
```

3. Reescribir updateCalibration() con las variables miembro

```cpp
void SlaveFSM::updateCalibration() {
    switch (calStep) {
        case MOVING:
            // Esperar 2 segundos mientras se mueve el motor
            if (millis() - calStepStart < 2000) {
                if (calIndex < 100) {
                    SonarSensorData_t data;
                    if (sonar->getLastSonarData(data)) {  // verificar que haya dato
                        calMeasurements[calIndex++] = data.a_vel;
                        // progreso: 10% base + hasta 40% por recolección
                        calibrationProgress = 10 + (calIndex * 40 / 100);
                    }
                }
            } else {
                // Termina fase de movimiento
                motorController->emergencyStop();
                calStep = ANALYZING;
                calStepStart = millis();
                calibrationProgress = 50;  // punto medio
            }
            break;

        case ANALYZING:
            if (millis() - calStepStart > 500) {
                calculateCalibrationParams(); // usa calMeasurements y calIndex
                calStep = DONE;
                calStepStart = millis();
                calibrationProgress = 90;
            }
            break;

        case DONE:
            if (millis() - calStepStart > 1000) {
                transitionTo(SLAVE_STATE_READY);
                // No hace falta resetear aquí, se hará en la próxima entrada a CALIBRATION
            }
            break;
    }
}
```

📌 Notas adicionales

· Antes de arrancar el movimiento, conviene enviar un comando al motor (p.ej., velocidad constante) durante la fase MOVING. El código actual no lo muestra; asegúrate de activar los motores en transitionTo(CALIBRATION) o al entrar en el estado MOVING.
· Protección de datos: si sonar->getLastSonarData() falla, es mejor no almacenar basura. Verifica la validez (como se hace en el ejemplo).
· Si el motor se debe mover durante esos 2 segundos, puedes llamar a motorController->setTargetSpeed(...) justo al iniciar la calibración.

Con estas correcciones, la calibración recolectará muestras reales y mostrará un progreso visible. ¿Necesitas ayuda con la parte del envío de comandos al motor durante la calibración?