Implementación de la tarea Master FSM

La tarea masterFSMTask será la encargada de orquestar la máquina de estados del Master. Su responsabilidad es:

1. Leer datos del Slave desde globalSensorData (actualizados por SPI).
2. Procesar comandos del usuario recibidos por BLE (en cola).
3. Actualizar la FSM (SystemState) según la información recibida.
4. Generar y enviar el paquete de estado MasterStatusPacket_t por BLE.

Para ello, necesitamos una cola de comandos BLE que permita la comunicación asíncrona entre la tarea BLE y la FSM.

---

1. Definición de la cola de comandos BLE

```cpp
// En un lugar común (ej. main.cpp o global)
QueueHandle_t xBLECommandQueue;

// Estructura para encapsular un comando BLE
typedef struct {
    uint8_t command;  // Por ejemplo: CMD_MANUAL, CMD_AUTO, CMD_CALIBRATE, etc.
    int16_t speed;    // Para comandos de movimiento (si aplica)
    int16_t angle;    // Para comandos de movimiento
} BLECommand_t;
```

Inicialización en setup():

```cpp
xBLECommandQueue = xQueueCreate(10, sizeof(BLECommand_t));
```

---

2. La tarea masterFSMTask

```cpp
void masterFSMTask(void *pvParameters) {
    TickType_t xLastWakeTime = xTaskGetTickCount();
    const TickType_t xFrequency = pdMS_TO_TICKS(50); // 20 Hz para la FSM

    BLECommand_t bleCmd;
    SensorData_t localSensorData; // copia local para usar bajo mutex

    // Configurar callbacks de la FSM (pueden enviar comandos al Slave)
    SystemState::setOnEnterEmergency([]() {
        Serial.println("[Master] ENTER EMERGENCY");
        // Enviar comando de emergencia al Slave (a través de SPI)
        SPIMaster::sendEmergencyCommand();
    });
    SystemState::setOnExitEmergency([]() {
        Serial.println("[Master] EXIT EMERGENCY");
    });
    SystemState::setOnEnterCalibrate([]() {
        Serial.println("[Master] ENTER CALIBRATE");
        // Iniciar calibración en el Slave
        SPIMaster::startCalibration();
    });
    SystemState::setOnExitCalibrate([]() {
        Serial.println("[Master] EXIT CALIBRATE");
        // Limpiar flags de calibración si es necesario
    });
    SystemState::setOnEnterReady([]() {
        Serial.println("[Master] ENTER READY");
        // El Slave ya está listo (o se activará mediante comando)
        SPIMaster::sendActiveCommand(); // Opcional: asegurar que Slave esté en ACTIVE
    });
    SystemState::setOnExitReady([]() {
        Serial.println("[Master] EXIT READY");
        SPIMaster::sendIdleCommand();   // Detener Slave al salir de READY
    });

    while (1) {
        vTaskDelayUntil(&xLastWakeTime, xFrequency);

        // ===== 1. Leer datos del Slave (bajo mutex) =====
        if (xSemaphoreTake(sensorMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
            localSensorData = globalSensorData; // copia rápida
            xSemaphoreGive(sensorMutex);
        } else {
            // No se pudo obtener el mutex, saltamos este ciclo
            continue;
        }

        // ===== 2. Procesar comandos BLE pendientes =====
        while (xQueueReceive(xBLECommandQueue, &bleCmd, 0) == pdTRUE) {
            handleBLECommand(bleCmd); // función que traduce comando a transición de estado
        }

        // ===== 3. Actualizar la FSM según los datos del Slave =====
        updateFSMFromSlaveData(localSensorData);

        // ===== 4. Generar y enviar estado por BLE =====
        sendStatusUpdate(); // llena el paquete MasterStatusPacket y lo envía
    }
}
```

---

3. Funciones auxiliares

a) handleBLECommand

Traduce el comando recibido por BLE a una transición en la FSM del Master.

