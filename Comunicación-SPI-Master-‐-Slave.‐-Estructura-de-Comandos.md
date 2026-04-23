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
    CMD_IDLE = 4,
    CMD_READY = 5,
    CMD_CALIBRATE = 6,
    CMD_EMERGENCY = 7,
    CMD_STATUS = 8,
    CMD_RESET_EMERGENCY = 9,
    CMD_RECONNECT = 10,
} ControlCommandType_t;

Los tipos del 4 al 7 se usan para pedir cambio de estado:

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
Es decir, por ejemplo, un comando