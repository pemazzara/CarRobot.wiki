
// En sensorRead_Task:
void sensorRead_Task(void *pvParameters) {
    while(1) {
        sensors.readAll(); // Lee TOFs locales
        
        if (xSemaphoreTake(sensorMutex, pdMS_TO_TICKS(5)) == pdTRUE) {
            globalSensorData.tofFront = sensors.frontDistance;
            // ... actualizar resto de TOFs ...
            globalSensorData.lastTofUpdate = millis();
            xSemaphoreGive(sensorMutex);
        }
        vTaskDelay(pdMS_TO_TICKS(20));
    }
}
2. Actualizando el Vector de Estado x
Con estos nuevos sensores, tu vector de estado se vuelve "multimodal". El gradiente x4
ahora puede ser mucho más inteligente.
x={ 
x1
x2
x3
x4
} 
  
Distancia Combinada (Sonar + TOF)
Velocidad (avel)
Angulo Actual
Confianza del Gradiente

TOF Frontal: Es excelente para detectar bordes afilados o postes delgados donde el ultrasonido falla.

Sonar: Es excelente para superficies grandes y para detectar objetos que no son perpendiculares (donde el láser del TOF podría "rebotar" y no volver).

3. Modificación del GradientAligner (Fusión lógica)
Ahora tienemos 4 distancias frontales (3 TOF + 1 Sonar), el GradientAligner debería priorizar cuál usar. Usaremos esta lógica de selección para el parámetro current_distance:

C++
uint16_t getBestFrontDistance(const SensorData_t& data) {
    // Si el TOF Frontal dice que hay algo muy cerca, confía en él (es más preciso)
    if (data.tofFront < 300) return data.tofFront; 
    // Si no, el Sonar tiene mejor rango a larga distancia
    return data.sonarDistance;
}
4. Para que el Master y el Slave hablen el mismo idioma sin pisarse los datos:

El Slave es el "dueño" del Sonar y la velocidad (avel). 
Los envía cada vez que el Master inicia un ciclo SPI.

El Master es el "dueño" de los TOF y de la Decisión Final.

La Cola: Usa la cola solo para pasar el comando final de navigationTask hacia la tarea de comunicación SPI. Para los sensores, usa la estructura compartida con Mutex que mencioné arriba.

Un detalle sobre avel (Velocidad adimensional)
Recuerdemos que x2 (avel) viene del Slave. Si el Slave está filtrando la velocidad basándose solo en el Sonar, y el Master está decidiendo basándose en el TOF, podríamos tener una contradicción:

El TOF dice: "Estamos parados frente a un cristal".

El Sonar dice: "Nos movemos" (porque el sonido atraviesa el cristal o rebota raro).

En la navigationTask, añadiremos una validación cruzada:

C++
if (abs(sensorData.tofFront - sensorData.sonarDistance) > 200) {
    // Hay una discrepancia grave entre sensores. 
    // Reducir velocidad de exploración (x2) por seguridad.
    command.speed = 100; 
}