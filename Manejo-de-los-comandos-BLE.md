Tu función `handleBLECommand` es el **filtro de seguridad final**. Está muy bien planteada porque aplica el principio de "mínimo privilegio": solo permites que el usuario mueva el robot si el sistema está en el estado (`READY`) y subestado (`MANUAL`) correctos.

Sin embargo, para que esta lógica sea 100% robusta y maneje los casos de **recuperación (ACK)** y **reset**, te sugiero pulir algunos casos específicos del `switch`.

Aquí tienes la versión optimizada con la gestión de errores y recuperación integrada:

---

### `handleBLECommand` Optimizado

```cpp
void handleBLECommand(const BLECommand_t& cmd) {
    SystemBaseState_t currentState = SystemState::getBaseState();

    switch (cmd.command) {
        
        case CMD_DRIVE:
            // Regla de oro: Solo se mueve si estamos en READY + MANUAL
            if (currentState == SYSTEM_STATE_READY && 
                SystemState::getReadySubState() == READY_SUBSTATE_MANUAL) {
                // Pasamos los parámetros al Slave vía SPI
                SPIMaster::sendDriveCommand(cmd.speed, cmd.angle);
            }
            break;

        case RESET_EMERGENCY:
            // Si el usuario presiona "RESETEAR" en la App tras una emergencia
            if (currentState == SYSTEM_STATE_EMERGENCY) {
                Serial.println("[FSM] Manual reset requested.");
                SystemState::setReady(); // Intentamos volver a READY (IDLE por defecto)
            }
            break;

        case RECONNECT:
            // Si hubo error de comunicación y el usuario pide reintentar
            if (currentState == SYSTEM_STATE_ERROR) {
                Serial.println("[FSM] Manual reconnection attempt.");
                // Forzamos al Master a volver a CALIBRATE para validar al Slave
                SystemState::setCalibrate(); 
            }
            break;

        case CMD_CALIBRATE:
            // Solo permitimos calibrar desde estados "seguros"
            if (currentState == SYSTEM_STATE_BOOT || currentState == SYSTEM_STATE_READY) {
                SystemState::setCalibrate();
            }
            break;

        case CMD_SET_MODE:
            // Cambios de subestado (Manual, Auto, Idle)
            if (currentState == SYSTEM_STATE_READY) {
                if (cmd.targetMode == ControlMode::MANUAL) SystemState::setManualMode();
                else if (cmd.targetMode == ControlMode.AUTOMATIC) SystemState::setAutonomousMode();
                else SystemState::setIdleMode();
            }
            break;

        case CMD_STOP:
            // Botón de pánico en la App: emergencia inmediata
            SystemState::setEmergency();
            break;

        default:
            Serial.printf("[BLE] Unknown or unhandled command: 0x%02X\n", cmd.command);
            break;
    }
}
```

---

### Detalles Clave de esta Implementación:

1.  **Protección de Movimiento:** Al separar `CMD_DRIVE` de los cambios de estado, evitas que un paquete de movimiento antiguo (latente en la cola) mueva el robot si acabas de entrar en modo `AUTONOMOUS`.
2.  **El camino de la recuperación:**
    * `RESET_EMERGENCY`: Es el "borrón y cuenta nueva" después de que el sensor detectó un obstáculo pero este ya fue retirado.
    * `RECONNECT`: Es vital para tu lógica de **Auto-Recovery**. Si la comunicación falló, el usuario puede forzar al Master a que intente hablar de nuevo con el Slave.
3.  **Unificación de Modos:** He agrupado `MANUAL`, `AUTONOMOUS` e `IDLE` en un solo caso `CMD_SET_MODE`. Esto simplifica el código si decides añadir más modos en el futuro (ej. "Follow Me" o "Home").

### Consideración sobre el `SPIMaster`
Recuerda que dentro de tu `masterFSMTask`, la función `handleBLECommand` se ejecuta **después** de leer los datos del Slave. Esto es perfecto: primero te enteras de si hay un obstáculo (vía SPI) y luego decides si el comando que envió el usuario (vía BLE) es seguro de ejecutar.

---

### ¿Cómo sigue la historia?
Ya tienes el flujo completo:
1.  **App Android:** Envía `ControlCommand` (14 bytes).
2.  **Master (ESP32):** Recibe el comando, lo valida en `handleBLECommand` contra la FSM.
3.  **Master -> Slave:** Si es válido, se envía por SPI.
4.  **Slave:** Ejecuta y devuelve feedback.
5.  **Master -> App:** Envía `MasterStatusPacket_t` para actualizar la UI.

¿Te gustaría que revisáramos la **función de envío SPI** (`SPIMaster::sendDriveCommand`) para asegurarnos de que los 1023 de velocidad se mapeen correctamente a lo que el Slave espera?


Corrección: Flujo de comandos BLE hacia el Slave

Tienes razón en señalar la inconsistencia. El flujo correcto debe ser:

```
App (BLE) → bleTask → masterFSMTask → spiMasterTask → Slave
```

No es correcto que bleTask envíe comandos directamente a spiMasterTask. La FSM central (masterFSMTask) debe ser la única que tome decisiones sobre qué comandos enviar al Slave, basándose en el estado actual del sistema y los comandos del usuario.

