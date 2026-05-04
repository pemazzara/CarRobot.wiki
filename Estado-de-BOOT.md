El estado **BOOT** es el "apretón de manos" inicial y la zona de seguridad del sistema. En una arquitectura Master-Slave (como la que estás construyendo con un ESP32 Master y un Slave), su utilidad no es solo estética, sino funcional y crítica para la estabilidad del hardware.

Aquí te detallo las 4 utilidades principales del estado **BOOT**:

### 1. Inicialización de Periféricos y Pilas (Stacks)
Antes de que el Master pueda tomar decisiones (IDLE) o moverse (READY), necesita asegurarse de que sus propios "órganos" funcionan. En el estado BOOT el Master realiza:
*   **Arranque del Stack Bluetooth:** Inicializar el servidor BLE y los servicios de telemetría.
*   **Setup del SPI Master:** Configurar la velocidad del bus y los pines de *Chip Select*.
*   **Autenticación de Sensores Locales:** Si el Master tiene un IMU (Giroscopio) o un monitor de batería, aquí se verifica que respondan correctamente por I2C.

### 2. Sincronización y "Handshake" con el Slave
El Master no sabe en qué punto de su propio arranque está el Slave. El estado **BOOT** sirve para esperar a que el Slave esté listo:
*   El Master envía tramas NOP (No Operation) o comandos `GET_SYSTEM` repetidamente.
*   Hasta que el Slave no responde con una trama válida (validación de CRC16 correcta), el Master no permite la transición a **IDLE**.
*   Esto evita que la App de Android muestre datos basura o que el Master intente enviar un comando de movimiento a un Slave que aún está "despertando".

### 3. Recuperación de Parámetros de Memoria (NVS)
En el BOOT es donde el Master lee de la memoria no volátil (Flash/EEPROM) los últimos datos conocidos:
*   **Constantes de Calibración:** Cargar los valores de $K$ (ganancia) y $\tau$ (constante de tiempo) calculados previamente para no tener que calibrar el robot cada vez que se enciende.
*   **Identificador de Sesión:** Preparar los datos que se enviarán a la App de Android para identificar el robot.

### 4. Seguridad de "Puesta en Marcha" (Anti-Jerk)
Imagina que apagas el robot mientras el joystick de la App estaba inclinado hacia adelante. Si el sistema arrancara directamente en **READY**, el robot podría dar un salto brusco al recibir energía.
*   El estado **BOOT** actúa como una barrera. Obliga a que el sistema pase por un flujo controlado: `BOOT` → `IDLE` (espera de conexión) → `CALIBRATION` (opcional) → `READY`.

---

### ¿Cómo se ve en la lógica de tu Master?

```cpp
case MASTER_STATE_BOOT:
    // 1. Intentar comunicación con el Slave
    if (spi_communicate(CMD_GET_SYSTEM)) { 
        // Si el Slave responde algo coherente...
        slaveDetected = true;
    }

    // 2. Verificar si el BLE está listo para recibir la App
    if (bleService.isStarted() && slaveDetected) {
        Serial.println("🚀 Master: Sistema listo. Pasando a IDLE.");
        transitionTo(MASTER_STATE_IDLE);
    } else {
        // Reintentar o parpadear LED de error si pasa mucho tiempo
        if (millis() - stateStartTime > 5000) {
             Serial.println("⚠️ Master: Error de sincronización con Slave.");
        }
    }
    break;
```



### Resumen
El estado **BOOT** garantiza el **determinismo**. Asegura que para cuando tu App de Android se conecte, el Master ya haya comprobado que el Slave está vivo, que los sensores están calibrados y que el bus de datos es confiable. Es el filtro que evita que un error de hardware se convierta en un accidente físico.

¿Tienes pensado implementar algún tipo de "self-test" (autodiagnóstico) en este estado antes de pasar a IDLE, o prefieres que pase lo más rápido posible?