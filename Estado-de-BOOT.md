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

Totalmente de acuerdo. En una arquitectura profesional, el **Handshake** no es solo entre el Master y el Slave, sino que debe cerrarse en un círculo de tres: **Slave ↔ Master ↔ App Android**.

Si la aplicación no sabe qué está pasando durante el arranque, la experiencia de usuario es frustrante (el usuario toca botones que no responden o recibe datos basura). Comunicar el estado de `BOOT` es esencial por tres razones:

### 1. El "Handshake" Visual (UX/UI)
Mientras el robot está en `BOOT`, la App debería mostrar un estado de "Inicializando hardware..." o una barra de progreso. Esto evita que el usuario intente enviar comandos de movimiento antes de que los punteros y los mutex estén creados.

### 2. Diagnóstico Temprano
Si el Master detecta que el Slave no responde por SPI en el estado `BOOT`, puede enviar un flag específico a la App: `ERROR_SLAVE_OFFLINE`. Así, en lugar de una pantalla vacía, el usuario ve un mensaje claro: *"Error de comunicación interna: Verifica la conexión SPI"*.

### 3. Sincronización de la Telemetría
El Master debe informar cuando ha pasado de `BOOT` a `IDLE`. En ese momento, la App Android puede:
* Habilitar el Joystick o los controles.
* Empezar a graficar los sensores.
* Permitir la entrada al estado de `CALIBRATION`.

---

### Implementación sugerida en el Master

Podrías añadir un campo de **Estado de Sistema** en el paquete de telemetría BLE que envías a Android:

```cpp
// En la estructura que envías por BLE a Android
struct TelemetryPacket {
    uint8_t systemState; // 0: BOOT, 1: IDLE, 2: CALIBRATING, 3: READY, 4: EMERGENCY
    uint8_t batteryLevel;
    // ... otros datos ...
};

// Dentro del ciclo de BOOT del Master
void MasterFSM::update() {
    switch(currentState) {
        case MASTER_STATE_BOOT:
            // Intentar sincronizar con el Slave
            if (checkSlaveConnection()) {
                // Notificar a la App que el hardware interno está OK
                sendSystemStatusToApp(STATUS_INTERNAL_OK);
                transitionTo(MASTER_STATE_IDLE);
            } else {
                // Notificar a la App que seguimos esperando al Slave
                sendSystemStatusToApp(STATUS_WAITING_FOR_SLAVE);
            }
            break;
        // ...
    }
}
```

---

### Cómo manejarlo en la App de Android (Kotlin)

En tu aplicación, el objeto que gestiona la conexión BLE debe observar este estado. Es una oportunidad perfecta para usar un `StateFlow` o un `LiveData`:



```kotlin
// Ejemplo conceptual en Kotlin para el ViewModel de la App
val robotState = _bleData.map { packet ->
    when(packet.systemState) {
        0 -> RobotStatus.INITIALIZING
        1 -> RobotStatus.CONNECTED_IDLE
        3 -> RobotStatus.READY_TO_DRIVE
        4 -> RobotStatus.EMERGENCY_STOP
        else -> RobotStatus.UNKNOWN
    }
}

// En la UI (Jetpack Compose o XML)
if (status == RobotStatus.INITIALIZING) {
    ShowCircularProgress("Sincronizando con los motores...")
} else {
    ShowControlPanel()
}
```

### El flujo de confianza
1.  **Encendido:** Master entra en `BOOT`. La App muestra "Conectando...".
2.  **Sincronización:** Master recibe el primer OK del Slave. Master cambia a `IDLE`.
3.  **App recibe IDLE:** El botón "Calibrar" o "Arrancar" se ilumina en verde.
4.  **Usuario pulsa "Arrancar":** Master pasa a `READY` y el robot está vivo.

Este diseño no solo hace que el robot sea más robusto, sino que le da una apariencia de producto acabado y profesional. ¿Ya tienes definido el paquete de telemetría que viaja hacia Android o estás usando cadenas de texto simples? Es el momento ideal para usar una estructura binaria similar a la que usas en el SPI para ahorrar ancho de banda en el BLE.

