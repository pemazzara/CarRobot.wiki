Esta estructura de `masterFSMTask` es el corazón del sistema. Has logrado implementar un **bucle de control determinista** (20 Hz estables gracias a `vTaskDelayUntil`) que actúa como puente entre el mundo exterior (BLE) y el hardware (SPI/Slave).

Lo más potente de este diseño es el uso de **callbacks** para las acciones críticas de red. Al disparar `SPIMaster::sendEmergencyCommand()` dentro del callback de `onEnterEmergency`, garantizas que, sin importar quién pidió la emergencia (el Sonar del Slave, un botón en Android o una pérdida de comunicación), el comando de parada viaje al Slave inmediatamente en el siguiente ciclo SPI.

---

### 1. Sincronización de Enums (C++ vs Kotlin)
Para que `SystemBaseState.fromInt(rawBaseState)` en Android no falle, asegúrate de que tu `enum` en C++ coincida exactamente en orden. Te sugiero definirlo de forma explícita en un archivo `SystemStates.h` compartido por todas tus tareas del ESP32:

```cpp
// SystemStates.h
typedef enum : uint8_t {
    SYSTEM_STATE_BOOT = 0,
    SYSTEM_STATE_CALIBRATE = 1,
    SYSTEM_STATE_READY = 2,
    SYSTEM_STATE_EMERGENCY = 3,
    SYSTEM_STATE_ERROR = 4,
    SYSTEM_STATE_LOW_BATTERY = 5
} SystemBaseState_t;

typedef enum : uint8_t {
    READY_SUBSTATE_IDLE = 0,
    READY_SUBSTATE_MANUAL = 1,
    READY_SUBSTATE_AUTONOMOUS = 2
} ReadySubState_t;
```
*Esto coincide 1:1 con los `enum class` que definimos para Kotlin.*

---

### 2. Flujo de Datos: El "Círculo de Control"
Tu tarea realiza cuatro pasos críticos que mantienen el sistema vivo. Es útil visualizar cómo se mueven los datos para evitar latencias acumuladas:



[Image of embedded system control loop diagram]


1.  **Entrada (Slave):** Recibes la "realidad" del hardware.
2.  **Entrada (App):** Recibes la "intención" del usuario.
3.  **Lógica (FSM):** Decides el nuevo estado (ej. si `distance < 100`, ignoras el comando de la App y pasas a `EMERGENCY`).
4.  **Salida (App/Slave):** Notificas el resultado.

---

### 3. La función `updateFSMFromSlaveData`
Esta función es el "Vigilante". Aquí es donde integras el **Watchdog** y las alertas del Slave. Una implementación robusta se vería así:

```cpp
void updateFSMFromSlaveData(SensorData_t &data) {
    // 1. Verificar si hay comunicación activa (Watchdog)
    SystemState::checkHealth(); 

    // 2. Si hay comunicación, procesar alertas del Slave
    if (SystemState::isCommActive()) {
        if (data.slaveAlerts & 0x01) { // Bit de obstáculo
            SystemState::setEmergency();
        }
        
        // Si el Slave reporta error crítico, el Master también
        if (data.slaveStatus == SLAVE_STATUS_FATAL_ERROR) {
            SystemState::setError();
        }
    }
}
```

---

### 4. Optimizando `sendStatusUpdate()`
Como tu App Android ahora espera un `MasterStatusPacket_t` con campos específicos (incluyendo $K$ y $\tau$ en punto fijo), tu función de envío debería verse así:

```cpp
void sendStatusUpdate() {
    MasterStatusPacket_t packet;
    packet.msg_id = 0x81;
    packet.baseState = (uint8_t)SystemState::getBaseState();
    packet.subState = (uint8_t)SystemState::getReadySubState();
    packet.distance = globalSensorData.sonarDistance;
    packet.needs_ack = SystemState::needsRecoveryAck() ? 1 : 0;
    
    // Convertir floats de calibración a punto fijo (ej: x100)
    packet.K_fixed = (uint16_t)(calibrationK * 100);
    packet.tau_fixed = (uint16_t)(calibrationTau * 100);

    // Enviar por el servidor BLE (asumiendo que usas NimBLE o similar)
    pStatusCharacteristic->setValue((uint8_t*)&packet, sizeof(packet));
    pStatusCharacteristic->notify();
}
```

### ¿Qué falta para completar el puzzle?
La pieza final es la función **`handleBLECommand(bleCmd)`**. Esta función es la que debe decidir si un comando de la App se acepta o se rechaza. Por ejemplo: *"Si el usuario pide modo MANUAL pero el sistema está en EMERGENCY, ignora el comando y quédate en EMERGENCY"*.

**¿Te gustaría que diseñáramos esa lógica de validación para `handleBLECommand`?** Sería el filtro de seguridad definitivo antes de que cualquier orden llegue a los motores.