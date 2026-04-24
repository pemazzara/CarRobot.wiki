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
Esto se debería a que al iniciar el Slave no estría listo o su estado no ha sido actualizado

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