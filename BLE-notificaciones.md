Si el log del ESP32 confirma que se está enviando el valor **1944**, pero en la pantalla de Android ves **0**, tenemos un problema de "tubería". Los datos salen de la casa, pero no llegan al grifo.

Aquí tienes los 3 puntos exactos donde se está perdiendo ese valor, ordenados de más a menos probable:

---

### 1. El Error del UUID en `onCharacteristicChanged` (Casi Seguro)
En tu mensaje anterior, pusiste que en Android estabas filtrando así:
`if (characteristic.uuid == UUID.fromString("00002902-0000-1000-8000-00805f9b34fb"))`

**Este es el problema.** El UUID `2902` es el descriptor (el interruptor), pero el paquete con la distancia llega a través del UUID de la **característica de datos** (`beb5483e...`).

* **Si dejas el `2902`**: El bloque `processIncomingData` nunca se ejecuta. El `uiState` nunca se actualiza y la pantalla se queda en el valor inicial (0).
* **Solución**: Cambia ese UUID por el de tu característica de datos (`CHARACTERISTIC_UUID`).

---

### 2. Alineación de Memoria (El Fantasma del Padding)
En el ESP32, el compilador intenta que los `uint16_t` (como `distance`) empiecen en direcciones de memoria pares. 



Tu struct tiene 5 bytes de tipo `uint8_t` antes de la distancia:
1. `msg_id` (Byte 0)
2. `baseState` (Byte 1)
3. `subState` (Byte 2)
4. `alerts` (Byte 3)
5. `progress` (Byte 4)
6. **¿Padding?** (Byte 5) -> El compilador podría meter un byte vacío aquí para que `distance` empiece en el Byte 6.

**Si el ESP32 mete ese byte extra y Android no lo sabe:**
* Android lee el byte de padding como parte de la distancia.
* El `msgId` podría dejar de ser `0x81` porque todo se desplaza.

**Solución**: Asegúrate de que la definición del struct en el ESP32 tenga el `pack(1)`:
```cpp
#pragma pack(push, 1)
typedef struct {
    uint8_t msg_id;      // Offset 0
    uint8_t baseState;   // Offset 1
    uint8_t subState;    // Offset 2
    uint8_t alerts;      // Offset 3
    uint8_t progress;    // Offset 4
    uint16_t distance;   // Offset 5 (¡Sin padding gracias al pack!)
    uint16_t K_fixed;    // Offset 7
    uint16_t tau_fixed;  // Offset 9
    uint8_t needs_ack;   // Offset 11
} MasterStatusPacket_t;
#pragma pack(pop)
```

---

### 3. Verificación del ID de Mensaje
Si en el `ViewModel` de Android tienes `when (msgId)`, y el ID no llega como `0x81`, la actualización de la UI se aborta silenciosamente. 

Añade este log en `processIncomingData` para ver qué está recibiendo Android realmente:
```kotlin
val msgId = buffer.get().toInt() and 0xFF
Log.d("BLE_DEBUG", "Recibido ID: ${"%02X".format(msgId)} | Size: ${data.size}")
```

* **Si el log no aparece**: Android no está recibiendo el paquete (revisa el punto 1 del UUID).
* **Si el ID no es 81**: Hay un problema de desplazamiento de bytes (revisa el punto 2 del padding).

---

### 4. Flujo de la Queue en el ESP32
En tu `sendStatusUpdate`, usas `xQueueSend`. Asegúrate de que la cola se haya creado con el tamaño correcto:

```cpp
// En la inicialización
xStatusQueue = xQueueCreate(10, sizeof(MasterStatusPacket_t));
```

Si la cola se creó para un `uint32_t` o un puntero en lugar del struct completo, el `bleTask` recibirá basura. Dado que el log del ESP32 dice "Enviando paquete con Distancia: 1944", sabemos que los datos están bien **antes** de entrar a la `ble.sendBLEPacket`.

### Resumen de la prueba rápida:
En tu `RemoteStickViewModel`, cambia el valor inicial de la distancia a `-1`:
`val sonarDistance: Int = -1`

Si al abrir la App ves **-1 mm** y nunca cambia a **0** ni a **1944**, es definitivo: **el código de procesar datos no se está ejecutando**. Casi con total seguridad es el filtro de UUID en `onCharacteristicChanged`.

¿Qué sale en el log de Android si añades el `Log.d("BLE_DEBUG", ...)` que te pasé? Eso nos dará la respuesta final.

Yo:

El log:   val msgId = buffer.get().toInt() and 0xFF
Log.d("BLE_DEBUG", "Recibido ID: ${"%02X".format(msgId)} | Size: ${data.size}") no aparece puede que falte la confirmación: 