---

📊 Flujo corregido

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            MASTER (ESP32)                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐                │
│  │   bleTask   │────▶│masterFSMTask│────▶│spiMasterTask│                │
│  │             │     │             │     │             │                │
│  │ - Recibe    │     │ - Procesa   │     │ - Envía     │                │
│  │   comandos  │     │   comandos  │     │   comandos  │                │
│  │   del user  │     │   BLE       │     │   al Slave  │                │
│  │ - Envía     │     │ - Actualiza │     │ - Recibe    │                │
│  │   estado    │     │   FSM       │     │   respuestas│                │
│  └─────────────┘     └─────────────┘     └─────────────┘                │
│         │                   │                   │                       │
│         │ xBLECommandQueue  │                   │                       │
│         └──────────────────►│                   │                       │
│                              │ xSPICommandQueue │                       │
│                              └──────────────────►│                       │
│                                                                          │
│                              ▲                   │                       │
│                              │                   │                       │
│                              │ globalSensorData  │                       │
│                              │ (con mutex)       │                       │
│                              └───────────────────┘                       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

🔧 Colas necesarias

Cola Origen Destino Propósito
xBLECommandQueue bleTask masterFSMTask Comandos del usuario (puros, sin decisión)
xSPICommandQueue masterFSMTask spiMasterTask Comandos ya procesados para enviar al Slave

---

📝 Implementación detallada

1. Definición de estructuras

```cpp
// Estructura para comandos BLE (comandos del usuario, alto nivel)
typedef struct {
    uint8_t command;      // CMD_MANUAL, CMD_AUTO, CMD_CALIBRATE, CMD_DRIVE, etc.
    int16_t speed;        // para CMD_DRIVE
    int16_t angle;        // para CMD_DRIVE
} BLECommand_t;

// Estructura para comandos SPI (bajo nivel, listos para enviar)
typedef struct {
    uint8_t type;         // CMD_DRIVE, CMD_STOP, CMD_START_CALIB, etc.
    int16_t speed;
    int16_t angle;
} SPICommand_t;
```

2. bleTask – solo recibe y reenvía

```cpp
void bleTask(void *pvParameters) {
    BLECommand_t bleCmd;
    MasterStatusPacket_t statusPacket;

    while (1) {
        // 1. Recibir comando de la app (BLE)
        if (ble_received_command()) {
            bleCmd.command = ble_get_command();
            bleCmd.speed = ble_get_speed();
            bleCmd.angle = ble_get_angle();
            // Enviar a la FSM para que decida
            xQueueSend(xBLECommandQueue, &bleCmd, 0);
        }

        // 2. Enviar estado a la app (si hay paquete nuevo)
        if (xQueueReceive(xStatusQueue, &statusPacket, 0) == pdTRUE) {
            ble_send_status(&statusPacket);
        }

        vTaskDelay(pdMS_TO_TICKS(20));
    }
}
```

3. masterFSMTask – procesa comandos y genera órdenes para SPI

```cpp
void masterFSMTask(void *pvParameters) {
    TickType_t xLastWakeTime = xTaskGetTickCount();
    const TickType_t xFrequency = pdMS_TO_TICKS(50); // 20 Hz

    BLECommand_t bleCmd;
    SPICommand_t spiCmd;
    SensorData_t localSensorData;

    while (1) {
        vTaskDelayUntil(&xLastWakeTime, xFrequency);

        // 1. Leer datos del Slave
        if (xSemaphoreTake(sensorMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
            localSensorData = globalSensorData;
            xSemaphoreGive(sensorMutex);
        }

        // 2. Procesar comandos BLE pendientes
        while (xQueueReceive(xBLECommandQueue, &bleCmd, 0) == pdTRUE) {
            handleBLECommand(bleCmd, &spiCmd); // traduce y eventualmente llena spiCmd
        }

        // 3. Actualizar FSM según datos del Slave
        updateFSMFromSlaveData(localSensorData);

        // 4. Si hay un comando SPI pendiente, enviarlo a spiMasterTask
        if (pending_spi_command) {
            xQueueSend(xSPICommandQueue, &spiCmd, 0);
            pending_spi_command = false;
        }

        // 5. Generar paquete de estado para BLE
        MasterStatusPacket_t statusPacket;
        buildStatusPacket(statusPacket, localSensorData);
        xQueueOverwrite(xStatusQueue, &statusPacket);
    }
}
```

4. handleBLECommand – traduce comando BLE a acción

