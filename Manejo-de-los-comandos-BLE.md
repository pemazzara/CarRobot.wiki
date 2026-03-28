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