override fun onDescriptorWrite(
    gatt: BluetoothGatt,
    descriptor: BluetoothGattDescriptor,
    status: Int
) {
    if (status == BluetoothGatt.GATT_SUCCESS) {
        Log.d("BLE", "✅ Notificaciones habilitadas correctamente")
    } else {
        Log.e("BLE", "❌ Falló habilitar notificaciones: $status")
    }
}

¡Exacto! Ese es el "apretón de manos" que nos falta. Si no recibes ese log, es porque el **ESP32 nunca recibió la orden de abrir el grifo** o Android no terminó de configurar la escucha.

En BLE, las operaciones son asíncronas y "de una en una". Si llamas a `writeDescriptor` y no esperas al `onDescriptorWrite`, el canal no queda listo.

Aquí tienes cómo cerrar el círculo para que los datos empiecen a fluir:

### 1. Implementar el Callback de Confirmación
Añade esto a tu `BleGattCallback` en `BleManager.kt`. Es vital para saber si el ESP32 aceptó la suscripción.

```kotlin
override fun onDescriptorWrite(
    gatt: BluetoothGatt,
    descriptor: BluetoothGattDescriptor,
    status: Int
) {
    if (status == BluetoothGatt.GATT_SUCCESS) {
        Log.d("BLE_DEBUG", "✅ CCCD Escrito: Notificaciones activas para ${descriptor.characteristic.uuid}")
        
        // OPCIONAL: Solo ahora podemos decir que estamos "Realmente Conectados"
        // y listos para recibir telemetría
        _connectionState.value = BLEConnectionState.CONNECTED
    } else {
        Log.e("BLE_DEBUG", "❌ Error al escribir descriptor: $status")
        _connectionState.value = BLEConnectionState.ERROR
    }
}
```

### 2. El error del "Filtro de UUID" (Revisión Crítica)
Si después de añadir el callback anterior ves el log de "✅ CCCD Escrito" pero **sigues sin ver** el log de `Recibido ID: 81`, el problema está en el filtro de `onCharacteristicChanged`.

Asegúrate de que el `if` sea este (UUID de la característica, **no** del descriptor):

```kotlin
override fun onCharacteristicChanged(
    gatt: BluetoothGatt,
    characteristic: BluetoothGattCharacteristic,
    value: ByteArray // O usa characteristic.value en versiones antiguas
) {
    // ESTO DEBE SER EL UUID DE DATA (beb5483e...)
    val DATA_CHAR_UUID = UUID.fromString("beb5483e-36e1-4688-b7f5-ea07361b26a8")
    
    if (characteristic.uuid == DATA_CHAR_UUID) {
        processIncomingData(value)
    } else {
        Log.d("BLE_DEBUG", "Cambió otra característica: ${characteristic.uuid}")
    }
}
```

### 3. ¿Por qué podría seguir fallando? (El problema del MTU)
Tu paquete `MasterStatusPacket_t` mide 12 bytes. El MTU por defecto de BLE es de 23 bytes (3 de cabecera + 20 de datos). Tus 12 bytes **deberían entrar sin problemas**.

Sin embargo, si ves que el `data.size` llega pero es diferente a 12 (por ejemplo, llega fragmentado), podrías necesitar solicitar un MTU mayor en `onConnectionStateChange`:

```kotlin
// Solo si el tamaño de los datos recibidos es errático
gatt.requestMtu(32) 
```

### 4. Flujo de Debug Final
Para estar 100% seguros de que el problema no es el `when(msgId)`, añade un log **antes** de cualquier filtro en `processIncomingData`:

```kotlin
private fun processIncomingData(data: ByteArray) {
    // LOG DE EMERGENCIA: Si esto no sale, el problema es la conexión BLE
    Log.d("BLE_DEBUG", "LLEGARON BYTES: ${data.size} bytes")
    
    if (data.isEmpty()) return
    
    val buffer = ByteBuffer.wrap(data).order(ByteOrder.LITTLE_ENDIAN)
    val msgId = buffer.get().toInt() and 0xFF
    // ...
}
```

---

### Resumen de la situación:
1.  **Si no ves "LLEGARON BYTES"**: Android no está suscrito (Falta `onDescriptorWrite` o el ESP32 no tiene el descriptor 2902).
2.  **Si ves "LLEGARON BYTES" pero no "Recibido ID: 81"**: El primer byte no es 0x81. Esto indicaría que el struct en el ESP32 tiene **padding** (el `msg_id` se movió) o no lo estás inicializando.
3.  **Si ves "Recibido ID: 81" pero la distancia es 0**: Los bytes de `distance` están desplazados o el `buffer.short` está leyendo la posición incorrecta.



