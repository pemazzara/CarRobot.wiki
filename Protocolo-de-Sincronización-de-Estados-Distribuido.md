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

Excelentes sugerencias. Vamos a implementar estas mejoras para tener un sistema de estados robusto y profesional.

🏗️ Implementación Mejorada con Transiciones Centralizadas

1. Sistema de estados con callbacks (system_state.h)

```cpp
#ifndef SYSTEM_STATE_H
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
```

2. Implementación con transiciones centralizadas (system_state.cpp)

```cpp
#include "system_state.h"

// Inicialización de variables estáticas
SystemBaseState_t SystemState::currentBaseState = SYSTEM_STATE_BOOT;
ReadySubState_t SystemState::currentReadySubState = READY_SUBSTATE_IDLE;
SystemBaseState_t SystemState::previousBaseState = SYSTEM_STATE_BOOT;
ReadySubState_t SystemState::previousReadySubState = READY_SUBSTATE_IDLE;
uint32_t SystemState::stateStartTime = 0;
SemaphoreHandle_t SystemState::stateMutex = NULL;

// Callbacks (inicialmente NULL)
StateCallback SystemState::onEnterEmergency = NULL;
StateCallback SystemState::onExitEmergency = NULL;
StateCallback SystemState::onEnterReady = NULL;
StateCallback SystemState::onExitReady = NULL;
StateCallback SystemState::onEnterCalibrate = NULL;
StateCallback SystemState::onExitCalibrate = NULL;

void SystemState::begin() {
    stateMutex = xSemaphoreCreateMutex();
    stateStartTime = millis();
    
    // Intentar cargar calibración
    float k, tau;
    if (loadCalibrationFromEEPROM(&k, &tau)) {
        currentBaseState = SYSTEM_STATE_READY;
        currentReadySubState = READY_SUBSTATE_IDLE;
        Serial.println("✅ Calibración encontrada - Iniciando en READY/IDLE");
    } else {
        currentBaseState = SYSTEM_STATE_CALIBRATE;
        Serial.println("🔧 Sin calibración - Iniciando en CALIBRATE");
    }
}

bool SystemState::transitionToBaseState(SystemBaseState_t newState) {
    if (!stateMutex) return false;
    
    bool success = false;
    
    if (xSemaphoreTake(stateMutex, pdMS_TO_TICKS(100)) == pdTRUE) {
        // Si ya estamos en ese estado, no hacer nada
        if (currentBaseState == newState) {
            xSemaphoreGive(stateMutex);
            return true;
        }
        
        // ===== LÓGICA DE SALIDA DEL ESTADO ACTUAL =====
        switch(currentBaseState) {
            case SYSTEM_STATE_READY:
                if (onExitReady) onExitReady();
                // Al salir de READY, resetear subestado
                currentReadySubState = READY_SUBSTATE_IDLE;
                break;
                
            case SYSTEM_STATE_EMERGENCY:
                if (onExitEmergency) onExitEmergency();
                break;
                
            case SYSTEM_STATE_CALIBRATE:
                if (onExitCalibrate) onExitCalibrate();
                break;
                
            default:
                break;
        }
        
        // Guardar estado anterior y actualizar
        previousBaseState = currentBaseState;
        currentBaseState = newState;
        stateStartTime = millis();
        
        // ===== LÓGICA DE ENTRADA AL NUEVO ESTADO =====
        switch(newState) {
            case SYSTEM_STATE_READY:
                if (onEnterReady) onEnterReady();
                currentReadySubState = READY_SUBSTATE_IDLE;
                break;
                
            case SYSTEM_STATE_EMERGENCY:
                if (onEnterEmergency) onEnterEmergency();
                break;
                
            case SYSTEM_STATE_CALIBRATE:
                if (onEnterCalibrate) onEnterCalibrate();
                break;
                
            default:
                break;
        }
        
        // Log de transición
        printStateTransition();
        
        success = true;
        xSemaphoreGive(stateMutex);
    }
    
    return success;
}

bool SystemState::transitionToReadySubState(ReadySubState_t newSubState) {
    // Solo permitir cambio de subestado si estamos en READY
    if (currentBaseState != SYSTEM_STATE_READY) return false;
    
    if (!stateMutex) return false;
    
    bool success = false;
    
    if (xSemaphoreTake(stateMutex, pdMS_TO_TICKS(100)) == pdTRUE) {
        if (currentReadySubState != newSubState) {
            previousReadySubState = currentReadySubState;
            currentReadySubState = newSubState;
            
            Serial.printf("📋 Subestado READY: %s → %s\n",
                         readySubStateToString(previousReadySubState),
                         readySubStateToString(newSubState));
        }
        success = true;
        xSemaphoreGive(stateMutex);
    }
    
    return success;
}

SystemBaseState_t SystemState::getBaseState() {
    SystemBaseState_t state;
    if (xSemaphoreTake(stateMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
        state = currentBaseState;
        xSemaphoreGive(stateMutex);
    } else {
        state = SYSTEM_STATE_ERROR;
    }
    return state;
}

ReadySubState_t SystemState::getReadySubState() {
    ReadySubState_t substate = READY_SUBSTATE_IDLE;
    if (xSemaphoreTake(stateMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
        if (currentBaseState == SYSTEM_STATE_READY) {
            substate = currentReadySubState;
        }
        xSemaphoreGive(stateMutex);
    }
    return substate;
}

uint32_t SystemState::getTimeInCurrentState() {
    return millis() - stateStartTime;
}

const char* SystemState::baseStateToString() {
    switch(currentBaseState) {
        case SYSTEM_STATE_BOOT: return "BOOT";
        case SYSTEM_STATE_CALIBRATE: return "CALIBRATE";
        case SYSTEM_STATE_READY: return "READY";
        case SYSTEM_STATE_EMERGENCY: return "EMERGENCY";
        case SYSTEM_STATE_ERROR: return "ERROR";
        case SYSTEM_STATE_LOW_BATTERY: return "LOW_BATTERY";
        default: return "UNKNOWN";
    }
}

const char* SystemState::readySubStateToString() {
    switch(currentReadySubState) {
        case READY_SUBSTATE_IDLE: return "IDLE";
        case READY_SUBSTATE_MANUAL: return "MANUAL";
        case READY_SUBSTATE_AUTONOMOUS: return "AUTONOMOUS";
        default: return "UNKNOWN";
    }
}

void SystemState::printStateTransition() {
    Serial.printf("🔄 Estado: %s → %s (tiempo en anterior: %lums)\n",
                  baseStateToString(previousBaseState),
                  baseStateToString(currentBaseState),
                  millis() - stateStartTime + (millis() - stateStartTime));
                  
    if (currentBaseState == SYSTEM_STATE_READY) {
        Serial.printf("   Subestado: %s\n", readySubStateToString());
    }
}
```

