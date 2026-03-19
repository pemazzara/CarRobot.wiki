
Se trataría de desarrollar una FSM en un sistema distribuido en dos procesadores.

Desarrollar una **FSM Distribuida** es subir de nivel en la ingeniería de sistemas. El reto no es solo programar los estados, sino garantizar que ambos procesadores "vean" la misma realidad al mismo tiempo. En un entorno de SPI, donde el Master dicta el ritmo pero el Slave tiene los sensores críticos (Sonar), el diseño debe ser **determinista**.

Aquí tienes una arquitectura propuesta para este sistema distrippppbuido:

---

## 1. El Patrón "State Mirroring" (Espejo de Estados)

En esta arquitectura, el **Máster** es el cerebro (toma decisiones) y el **Slave** es el sistema nervioso (ejecuta y siente). El estado vive en el Máster, pero se proyecta en el Slave en cada ciclo SPI.

### Estructura del Frame de Comunicación
Para que esto funcione, cada transacción SPI debe llevar un "latido" de estado. Define una estructura común para ambos:

```cpp
struct SPI_Packet {
    uint8_t system_state;      // Estado base (READY, EMERGENCY, etc.)
    uint8_t ready_substate;    // Subestado (MANUAL, AUTO)
    int8_t motor_speed;        // Comando para el Slave
    uint8_t sonar_distance;    // Feedback para el Máster
    uint8_t slave_status_bits; // Bits de error/alerta del Slave
    uint8_t crc;               // Crucial para evitar estados falsos por ruido
};
```



---

## 2. Lógica del Slave: La FSM de Supervivencia

El Slave no debe ser un "tonto" que solo obedece; debe tener una **FSM de Seguridad** local. Si el Máster se bloquea, el Slave debe saber detenerse.

* **Estado LOCAL_SAFE:** Si pasan más de X milisegundos sin un mensaje SPI válido, el Slave ignora el último comando y apaga motores.
* **Reporte de Eventos:** Si el Sonar detecta algo, el Slave no cambia el estado global (no puede), pero marca un bit de `OBSTACLE_DETECTED` en su respuesta SPI.

---

## 3. Implementación del Máster (Cerebro)

Tu clase `SystemState` en el Máster debe integrar ahora la lógica de red. Cuando llamas a `setEmergency()`, el cambio debe ser inmediato en el siguiente paquete enviado.

### El bucle de control (Pseudo-código)
```cpp
void logicTask() {
    // 1. Leer sensores locales y procesar lógica de navegación
    
    // 2. Transacción SPI
    SPI_Packet tx = { SystemState::getBaseState(), SystemState::getReadySubState(), speed, 0, 0, 0 };
    SPI_Packet rx;
    
    if (spi_exchange(&tx, &rx)) {
        // 3. El Slave nos avisa de algo?
        if (rx.slave_status_bits & BIT_SONAR_ALARM) {
            SystemState::setEmergency(); 
            Serial.println("¡Emergencia: Obstáculo detectado por el Slave!");
        }
        
        // 4. Actualizar datos de telemetría (Sonar)
        RobotData::updateSonar(rx.sonar_distance);
    } else {
        // Error de comunicación
        SystemState::setError();
    }
}
```

---

## 4. Consideraciones Críticas de Seguridad

### A. Coherencia en el arranque
¿Qué pasa si el Slave arranca más rápido que el Máster?
* **Regla:** El Slave debe iniciar siempre en `SYSTEM_STATE_BOOT` y con los motores bloqueados (High-Z o PWM a 0) hasta que reciba el primer paquete `READY` del Máster.

### B. El "Glitch" del SPI
El ruido de los motores puede corromper un byte. Si el bit de `SYSTEM_STATE` cambia de `READY` (2) a `EMERGENCY` (3) por un pico de tensión:
* **Solución:** Implementa un **Checksum simple (XOR)** o un CRC8. Si el paquete no es válido, el Slave mantiene el *último estado seguro conocido* por un máximo de 50ms antes de entrar en `LOCAL_SAFE`.