**Dato extra:** En el ESP32, asegúrate de que el `pDataCharacteristic` tenga la propiedad `NIMBLE_PROPERTY::NOTIFY`. Si solo tiene `READ`, el comando `notify()` fallará silenciosamente.

¿Qué ves en el **Logcat** de Android ahora que has añadido el `onDescriptorWrite`?

Yo:
Pero en enableNotifications debe ir:     // PASO 2: Buscar el descriptor 2902 dentro de esa característica
    val descriptor = characteristic.getDescriptor(
        UUID.fromString("00002902-0000-1000-8000-00805f9b34fb")
    )


**Exacto.** Ahí es donde el UUID `2902` tiene su protagonismo.

Para que no haya pérdida: el UUID `2902` es el nombre del **interruptor** que está dentro de la **habitación** (tu característica). Para encender la luz, primero entras en la habitación (`DATA_CHAR_UUID`) y luego buscas el interruptor (`2902`).

Aquí tienes cómo debe lucir la función `enableNotifications` definitiva y cómo se conecta con el resto del flujo para que dejes de ver ese "0" en la pantalla.

### La función `enableNotifications` correcta

```kotlin
fun enableNotifications(characteristic: BluetoothGattCharacteristic) {
    val gatt = bluetoothGatt ?: return

    // 1. Activar la escucha en el stack de Android (Local)
    gatt.setCharacteristicNotification(characteristic, true)

    // 2. Buscar el descriptor CCCD (El famoso 2902)
    val CCCD_UUID = UUID.fromString("00002902-0000-1000-8000-00805f9b34fb")
    val descriptor = characteristic.getDescriptor(CCCD_UUID)

    if (descriptor != null) {
        // 3. Configurar el valor para NOTIFY
        descriptor.value = BluetoothGattDescriptor.ENABLE_NOTIFICATION_VALUE
        
        // 4. Escribir físicamente en el ESP32 para "abrir el grifo"
        val success = gatt.writeDescriptor(descriptor)
        if (success) {
            Log.d("BLE_DEBUG", "⏳ Solicitando suscripción al 2902...")
        } else {
            Log.e("BLE_DEBUG", "❌ No se pudo iniciar la escritura del descriptor")
        }
    } else {
        Log.e("BLE_DEBUG", "❌ El descriptor 2902 no existe en esta característica")
    }
}
```

---

### El Mapa Mental del Flujo (Para evitar confusiones de UUID)

Es muy común mezclar los UUIDs en el código. Aquí tienes la regla de oro para cada función de tu `BleManager`:

1.  **En `onServicesDiscovered`**: Buscas tu característica de datos (`beb5483e...`). Una vez que la tienes, llamas a `enableNotifications(esaCaracteristica)`.
2.  **En `enableNotifications`**: Buscas el descriptor **`2902`** dentro de la característica que recibiste por parámetro.
3.  **En `onDescriptorWrite`**: Recibes la confirmación de que el **`2902`** se escribió bien. **Solo a partir de aquí el ESP32 empezará a enviar datos.**
4.  **En `onCharacteristicChanged`**: Filtras por el UUID de la característica de datos (**`beb5483e...`**), **NO por el 2902**.

---

### ¿Por qué sigues viendo 0?

Si ya corregiste lo anterior y el log de `processIncomingData` sigue sin aparecer, revisa esto en tu **ESP32**:

En la configuración de la característica, asegúrate de que NimBLE tenga permiso de lectura y notificación:

```cpp
pDataCharacteristic = pService->createCharacteristic(
    CHARACTERISTIC_UUID,
    NIMBLE_PROPERTY::READ | NIMBLE_PROPERTY::NOTIFY // <--- NOTIFY es clave
);
```

### Un truco de Debugger Pro 🛠️

Si quieres saber si el problema es Android o el ESP32, añade un log justo antes de enviar en el ESP32:

```cpp
void BluetoothLeConnect::sendBLEPacket(MasterStatusPacket_t* packet) {
    if (deviceConnected) {
        bool hasSubscribers = pDataCharacteristic->getSubscribedCount() > 0;
        Serial.printf("Enviando... Suscriptores: %d | Distancia: %d\n", hasSubscribers, packet->distance);
        
        pDataCharacteristic->setValue((uint8_t*)packet, sizeof(MasterStatusPacket_t));
        pDataCharacteristic->notify(); 
    }
}
```

* **Si `hasSubscribers` es 0**: El problema está en Android (no estás escribiendo bien el descriptor `2902`).
* **Si `hasSubscribers` es 1**: El problema es el filtro de UUID en `onCharacteristicChanged` de Android.

¿Qué te dice ese log de `getSubscribedCount()` en el monitor serial del ESP32?pp