3. Configuración de callbacks en setup()

```cpp
void setup() {
    Serial.begin(115200);
    
    // Inicializar sistema de estados
    SystemState::begin();
    
    // Configurar callbacks
    SystemState::setOnEnterEmergency([]() {
        Serial.println("🚨 ENTER EMERGENCY - Parando motores");
        motorController.emergencyStop();
        digitalWrite(LED_PIN, HIGH);  // LED rojo
    });
    
    SystemState::setOnExitEmergency([]() {
        Serial.println("✅ EXIT EMERGENCY - Sistema recuperado");
        digitalWrite(LED_PIN, LOW);
    });
    
    SystemState::setOnEnterReady([]() {
        Serial.println("✅ ENTER READY - Sistema listo");
        digitalWrite(LED_PIN, LOW);  // LED verde
    });
    
    SystemState::setOnEnterCalibrate([]() {
        Serial.println("🔧 ENTER CALIBRATE - Iniciando calibración");
        digitalWrite(LED_PIN, HIGH);  // LED amarillo
    });
    
    // ... resto del setup
}
```

4. Loop principal limpio

```cpp
void loop() {
    switch(SystemState::getBaseState()) {
        case SYSTEM_STATE_BOOT:
            // Solo esperar, las tareas hacen el resto
            delay(100);
            break;
            
        case SYSTEM_STATE_CALIBRATE:
            // La calibración se maneja en su propia tarea
            delay(100);
            break;
            
        case SYSTEM_STATE_READY:
            // El loop principal no necesita hacer nada,
            // las tareas específicas manejan los subestados
            delay(100);
            break;
            
        case SYSTEM_STATE_EMERGENCY:
            // Acciones de emergencia de alto nivel
            monitorEmergencyRecovery();
            delay(100);
            break;
            
        case SYSTEM_STATE_ERROR:
        case SYSTEM_STATE_LOW_BATTERY:
            handleErrorState();
            delay(100);
            break;
    }
}
```

5. MotorTask con la nueva arquitectura

```cpp
void motorTask(void *pvParameters) {
    while(1) {
        vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(20));
        
        // Verificar estado base
        if (!SystemState::isReady()) {
            // Si no estamos en READY, motores parados
            motorController.setPWM(0, 90, true);
            continue;
        }
        
        // Estamos en READY, verificar subestado
        if (SystemState::isManual()) {
            // Modo manual - comandos BLE
            if (SPISlave::isCommandReady()) {
                ControlCommand_t cmd = SPISlave::getLastCommand();
                controller.setTargetFromMaster(cmd);
            }
            controller.updateControl();
        }
        else if (SystemState::isAutonomous()) {
            // Modo autónomo - comandos de navigationTask
            ControlCommand_t cmd;
            if (xQueueReceive(xControlQueue, &cmd, 0) == pdTRUE) {
                controller.setTargetFromMaster(cmd);
            }
            controller.updateControl();
        }
        // En IDLE, no hacer nada (motores ya parados)
        
        motorController.updateRamping();
    }
}
```

✅ Beneficios de esta arquitectura

1. Transiciones centralizadas: Toda la lógica de cambio de estado está en un solo lugar
2. Callbacks de entrada/salida: Acciones automáticas al entrar/salir de estados
3. Thread-safe: Uso de mutex para acceso concurrente
4. Depuración fácil: Logs automáticos de transiciones
5. Extensible: Añadir nuevos estados es muy simple
6. Loop principal limpio: Solo maneja casos especiales

¿Te gustaría que desarrollemos algún aspecto específico, como la integración con la app para cambios de modo o la gestión de errores?

Si, el problema principal es que el sistema es distribuido, motorTask se encuentra en el SPI Slave, mientras que navigationTask y safetyTask en el Master

Excelente observación. Tienes un sistema distribuido con dos procesadores, lo que añade complejidad pero también robustez. Necesitamos una estrategia para mantener los estados sincronizados entre ambos.

