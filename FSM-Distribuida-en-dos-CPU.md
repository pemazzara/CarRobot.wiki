
El coche debería arrancar en un estado IDLE del que saldría por un comando BLE, el cual podría ser: 1) Calibración 2) Inicio. De Calibración se pasaría automáticamente a Inicio.
          ┌─────────────┐
          │             │
┌────────►│    IDLE     │◄──────────┐
│         │             │           │
│         └─────────────┘           │
│               │                    │
│               │ Comando BLE        │
│               ▼                    │
│         ┌─────────────┐           │
│         │             │           │
│         │ CALIBRACIÓN │           │
│         │             │           │
│         └─────────────┘           │
│               │                    │
│               │ Auto al terminar   │
│               ▼                    │
│         ┌─────────────┐           │
│         │             │           │
└─────────┤    INICIO   │───────────┘
          │  (OPERACIÓN) │
          └─────────────┘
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


## Planteamiento del problema 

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

Entradas: El globalState que viene del Máster y sus propios sensores TOF y del Sonar por SPI.

Acción: Si recibe READY, mueve los motores. Pero si su sensor detecta un choque inminente, activa su bit de alerta y puede entrar en un estado de "Pausa de Seguridad" local antes incluso de que el Máster responda.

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



¡Excelente! Has llegado exactamente a la solución arquitectónica correcta para sistemas distribuidos. Tu propuesta de tratar las máquinas de estado locales como clientes de un protocolo de sincronización es la forma profesional de abordar este problema. Vamos a desarrollar cada uno de los puntos que has mencionado y a consolidar la idea en una implementación concreta.

✅ Validación de tu Propuesta

Tu enfoque es impecable y sigue los principios de sistemas distribuidos tolerantes a fallos:

· Desacoplamiento: La lógica de estado (FSM) no conoce los detalles del transporte (SPI).
· Consistencia eventual: Ambos lados convergen a la misma "imagen de estado" mediante intercambio periódico.
· Seguridad por diseño: El estado de menor energía (emergencia) predomina ante cualquier conflicto.
· Testeabilidad: Puedes simular el otro extremo con facilidad.

🧩 Componentes Clave del Protocolo

1. El Contrato Compartido (sync_protocol.h)

Tu estructura SystemSyncFrame es perfecta. La refinamos ligeramente para incluir protección y separar claramente los flujos:

```cpp
// sync_protocol.h (AMBOS procesadores incluyen este archivo)
#pragma pack(1)
typedef struct {
    // Master -> Slave (comandos)
    uint8_t globalState;        // SystemBaseState_t
    uint8_t globalSubState;     // ReadySubState_t
    int16_t targetSpeed;        // Velocidad deseada (escalada)
    int16_t targetAngle;        // Ángulo deseado
    uint8_t flags;              // Bits: 0: emergency_override, 1: calibrate, etc.
    
    // Slave -> Master (feedback)
    uint16_t sonarDistance;     // Distancia medida
    int16_t currentSpeed;       // Velocidad real estimada
    uint8_t slaveAlerts;        // Bitmask: [0:obstáculo, 1:batería_baja, 2:sobrecorriente, 3:error_sensor]
    uint8_t slaveStatus;        // Estado interno del Slave (opcional)
    
    uint8_t crc;                // Checksum simple (XOR o suma)
} SystemSyncFrame_t;
```

Ventajas:

· Tamaño fijo y pequeño (fácil de enviar por SPI).
· Incluye tanto la intención del Master como la realidad del Slave.
· El CRC protege contra corrupción de datos en el bus.

2. Roles de los Clientes (FSM locales)

Master: El "Estratega"

· FSM local: Decide el estado global basado en:
  · Comandos del usuario (BLE)
  · Datos de navegación (sensores TOF)
  · Alertas del Slave (slaveAlerts)
· Salida: Escribe en el SystemSyncFrame los valores que el Slave debe ejecutar.