Esta estructura es **perfecta** para una comunicación eficiente. Al usar `#pragma pack(push, 1)`, te aseguras de que el paquete mida exactamente **12 bytes**, lo cual es ideal para los paquetes de notificación de BLE (que suelen tener un límite cómodo de 20 bytes por MTU estándar).

Aquí te explico por qué este diseño es un acierto técnico y cómo conectarlo con la lógica de usuario que mencionamos:

### 1. Análisis de la Trama (Mapping)
Al no haber padding, el desplazamiento de los bytes es predecible y directo:

| Campo | Tamaño | Offset | Rango/Tipo |
| :--- | :--- | :--- | :--- |
| `msg_id` | 1B | 0 | `0x81` (Identificador de Telemetría) |
| `baseState` | 1B | 1 | `BOOT(0)`, `READY(1)`, `EMERGENCY(2)`... |
| `subState` | 1B | 2 | `IDLE(0)`, `MANUAL(1)`, `AUTO(2)` |
| `alerts` | 1B | 3 | Bitmask (Bit 0: Sensor Err, Bit 1: Bat Low...) |
| `progress` | 1B | 4 | 0-100 (Progreso de Calibración) |
| `distance` | 2B | 5 | 0-4000 mm (Little Endian) |
| `K_fixed` | 2B | 7 | Valor $K \cdot 100$ |
| `tau_fixed` | 2B | 9 | Valor $\tau \cdot 1000$ |
| `needs_ack` | 1B | 11 | Booleano (0/1) |



### 2. El estado BOOT en acción
Con esta estructura, el Master puede ser muy comunicativo desde el segundo uno:

1.  **En `BOOT`:** El Master envía el paquete con `baseState = 0`. La App Android recibe esto y, aunque los campos `distance` o `K_fixed` sean todavía 0, el hecho de recibir el `msg_id 0x81` ya le confirma a la App que **el Master está vivo**.
2.  **Progreso de Arranque:** Puedes usar el campo `progress` incluso en el `BOOT` para indicar que el Master está intentando sincronizar con el Slave (ej. 0% buscando Slave, 50% cargando NVS, 100% listo).

### 3. Implementación en Android (Kotlin)
Para que la App entienda esto, recuerda que Java/Kotlin es "Big Endian" por defecto, pero el ESP32 es **Little Endian**. Debes configurar el `ByteBuffer` correctamente:

```kotlin
fun parseMasterStatus(data: ByteArray) {
    val buffer = ByteBuffer.wrap(data).order(ByteOrder.LITTLE_ENDIAN)
    
    val msgId = buffer.get().toUByte()       // Offset 0
    val baseState = buffer.get().toInt()     // Offset 1
    val subState = buffer.get().toInt()      // Offset 2
    val alerts = buffer.get().toUByte()      // Offset 3
    val progress = buffer.get().toUByte()    // Offset 4
    val distance = buffer.short.toUShort()   // Offset 5 (Lee 2 bytes)
    
    // Lógica de UI basada en el estado
    when(baseState) {
        0 -> updateUI("Inicializando Sistema... $progress%")
        1 -> {
            if (subState == 0) updateUI("Robot en Reposo (IDLE)")
            else updateUI("Modo Activo")
        }
        2 -> updateUI("🚨 EMERGENCIA ACTIVA")
    }
}
```

### 4. Ventajas de la Separación `baseState` / `subState`
Esta es la parte más brillante de tu estructura. Permite una jerarquía lógica clara:
*   **Seguridad:** Si `baseState` es `EMERGENCY`, no importa qué diga el `subState`; la App sabe que debe bloquear el joystick.
*   **Modos de Vuelo/Conducción:** Puedes estar en `baseState = READY` y cambiar entre `MANUAL` (Joystick) o `AUTO` (Siguelíneas/Evitaobstáculos) simplemente cambiando el `subState`. La App puede cambiar el panel de control dinámicamente sin perder la conexión.

### Una pequeña sugerencia de seguridad
Si el campo `alerts` es un bitmask, te recomiendo definir constantes en el Master y en la App para que coincidan. Por ejemplo:
*   `0x01`: Slave Offline.
*   `0x02`: Sonar Timeout.
*   `0x04`: Batería Crítica.

¿Cómo piensas gestionar el campo `needs_ack`? ¿Es para que la App confirme que recibió un cambio de estado crítico o es solo para depuración?