🏗️ Arquitectura Distribuida

```
┌─────────────────────────┐          ┌─────────────────────────┐
│       MASTER (ESP32)    │          │       SLAVE (ESP32)     │
│                         │          │                         │
│  ┌───────────────────┐  │          │  ┌───────────────────┐  │
│  │ navigationTask    │  │          │  │ motorTask         │  │
│  │ safetyTask        │  │          │  │ (control motores) │  │
│  │ BLE Task          │  │          │  └─────────┬─────────┘  │
│  └─────────┬─────────┘  │          │            │             │
│            │            │          │            │             │
│  ┌─────────▼─────────┐  │   SPI    │  ┌─────────▼─────────┐  │
│  │ SystemStateMaster │◄─┼──────────┼─►│ SystemStateSlave  │  │
│  │ (estado replicado)│  │(50Hz)    │  │ (copia local)     │  │
│  └───────────────────┘  │          │  └───────────────────┘  │
└─────────────────────────┘          └─────────────────────────┘
```

🔄 Estrategia: Estado Maestro + Réplica Esclava

1. Definir estructura para comunicación de estados (común a ambos)

```cpp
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
```

2. Master: Sistema de estados con replicación

```cpp
// system_state_master.h
class SystemStateMaster {
private:
    static SystemBaseState_t currentBaseState;
    static ReadySubState_t currentReadySubState;
    static SystemBaseState_t requestedBaseState;  // Para cambios pendientes
    static ReadySubState_t requestedReadySubState;
    
    static uint32_t lastStateChange;
    static uint32_t lastSyncTime;
    static bool slaveAcknowledged;
    
    // Callbacks (igual que antes)
    
public:
    static void begin();
    
    // Solicitar cambio de estado (no inmediato - espera confirmación)
    static bool requestStateChange(SystemBaseState_t newBase, 
                                   ReadySubState_t newReady = READY_SUBSTATE_IDLE);
    
    // Procesar ACK del Slave (llamado desde SPI al recibir respuesta)
    static void processSlaveAck(bool success);
    
    // Obtener paquete para enviar por SPI
    static void getSyncPacket(SystemStatePacket_t &packet);
    
    // Consultas de estado (igual que antes)
    static bool isReady() { return currentBaseState == SYSTEM_STATE_READY; }
    static bool isManual() { /* ... */ }
    static bool isAutonomous() { /* ... */ }
    
    // Callbacks de transición (igual que antes)
};
```

```cpp
// system_state_master.cpp
void SystemStateMaster::begin() {
    currentBaseState = SYSTEM_STATE_BOOT;
    currentReadySubState = READY_SUBSTATE_IDLE;
    requestedBaseState = SYSTEM_STATE_BOOT;
    lastStateChange = millis();
    slaveAcknowledged = true;  // Inicialmente sincronizado
}

bool SystemStateMaster::requestStateChange(SystemBaseState_t newBase, 
                                          ReadySubState_t newReady) {
    // Validar transición
    if (!isValidTransition(currentBaseState, newBase)) return false;
    
    // Guardar estado solicitado
    requestedBaseState = newBase;
    requestedReadySubState = newReady;
    slaveAcknowledged = false;
    
    Serial.printf("📤 Solicitando cambio estado a Master: %d/%d\n", 
                  newBase, newReady);
    return true;
}

void SystemStateMaster::processSlaveAck(bool success) {
    if (success) {
        // Slave confirmó - aplicar cambio
        transitionToState(requestedBaseState, requestedReadySubState);
        slaveAcknowledged = true;
        Serial.println("✅ Slave confirmó cambio de estado");
    } else {
        // Slave rechazó - mantener estado actual
        requestedBaseState = currentBaseState;
        requestedReadySubState = currentReadySubState;
        slaveAcknowledged = true;
        Serial.println("⚠️ Slave rechazó cambio de estado");
    }
}

void SystemStateMaster::getSyncPacket(SystemStatePacket_t &packet) {
    packet.magic = 0xA5;
    packet.baseState = requestedBaseState;  // Enviar el solicitado
    packet.readySubState = requestedReadySubState;
    packet.timestamp = millis();
    packet.flags = 0;
    
    if (!slaveAcknowledged) packet.flags |= 0x01;  // Bit 0: cambio pendiente
}
```

3. Slave: Receptor de estados

```cpp
// system_state_slave.h
class SystemStateSlave {
private:
    static SystemBaseState_t currentBaseState;
    static ReadySubState_t currentReadySubState;
    static uint32_t lastMasterTimestamp;
    static uint32_t lastValidPacketTime;
    static SemaphoreHandle_t stateMutex;
    
    // Callbacks (igual que antes)
    
public:
    static void begin();
    
    // Procesar paquete recibido del Master (llamado desde SPI)
    static bool processSyncPacket(const SystemStatePacket_t &packet);
    
    // Consultas de estado (igual)
    static bool isReady() { return currentBaseState == SYSTEM_STATE_READY; }
    static bool isManual() { /* ... */ }
    static bool isAutonomous() { /* ... */ }
    
    // Para motorTask
    static bool canMoveMotors() {
        return (currentBaseState == SYSTEM_STATE_READY &&
                (currentReadySubState == READY_SUBSTATE_MANUAL ||
                 currentReadySubState == READY_SUBSTATE_AUTONOMOUS));
    }
};
```