```cpp
void handleBLECommand(const BLECommand_t& cmd) {
    switch (cmd.command) {
        case CMD_CALIBRATE:
            if (SystemState::getBaseState() == SYSTEM_STATE_BOOT ||
                SystemState::getBaseState() == SYSTEM_STATE_READY) {
                SystemState::setCalibrate(); // entra en CALIBRATE
            }
            break;

        case CMD_MANUAL:
            if (SystemState::getBaseState() == SYSTEM_STATE_READY) {
                SystemState::setManualMode(); // transición a subestado MANUAL
            }
            break;

        case CMD_AUTONOMOUS:
            if (SystemState::getBaseState() == SYSTEM_STATE_READY) {
                SystemState::setAutonomousMode(); // subestado AUTONOMOUS
            }
            break;

        case CMD_IDLE:
            if (SystemState::getBaseState() == SYSTEM_STATE_READY) {
                SystemState::setIdleMode(); // vuelve a IDLE dentro de READY
            }
            break;

        case CMD_STOP:
            // Forzar emergencia (resetear cualquier estado)
            SystemState::setEmergency();
            break;

        case CMD_DRIVE:
            // Solo si estamos en READY y en modo MANUAL, podemos actualizar la referencia de movimiento
            if (SystemState::getBaseState() == SYSTEM_STATE_READY &&
                SystemState::getReadySubState() == READY_SUBSTATE_MANUAL) {
                SPIMaster::sendDriveCommand(cmd.speed, cmd.angle);
            }
            break;
        // otros comandos...
    }
}
```

b) updateFSMFromSlaveData

Actualiza la FSM según el estado y los datos provenientes del Slave.

```cpp
void updateFSMFromSlaveData(const SensorData_t& data) {
    SystemBaseState_t currentMasterState = SystemState::getBaseState();

    // 1. Verificar emergencia reportada por el Slave
    if (data.emergency || data.lastSlaveState == SLAVE_STATE_EMERGENCY) {
        if (currentMasterState != SYSTEM_STATE_EMERGENCY) {
            SystemState::setEmergency();
        }
        return; // Prioridad máxima
    }

    // 2. Si el Slave está en CALIBRATION, el Master debe estar en CALIBRATE
    if (data.lastSlaveState == SLAVE_STATE_CALIBRATION) {
        if (currentMasterState != SYSTEM_STATE_CALIBRATE) {
            SystemState::setCalibrate();
        }
        // Si ya estamos en CALIBRATE, no hacer más
        return;
    }

    // 3. Si el Slave está en READY y el Master no está en READY, pasar a READY (si hay calibración válida)
    if (data.lastSlaveState == SLAVE_STATE_READY && data.calibrationValid) {
        if (currentMasterState != SYSTEM_STATE_READY) {
            SystemState::setReady(); // Entra en READY (subestado IDLE por defecto)
        }
        // Ya en READY, no hacer más
        return;
    }

    // 4. Si el Slave está en IDLE, el Master puede estar en READY (pero con subestado IDLE)
    if (data.lastSlaveState == SLAVE_STATE_IDLE) {
        if (currentMasterState == SYSTEM_STATE_READY &&
            SystemState::getReadySubState() != READY_SUBSTATE_IDLE) {
            SystemState::setIdleMode(); // Volver a IDLE dentro de READY
        }
        // Si el Master no está en READY, podríamos intentar ir a READY solo si hay calibración
        else if (currentMasterState != SYSTEM_STATE_READY && data.calibrationValid) {
            SystemState::setReady();
        }
    }

    // 5. Si no hay calibración válida y el Slave no está en CALIBRATION, el Master debe estar en BOOT o CALIBRATE
    if (!data.calibrationValid && data.lastSlaveState != SLAVE_STATE_CALIBRATION) {
        if (currentMasterState != SYSTEM_STATE_CALIBRATE && currentMasterState != SYSTEM_STATE_BOOT) {
            SystemState::setCalibrate();
        }
    }

    // 6. Sincronización de heartbeat: notificar que hay comunicación
    SystemState::notifySyncSuccess();
}
```

c) sendStatusUpdate – generar y enviar paquete BLE