---

## ¿Cómo planeas manejar la prioridad?
Si el **Máster** quiere ir en `AUTONOMOUS` pero el **Slave** ve un obstáculo por el sonar, ¿debería el Slave tener permiso para detener los motores por su cuenta antes de avisar al Máster, o debe esperar la orden de vuelta?

**¿Te gustaría que diseñemos la estructura de la función de comprobación de errores (CRC) para asegurar que los cambios de estado sean 100% fiables?**


No deberíamos tener el mismo protocolo en ambos. Al tratar las FSM locales como "clientes" de un protocolo de sincronización, estás desacoplando la lógica de estado del transporte físico (SPI).

En este modelo, el "Protocolo" actúa como un bus de datos que garantiza que la Imagen de Estado sea consistente en ambos lados.

Estructura de la FSM Distribuida
Para que ambos procesadores actúen como clientes coordinados, necesitas definir tres componentes: el Estado Global (Shared), el Estado Local (Private) y el Evento de Sincronización.

1. El "Contrato" (Shared Header)
Ambos procesadores deben compartir el mismo archivo .h para que hablen el mismo idioma.

C++
// sync_protocol.h
struct SystemSyncFrame {
    // Parte "Master -> Slave" (Comandos y Estado)
    SystemBaseState_t globalState;
    ReadySubState_t globalSubState;
    uint8_t motorCommand;
    
    // Parte "Slave -> Master" (Feedback y Alertas)
    uint8_t sonarDistance;
    uint8_t slaveAlerts; // Bitmask: [0: Obstáculo, 1: LowBat, 2: Overcurrent...]
    
    uint8_t crc; 
};
2. Roles de los "Clientes"
El Máster: Cliente "Decisor"
Su FSM local se encarga de la estrategia.

Entradas: Datos de navegación, comandos BLE, y el slaveAlerts que recibe por SPI.

Acción: Si el slaveAlerts indica un obstáculo, la FSM del Máster transiciona a EMERGENCY. En el siguiente ciclo SPI, el nuevo estado se propaga al Slave.

El Slave: Cliente "Ejecutor y Centinela"
Su FSM local se encarga de la táctica y seguridad inmediata.

Entradas: El globalState que viene del Máster y sus propios sensores (Sonar).

Acción: Si recibe READY/MANUAL, mueve los motores. Pero si su sensor detecta un choque inminente, activa su bit de alerta y puede entrar en un estado de "Pausa de Seguridad" local antes incluso de que el Máster responda.

3. El Protocolo como "Middleware"
Para que la sincronización no bloquee el procesador (especialmente en el ESP32 con FreeRTOS), el protocolo debería funcionar de forma asíncrona:

Tarea de Comunicación (Baja prioridad): Se encarga de enviar/recibir el SystemSyncFrame por SPI cada 20ms-50ms. Actualiza una "Sombra de Estado" (Shadow State).

Tarea de Lógica (Alta prioridad): Lee la "Sombra de Estado", ejecuta la FSM y escribe los resultados para que la Tarea de Comunicación los envíe en el próximo viaje.

4. Manejo de Conflictos (El "Split-Brain")
¿Qué pasa si el Máster dice AUTONOMOUS pero el Slave detecta un error de hardware en los motores?

Regla de Oro: En un sistema distribuido, el estado de MENOR energía (Seguridad) siempre gana.

Si el Máster dice READY pero el Slave dice ERROR, el sistema total está en ERROR.

El Máster debe tener la lógica para aceptar el estado del Slave: "Si mi estado es READY pero el reporte del Slave es ERROR, yo también paso a ERROR".

Ventajas de este modelo
Testeo Independiente: Puedes testear la FSM del Slave enviándole paquetes SPI falsos desde una PC y ver si reacciona bien, sin necesidad del Máster real.

Robustez: Si el cable SPI tiene ruido, el "Cliente" de sincronización descarta el paquete (CRC fail) y la FSM local mantiene el último estado seguro.