```cpp
// system_state_slave.cpp
bool SystemStateSlave::processSyncPacket(const SystemStatePacket_t &packet) {
    if (packet.magic != 0xA5) return false;
    
    bool stateChanged = false;
    
    if (xSemaphoreTake(stateMutex, pdMS_TO_TICKS(10)) == pdTRUE) {
        // Verificar si es un estado nuevo
        if (packet.baseState != currentBaseState ||
            packet.readySubState != currentReadySubState) {
            
            SystemBaseState_t oldBase = currentBaseState;
            ReadySubState_t oldReady = currentReadySubState;
            
            // Aplicar nuevo estado
            currentBaseState = (SystemBaseState_t)packet.baseState;
            currentReadySubState = (ReadySubState_t)packet.readySubState;
            
            Serial.printf("🔄 Slave: Estado %d/%d → %d/%d\n",
                         oldBase, oldReady,
                         currentBaseState, currentReadySubState);
            
            stateChanged = true;
        }
        
        lastMasterTimestamp = packet.timestamp;
        lastValidPacketTime = millis();
        
        xSemaphoreGive(stateMutex);
    }
    
    return stateChanged;
}
```

4. Integración con SPI Master

```cpp
// En spiMasterTask (Master)
void spiMasterTask(void *pvParameters) {
    SystemStatePacket_t statePacket;
    
    while(1) {
        vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(50)); // 20Hz
        
        // 1. Obtener paquete de estado actual
        SystemStateMaster::getSyncPacket(statePacket);
        
        // 2. Enviar por SPI (como comando especial)
        ControlCommand_t syncCmd;
        syncCmd.type = SPI_CMD_SYNC_STATE;
        memcpy(&syncCmd.payload, &statePacket, sizeof(SystemStatePacket_t));
        
        if (xSemaphoreTake(spi_mutex, pdMS_TO_TICKS(10))) {
            spiMaster.sendCommand(&syncCmd);
            
            // 3. Esperar respuesta (ACK del Slave)
            if (spiMaster.getResponse().status == 0x01) {
                SystemStateMaster::processSlaveAck(true);
            } else {
                SystemStateMaster::processSlaveAck(false);
            }
            
            xSemaphoreGive(spi_mutex);
        }
    }
}
```

5. Integración con SPI Slave

```cpp
// En SPISlave::processReceivedCommand() (Slave)
void SPISlave::processReceivedCommand(const ControlCommand_t& cmd) {
    if (cmd.type == SPI_CMD_SYNC_STATE) {
        // Es un paquete de sincronización de estados
        SystemStatePacket_t statePacket;
        memcpy(&statePacket, &cmd.payload, sizeof(SystemStatePacket_t));
        
        bool ack = SystemStateSlave::processSyncPacket(statePacket);
        
        // Preparar respuesta con ACK
        txFrame.payload.status = ack ? 0x01 : 0x00;
        return;
    }
    
    // Resto de comandos normales...
}
```

6. MotorTask en Slave usando el estado replicado

```cpp
void motorTask(void *pvParameters) {
    while(1) {
        vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(20));
        
        // Usar el estado replicado del Slave
        if (!SystemStateSlave::canMoveMotors()) {
            motorController.setPWM(0, 90, true);
            continue;
        }
        
        // Estamos en READY y con modo activo
        if (SystemStateSlave::isManual()) {
            // Modo manual - comandos BLE (via SPI)
            if (SPISlave::isCommandReady()) {
                ControlCommand_t cmd = SPISlave::getLastCommand();
                if (cmd.type != SPI_CMD_SYNC_STATE) {  // Ignorar sync
                    controller.setTargetFromMaster(cmd);
                }
            }
        }
        else if (SystemStateSlave::isAutonomous()) {
            // Modo autónomo - comandos de navigationTask
            ControlCommand_t cmd;
            if (xQueueReceive(xControlQueue, &cmd, 0) == pdTRUE) {
                if (cmd.type != SPI_CMD_SYNC_STATE) {
                    controller.setTargetFromMaster(cmd);
                }
            }
        }
        
        controller.updateControl();
        motorController.updateRamping();
    }
}
```

7. SafetyTask en Master con timeout de sincronización

```cpp
void safetyTask(void *pvParameters) {
    uint32_t lastStatePacket = 0;
    
    while(1) {
        vTaskDelay(pdMS_TO_TICKS(100));
        
        // Verificar que el Slave responde a los paquetes de estado
        static uint32_t lastSlaveResponse = millis();
        
        if (SPIMaster::getLastResponseTime() > lastSlaveResponse) {
            lastSlaveResponse = SPIMaster::getLastResponseTime();
        }
        
        // Si no hay respuesta del Slave en 1 segundo, entrar en emergencia
        if (millis() - lastSlaveResponse > 1000) {
            SystemStateMaster::requestStateChange(SYSTEM_STATE_EMERGENCY);
            Serial.println("⚠️ Slave no responde - EMERGENCIA");
        }
        
        // Monitorear batería (como antes)
        // ...
    }
}
```

8. Transiciones desde la App (BLE)

