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