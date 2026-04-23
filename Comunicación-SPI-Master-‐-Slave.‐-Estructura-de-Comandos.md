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

Para implementar prepareResponse correctamente, necesitas que la respuesta refleje el tipo de comando que se recibió en la transacción SPI anterior. En tu flujo actual, cuando el maestro envía un comando, el esclavo lo procesa y prepara la respuesta para la siguiente transacción. Por lo tanto, la función debe conocer el tipo de comando recibido para decidir si el payload debe ser de telemetría de sensores (TYPE_SENSORS) o de sistema (TYPE_SYSTEM), y rellenar los campos correspondientes.

El enfoque más limpio es guardar una bandera de tipo de respuesta durante el procesamiento del comando, y luego usarla en prepareResponse. Como todo se ejecuta dentro de la misma tarea SPI, no hay problemas de concurrencia (aunque igual respetemos los mutex ya definidos).

Propuesta de implementación

1. Ampliar la clase SPISlave

Agrega miembros para almacenar el tipo de respuesta pendiente y el msg_id del último comando recibido (para llenar last_rx_id):

```cpp
class SPISlave {
    // ... existentes ...
    ResponseType pending_response_type;
    uint8_t last_rx_msg_id;
    // ...
};
```

Inicialízalos en el constructor:

```cpp
pending_response_type = TYPE_SENSORS; // por defecto
last_rx_msg_id = 0;
```

2. Modificar processReceivedCommand

Dentro de esta función, después de copiar el comando, determina el tipo de respuesta en función de rxFrame.payload.type:

```cpp
void SPISlave::processReceivedCommand(const SPIFrame_t& rxFrame) {
    // ... (tu código de mutex y semáforo actual) ...

    // Guardar el tipo de comando para la respuesta
    switch (rxFrame.payload.type) {
        case CMD_READ_SENSORS:
            pending_response_type = TYPE_SENSORS;
            break;
        case CMD_GET_SYSTEM:
        case CMD_CALIBRATE:
        case CMD_STATUS:        // si también devuelve datos de sistema
            pending_response_type = TYPE_SYSTEM;
            break;
        default:
            // Para comandos como STOP, DRIVE, HEARTBEAT...
            // (puedes mantener el último tipo o un valor por defecto)
            pending_response_type = TYPE_SENSORS; 
            break;
    }

    // Guardar el msg_id del maestro para reflejarlo en last_rx_id
    last_rx_msg_id = rxFrame.msg_id;
}
```

3. Implementar prepareResponse

Ahora la función sabe qué tipo de respuesta generar y llena la unión correctamente. Aquí un ejemplo completo que incluye datos realistas obtenidos de tus controladores/sensores:

```cpp
void SPISlave::prepareResponse(SPIResponseFrame_t &txFrame) {
    // 1. Limpiar todo el frame
    memset(&txFrame, 0, sizeof(SPIResponseFrame_t));

    // 2. Campos fijos
    txFrame.msg_id      = getNextMsgId();       // contador local de respuestas
    txFrame.magic_word  = SPI_MAGIC_SLAVE;      // 0x5A
    txFrame.type        = pending_response_type;
    txFrame.last_rx_id  = last_rx_msg_id;       // para que el maestro sepa a qué comando responde

    // 3. Proteger acceso a datos compartidos (motores, sistema, etc.)
    if (xSemaphoreTake(response_mutex, pdMS_TO_TICKS(10)) != pdTRUE) {
        return; // no se pudo obtener el mutex, se envía frame vacío (pero con magic)
    }

    // 4. Rellenar payload según el tipo
    if (pending_response_type == TYPE_SENSORS) {
        // ----- Telemetría de motores y sonar -----
        if (motor_controller != nullptr && motor_controller->isInitialized()) {
            txFrame.payload.motors.rpm_left  = motor_controller->getCurrentLeft();
            txFrame.payload.motors.rpm_right = motor_controller->getCurrentRight();
            // Bandera de motores parados
            if (motor_controller->getTargetLeft() == 0 && 
                motor_controller->getTargetRight() == 0) {
                txFrame.payload.motors.motor_flags |= 0x01;
            }
        } else {
            // Error: controlador no disponible
            txFrame.payload.motors.motor_flags = 0x80;
        }

        // Datos del sonar (ejemplo)
        if (sonar_sensor != nullptr) {
            txFrame.payload.motors.distance = sonar_sensor->getDistance();
        }

        // Velocidad de acercamiento (calculada por el esclavo)
        txFrame.payload.motors.a_vel = calculateApproachVelocity();

    } else if (pending_response_type == TYPE_SYSTEM) {
        // ----- Información de sistema / calibración -----
        // Supongamos que tienes un objeto system_info
        txFrame.payload.system.K_fixed  = system_info.K_fixed;
        txFrame.payload.system.tau_fixed = system_info.tau_fixed;
        txFrame.payload.system.progress  = system_info.calibration_progress;
        txFrame.payload.system.state     = static_cast<uint8_t>(system_info.current_state);
        txFrame.payload.system.calibration_valid = system_info.is_calibrated ? 1 : 0;
        // El padding[3] ya fue limpiado con memset
    }

    xSemaphoreGive(response_mutex);

    // 5. Calcular checksum (CRC16, suma de complemento, etc.)
    //    Ejemplo con una función hipotética:
    // txFrame.checksum = calculateChecksum((uint8_t*)&txFrame, sizeof(SPIResponseFrame_t) - sizeof(uint16_t));
    // Asegúrate de que tu implementación de checksum excluya el campo checksum mismo.
}
```

4. Ajustar la llamada en processSPICommunication

La llamada se mantiene igual, pero ahora prepareResponse tiene acceso al tipo correcto:

```cpp
void SPISlave::processSPICommunication() {
    // ... (copiar spi_rx_buffer a rx_local, verificar magic) ...
    if (rx_local.magic_word == 0xA5) {
        processReceivedCommand(rx_local);
    }
    SPIResponseFrame_t nextResponse;
    prepareResponse(nextResponse);
    // ... (copiar nextResponse al buffer de transmisión para la siguiente transacción SPI) ...
}
```

Consideraciones adicionales

· Comandos que no requieren datos específicos: Si recibes CMD_STOP o CMD_DRIVE, la respuesta puede mantener el último tipo válido o simplemente devolver el estado actual de los sensores (como hiciste por defecto). La lógica del maestro debe saber ignorar el payload si no le interesa.
· Sincronización: Los datos de motores/sistema podrían actualizarse en otra tarea. response_mutex (o un mutex específico) evita lecturas inconsistentes.
· Checksum: No lo cálculo en el ejemplo; deberás implementarlo según tu protocolo.
· Inicialización: Asegúrate de que pending_response_type tenga un valor sensato antes de la primera respuesta (p. ej. TYPE_SENSORS).
· Comando CMD_HEARTBEAT: Puede simplemente responder con el último tipo de telemetría para mantener vivo el enlace sin cambiar nada.

Con esta estructura, cada respuesta SPI reflejará correctamente la naturaleza del último comando recibido, y tu comunicación maestro-esclavo será robusta y predecible.