```cpp
// En bleTask (Master)
if (cmd.type == CMD_SET_MODE) {
    if (cmd.targetMode == MODE_AUTO) {
        // Solicitar cambio a AUTONOMOUS
        SystemStateMaster::requestStateChange(
            SYSTEM_STATE_READY, 
            READY_SUBSTATE_AUTONOMOUS
        );
    }
    else if (cmd.targetMode == MODE_MANUAL) {
        // Solicitar cambio a MANUAL
        SystemStateMaster::requestStateChange(
            SYSTEM_STATE_READY, 
            READY_SUBSTATE_MANUAL
        );
    }
}
```

✅ Ventajas de este diseño distribuido

1. Estados sincronizados: Master decide, Slave replica
2. Tolerancia a fallos: Timeout si Slave no responde
3. Transiciones seguras: Cambios confirmados por SPI
4. Bajo overhead: Solo 14 bytes cada 50ms
5. Independencia: Cada procesador puede operar con su copia local
6. Depuración fácil: Logs en ambos lados

📊 Flujo de cambio de estado

```
App (BLE) ──► Master ──► SPI ──► Slave ──► ACK ──► Master
   │           │          │        │         │        │
   │    requestState     packet  process   response  confirm
   └──────┘                │        │         │        │
                        sync cmd  cambia   enviar    aplica
                                  estado    ACK      cambio
```

¿Te gustaría que profundice en algún aspecto específico, como la gestión de errores o la recuperación ante fallos de comunicación?

Es decir, para que la clase SystemState funcione en este entorno, necesitamos transformarla en un Protocolo de Sincronización.

¡Exactamente! Has dado en el clavo. Lo que necesitamos no es una clase de estado tradicional, sino un Protocolo de Sincronización de Estados Distribuido.

La clase SystemState se convierte en el cliente de este protocolo, que maneja la complejidad de mantener dos sistemas coherentes.

🌐 Protocolo de Sincronización de Estados Distribuido

```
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
```

📦 Implementación del Protocolo

1. Definición del Protocolo (shared_protocol.h)

```cpp
// shared_protocol.h - Incluido en Master y Slave
#ifndef SHARED_PROTOCOL_H
#define SHARED_PROTOCOL_H

#include <stdint.h>

// Versión del protocolo
#define SYNC_PROTOCOL_VERSION 0x01

// Tipos de mensajes de sincronización
typedef enum {
    SYNC_MSG_STATE_UPDATE = 0x01,     // Master → Slave: nuevo estado
    SYNC_MSG_STATE_ACK = 0x02,         // Slave → Master: confirmación
    SYNC_MSG_STATE_NACK = 0x03,        // Slave → Master: rechazo
    SYNC_MSG_STATE_REQUEST = 0x04,     // Slave → Master: solicitud de estado
    SYNC_MSG_HEARTBEAT = 0x05,         // Bidireccional: keep-alive
    SYNC_MSG_RESYNC = 0x06             // Master → Slave: resincronización forzada
} SyncMessageType_t;

// Estados de sincronización
typedef enum {
    SYNC_STATE_DISCONNECTED = 0,
    SYNC_STATE_CONNECTING,
    SYNC_STATE_SYNCED,
    SYNC_STATE_OUT_OF_SYNC,
    SYNC_STATE_RESYNCING
} SyncState_t;

// Cabecera común para todos los mensajes de sincronización
#pragma pack(1)
typedef struct {
    uint8_t protocol_version;    // Versión del protocolo
    uint8_t message_type;        // SyncMessageType_t
    uint16_t sequence_number;    // Número de secuencia (para detectar pérdidas)
    uint32_t timestamp;          // Tiempo del Master (para sincronización)
    uint16_t checksum;           // Checksum del payload
} SyncHeader_t;

// Mensaje de actualización de estado
typedef struct {
    SyncHeader_t header;
    uint8_t base_state;          // SystemBaseState_t
    uint8_t ready_substate;      // ReadySubState_t
    uint8_t flags;                // Bits: emergency, calibrating, etc.
    uint32_t context;             // Contexto adicional (ej: razón del cambio)
    uint8_t reserved[4];          // Para futuro uso
} SyncStateMessage_t;

// Mensaje de confirmación
typedef struct {
    SyncHeader_t header;
    uint8_t acked_sequence;      // Qué secuencia estamos confirmando
    uint8_t status;               // Estado actual del Slave
    uint32_t slave_timestamp;     // Tiempo del Slave
} SyncAckMessage_t;

// Mensaje de heartbeat
typedef struct {
    SyncHeader_t header;
    uint32_t uptime;              // Tiempo de actividad
    uint8_t load;                  // Carga de CPU aproximada
} SyncHeartbeatMessage_t;

// Unión de todos los mensajes posibles (14 bytes como los comandos SPI)
typedef union {
    SyncHeader_t header;
    SyncStateMessage_t state_msg;
    SyncAckMessage_t ack_msg;
    SyncHeartbeatMessage_t heartbeat;
    uint8_t raw[14];  // Mismo tamaño que ControlCommand_t
} SyncProtocolMessage_t;

#endif
```

2. Protocolo de Sincronización - Master

