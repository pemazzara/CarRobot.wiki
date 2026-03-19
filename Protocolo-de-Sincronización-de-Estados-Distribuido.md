Puede ser útil crear una clase que maneje los estados del sistema :
// system_state.h

typedef enum {
    SYSTEM_STATE_BOOT = 0,
    SYSTEM_STATE_CALIBRATE,
    SYSTEM_STATE_READY,           // Base state
    SYSTEM_STATE_EMERGENCY,
    SYSTEM_STATE_ERROR,
    SYSTEM_STATE_LOW_BATTERY
} SystemBaseState_t;

// Subestados para READY
typedef enum {
    READY_SUBSTATE_IDLE = 0,      // READY pero sin modo activo
    READY_SUBSTATE_MANUAL,        // Control por BLE
    READY_SUBSTATE_AUTONOMOUS      // Navegación autónoma
} ReadySubState_t;

class SystemState {
private:
    static SystemBaseState_t currentBaseState;
    static ReadySubState_t currentReadySubState;
    // ... resto igual
    
public:
    // Getters para el modo actual
    static bool isManual() {
        return (currentBaseState == SYSTEM_STATE_READY && 
                currentReadySubState == READY_SUBSTATE_MANUAL);
    }
    
    static bool isAutonomous() {
        return (currentBaseState == SYSTEM_STATE_READY && 
                currentReadySubState == READY_SUBSTATE_AUTONOMOUS);
    }
    
    static bool isReady() {
        return (currentBaseState == SYSTEM_STATE_READY);
    }
    
    // Cambiar modo (solo desde READY)
    static bool setManualMode() {
        if (currentBaseState != SYSTEM_STATE_READY) return false;
        return setSubState(READY_SUBSTATE_MANUAL);
    }
    
    static bool setAutonomousMode() {
        if (currentBaseState != SYSTEM_STATE_READY) return false;
        return setSubState(READY_SUBSTATE_AUTONOMOUS);
    }
    
    static bool setIdleMode() {
        if (currentBaseState != SYSTEM_STATE_READY) return false;
        return setSubState(READY_SUBSTATE_IDLE);
    }
};

                    ┌─────────────────────────────────────┐
                    │                                     │
BOOT ──→ CALIBRATE ──→ READY (IDLE) ──┬──→ MANUAL (BLE)  │
         (auto)         │   ↑          │                   │
                        │   │          └──→ AUTONOMOUS (auto)
                        │   │               ↑      │
                        │   └───────────────┘      │
                        │         (tiempo o stop)  │
                        │                           │
                        └──→ EMERGENCY ←────────────┘
                             (obstáculo/batería)
Definitivamente es una excelente idea. Implementar una **Máquina de Estados (FSM - Finite State Machine)** centralizada es un estándar en sistemas embebidos y robótica por una razón simple: evita que el comportamiento del sistema se vuelva impredecible al crecer el código.

Tu enfoque actual es sólido porque introduce una **jerarquía básica**, lo cual es un paso hacia una *Hierarchical State Machine* (HSM).

Aquí te detallo por qué es útil y cómo podrías llevarlo al siguiente nivel:

---

## Ventajas de tu enfoque
* **Fuente única de verdad:** Evitas tener variables como `bool is_running`, `bool emergency_stop`, etc., dispersas por todo el código, que a menudo terminan en estados contradictorios.
* **Legibilidad:** `SystemState::isManual()` es mucho más descriptivo que `if (state == 2 && substate == 1)`.
* **Seguridad:** Al validar en `setManualMode` que el estado base sea `READY`, proteges al sistema de saltar a modos operativos si no ha sido calibrado o si hay un error.

---

## Sugerencias para mejorar la implementación

### 1. Centralizar las transiciones
En lugar de tener muchos métodos `setXXX`, podrías usar una función de transición central. Esto te permite depurar más fácilmente (por ejemplo, imprimiendo por consola cada vez que el estado cambia).



### 2. Manejo de "Callbacks" (Entrada y Salida)
A menudo, al entrar en un estado (como `EMERGENCY`), necesitas hacer algo inmediato (detener motores). Tu clase podría manejar esto:

```cpp
static bool transitionToBaseState(SystemBaseState_t newState) {
    if (currentBaseState == newState) return true;
    
    // Lógica de salida del estado anterior
    if (currentBaseState == SYSTEM_STATE_READY) {
        stopAllActuators(); 
    }

    currentBaseState = newState;

    // Lógica de entrada al nuevo estado
    if (newState == SYSTEM_STATE_EMERGENCY) {
        triggerAlarm();
    }
    return true;
}
```

### 3. Consideración sobre el uso de `static`
El uso de miembros `static` es común en Arduino/C++ embebido para ahorrar memoria y evitar instanciación innecesaria. Sin embargo, asegúrate de inicializar esas variables en tu archivo `.cpp`:
```cpp
// system_state.cpp
SystemBaseState_t SystemState::currentBaseState = SYSTEM_STATE_BOOT;
ReadySubState_t SystemState::currentReadySubState = READY_SUBSTATE_IDLE;
```

---

## Ejemplo de evolución: Estructura recomendada

Si tu proyecto crece, podrías organizar los estados de forma que el "Loop" principal sea extremadamente limpio:

```cpp
void loop() {
    switch (SystemState::getState()) {
        case SYSTEM_STATE_BOOT:
            doBootSequence();
            break;
        case SYSTEM_STATE_READY:
            if (SystemState::isAutonomous()) {
                handleAutonomousNavigation();
            } else {
                handleManualControl();
            }
            break;
        case SYSTEM_STATE_EMERGENCY:
            handleSafeMode();
            break;
        // ...
    }
}
```

## ¿Es útil para ti ahora?
**Sí, especialmente por los subestados de READY.** Separar la "infraestructura" del sistema (Boot, Calibración, Error) de la "operación" (Manual, Autónomo) es una decisión de arquitectura muy madura.

¿Te gustaría que te ayude a implementar un sistema de **logs o eventos** para que el sistema te avise automáticamente por consola cada vez que cambie de estado?
Algo así la estructura? #ifndef SYSTEM_STATE_H
#define SYSTEM_STATE_H

#include <Arduino.h>

// Estados base
typedef enum {
    SYSTEM_STATE_BOOT = 0,
    SYSTEM_STATE_CALIBRATE,
    SYSTEM_STATE_READY,
    SYSTEM_STATE_EMERGENCY,
    SYSTEM_STATE_ERROR,
    SYSTEM_STATE_LOW_BATTERY
} SystemBaseState_t;

// Subestados para READY
typedef enum {
    READY_SUBSTATE_IDLE = 0,
    READY_SUBSTATE_MANUAL,
    READY_SUBSTATE_AUTONOMOUS
} ReadySubState_t;

// Callbacks para entrada/salida de estados
typedef void (*StateCallback)();

class SystemState {
private:
    static SystemBaseState_t currentBaseState;
    static ReadySubState_t currentReadySubState;
    static SystemBaseState_t previousBaseState;
    static ReadySubState_t previousReadySubState;
    
    static uint32_t stateStartTime;
    static SemaphoreHandle_t stateMutex;
    
    // Callbacks estáticos
    static StateCallback onEnterEmergency;
    static StateCallback onExitEmergency;
    static StateCallback onEnterReady;
    static StateCallback onExitReady;
    static StateCallback onEnterCalibrate;
    static StateCallback onExitCalibrate;
    
    // Función central de transición base
    static bool transitionToBaseState(SystemBaseState_t newState);
    
    // Función central de transición de subestado
    static bool transitionToReadySubState(ReadySubState_t newSubState);
    
public:
    // Inicialización
    static void begin();
    
    // Registro de callbacks
    static void setOnEnterEmergency(StateCallback cb) { onEnterEmergency = cb; }
    static void setOnExitEmergency(StateCallback cb) { onExitEmergency = cb; }
    static void setOnEnterReady(StateCallback cb) { onEnterReady = cb; }
    static void setOnExitReady(StateCallback cb) { onExitReady = cb; }
    static void setOnEnterCalibrate(StateCallback cb) { onEnterCalibrate = cb; }
    static void setOnExitCalibrate(StateCallback cb) { onExitCalibrate = cb; }
    
    // Transiciones públicas
    static bool setBoot() { return transitionToBaseState(SYSTEM_STATE_BOOT); }
    static bool setCalibrate() { return transitionToBaseState(SYSTEM_STATE_CALIBRATE); }
    static bool setReady() { return transitionToBaseState(SYSTEM_STATE_READY); }
    static bool setEmergency() { return transitionToBaseState(SYSTEM_STATE_EMERGENCY); }
    static bool setError() { return transitionToBaseState(SYSTEM_STATE_ERROR); }
    static bool setLowBattery() { return transitionToBaseState(SYSTEM_STATE_LOW_BATTERY); }
    