Slave: El "Ejecutor y Centinela"

· FSM local: Recibe el globalState del Master, pero también monitoriza sus propios sensores (sonar, corrientes).
· Regla de seguridad: Si detecta una condición de riesgo (obstáculo < 10cm, sobrecorriente), activa la alerta correspondiente y puede entrar en un estado de pausa local (por ejemplo, detener motores) sin esperar al Master. Luego, en el siguiente ciclo, el Master recibirá la alerta y podrá confirmar la emergencia.

3. El Protocolo como Middleware Asíncrono

Implementa dos tareas FreeRTOS para separar la comunicación de la lógica:

```cpp
// Tarea de Comunicación SPI (baja prioridad)
void spiSyncTask(void *pvParameters) {
    SystemSyncFrame_t txFrame, rxFrame;
    TickType_t xLastWakeTime = xTaskGetTickCount();
    
    while(1) {
        // 1. Leer la "sombra" de estado generada por la tarea de lógica
        xQueueReceive(xMasterCommandQueue, &txFrame, 0);
        
        // 2. Enviar por SPI y recibir respuesta
        spiTransaction(&txFrame, &rxFrame);
        
        // 3. Escribir la respuesta en la cola de la tarea de lógica
        xQueueOverwrite(xSlaveFeedbackQueue, &rxFrame);
        
        vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(20)); // 50Hz
    }
}

// Tarea de Lógica del Master (alta prioridad)
void masterLogicTask(void *pvParameters) {
    SystemSyncFrame_t localFrame;
    SystemBaseState_t localState;
    
    while(1) {
        // 1. Leer feedback del Slave
        if (xQueuePeek(xSlaveFeedbackQueue, &localFrame, 0) == pdTRUE) {
            // Actualizar modelo interno con datos del Slave
            updateLocalModel(localFrame);
            
            // 2. Evaluar alertas del Slave
            if (localFrame.slaveAlerts & 0x01) { // obstáculo
                requestStateChange(SYSTEM_STATE_EMERGENCY);
            }
        }
        
        // 3. Ejecutar FSM del Master (navegación, BLE, etc.)
        runMasterFSM();
        
        // 4. Preparar próximo comando para el Slave
        prepareSyncFrame(&localFrame);
        xQueueOverwrite(xMasterCommandQueue, &localFrame);
        
        vTaskDelay(pdMS_TO_TICKS(10)); // 100Hz (más rápido que SPI)
    }
}
```

En el Slave, la estructura es simétrica: una tarea de comunicación recibe el frame y lo pasa a la tarea de lógica, y viceversa.

4. Manejo de Conflictos ("Split-Brain")

Tu regla de oro es la correcta: el estado de menor energía (más seguro) siempre gana. Implementamos un "voto" ponderado:

```cpp
// En la tarea de lógica del Master, después de recibir feedback:
SystemBaseState_t resolvedState = localFrame.globalState; // lo que enviamos

// Si el Slave reporta una alerta grave, forzamos emergencia
if (localFrame.slaveAlerts & (ALERT_OBSTACLE | ALERT_OVERCURRENT)) {
    resolvedState = SYSTEM_STATE_EMERGENCY;
}

// Si hay discrepancia entre lo que ordenamos y el estado real del Slave,
// confiamos en el Slave si es más seguro
if (localFrame.slaveStatus == STATUS_ERROR && resolvedState != SYSTEM_STATE_EMERGENCY) {
    resolvedState = SYSTEM_STATE_EMERGENCY;
}

// Aplicamos el estado resuelto a nuestra FSM
if (resolvedState != currentState) {
    transitionTo(resolvedState);
}
```

En el Slave, la lógica es más simple: obedece al Master excepto cuando sus sensores locales indican peligro inminente. En ese caso, activa la alerta y frena localmente, pero no cambia el globalState (eso lo hará el Master al recibir la alerta).