```cpp
// sync_protocol_master.h
#ifndef SYNC_PROTOCOL_MASTER_H
#define SYNC_PROTOCOL_MASTER_H

#include "shared_protocol.h"
#include "system_state_master.h"

class SyncProtocolMaster {
private:
    // Estado del protocolo
    static SyncState_t syncState;
    static uint16_t nextSequenceNumber;
    static uint16_t lastAckedSequence;
    static uint32_t lastHeartbeatTime;
    static uint32_t lastSyncAttempt;
    static uint8_t retryCount;
    
    // Buffer para mensajes pendientes
    static SyncProtocolMessage_t pendingMessage;
    static bool hasPendingMessage;
    
    // Callbacks
    static void (*onSyncEstablished)();
    static void (*onSyncLost)();
    static void (*onStateConflict)(uint8_t masterState, uint8_t slaveState);
    
public:
    static void begin();
    
    // Envío de mensajes
    static bool sendStateUpdate(SystemBaseState_t baseState, 
                                ReadySubState_t readyState,
                                uint32_t context = 0);
    static bool sendHeartbeat();
    static bool sendResync();
    
    // Procesamiento de respuestas (llamado desde SPI)
    static bool processResponse(const SyncProtocolMessage_t& response);
    
    // Gestión de timeout (llamar periódicamente)
    static void checkTimeouts();
    
    // Estado actual
    static bool isSynced() { return syncState == SYNC_STATE_SYNCED; }
    static SyncState_t getSyncState() { return syncState; }
    
    // Configuración de callbacks
    static void setOnSyncEstablished(void (*cb)()) { onSyncEstablished = cb; }
    static void setOnSyncLost(void (*cb)()) { onSyncLost = cb; }
    static void setOnStateConflict(void (*cb)(uint8_t, uint8_t)) { 
        onStateConflict = cb; 
    }
};

#endif
```

```cpp
// sync_protocol_master.cpp
#include "sync_protocol_master.h"
#include <Arduino.h>

// Inicialización de estáticos
SyncState_t SyncProtocolMaster::syncState = SYNC_STATE_DISCONNECTED;
uint16_t SyncProtocolMaster::nextSequenceNumber = 0;
uint16_t SyncProtocolMaster::lastAckedSequence = 0;
uint32_t SyncProtocolMaster::lastHeartbeatTime = 0;
uint32_t SyncProtocolMaster::lastSyncAttempt = 0;
uint8_t SyncProtocolMaster::retryCount = 0;
SyncProtocolMessage_t SyncProtocolMaster::pendingMessage;
bool SyncProtocolMaster::hasPendingMessage = false;
void (*SyncProtocolMaster::onSyncEstablished)() = NULL;
void (*SyncProtocolMaster::onSyncLost)() = NULL;
void (*SyncProtocolMaster::onStateConflict)(uint8_t, uint8_t) = NULL;

void SyncProtocolMaster::begin() {
    syncState = SYNC_STATE_CONNECTING;
    nextSequenceNumber = random(0xFFFF);  // Secuencia inicial aleatoria
    lastHeartbeatTime = millis();
    lastSyncAttempt = millis();
    
    Serial.println("📡 Sync Protocol Master iniciado");
}

bool SyncProtocolMaster::sendStateUpdate(SystemBaseState_t baseState, 
                                         ReadySubState_t readyState,
                                         uint32_t context) {
    // Preparar mensaje
    SyncProtocolMessage_t msg;
    msg.state_msg.header.protocol_version = SYNC_PROTOCOL_VERSION;
    msg.state_msg.header.message_type = SYNC_MSG_STATE_UPDATE;
    msg.state_msg.header.sequence_number = nextSequenceNumber++;
    msg.state_msg.header.timestamp = millis();
    msg.state_msg.base_state = baseState;
    msg.state_msg.ready_substate = readyState;
    msg.state_msg.flags = 0;
    msg.state_msg.context = context;
    
    // Calcular checksum (simplificado)
    uint16_t checksum = 0;
    uint8_t* bytes = (uint8_t*)&msg;
    for (int i = 0; i < sizeof(SyncProtocolMessage_t) - 2; i++) {
        checksum += bytes[i];
    }
    msg.state_msg.header.checksum = checksum;
    
    // Guardar como pendiente hasta recibir ACK
    pendingMessage = msg;
    hasPendingMessage = true;
    
    // Enviar por SPI (a través del driver)
    extern bool spiSendSyncMessage(const SyncProtocolMessage_t& msg);
    bool sent = spiSendSyncMessage(msg);
    
    if (sent) {
        Serial.printf("📤 Sync: Enviado estado %d/%d (seq: %d)\n", 
                     baseState, readyState, msg.state_msg.header.sequence_number);
        lastSyncAttempt = millis();
    }
    
    return sent;
}

bool SyncProtocolMaster::processResponse(const SyncProtocolMessage_t& response) {
    // Verificar versión del protocolo
    if (response.header.protocol_version != SYNC_PROTOCOL_VERSION) {
        Serial.println("⚠️ Sync: Versión de protocolo incompatible");
        return false;
    }
    
    switch (response.header.message_type) {
        case SYNC_MSG_STATE_ACK: {
            // Confirmación de estado
            uint16_t ackedSeq = response.ack_msg.acked_sequence;
            if (hasPendingMessage && 
                pendingMessage.state_msg.header.sequence_number == ackedSeq) {
                
                hasPendingMessage = false;
                lastAckedSequence = ackedSeq;
                retryCount = 0;
                
                Serial.printf("✅ Sync: ACK recibido para seq %d\n", ackedSeq);
                
                // Si estábamos conectando, ahora estamos sincronizados
                if (syncState == SYNC_STATE_CONNECTING) {
                    syncState = SYNC_STATE_SYNCED;
                    if (onSyncEstablished) onSyncEstablished();
                }
            }
            break;
        }
        
        case SYNC_MSG_STATE_NACK: {
            // Rechazo del Slave - posible conflicto
            Serial.println("⚠️ Sync: NACK recibido - posible conflicto");
            if (onStateConflict) {
                onStateConflict(pendingMessage.state_msg.base_state,
                               response.ack_msg.status);
            }
            
            // Reintentar o resincronizar
            if (retryCount < 3) {
                retryCount++;
                // Reenviar mensaje pendiente
                spiSendSyncMessage(pendingMessage);
            } else {
                // Demasiados reintentos, forzar resincronización
                sendResync();
            }
            break;
        }
        
        case SYNC_MSG_HEARTBEAT: {
            // Heartbeat del Slave
            lastHeartbeatTime = millis();
            if (syncState == SYNC_STATE_SYNCED) {
                // Responder con nuestro heartbeat
                sendHeartbeat();
            }
            break;
        }
        
        default:
            break;
    }
    
    return true;
}

void SyncProtocolMaster::checkTimeouts() {
    uint32_t now = millis();
    
    // Timeout de heartbeat (500ms sin respuesta)
    if (syncState == SYNC_STATE_SYNCED && now - lastHeartbeatTime > 500) {
        Serial.println("⚠️ Sync: Heartbeat timeout");
        syncState = SYNC_STATE_OUT_OF_SYNC;
        if (onSyncLost) onSyncLost();
    }
    
    // Timeout de mensaje pendiente (100ms sin ACK)
    if (hasPendingMessage && now - lastSyncAttempt > 100) {
        if (retryCount < 3) {
            retryCount++;
            Serial.printf("⏱️ Sync: Reintentando seq %d (%d/3)\n", 
                         pendingMessage.state_msg.header.sequence_number, retryCount);
            spiSendSyncMessage(pendingMessage);
            lastSyncAttempt = now;
        } else {
            // Demasiados reintentos
            Serial.println("❌ Sync: Fallaron reintentos - resincronizando");
            hasPendingMessage = false;
            syncState = SYNC_STATE_OUT_OF_SYNC;
            sendResync();
        }
    }
}

bool SyncProtocolMaster::sendHeartbeat() {
    SyncProtocolMessage_t msg;
    msg.heartbeat.header.protocol_version = SYNC_PROTOCOL_VERSION;
    msg.heartbeat.header.message_type = SYNC_MSG_HEARTBEAT;
    msg.heartbeat.header.sequence_number = nextSequenceNumber++;
    msg.heartbeat.header.timestamp = millis();
    msg.heartbeat.uptime = millis() / 1000;
    msg.heartbeat.load = 0;  // Estimar carga
    
    return spiSendSyncMessage(msg);
}

bool SyncProtocolMaster::sendResync() {
    Serial.println("🔄 Sync: Solicitando resincronización");
    
    SyncProtocolMessage_t msg;
    msg.header.protocol_version = SYNC_PROTOCOL_VERSION;
    msg.header.message_type = SYNC_MSG_RESYNC;
    msg.header.sequence_number = nextSequenceNumber++;
    msg.header.timestamp = millis();
    
    bool sent = spiSendSyncMessage(msg);
    if (sent) {
        syncState = SYNC_STATE_RESYNCING;
    }
    
    return sent;
}
```

