En la comunicación Master-Slave se envían comandos de los tipos:
typedef enum : uint8_t {
    CMD_STOP = 0,
    CMD_DRIVE = 1,
    CMD_HEARTBEAT = 2,
    CMD_READ_SENSORS = 3,
    CMD_SET_STATE = 5,
    CMD_STATUS = 6,
    CMD_RESET_EMERGENCY = 9,
    RECONNECT = 10,
} ControlCommandType_t;

Con CMD_SET_STATE pedimos cambios de estado:

// Estados del Slave
typedef enum {
    SLAVE_STATE_IDLE = 0,
    SLAVE_STATE_CALIBRATION,
    SLAVE_STATE_READY,
    SLAVE_STATE_EMERGENCY
} SlaveState_t;