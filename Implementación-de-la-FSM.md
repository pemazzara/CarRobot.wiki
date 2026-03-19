Hasta ahora tengo esto: // slave_main.cpp
#include "sync_protocol.h"
#include "motorController.h"
#include "sonar.h"

QueueHandle_t xMasterCommandQueue;  // frames recibidos del Master
QueueHandle_t xSlaveFeedbackQueue;   // frames a enviar al Master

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