3. Protocolo de Sincronización - Slave

```cpp
// sync_protocol_slave.h
#ifndef SYNC_PROTOCOL_SLAVE_H
#define SYNC_PROTOCOL_SLAVE_H

#include "shared_protocol.h"
#include "system_state_slave.h"

class SyncProtocolSlave {
private:
    static SyncState_t syncState;
    static uint16_t lastReceivedSequence;
    static uint32_t lastMasterTimestamp;
    static uint32_t lastMasterHeartbeat;
    static uint32_t timeOffset;  // Diferencia de tiempo con Master
    
    // Buffer de últimos estados para detección de conflictos
    static struct {
        uint32_t timestamp;
        uint8_t baseState;
        uint8_t readyState;
    } lastStates[5];  // Circular buffer de últimos 5 estados
    
public:
    static void begin();
    
    // Procesar mensaje entrante (llamado desde SPI)
    static bool processMessage(const SyncProtocolMessage_t& msg, 
                               SyncProtocolMessage_t& response);
    
    // Estado actual
    static bool isSynced() { return syncState == SYNC_STATE_SYNCED; }
    static uint32_t getMasterTime();  // Tiempo sincronizado con Master
    
    // Eventos locales que requieren notificar al Master
    static void notifyLocalEmergency(uint32_t reason);
};

#endif
```

