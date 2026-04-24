El Master presenta los siguientes estados:
// Estados base
typedef enum : uint8_t {
    SYSTEM_STATE_BOOT = 0,
    SYSTEM_STATE_CALIBRATE = 1,
    SYSTEM_STATE_READY = 2,
    SYSTEM_STATE_EMERGENCY = 3,
    SYSTEM_STATE_ERROR = 4,
    SYSTEM_STATE_LOW_BATTERY = 5
} SystemBaseState_t;

// Subestados para READY
typedef enum : uint8_t {
    READY_SUBSTATE_IDLE = 0,
    READY_SUBSTATE_MANUAL = 1,
    READY_SUBSTATE_AUTONOMOUS = 2
} ReadySubState_t;
El Master se inicia en:
// Inicialización de miembros estáticos
SystemBaseState_t SystemState::currentBaseState = SYSTEM_STATE_BOOT;
ReadySubState_t SystemState::currentReadySubState = READY_SUBSTATE_IDLE;
SystemBaseState_t SystemState::previousBaseState = SYSTEM_STATE_BOOT;
ReadySubState_t SystemState::previousReadySubState = READY_SUBSTATE_IDLE;
Recibe comandos del usaurio por BLE:
data class ControlCommand (
    val type: ControlCommandType = ControlCommandType.CMD_DRIVE,
    val speed: Int = 0,          // 0 a 1023 (Sugerido para máxima resolución)
    val angle: Int = 0,          // 0-359 grados
    val distance: Int = 0,
    val timestamp: Int = (System.currentTimeMillis() and 0xFFFFFFFF).toInt(),
    val priority: Byte = 5,
    val status: Byte = 0x00,
    val targetMode: ControlMode = ControlMode.MANUAL
)
Según el tipo de comando sería la acción a ejecutar en el Master:
enum class ControlCommandType(val value: Byte) {
    CMD_STOP(0x00),     // Parada de emergencia
    CMD_DRIVE(0x01),              // Movimiento con velocidad+ángulo
    CMD_HEARTBEAT(0x02),
    CMD_READ_SENSORS(0x03),      // Leer sensores
    CMD_MOVE_DISTANCE(0x04),
    CMD_SET_MODE(0x05),          // Cambiar modo de operación
    CMD_STATUS(0x06),
    CMD_IDLE(0x07),
    CMD_READY(0x08),
    RESET_EMERGENCY(0x09),
    RECONNECT(0x0A),
    CMD_CALIBRATE(0x0B);         // Modo calibración
El usuario dispone en RemoteStickViewmodel de los métodos:
    fun setSystemBaseState(state: SystemBaseState) {
        _uiState.value = _uiState.value.copy(systemBaseState = state)
    }
    fun setReadySubMode(subMode: ReadySubState) {
        _uiState.value = _uiState.value.copy(readySubState = subMode)
        val command = ControlCommand(
            type = ControlCommandType.CMD_SET_MODE,
            targetMode = when(subMode) {
                ReadySubState.MANUAL -> ControlMode.MANUAL
                ReadySubState.AUTONOMOUS -> ControlMode.AUTOMATIC
                ReadySubState.IDLE -> ControlMode.MANUAL // O una lógica de reposo
            }
        )
        processAndSendCommand(command)
    }
Mediante los cuales el Master puede pasar de su estado inicial BOOT a IDLE - MANUAL o IDLE - AUTOMATIC.
Cuando los comandos BLE llegab al Master se activa:
void BluetoothLeConnect::CommandCallbacks::onWrite(NimBLECharacteristic* pCharacteristic) {
  NimBLEAttValue value = pCharacteristic->getValue();
// Se indica que llegó un camando nuevo 
  bleConnect->hasNewCommand = true;
    // Recibimos un comando estructurado
    if (value.length() == sizeof(BLECommand_t)) {
      // Copiar datos al comando  
      memcpy(&bleConnect->lastCommand, value.data(), sizeof(BLECommand_t));
    } ...
En la bleTask del Master:
if (ble.hasNewCommand) { // Solo si realmente llegó algo nuevo por BLE
            BLECommand_t bleCmd = ble.getLastCommand();
            // Se envia a la cola de la FSM
            if (xQueueSend(xBLECommandQueue, &bleCmd, 0) != pdTRUE) {
                Serial.println("⚠️ BLE: cola de comandos llena");
            } ...
En la masterFSMTask:
        while (xQueueReceive(xBLECommandQueue, &bleCmd, 0) == pdTRUE) {
            // La función handleBLECommand ahora recibe referencia a pendingSPICmd y pendingSPI
            handleBLECommand(bleCmd, pendingSPICmd, pendingSPI);
        }

        // 3. Actualizar la FSM según los datos del Slave
        updateFSMFromSlaveData(globalSensorData); ...
En handleBLECommand:
        case 0x05: // CMD_SET_MODE
                    SystemState::setBaseState(SYSTEM_STATE_READY);
                    if (cmd.targetMode == 0x02 || cmd.targetMode == 0x00) { // MANUAL o JOYSTICK
                        SystemState::setManualMode();
                    } 
                    else if (cmd.targetMode == 0x03) { // AUTOMATIC
                        SystemState::setAutonomousMode();
                    }
                    break; ...
Actualmente, cuando la App Android se inicia aparece una pantalla emergente que indica o bien "¡EMERGENCIA!" o "ERROR DE SISTEMA":   
             // ControlScreen
             // CAPA DE SEGURIDAD (Se muestra sobre todo lo demás)
            when (uiState.systemBaseState) {
                SystemBaseState.EMERGENCY -> {
                    SafetyOverlay(
                        title = "¡EMERGENCIA!",
                        message = "Obstáculo detectado o parada forzada.",
                        color = Color.Red,
                        actionLabel = "RESETEAR",
                        onAction = { viewModel.sendCommand(ControlCommand(ControlCommandType.RESET_EMERGENCY))}
                    )
                }
                SystemBaseState.ERROR -> {
                    SafetyOverlay(
                        title = "ERROR DE SISTEMA",
                        message = "Se perdió la comunicación con los motores.",
                        color = Color.Gray,
                        actionLabel = "REINTENTAR",
                        onAction = {
                            viewModel.sendCommand(ControlCommand(ControlCommandType.RECONNECT)) }
                    )
                }
Esto se debería a que al iniciar el Slave no estría listo o su estado no ha sido actualizado.
Para evitar la pantalla de "ERROR DE SISTEMA" en la spiMasterTask agregué en:
while(1) { ...
        ControlCommand_t reqCmd;
        reqCmd.type = CMD_READ_SENSORS;
        if (spiMaster.performSpiExchange(reqCmd, globalSensorData)){
            SystemState::updateSyncTime(millis());
        }
¿Cómo debería ser el control de la FSM de Slave para evitar estos problemas?
Para evitar que la app Android muestre inmediatamente los overlays de “ERROR DE SISTEMA” o “¡EMERGENCIA!” al arrancar, es necesario un control coordinado entre la FSM del Slave y la del Master, sobre todo en la fase de arranque. El problema surge porque el Master interpreta la ausencia de respuestas válidas como un error, y el Slave aún no ha notificado su estado real. Aquí te detallo **cómo diseñar correctamente la FSM del Slave** para que el sistema sea robusto desde el primer intercambio SPI.

## 1. Principios fundamentales

- **El Slave debe estar siempre listo para responder** una transacción SPI, incluso cuando sus motores no estén calibrados o esté en estado IDLE.  
- Cada trama de respuesta debe incluir **el estado actual del Slave** (campo `state` en `system` o flags en `motors`), para que el Master sepa exactamente en qué fase se encuentra.  
- Las transiciones de estado del Slave deben ser **no bloqueantes**, manejadas mediante una máquina de estados que se evalúa en cada ciclo.  
- La detección de emergencias (sobrecorriente, obstáculo, error de motor) la hace el propio Slave y lo refleja en la respuesta. El Master se limita a replicar ese estado en su UI.

## 2. Diseño de la FSM del Slave

### 2.1. Estados definidos
Ya tienes `SlaveState_t` con `IDLE, CALIBRATION, READY, EMERGENCY`. Añade uno de inicialización (opcional) si necesitas una fase de configuración interna al boot.

### 2.2. Transiciones controladas por comandos
Cuando el Master envía ciertos comandos, el Slave actualiza su estado interno:

| Comando recibido         | Acción en el Slave                                                                 |
|--------------------------|------------------------------------------------------------------------------------|
| `CMD_CALIBRATE`          | Entra en `CALIBRATION` e inicia el proceso de calibración de forma no bloqueante. |
| `CMD_READY`              | Si la calibración fue exitosa, pasa a `READY`. Si no, se mantiene o notifica error.|
| `CMD_STOP`               | Detiene motores, pero **no cambia de estado** (puede seguir en READY).             |
| `CMD_EMERGENCY`          | Fuerza el paso a `EMERGENCY` (por comando del usuario o por seguridad).            |
| `CMD_RESET_EMERGENCY`    | Sale de `EMERGENCY` solo si las condiciones de seguridad se han restablecido.      |
| `CMD_READ_SENSORS`       | No cambia el estado, simplemente prepara la telemetría.                            |
| `CMD_GET_SYSTEM`         | Ídem, pero devuelve datos del sistema.                                             |

### 2.3. Emergencias autónomas
El Slave debe monitorizar continuamente (por ejemplo, en la tarea de control de motores o en la SPI task) condiciones como:
- Sobrecorriente en algún motor.
- Temperatura excesiva.
- Fallo en el encoder.
- Pérdida de comunicación con sensores críticos.

Cuando se detecta una de ellas, el Slave **se auto‑transiciona a `EMERGENCY`** y lo refleja en la siguiente respuesta. Así el Master lo sabrá inmediatamente después de la próxima transacción SPI.

### 2.4. Procesamiento de comandos en el Slave
Dentro de `processReceivedCommand` (que se ejecuta en el contexto de la tarea SPI), evalúas el campo `type` y actualizas una variable global `current_state`. No realices acciones bloqueantes aquí; simplemente cambias el estado y, si es necesario, activas banderas para que otras tareas ejecuten la calibración, etc.

Ejemplo simplificado:
```cpp
void SPISlave::processReceivedCommand(const SPIFrame_t& rxFrame) {
    // ... copia de comando y semáforos ...
    switch (rxFrame.payload.type) {
        case CMD_CALIBRATE:
            if (current_state != EMERGENCY) {
                current_state = SLAVE_STATE_CALIBRATION;
                startCalibration(); // bandera para la tarea de calibración
            }
            break;
        case CMD_READY:
            if (current_state == SLAVE_STATE_CALIBRATION && calibration_ok) {
                current_state = SLAVE_STATE_READY;
            }
            break;
        case CMD_EMERGENCY:
            current_state = SLAVE_STATE_EMERGENCY;
            break;
        case CMD_RESET_EMERGENCY:
            if (current_state == SLAVE_STATE_EMERGENCY && checkSafeConditions()) {
                current_state = SLAVE_STATE_IDLE; // o al estado previo
            }
            break;
        // ... otros comandos
    }
    // Guardar el tipo de respuesta que se debe preparar
    if (rxFrame.payload.type == CMD_READ_SENSORS) pending_response_type = TYPE_SENSORS;
    else if (rxFrame.payload.type == CMD_GET_SYSTEM || 
             rxFrame.payload.type == CMD_CALIBRATE) pending_response_type = TYPE_SYSTEM;
    // ...
}
```

### 2.5. Preparación de la respuesta
En `prepareResponse`, además de rellenar los datos de sensores o sistema, **siempre incluye el estado actual del Slave**:

- Si respondes con `TYPE_SENSORS`:
  - El campo `motor_flags` puede contener bits de error (sobrecorriente, stall, etc.) que indican problemas.
  - Puedes dedicar un bit o combinación para señalar que el Slave está en EMERGENCY.  
  - Pero también es buena práctica que el `ResponseType` sea `TYPE_SYSTEM` y el campo `state` contenga directamente el `SlaveState_t`. Para simplificar, podrías responder siempre con `TYPE_SYSTEM` cuando el estado no sea READY, o incluso añadir un campo de estado en la unión de sensores (p.ej. usando `reserved` para el estado).

Alternativa más limpia: modifica la estructura de respuesta para tener un campo fijo de estado del Slave en los primeros bytes, independientemente del payload. Pero si no quieres cambiar la estructura, usa la unión `system` para reportar estado y calibración cada vez que el Master pida `CMD_GET_SYSTEM` (y también en el arranque).

De cualquiera de las formas, el Master debe poder leer ese campo.

## 3. Estrategia de arranque del Master y su FSM

Aunque la pregunta se centra en el Slave, para eliminar la pantalla inicial de error debes ajustar también el lado Master:

- **No declares `SYSTEM_STATE_ERROR` al primer fallo de SPI**. Mantén un contador de intentos fallidos; solo pasa a ERROR tras 3‑5 fallos consecutivos.
- Al arrancar, el Master está en `SYSTEM_STATE_BOOT` y su UI debería mostrar un “Conectando…” en lugar de un overlay de error.
- En cuanto se reciba la primera respuesta SPI exitosa, el Master puede transicionar a `SYSTEM_STATE_READY` (si el Slave reporta `READY`) o a un estado intermedio.
- El campo `slave_state` (o el `state` del payload de sistema) que envíe el Slave permite al Master mapear directamente a su `SystemBaseState_t`.

Por ejemplo, en `updateFSMFromSlaveData`:
```cpp
switch (sensorData.slave_state) {
    case SLAVE_STATE_IDLE:
        SystemState::setBaseState(SYSTEM_STATE_READY);
        SystemState::setIdleSubState(); // IDLE
        break;
    case SLAVE_STATE_READY:
        SystemState::setBaseState(SYSTEM_STATE_READY);
        // El substate lo decide el comando BLE (MANUAL/AUTONOMOUS)
        break;
    case SLAVE_STATE_EMERGENCY:
        SystemState::setBaseState(SYSTEM_STATE_EMERGENCY);
        break;
    // ...
}
```
Y la comunicación periódica que ya implementaste con `CMD_READ_SENSORS` mantiene actualizado ese dato.

## 4. Ejemplo de flujo de inicio exitoso

1. **Slave boot** → `current_state = SLAVE_STATE_IDLE`. Responde a cualquier SPI con `TYPE_SYSTEM` (o `TYPE_SENSORS` pero con flags indicando estado IDLE).
2. **Master boot** → `SYSTEM_STATE_BOOT`. SPI task comienza a enviar `CMD_READ_SENSORS` cada ciclo.
3. Tras la primera respuesta válida, el Master ve `slave_state = IDLE` → transición a `SYSTEM_STATE_READY` + substate `IDLE`.
4. La app solo muestra el overlay de EMERGENCY cuando el estado es `SYSTEM_STATE_EMERGENCY`, y el de ERROR cuando se pierde comunicación durante varios ciclos.
5. El usuario, mediante la app, envía `CMD_CALIBRATE`, `CMD_READY`, etc. El Slave los procesa y actualiza su estado; el Master detecta los cambios vía las respuestas periódicas y actualiza su propia FSM.

## 5. Conclusión

La clave es que el Slave:
- **Nunca deje de responder** a las transacciones SPI.
- **Reporte siempre su estado real** en la trama de respuesta.
- **Transite a EMERGENCY automáticamente** ante fallos de hardware y se recupere solo por comando explícito o cuando la condición desaparezca.

Y que el Master:
- **Tolere algunos fallos de comunicación** antes de mostrar error.
- Muestre una pantalla de “Conectando” en BOOT.
- Mapee el estado reportado por el Slave a su propia FSM.

Con estas pautas, la app jamás mostrará un error al iniciar si el Slave está funcionando, y reflejará fielmente la realidad del sistema.
En la comunicación Master-Slave se envían comandos 
// Payload Master -> Slave (8 bytes)
typedef struct __attribute__((packed)) {
    uint8_t type;          // ControlCommandType
    int16_t speed;         
    int16_t angle;               
    uint16_t timestamp;
    uint8_t state;        // Padding para llegar a 10 bytes
} ControlCommand_t;

Dentro de un frame:
// Estructura Master -> Slave (Total: 2+10+2 = 14 bytes)
typedef struct __attribute__((packed)) {
    uint8_t msg_id;              // ID de mensaje para tracking
    uint8_t magic_word;           // 0xA5    
    ControlCommand_t payload;     // 8 bytes
    uint8_t padding[4]; // 👈 Esto completa los 16 bytes (1+1+8+4+2 = 16)
    uint16_t checksum;            // 2 bytes
} SPIFrame_t;
El campo type se especifica en el enum ControlCommandType:
typedef enum : uint8_t {
    CMD_STOP = 0,
    CMD_DRIVE = 1,
    CMD_HEARTBEAT = 2,
    CMD_READ_SENSORS = 3,
    CMD_GET_SYSTEM = 4,
    CMD_IDLE = 5,
    CMD_READY = 6,
    CMD_CALIBRATE = 7,
    CMD_EMERGENCY = 8,
    CMD_STATUS = 9,
    CMD_RESET_EMERGENCY = 10,
    CMD_RECONNECT = 11
} ControlCommandType_t;

Los tipos del 5 al 8 se usan para pedir cambio de estado:

// Estados del Slave
typedef enum {
    SLAVE_STATE_IDLE = 0,
    SLAVE_STATE_CALIBRATION,
    SLAVE_STATE_READY,
    SLAVE_STATE_EMERGENCY
} SlaveState_t;

El comando CMD_READ_SENSORS se utiliza para pedir telemetría al sonar.
La respuesta se envía en una unión de dos estructuras: "motors" y "system"
El tipo de respuesta se indica en en campo: ResponseType  type;  (Offset 2: 0 = Telemetría Motor, 1 = Sistema)

typedef enum : uint8_t {
    TYPE_SENSORS = 0,
    TYPE_SYSTEM = 1,
} ResponseType;

// Slave -> Master (16 bytes total)
#pragma pack(push, 1)
typedef struct {
    // --- CONTROL & ALINEACIÓN (4 bytes) ---
    uint8_t  msg_id;       // Offset 0
    uint8_t  magic_word;   // Offset 1 (0x5A)
    ResponseType  type;         // Offset 2 (0=Telemetría Motor, 1=Sistema)
    uint8_t  last_rx_id; // Offset 3 (ERRORES: Overcurrent, Temp, Stall)

    // --- PAYLOAD ALINEADO A 4-BYTES (Offset 4) ---
    union {
        struct {
            int16_t  rpm_left;   // Bytes 4-5 (Si tienes encoders)
            int16_t  rpm_right;  // Bytes 6-7
            uint16_t a_vel; // Bytes 8-9 (Velocidad de acercamiento, calculada por el Slave)
            uint16_t distance;    // Bytes 10-11 (Distancia del sonar)
            uint8_t  motor_flags; // Byte 12 (Bits de error: Overcurrent, Stall, etc)
            uint8_t reserved;   // Byte 13
        } motors;

        struct {
            uint16_t K_fixed;    // Bytes 4-5
            uint16_t tau_fixed;  // Bytes 6-7
            uint8_t  progress;   // Byte 8
            uint8_t  state;      // Byte 9
            uint8_t  calibration_valid; // Byte 10 (1=K/Tau válidos, 0=Inválidos)
            uint8_t pad[3];     // Bytes 11-13
        } system;
    } payload;

    // --- INTEGRIDAD (2 bytes) ---
    uint16_t checksum;     // Offset 14-15
} SPIResponseFrame_t; 
#pragma pack(pop)

typedef struct __attribute__((packed)) {
    uint8_t status;         // Estado del sistema (bits de error, etc)
    uint16_t distance;      // Distancia del sonar (mm)
    uint16_t a_vel;         // Telemetría motores
    int16_t left_speed;     // Telemetría motores
    int16_t right_speed;
    uint8_t slave_state;    // Estado interno del Slave (bits de error, modo, etc)
} SPIResponsePayload_t;


El flujo de los datos desde su llagada por SPI sería:
En 
void spiSlaveTask(void* pvParameters){... 
      while(1) {... spiSlave.processSPICommunication();
      }
} ->
void SPISlave::processSPICommunication(){...
     // Nota: spi_rx_buffer es puntero, rx_frame es objeto (usamos &)
     memcpy(&rx_local, spi_rx_buffer, sizeof(SPIFrame_t)); // Se copia el buffer rx en rx_local
     // Procesar el comando
     if (rx_local.magic_word == 0xA5) processReceivedCommand(rx_local);
    
    // PREPARAR LA RESPUESTA PARA LA SIGUIENTE VEZ
    // Usamos una variable local para construir la respuesta tranquilamente
    SPIResponseFrame_t nextResponse;
    prepareResponse(nextResponse); 
} ->
void SPISlave::processReceivedCommand(const SPIFrame_t& rxFrame){
    // 2. Guaradr y Señalar que hay nuevo comando        
    if (xSemaphoreTake(cmd_mutex, pdMS_TO_TICKS(10)) == pdTRUE) {
        last_command = rxFrame.payload;
        xSemaphoreGive(cmd_mutex); // Liberar para que MotorTask lo procese
        
    }
     xSemaphoreGive(cmd_ready_sem);   
}
Dado que la respuesta va a depender del tipo de comando, es decir, por ejemplo, un comando CMD_READ_SENSORS va a originar una respuesta ResponseType  type= TYPE_SENSORS; // = 0 = Telemetría ¿Cómo debemos implementar 
void SPISlave::prepareResponse(SPIResponseFrame_t &txFrame){
   memset(&txFrame, 0, sizeof(SPIResponseFrame_t)); // Limpiar todo, incluyendo padding
    if (xSemaphoreTake(response_mutex, pdMS_TO_TICKS(10)) != pdTRUE) return;
    // Rellenar la estructura de respuesta
    txFrame.msg_id = getNextMsgId(); // Opcional: podrías implementar un contador de mensajes
    // 1. Magic word
    txFrame.magic_word = SPI_MAGIC_SLAVE;
    // 2. Tipo de respuesta
    // Acá es dónde se presenta la duda, ya que necesitaríamos saber el tipo de comando que llegó
    txFrame.type = TYPE_SENSORS; // Por defecto, respondemos con datos de sensores
    txFrame.payload.motors.motor_flags = 0;
    
    // Motores (Verificar que el puntero no sea NULL antes de usar ->)
    if (motor_controller != nullptr && motor_controller->isInitialized()) {
        txFrame.payload.motors.rpm_left = motor_controller->getCurrentLeft();
        txFrame.payload.motors.rpm_right = motor_controller->getCurrentRight();
    }
    // Bit 0: Motores parados
    if (motor_controller->getTargetLeft() == 0 && motor_controller->getTargetRight() == 0) {
       txFrame.payload.motors.motor_flags |= 0x01; // Bit 0: motores parados
    } 
    else {
            txFrame.payload.motors.motor_flags = 0x80; // Error: No vinculado o no inicializado
        }
}