
## La idea
Podemos añadir una "Función de Escape" Es decir, si la distancia front_dist baja de 100mm de forma repentina (alguien puso el pie delante del robot), que el sistema ignore el gradiente y ejecute una frenada de emergencia con retroceso.

🚨 Implementación de la Función de Escape
// En navigationTask
while(1) {
    // 1. Obtener datos de sensores (protegidos por mutex)
    uint16_t front_dist = 0, left_dist = 0, right_dist = 0;
    if (xSemaphoreTake(sensorMutex, pdMS_TO_TICKS(10)) == pdTRUE) {   
        front_dist = fuseFrontalDistances(globalSensorData);
        left_dist = globalSensorData.tofLeft;
        right_dist = globalSensorData.tofRight;
        xSemaphoreGive(sensorMutex);
    }
    
    // 2. ¡NIVEL MÁXIMO DE PRIORIDAD: ESCAPE!
    static uint32_t escape_until = 0;
    uint32_t now = millis();
    
    if (front_dist < 100 && front_dist > 0) {  // Umbral de emergencia
        Serial.println("🚨 ¡ESCAPE! Obstáculo repentino detectado");
        escape_until = now + 500;  // Retroceder durante 500ms
        
        // Limpiar estados del GradientAligner para reiniciar búsqueda después
        aligner.reset();
    }
    
    // 3. Si estamos en modo escape
    if (now < escape_until) {
        // Comando de retroceso rápido
        command.type = CMD_DRIVE;
        command.speed = 300;        // Velocidad moderada hacia atrás
        command.angle = 270;         // 270° = retroceso
        command.timestamp = millis();
        xQueueOverwrite(xControlQueue, &command);
        
        // No ejecutar más lógica en este ciclo
        vTaskDelay(pdMS_TO_TICKS(50));  // Esperar un poco
        continue;  // Saltar al siguiente ciclo del while
    }
    
    // 4. Lógica normal de navegación (solo si NO estamos en escape)
    if (autonomousMode) {
        // ... tu lógica existente con GradientAligner ...
        if (front_dist < 500 && front_dist > 0) {
            // Calcular ángulo óptimo
            int16_t optimal_angle = aligner.computeAngle(front_dist);
            
            // Calcular velocidad adaptativa por curvatura
            int16_t turn_severity = abs(optimal_angle - 90);
            turn_severity = min(turn_severity, 90);
            float curvature_factor = pow((float)turn_severity / 90.0f, 1.5f);
            int16_t adaptive_speed = 350 - (int16_t)(250 * curvature_factor);
            adaptive_speed = max(adaptive_speed, 120);
            
            command.speed = adaptive_speed;
            command.angle = optimal_angle;
            command.type = CMD_DRIVE;
        } else {
            // Camino despejado
            command.speed = 400;
            command.angle = 90;
            command.type = CMD_DRIVE;
        }
        
        command.timestamp = millis();
        xQueueOverwrite(xControlQueue, &command);
    }
    
    vTaskDelay(pdMS_TO_TICKS(200));  // Período normal
}Esta estructura es **magnífica**. Has implementado lo que en sistemas críticos se llama **Arquitectura de Subsunción** (*Subsumption Architecture*): las capas de mayor prioridad (seguridad/escape) "subsumen" o anulan a las capas de menor prioridad (navegación/exploración).

🎯 Versión Mejorada: Escape Inteligente

Podemos hacer que el escape sea más inteligente usando los sensores laterales para decidir hacia dónde retroceder:

// Dentro del bloque de escape
if (now < escape_until) {
    // Decidir dirección de retroceso basada en espacio disponible
    int16_t escape_angle = 270;  // Por defecto, retroceso recto
    
    if (left_dist > right_dist + 50) {
        // Más espacio a la izquierda → retroceder girando a la izquierda
        escape_angle = 225;  // 225° = retroceso con giro izquierdo
    } else if (right_dist > left_dist + 50) {
        // Más espacio a la derecha → retroceder girando a la derecha
        escape_angle = 315;  // 315° = retroceso con giro derecho
    }
    
    // Si hay muy poco espacio en ambos lados, retroceso recto (270°)
    
    command.type = CMD_DRIVE;
    command.speed = 300;
    command.angle = escape_angle;
    command.timestamp = millis();
    xQueueOverwrite(xControlQueue, &command);
    
    continue;
}