```cpp
void handleBLECommand(const BLECommand_t& bleCmd, SPICommand_t* spiCmd) {
    SystemBaseState_t baseState = SystemState::getBaseState();

    switch (bleCmd.command) {
        case CMD_MANUAL:
            if (baseState == SYSTEM_STATE_READY) {
                SystemState::setManualMode();
                // No enviamos comando SPI aún; la FSM ya está en MANUAL
                // Los comandos de movimiento llegarán por separado
            }
            break;

        case CMD_AUTONOMOUS:
            if (baseState == SYSTEM_STATE_READY) {
                SystemState::setAutonomousMode();
            }
            break;

        case CMD_CALIBRATE:
            if (baseState == SYSTEM_STATE_IDLE || baseState == SYSTEM_STATE_READY) {
                SystemState::setCalibrate();
                // La FSM ya enviará CMD_START_CALIB al Slave
            }
            break;

        case CMD_DRIVE:
            // Solo se aceptan comandos de movimiento si estamos en MANUAL
            if (SystemState::isManual() && baseState == SYSTEM_STATE_READY) {
                spiCmd->type = CMD_DRIVE;
                spiCmd->speed = bleCmd.speed;
                spiCmd->angle = bleCmd.angle;
                pending_spi_command = true;
            }
            break;

        case CMD_STOP:
            spiCmd->type = CMD_EMERGENCY;
            pending_spi_command = true;
            break;

        // otros comandos...
    }
}
```

5. updateFSMFromSlaveData – sincroniza con el Slave

```cpp
void updateFSMFromSlaveData(const SensorData_t& data) {
    SystemBaseState_t currentState = SystemState::getBaseState();

    // 1. Emergencia desde Slave
    if (data.emergency || data.lastSlaveState == SLAVE_STATE_EMERGENCY) {
        if (currentState != SYSTEM_STATE_EMERGENCY) {
            SystemState::setEmergency();
        }
        return;
    }

    // 2. Slave en calibración
    if (data.lastSlaveState == SLAVE_STATE_CALIBRATION) {
        if (currentState != SYSTEM_STATE_CALIBRATE) {
            SystemState::setCalibrate();
        }
        return;
    }

    // 3. Slave en READY con calibración válida
    if (data.lastSlaveState == SLAVE_STATE_READY && data.calibrationValid) {
        if (currentState != SYSTEM_STATE_READY) {
            SystemState::setReady();
        }
        return;
    }

    // 4. Slave en IDLE
    if (data.lastSlaveState == SLAVE_STATE_IDLE) {
        if (currentState == SYSTEM_STATE_READY && SystemState::getReadySubState() != READY_SUBSTATE_IDLE) {
            SystemState::setIdleMode();
        }
    }

    // 5. Notificar que la comunicación está activa
    SystemState::notifySyncSuccess();
}
```

6. spiMasterTask – solo envía comandos y recibe respuestas

```cpp
void spiMasterTask(void *pvParameters) {
    SPICommand_t spiCmd;
    SPIFrame_t txFrame, rxFrame;

    while (1) {
        // 1. Si hay comando pendiente, enviarlo
        if (xQueueReceive(xSPICommandQueue, &spiCmd, 0) == pdTRUE) {
            // Convertir SPICommand_t a SPIFrame_t
            txFrame.messageType = MSG_TYPE_COMMAND;
            txFrame.specific.cmd.type = spiCmd.type;
            txFrame.specific.cmd.speed = spiCmd.speed;
            txFrame.specific.cmd.angle = spiCmd.angle;
            txFrame.msgId = getNextMsgId();
            txFrame.crc = calcularCRC16(&txFrame, sizeof(SPIFrame_t) - 2);

            spi_transfer(&txFrame, &rxFrame);
        } else {
            // Enviar heartbeat o solicitud de estado
            txFrame.messageType = MSG_TYPE_REQUEST;
            txFrame.specific.req.type = REQ_STATUS_UPDATE;
            txFrame.msgId = getNextMsgId();
            txFrame.crc = calcularCRC16(&txFrame, sizeof(SPIFrame_t) - 2);
            spi_transfer(&txFrame, &rxFrame);
        }

        // 2. Procesar respuesta y actualizar globalSensorData
        updateSensorDataFromSPI(rxFrame);

        vTaskDelay(pdMS_TO_TICKS(20));
    }
}
```

---

✅ Resumen del flujo correcto

Paso Origen Destino Contenido
1 App (BLE) bleTask Comando del usuario (ej. "ir a 500, 90°")
2 bleTask masterFSMTask (cola xBLECommandQueue) BLECommand_t con el comando
3 masterFSMTask Decide si es válido según estado actual -
4 masterFSMTask spiMasterTask (cola xSPICommandQueue) SPICommand_t listo para enviar
5 spiMasterTask Slave (por SPI) Comando en formato SPIFrame_t
6 Slave spiMasterTask Respuesta SPI
7 spiMasterTask globalSensorData (con mutex) Datos actualizados
8 masterFSMTask Lee globalSensorData Actualiza su estado interno
9 masterFSMTask bleTask (cola xStatusQueue) MasterStatusPacket_t para enviar a app
10 bleTask App (BLE) Estado actualizado

Este flujo mantiene la FSM centralizada y asegura que ningún comando se envíe al Slave sin pasar por la lógica de estado del Master.

También hay que observar el contenido, sentido y propósito de los mensajes. Tanto en BLE como en SPI, son bidireccionales. De los mensajes que envía el usuario algunos campos son para el Máster (MODO: manual, auto) otros para el Slave (tipo, velocidad, ángulo).Los mensajes que se envían por SPI tienen partes que llenan por una tarea y otras por otra 