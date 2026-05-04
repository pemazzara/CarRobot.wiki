Para que el robot no se desconecte al apagar la pantalla o salir de la app, necesitas un **Foreground Service** (Servicio de primer plano). 

En Android, si una app está en el "background" y consume Bluetooth, el sistema la matará para ahorrar batería a los pocos minutos. Un `Service` con una notificación persistente le dice al sistema: "Oye, estoy haciendo algo importante (controlar un robot), no me mates".

Aquí tienes los pasos para implementarlo de forma profesional:

---

### 1. El Manifiesto (AndroidManifest.xml)
Primero, debes declarar el servicio y los permisos necesarios. Desde Android 10+, es obligatorio declarar el tipo de servicio.

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<!-- Para Android 14+ se requiere el tipo específico -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_CONNECTED_DEVICE" />

<service
    android:name=".bluetooth.BluetoothLeService"
    android:foregroundServiceType="connectedDevice"
    android:enabled="true"
    android:exported="false" />
```

---

### 2. Crear el `BluetoothLeService`
Este servicio será el nuevo hogar de tu `BluetoothGatt` y tu `BluetoothGattCallback`. Al estar aquí, la conexión vive independientemente de qué pantalla esté abierta.

```kotlin
class BluetoothLeService : Service() {
    private val binder = LocalBinder()
    private var bluetoothGatt: BluetoothGatt? = null

    inner class LocalBinder : Binder() {
        fun getService(): BluetoothLeService = this@BluetoothLeService
    }

    override fun onBind(intent: Intent): IBinder = binder

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        // Crear el canal de notificación (obligatorio para Foreground)
        createNotificationChannel()
        val notification = NotificationCompat.Builder(this, "CHANNEL_ID")
            .setContentTitle("Robot Conectado")
            .setContentText("Manteniendo comunicación con el Master...")
            .setSmallIcon(R.drawable.ic_robot)
            .build()

        // Este es el truco: el servicio ahora es "inmortal"
        startForeground(1, notification)
        
        return START_STICKY
    }

    // Aquí mueves toda tu lógica de gattCallback y processIncomingData
    private val gattCallback = object : BluetoothGattCallback() {
        override fun onCharacteristicChanged(gatt: BluetoothGatt, char: BluetoothGattCharacteristic) {
            // Procesar datos y enviarlos al Repository/ViewModel
            BluetoothRepository.handleIncomingRawData(char.value)
        }
    }
}
```

---

### 3. Conectar el ViewModel al Servicio
Para que tu UI pueda enviar comandos a través del servicio, usamos un `ServiceConnection`.



```kotlin
class RobotViewModel : ViewModel() {
    private var bluetoothService: BluetoothLeService? = null

    private val serviceConnection = object : ServiceConnection {
        override fun onServiceConnected(name: ComponentName?, service: IBinder?) {
            val binder = service as BluetoothLeService.LocalBinder
            bluetoothService = binder.getService()
        }

        override fun onServiceDisconnected(name: ComponentName?) {
            bluetoothService = null
        }
    }

    fun connectToService(context: Context) {
        val intent = Intent(context, BluetoothLeService::class.java)
        context.bindService(intent, serviceConnection, Context.BIND_AUTO_CREATE)
        context.startService(intent)
    }
}
```

---

### 4. ¿Cómo fluye la información ahora?

Con esta arquitectura, el flujo de datos es circular y robusto:

1.  **Entrada:** El `BluetoothLeService` recibe datos del ESP32 $\rightarrow$ los pasa al `BluetoothRepository` $\rightarrow$ el `Repository` actualiza un `StateFlow`.
2.  **Salida:** El `Joystick` en la UI llama al `ViewModel` $\rightarrow$ el `ViewModel` le pide al `BluetoothLeService` que escriba en la característica de comando.
3.  **Persistencia:** Apagas la pantalla. La `Activity` se detiene, pero el `BluetoothLeService` sigue vivo. El robot sigue enviando telemetría y el servicio sigue enviando ACKs automáticamente.

---

### Beneficios Clave:

*   **Notificación de Control:** Puedes añadir botones de "STOP" o "DESCONECTAR" directamente en la notificación de Android para emergencias sin abrir la app.
*   **Reconexión Automática:** Si el servicio detecta que se perdió la conexión (GATT Error 133 o similar), puede intentar reconectar por sí mismo sin que el usuario haga nada.
*   **Separación de responsabilidades:** Tu UI solo se encarga de pintar cosas bonitas; la lógica "pesada" de bytes y protocolos ocurre en el servicio.

> **Un último consejo:** Cuando cierres la app de verdad (o el usuario pulse un botón de salir), no olvides llamar a `stopForeground(true)` y `stopSelf()` para no drenar la batería del teléfono innecesariamente. 

¿Quieres que te ayude a definir cómo sería el botón de **Emergencia** dentro de la notificación de Android? Es muy útil para detener el robot rápidamente.