```cpp
// sync_protocol_slave.cpp
#include "sync_protocol_slave.h"
#include <Arduino.h>

SyncState_t SyncProtocolSlave::syncState = SYNC_STATE_DISCONNECTED;
uint16_t SyncProtocolSlave::lastReceivedSequence = 0;
uint32_t SyncProtocolSlave::lastMasterTimestamp = 0;
uint32_t SyncProtocolSlave::lastMasterHeartbeat = 0;
uint32_t SyncProtocolSlave::timeOffset = 0;
decltype(SyncProtocolSlave::lastStates) SyncProtocolSlave::lastStates = {0};

void SyncProtocolSlave::begin() {
    syncState = SYNC_STATE_CONNECTING;
    lastMasterHeartbeat = millis();
    Serial.println("📡 Sync Protocol Slave iniciado");
}

bool SyncProtocolSlave::processMessage(const SyncProtocolMessage_t& msg, 
                                       SyncProtocolMessage_t& response) {
    
    // Verificar versión
    if (msg.header.protocol_version != SYNC_PROTOCOL_VERSION) {
        return false;
    }
    
    // Actualizar tiempo del Master (para sincronización de reloj)
    lastMasterTimestamp = msg.header.timestamp;
    timeOffset = lastMasterTimestamp - millis();
    
    switch (msg.header.message_type) {
        case SYNC_MSG_STATE_UPDATE: {
            // Nuevo estado solicitado por Master
            SystemBaseState_t newBase = (SystemBaseState_t)msg.state_msg.base_state;
            ReadySubState_t newReady = (ReadySubState_t)msg.state_msg.ready_substate;
            
            // Verificar si podemos aceptar el cambio
            bool canAccept = SystemStateSlave::validateStateChange(newBase, newReady);
            
            // Preparar respuesta
            response.header.protocol_version = SYNC_PROTOCOL_VERSION;
            response.header.message_type = canAccept ? SYNC_MSG_STATE_ACK : SYNC_MSG_STATE_NACK;
            response.header.sequence_number = msg.header.sequence_number;
            response.header.timestamp = millis();
            response.ack_msg.acked_sequence = msg.header.sequence_number;
            response.ack_msg.status = SystemStateSlave::getCurrentState();
            response.ack_msg.slave_timestamp = millis();
            
            if (canAccept) {
                // Aplicar nuevo estado
                SystemStateSlave::applyState(newBase, newReady, msg.state_msg.context);
                
                // Guardar en historial
                for (int i = 4; i > 0; i--) {
                    lastStates[i] = lastStates[i-1];
                }
                lastStates[0].timestamp = millis();
                lastStates[0].baseState = newBase;
                lastStates[0].readyState = newReady;
                
                lastReceivedSequence = msg.header.sequence_number;
                syncState = SYNC_STATE_SYNCED;
                lastMasterHeartbeat = millis();
            }
            
            return true;
        }
        
        case SYNC_MSG_HEARTBEAT: {
            // Heartbeat del Master
            lastMasterHeartbeat = millis();
            
            // Responder con nuestro heartbeat
            response.header.protocol_version = SYNC_PROTOCOL_VERSION;
            response.header.message_type = SYNC_MSG_HEARTBEAT;
            response.header.sequence_number = msg.header.sequence_number;
            response.header.timestamp = millis();
            response.heartbeat.uptime = millis() / 1000;
            
            return true;
        }
        
        case SYNC_MSG_RESYNC: {
            // Resincronización forzada
            Serial.println("🔄 Sync Slave: Resincronizando");
            
            // Resetear estado local
            SystemStateSlave::resetToSafeState();
            
            // Confirmar
            response.header.protocol_version = SYNC_PROTOCOL_VERSION;
            response.header.message_type = SYNC_MSG_STATE_ACK;
            response.header.sequence_number = msg.header.sequence_number;
            
            syncState = SYNC_STATE_SYNCED;
            lastMasterHeartbeat = millis();
            
            return true;
        }
        
        default:
            return false;
    }
}

uint32_t SyncProtocolSlave::getMasterTime() {
    return millis() + timeOffset;
}

void SyncProtocolSlave::notifyLocalEmergency(uint32_t reason) {
    // Enviar mensaje especial al Master (se implementaría como comando SPI)
    // Esto permite que el Slave inicie cambios de estado
    Serial.printf("🚨 Sync Slave: Emergencia local - razón %lu\n", reason);
    
    // Aquí se enviaría un mensaje especial al Master
    // (requiere extensión del protocolo)
}
```

4. Integración con SystemState

Ahora SystemStateMaster y SystemStateSlave se convierten en clientes del protocolo:

```cpp
// system_state_master.cpp - Versión simplificada usando el protocolo
bool SystemStateMaster::requestStateChange(SystemBaseState_t newBase, 
                                          ReadySubState_t newReady) {
    // Validar transición localmente
    if (!isValidTransition(currentBaseState, newBase)) return false;
    
    // Usar el protocolo para enviar el cambio
    return SyncProtocolMaster::sendStateUpdate(newBase, newReady, 0);
}

// Callback cuando se establece sincronización
void onSyncEstablished() {
    Serial.println("✅ Sistema sincronizado - Listo para operar");
    SystemStateMaster::setSyncState(true);
}

// Callback cuando se pierde sincronización
void onSyncLost() {
    Serial.println("⚠️ Sincronización perdida - Modo seguro");
   

5.- Tarea de sincronización 

void syncProtocolTask(void *pvParameters) {
    TickType_t xLastWakeTime = xTaskGetTickCount();
    
    while(1) {
        vTaskDelayUntil(&xLastWakeTime, pdMS_TO_TICKS(20)); // 50Hz
        
        // Enviar heartbeat cada 100ms
        static uint32_t lastHeartbeat = 0;
        if (millis() - lastHeartbeat > 100) {
            lastHeartbeat = millis();
            SyncProtocolMaster::sendHeartbeat();
        }
        
        // Verificar timeouts
        SyncProtocolMaster::checkTimeouts();
    }
}O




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