```cpp
void sendStatusUpdate() {
    // Obtener estado actual del Master
    SystemBaseState_t base = SystemState::getBaseState();
    ReadySubState_t sub = SystemState::getReadySubState();

    // Obtener datos del Slave (última copia local, ya bajo mutex en el bucle)
    // usamos la copia local que ya tenemos en la tarea, o la leemos de nuevo.
    // Asumimos que localSensorData está accesible en el ámbito de la tarea.

    MasterStatusPacket_t packet;
    packet.msg_id = 0x81;
    packet.baseState = (uint8_t)base;
    packet.subState = (uint8_t)sub;

    // Construir alerts (bits)
    uint8_t alerts = 0;
    if (localSensorData.emergency) alerts |= 0x01;
    if (!SystemState::isCommActive()) alerts |= 0x02;
    if (localSensorData.batteryLow) alerts |= 0x04; // (añadir campo a SensorData si no)
    packet.alerts = alerts;

    // Progreso de calibración: si estamos en CALIBRATE, usar el progreso del Slave (si está en CALIBRATION)
    packet.progress = (base == SYSTEM_STATE_CALIBRATE) ? localSensorData.calibrationProgress : 0;

    packet.distance = localSensorData.sonarDistance;

    // Parámetros de calibración (punto fijo)
    packet.K_fixed = (uint16_t)(localSensorData.K * 1000);
    packet.tau_fixed = (uint16_t)(localSensorData.tau * 100);

    // needs_ack: si estamos en estado que requiere confirmación (ej. EMERGENCY)
    packet.needs_ack = (base == SYSTEM_STATE_EMERGENCY || base == SYSTEM_STATE_ERROR) ? 1 : 0;

    // Enviar por BLE (asumiendo que tenemos acceso a la característica)
    // Nota: si la tarea BLE es otra, podríamos poner el paquete en una cola para que la envíe.
    // Por simplicidad, aquí lo enviamos directamente (si estamos en el mismo contexto que la BLE).
    // En la práctica, lo más seguro es usar una cola para la característica.
    // Asumimos que existe una función `sendBLEPacket(MasterStatusPacket_t*)`.
    sendBLEPacket(&packet);
}
```

---

4. Integración en el setup()

```cpp
void setup() {
    // ... inicializaciones SPI, motores, sonar, etc. ...
    
    // Inicializar la FSM del Master
    SystemState::begin();
    
    // Crear la cola de comandos BLE
    xBLECommandQueue = xQueueCreate(10, sizeof(BLECommand_t));
    
    // Crear la tarea Master FSM
    xTaskCreatePinnedToCore(
        masterFSMTask,
        "MasterFSM",
        4096,
        NULL,
        3,          // prioridad alta (mayor que la tarea BLE, menor que SPI)
        NULL,
        1           // core 1
    );
    
    // ... otras tareas (SPI, BLE) ...
}
```

---

5. Notas importantes

· Sincronización: La tarea FSM debe tener prioridad suficiente para procesar los datos antes de que se envíe el siguiente paquete BLE. Usa vTaskDelayUntil para mantener un ciclo fijo (20-50 Hz).
· Copias locales: Para evitar mantener el mutex de globalSensorData durante todo el ciclo, se toma una copia rápida al inicio.
· Comunicación con BLE: Si el envío de BLE es bloqueante (por ejemplo, si usa notify() que puede demorar), se recomienda enviar el paquete a una cola y dejar que la tarea BLE lo transmita. En el ejemplo lo hemos simplificado.
· Comandos BLE: Los comandos recibidos por BLE deben ser puestos en la cola xBLECommandQueue por la tarea BLE. Asegúrate de que la tarea BLE tenga acceso a esta cola.
· Transiciones automáticas: La FSM del Master reacciona automáticamente al estado del Slave (emergencia, calibración, etc.). También responde a comandos explícitos del usuario.

Este diseño mantiene separadas las responsabilidades: SPI actualiza los datos, BLE recibe comandos, y la FSM centraliza la lógica de estado, generando el feedback para la app.