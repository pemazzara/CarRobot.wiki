Para implementar el mecanismo de ACK desde la app Android hacia el ESP32 Master necesitas coordinar ambas partes: que la app sepa cuándo debe enviar el ACK y que el Master lo procese correctamente para cerrar el ciclo. A continuación te detallo una implementación completa y robusta.

---

1. Definición del formato del ACK

Usa tramas fijas de 2 bytes:

```
Byte 0:  Comando de ACK (0x40)
Byte 1:  Estado confirmado (SystemBaseState)
```

Puedes ampliarlo más adelante si necesitas incluir el msg_id que se está confirmando, pero con 2 bytes es suficiente para el caso actual.

---

2. Lado Android (Kotlin)

2.1 Extraer la bandera needs_ack de los datos entrantes

En tu función processIncomingData ya tienes la lógica. Asegúrate de que el frame enviado por el Master tenga un byte para needs_ack en una posición fija (p.ej. offset 11). Si aún no lo has añadido al protocolo, modifica el empaquetado en el Master:

En el Master, al construir la trama de estado BLE:

```cpp
// statusFrame[11] = (requiresAck) ? 1 : 0;
```

2.2 Envío del ACK

Tu código de ejemplo es básicamente correcto. Para hacerlo más robusto, encapsula la escritura y evita errores si la característica no está disponible:

```kotlin
private fun sendAckToMaster(confirmedState: Int) {
    val ackPacket = byteArrayOf(0x40, confirmedState.toByte())
    
    val characteristic = bluetoothGatt?.getService(SERVICE_UUID)
        ?.getCharacteristic(COMMAND_UUID) ?: return
    
    if (!characteristic.isWritable()) {
        Log.w("BLE", "Characteristic not writable")
        return
    }
    
    characteristic.value = ackPacket
    characteristic.writeType = BluetoothGattCharacteristic.WRITE_TYPE_NO_RESPONSE
    bluetoothGatt?.writeCharacteristic(characteristic)?.let { success ->
        if (!success) Log.w("BLE", "ACK write failed")
    }
}
```

Consideraciones importantes:

· Usa WRITE_TYPE_NO_RESPONSE para no esperar confirmación del GATT, lo que reduce latencia.
· Asegúrate de que la operación se ejecute en el hilo de BLE (generalmente en el callback de onCharacteristicChanged ya estás en el contexto adecuado; si no, debes usar un Handler con el Looper de BLE).
· Si tu app usa varios servicios/actividades, centraliza esta lógica en el ViewModel o en un repositorio BLE.

---

3. Lado ESP32 Master (C++)

3.1 Callback de escritura en la característica

Debes distinguir el comando de ACK de los comandos de control. Tu ejemplo lo hace:

```cpp
class MyCommandCallbacks: public BLECharacteristicCallbacks {
    void onWrite(BLECharacteristic *pCharacteristic) {
        std::string value = pCharacteristic->getValue();
        if (value.length() >= 1) {
            uint8_t cmdType = value[0];

            if (cmdType == 0x40) { // CMD_ACK_STATUS
                if (value.length() >= 2) {
                    uint8_t confirmedState = value[1];
                    MasterFSM::getInstance().onAckReceived(confirmedState);
                }
            } else {
                // Comando normal de movimiento/control → encolar
                if (value.length() == sizeof(BLECommand_t)) {
                    enqueueBLECommand(value); // tu lógica actual
                }
            }
        }
    }
};
```

3.2 Integración con la máquina de estados del Master

MasterFSM::onAckReceived(confirmedState) puede hacer varias cosas:

· Confirmación de estado: Cuando el Master envía una notificación de cambio de estado (p.ej. SYSTEM_STATE_READY) y requiere ACK, al recibir el ACK con ese mismo estado, puede marcar que la app está al tanto y continuar con la operación.
· Watchdog de conectividad: Mantén una variable lastAckTime. Si el Master envía un needs_ack = true y no recibe ACK en un tiempo determinado (p.ej. 300 ms), puede declarar la app desconectada y tomar medidas (como enviar CMD_STOP al Slave).
· Reintentos: Puedes enviar hasta N veces el mismo paquete con needs_ack hasta recibir confirmación, y luego pasar al siguiente estado.

Ejemplo sencillo en MasterFSM:

```cpp
class MasterFSM {
public:
    void onAckReceived(uint8_t confirmedState) {
        if (confirmedState == pendingConfirmedState) {
            ackReceived = true;
            // Opcional: resetear contador de tiempo de espera
        }
    }

    void sendStatusWithAck() {
        pendingConfirmedState = currentBaseState;
        ackReceived = false;
        statusFrame.needsAck = 1;
        sendStatusFrame(statusFrame);
        ackTimeout = millis() + ACK_TIMEOUT_MS;
    }

    void checkAckTimeout() {
        if (statusFrame.needsAck && !ackReceived && millis() > ackTimeout) {
            // App no respondió → desconexión
            handleAppDisconnected();
        }
    }
    // ...
};
```

Este checkAckTimeout() se llama periódicamente en la tarea principal del Master (por ejemplo, cada 100 ms).

3.3 Flujo típico con sincronización

1. El Master, por ejemplo, al transicionar a SYSTEM_STATE_CALIBRATE, envía un frame de estado con needs_ack = 1 y guarda pendingConfirmedState = SYSTEM_STATE_CALIBRATE.
2. La app recibe el frame, actualiza UI y ve needs_ack == 1 → envía ACK con 0x40 seguido de SYSTEM_STATE_CALIBRATE.
3. El Master recibe el ACK, comprueba que confirmedState coincide, y establece ackReceived = true. A partir de ese momento, el Master sabe que la app está al tanto del cambio y puede proceder (por ejemplo, iniciar la comunicación SPI de calibración o mostrar una barra de progreso).

---

4. Consideraciones adicionales

· Simplicidad: Si tu única necesidad es confirmar que la app sigue viva, puedes usar el ACK sin estado (solo 0x40) y que el Master simplemente lo tome como heartbeat.
· Concurrencia: El callback BLE se ejecuta en el contexto de la tarea BLE de NimBLE. Si tu FSM no tiene protección para ser llamada desde ese hilo, usa una cola de eventos o un flag y luego procesa en una tarea dedicada. Ejemplo: en onWrite, en lugar de llamar directamente a MasterFSM::onAckReceived, puedes hacer xSemaphoreGive(ackSemaphore) o enviar un mensaje a una cola que la tarea masterTask consume.
· Pruebas: Asegúrate de que el needs_ack solo se envíe cuando realmente se necesita confirmación. De lo contrario, el tráfico BLE aumentará innecesariamente.
· Compatibilidad: Añade un comando de versión o negociación si en el futuro cambias el formato.

Con esta implementación, el ciclo de reconocimiento queda cerrado y tu sistema gana robustez frente a desconexiones silenciosas de la app.Para optimizar la comunicación BLE y centralizar la lógica en Android, estamos entrando en el terreno de la arquitectura limpia. El objetivo es que tu **Master** reciba órdenes casi instantáneas y que tu **App** no se convierta en un caos de código repetido.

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