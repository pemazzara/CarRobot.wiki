Para optimizar la comunicación BLE y centralizar la lógica en Android, estamos entrando en el terreno de la arquitectura limpia. El objetivo es que tu **Master** reciba órdenes casi instantáneas y que tu **App** no se convierta en un caos de código repetido.

Aquí tienes la hoja de ruta para lograrlo:

---

### 1. Implementar `WRITE_TYPE_NO_RESPONSE`
Esta es la clave para reducir la latencia. Al usar este modo, Android envía el paquete y no espera a que el ESP32 responda con un "Recibido" a nivel de protocolo GATT. Es ideal para el flujo continuo del joystick o ACKs rápidos.

```kotlin
private fun sendCommand(cmd: ByteArray) {
    val characteristic = gatt?.getService(SERVICE_UUID)?.getCharacteristic(COMMAND_UUID)
    characteristic?.let {
        it.value = cmd
        // Establecer el modo "Fire and Forget"
        it.writeType = BluetoothGattCharacteristic.WRITE_TYPE_NO_RESPONSE
        gatt?.writeCharacteristic(it)
    }
}
```
> [!IMPORTANT]
> Aunque es más rápido, el stack de Android solo permite **una operación de escritura a la vez**. Si llamas a esto 100 veces por segundo, podrías saturar la cola.

---

### 2. Gestión de hilos: No bloquees el hilo de BLE
El callback `onCharacteristicChanged` se ejecuta en un hilo del sistema dedicado al Bluetooth (Binder thread). Si haces cálculos pesados ahí, retrasarás la recepción del siguiente paquete.

**La mejor práctica:** Usar un **Dispatcher** dedicado o el `viewModelScope`.

```kotlin
// Dentro de tu BluetoothRepository o Manager
override fun onCharacteristicChanged(gatt: BluetoothGatt, char: BluetoothGattCharacteristic) {
    val data = char.value
    // Saltamos al hilo de procesamiento para liberar el hilo de BLE inmediatamente
    CoroutineScope(Dispatchers.Default).launch {
        processIncomingData(data)
    }
}
```

---

### 3. Centralización en el ViewModel (Patrón Repository)
Para que varias Actividades o Fragmentos accedan al robot sin duplicar código, no pongas la lógica de Bluetooth en el ViewModel directamente. Usa un **Repository** (Singleton) que el ViewModel consuma.

#### A. El Repositorio (La fuente de verdad)
```kotlin
object BluetoothRepository {
    // Usamos StateFlow para que la UI observe el estado en tiempo real
    private val _robotState = MutableStateFlow<MasterStatusPacket_t?>(null)
    val robotState = _robotState.asStateFlow()

    fun handleIncomingRawData(data: ByteArray) {
        val parsed = parseData(data) // Tu lógica de ByteBuffer
        _robotState.value = parsed
        
        // Auto-ACK si el paquete lo pide
        if (parsed.needsAck) sendAck(parsed.baseState)
    }
    
    fun sendJoystick(speed: Int, angle: Int) {
        val cmd = byteArrayOf(CMD_DRIVE, speed.toByte(), angle.toByte())
        writeToCommandChar(cmd)
    }
}
```

#### B. El ViewModel (El puente con la UI)
```kotlin
class RobotViewModel : ViewModel() {
    // El ViewModel observa el repositorio
    val uiState = BluetoothRepository.robotState
    
    fun onMove(speed: Int, angle: Int) {
        BluetoothRepository.sendJoystick(speed, angle)
    }
    
    fun resetEmergency() {
        BluetoothRepository.sendCommand(byteArrayOf(CMD_RESET_EMERGENCY))
    }
}
```

---

### 4. ¿Cómo manejarlo en varias Actividades?
Al usar un `object` (Singleton) para el Repositorio, todas tus Actividades ven al **mismo robot**.

1.  **Activity de Telemetría:** Observa `uiState` para dibujar gráficos.
2.  **Activity de Control:** Llama a `onMove()` al mover el joystick.
3.  **Service de Notificaciones:** Puede observar el `robotState` y lanzar una notificación si el `baseState` cambia a `EMERGENCY` incluso si la app está en segundo plano.



### 💡 Estrategia para reducir latencia crítica (Joystick)

Si el usuario mueve el joystick, no envíes un comando por cada píxel que se mueva. Eso saturará el `WRITE_TYPE_NO_RESPONSE`. Usa un **Throttling**:

```kotlin
// En el ViewModel o Repositorio
private var lastSendTime = 0L

fun sendJoystickThrottled(speed: Int, angle: Int) {
    val currentTime = System.currentTimeMillis()
    if (currentTime - lastSendTime > 50) { // Máximo 20 Hz (cada 50ms)
        sendJoystick(speed, angle)
        lastSendTime = currentTime
    }
}
```

**Resumen de la arquitectura:**
*   **Low Latency:** `WRITE_TYPE_NO_RESPONSE`.
*   **Threading:** `onCharacteristicChanged` -> `Coroutine (Dispatchers.Default)`.
*   **Organización:** `GattCallback` -> `Repository (Singleton)` -> `ViewModel` -> `UI`.

¿Te gustaría que profundizáramos en cómo configurar el `Service` de Android para que el robot no se desconecte al cerrar la pantalla?