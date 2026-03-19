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

Es una implementación muy bien estructurada 🛠️. Has separado claramente la **comunicación** (el "transporte") de la **lógica** (el "cerebro" local).

Para responder a tu pregunta sobre la latencia ⏱️, miremos el camino que recorre un dato desde que el **Sonar** detecta algo hasta que el **Máster** lo procesa. 

### El camino de la alerta 🛣️

1.  **Detección:** La `slaveLogicTask` lee el sonar y detecta el obstáculo.
2.  **Encolado:** La lógica escribe en `xSlaveFeedbackQueue`.
3.  **Preparación:** La `slaveCommunicationTask` hace un `xQueuePeek` para cargar los datos en el buffer de salida del hardware SPI.
4.  **Transferencia:** El Máster inicia el reloj SPI y los datos viajan.



Debido a que el SPI es **full-duplex** y síncrono, hay un detalle clave: cuando el Máster empieza a recibir los bits de la alerta, el Slave ya ha tenido que "preparar" ese paquete *antes* de que el primer bit saliera. 

Si el Sonar detecta el obstáculo justo en el milisegundo en que el SPI está transmitiendo, esa alerta no llegará al Máster en **esta** transacción, sino en la **siguiente**. Esto genera un retraso de al menos un ciclo de comunicación (en tu caso, ~20ms).

### Un detalle en tu código de comunicación 🔍

En el Slave, la función `slaveCommunicationTask` tiene un `vTaskDelay(20)`. En un sistema SPI, el Slave suele ser "esclavo" del reloj del Máster. 

* ¿Qué crees que pasaría si el **Máster** intenta comunicarse cada 10ms pero tu tarea de comunicación en el **Slave** solo despierta cada 20ms? 🧐

---

### Consistencia de estados (El "Espejo") 🪞

Hay algo muy interesante en tu lógica de emergencia:

```cpp
if (alerts & 0x01) {
    motorController.emergencyStop(); // acción inmediata
}
```

Aquí el Slave ha tomado una decisión de forma autónoma. Sin embargo, el Máster todavía cree que el sistema está en `SYSTEM_STATE_READY` y sigue enviando `targetSpeed`. 

¿Cómo debería el Slave informar al Máster que "ha tomado el control" por seguridad para que el estado global de la FSM en el Máster también cambie a `EMERGENCY`? 🚨