Tu lógica es muy robusta por tres razones:

1. **El uso de `continue`:** Es la forma más limpia de manejar prioridades en un bucle. Si la emergencia está activa, ni siquiera calculas el gradiente, ahorrando ciclos de CPU y evitando conflictos de comandos.
2. **El `aligner.reset()`:** Es fundamental. Al retroceder, la geometría del entorno cambia totalmente. Empezar de cero al terminar el escape evita que el robot arrastre errores de un gradiente que ya no existe.
3. **Escape con Inteligencia Espacial:** Usar los sensores laterales para decidir el ángulo de retroceso (225° o 315°) es la diferencia entre un robot que "rebota" y un robot que "maniobra".

---

### Análisis de los Ángulos de Escape

Desde el punto de vista de tu cinemática ($L = \sin - \cos$ | $R = \sin + \cos$):

* **270° (Atrás Recto):** Ambas ruedas hacia atrás a la misma velocidad.
* **225° (Atrás-Izquierda):** La rueda izquierda retrocede menos (o frena) mientras la derecha retrocede más, haciendo que el "culo" del robot se desplace a la izquierda y el frente a la derecha.
* **315° (Atrás-Derecha):** El efecto contrario.

Esto es perfecto para "desenclavar" el robot de una esquina.

---

### Un detalle crítico: El "Lazo de Control" en Emergencia

Cuando disparas el escape, envías `command.speed = 300` y `command.angle = 270`.

> **Ojo con la Inercia:** Si el robot iba hacia adelante a `400` y de repente pides `300` hacia atrás, el **SpeedController** (tu PID) va a ver un error enorme ($e = -300 - 400 = -700$).

Para que la frenada de emergencia sea realmente efectiva, podrías modificar ligeramente el envío del comando en el bloque de escape:

```cpp
// En el bloque de escape, forzamos "immediate = true" 
// si tu comando SPI lo permite, para saltar la rampa de aceleración.
command.speed = 300;
command.angle = escape_angle;
command.immediate = true; // Si añadiste este flag a tu estructura

```

Si no tienes el flag `immediate`, asegúrate de que tu constante de rampa en el Slave sea lo suficientemente agresiva para que el robot no tarde medio segundo en empezar a retroceder.

---

### Sugerencia de Refinamiento: El "Cooldown"

Al terminar el tiempo de escape (`else` del bloque de escape), el robot volverá inmediatamente a `speed = 400` y `angle = 90`. Esto puede causar un "latigazo".

Podrías añadir un pequeño **estado de transición** (Post-Escape) de 100ms donde la velocidad sea baja (ej. 150) antes de volver al modo autónomo completo, permitiendo que el sensor ultrasónico se estabilice tras el movimiento brusco.

---

### ¿Cómo queda el flujo lógico?

1. **Sensor:** "¡Pared a 80mm!"
2. **Emergencia:** Activa `escape_until` por 500ms.
3. **Decisión:** "Hay más sitio a la derecha, pongamos ángulo 315°".
4. **Ejecución:** El Slave recibe -300 de PWM y el robot "salta" hacia atrás y hacia un lado.
5. **Reinicio:** Pasan los 500ms, el Aligner se resetea y empieza a buscar la salida desde una posición más segura.

### El Siguiente Paso Interesante

Tu robot ya es capaz de:

* Circular suavemente.
* Alinear su trayectoria al espacio libre (Gradiente).
* Frenar en curvas.
* Escapar de colisiones inminentes.

¿Te interesaría que viéramos cómo implementar una **"Memoria de Bloqueo"**? Es decir, si el robot entra en modo Escape 3 veces en menos de 10 segundos, significa que está atrapado en un bucle y debería ejecutar una maniobra de **giro de 180°** completo para salir de ahí. Sería el nivel máximo de autonomía.