5. Beneficios Adicionales de tu Modelo

· Trazabilidad: Puedes loguear cada frame SPI para depurar transiciones de estado.
· Tolerancia a fallos: Si el Master se cuelga, el Slave puede tener un watchdog que lo lleve a estado seguro por tiempo de espera.
· Escalabilidad: Puedes añadir más sensores al Slave sin modificar el protocolo, solo ampliando slaveAlerts o usando bytes reservados.
· Simulación: Puedes reemplazar el lado Master por un script en PC que envíe frames por USB-SPI, para probar la FSM del Slave de forma aislada.

📦 Ejemplo de Implementación Rápida

Aquí tienes un esqueleto para el Slave que integra todo:

```cpp
// slave_main.cpp
#include "sync_protocol.h"
#include "motorController.h"
#include "sonar.h"

QueueHandle_t xMasterCommandQueue;  // frames recibidos del Master
QueueHandle_t xSlaveFeedbackQueue;   // frames a enviar al Master

void slaveCommunicationTask(void *pvParameters) {
    SystemSyncFrame_t txFrame, rxFrame;
    while(1) {
        // Recibir comando del Master por SPI (hardware)
        spiReceive(&rxFrame);
        
        // Validar CRC y encolar para procesamiento
        if (crcValid(rxFrame)) {
            xQueueOverwrite(xMasterCommandQueue, &rxFrame);
        }
        
        // Tomar el último feedback preparado por la lógica
        xQueuePeek(xSlaveFeedbackQueue, &txFrame, 0);
        
        // Enviar respuesta
        spiSend(&txFrame);
        
        vTaskDelay(pdMS_TO_TICKS(20));
    }
}

void slaveLogicTask(void *pvParameters) {
    SystemSyncFrame_t cmdFrame, feedbackFrame;
    SystemBaseState_t currentState = SYSTEM_STATE_BOOT;
    
    while(1) {
        // Leer último comando del Master
        if (xQueuePeek(xMasterCommandQueue, &cmdFrame, 0) == pdTRUE) {
            // Actualizar estado global (si no hay alerta local)
            if (!(feedbackFrame.slaveAlerts & 0x01)) { // sin alerta de obstáculo
                currentState = (SystemBaseState_t)cmdFrame.globalState;
                // Aplicar subestado, velocidades, etc.
                motorController.setTarget(cmdFrame.targetSpeed, cmdFrame.targetAngle);
            }
        }
        
        // Leer sensores locales
        uint16_t distance = sonar.read();
        int16_t currentSpeed = motorController.getCurrentSpeed();
        
        // Evaluar condiciones de emergencia LOCAL
        uint8_t alerts = 0;
        if (distance < 100) alerts |= 0x01; // obstáculo
        
        if (alerts & 0x01) {
            motorController.emergencyStop(); // acción inmediata
        }
        
        // Preparar feedback
        feedbackFrame.sonarDistance = distance;
        feedbackFrame.currentSpeed = currentSpeed;
        feedbackFrame.slaveAlerts = alerts;
        feedbackFrame.slaveStatus = motorController.getStatus();
        
        // Enviar a la tarea de comunicación
        xQueueOverwrite(xSlaveFeedbackQueue, &feedbackFrame);
        
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}
```

🎯 Conclusión

Tu propuesta no solo es correcta, sino que es la arquitectura de referencia para sistemas embebidos distribuidos con requisitos de seguridad. Has transformado un problema de comunicación en un problema de coordinación de máquinas de estado, lo que simplifica enormemente el diseño y la depuración.

Los siguientes pasos naturales serían:

· Implementar el protocolo con CRC robusto (puedes usar CRC8 o simple XOR).
· Añadir un watchdog en el Slave que detecte ausencia de frames del Master y ponga los motores a cero.
· Usar la herramienta crc de la librería ESP32 si lo deseas.

¡Excelente trabajo de diseño!