    // Transiciones de subestado (solo válidas en READY)
    static bool setManualMode() { 
        return transitionToReadySubState(READY_SUBSTATE_MANUAL); 
    }
    static bool setAutonomousMode() { 
        return transitionToReadySubState(READY_SUBSTATE_AUTONOMOUS); 
    }
    static bool setIdleMode() { 
        return transitionToReadySubState(READY_SUBSTATE_IDLE); 
    }
    
    // Getters
    static SystemBaseState_t getBaseState();
    static ReadySubState_t getReadySubState();
    
    // Consultas de estado
    static bool isReady() { return getBaseState() == SYSTEM_STATE_READY; }
    static bool isManual() { 
        return isReady() && getReadySubState() == READY_SUBSTATE_MANUAL; 
    }
    static bool isAutonomous() { 
        return isReady() && getReadySubState() == READY_SUBSTATE_AUTONOMOUS; 
    }
    static bool isEmergency() { return getBaseState() == SYSTEM_STATE_EMERGENCY; }
    
    static uint32_t getTimeInCurrentState();
    static const char* baseStateToString();
    static const char* readySubStateToString();
    
    // Helper para depuración
    static void printStateTransition();
};

#endif










🔄 Estrategia: Estado Maestro + Réplica Esclava
1. Definir estructura para comunicación de estados (común a ambos)
cpp
// shared_defs.h (incluido en Master y Slave)
#pragma pack(1)  // Para comunicación SPI

typedef struct {
    uint8_t magic;           // 0xA5 para verificar sincronización
    uint8_t baseState;       // SystemBaseState_t
    uint8_t readySubState;   // ReadySubState_t
    uint32_t timestamp;      // Tiempo del Master
    uint8_t flags;           // Bits: emergency, calibrating, etc.
    uint8_t reserved[7];     // Para futuros usos (total 14 bytes como comando)
} SystemStatePacket_t;

// Comando especial para sincronización de estados
#define SPI_CMD_SYNC_STATE 0xFD
┌─────────────────────────────────────────────────────────────────┐
│                    PROTOCOLO DE SINCRONIZACIÓN                  │
├──────────────────────────┬──────────────────────────────────────┤
│         MASTER           │               SLAVE                  │
├──────────────────────────┼──────────────────────────────────────┤
│  ┌──────────────────┐    │    ┌──────────────────┐              │
│  │ App/User request │    │    │  Local actions   │              │
│  │      (BLE)       │    │    │ (emergency, etc) │              │
│  └────────┬─────────┘    │    └────────┬─────────┘              │
│           │              │             │                         │
│           ▼              │             ▼                         │
│  ┌──────────────────┐    │    ┌──────────────────┐              │
│  │   State Machine  │    │    │   State Machine  │              │
│  │    (Master)      │    │    │    (Slave)       │              │
│  └────────┬─────────┘    │    └────────┬─────────┘              │
│           │              │             │                         │
│           ▼              │             │                         │
│  ┌──────────────────┐    │    ┌──────────────────┐              │
│  │Sync Protocol Layer│───┼────┼─►Sync Protocol   │              │
│  │- Version         │    │    │ Layer            │              │
│  │- Sequence #      │    │    │- Validate        │              │
│  │- Retransmission  │    │    │- Apply           │              │
│  │- Timeout         │    │    │- Respond         │              │
│  └──────────────────┘    │    └──────────────────┘              │
│           │              │             ▲                         │
│           ▼              │             │                         │
│  ┌──────────────────┐    │    ┌──────────────────┐              │
│  │    SPI Driver    │────┼────┼─► SPI Driver     │              │
│  └──────────────────┘    │    └──────────────────┘              │
└──────────────────────────┴──────────────────────────────────────┘
Este es un enfoque de Arquitectura de Software muy profesional. Al tratar las FSM locales como "clientes" de un protocolo de sincronización, estás desacoplando la lógica de estado del transporte físico (SPI).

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

¿Te gustaría que definamos cómo debería ser el "Handshake" inicial? Es decir, cómo se ponen de acuerdo ambos procesadores al encenderse para pasar de BOOT a CALIBRATE de forma sincronizada.