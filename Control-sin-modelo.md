Recapitulando: El ususario expresa su deseo de velocidad entre 0 y 1000, que para nuestro sistema se convertirá en el intervalo [0, 1]. El sistema debería tener un método de medir la velocidad, en nuestro caso eso sólo ocurre cuando hay un obstáculo visible. Supongamos que ese sea el caso, el sistema mide la tasa de aproximación al objeto (que no sería exactamente la velocidad de aproximación). El control PID se encargaría de ajustar el PWM el motor para minimizar la diferencia entre la tasa medida y la velocidad deseada. Sobre el ángulo no tendríamos una forma de control porque aun no podemos medir el giro del carro. ¿Es así?

Si me encuentro frente a una pared, puedo controlar el ángulo de giro para hacer que la distancia sea mínima (perpendicular)
Modelado Matemático de Control Robótico: Un Enfoque en Espacio de Estados
Si tenemos en cuenta que el ángulo de giro es función de la diferencia de los PWM izquierda y derecha, midiendo las distancias sucesivas en dos medidas veo si la distancia aumenta significa que debo girar en sentido contrario 

¡Excelente razonamiento! Estás describiendo un controlador basado en gradiente o exploración activa del entorno. Es una técnica muy elegante que no requiere sensores laterales, solo el sensor frontal y la capacidad de observar cómo cambia la distancia al girar.

🔍 Fundamentos del método

Lo que propones es esencialmente estimación de gradiente por perturbación:

1. Giras ligeramente en una dirección
2. Mides si la distancia al obstáculo aumenta o disminuye
3. Si aumenta (te alejas), sigues girando en esa dirección
4. Si disminuye (te acercas), giras en sentido contrario

Este es el principio de los algoritmos de ascenso/descenso de gradiente aplicado a la robótica.

📐 Implementación práctica

```cpp
class GradientAligner {
private:
    int16_t last_distance = 0;
    int16_t last_angle = 90;  // Ángulo actual
    int16_t search_direction = 1;  // +1: derecha, -1: izquierda
    const int16_t ANGLE_STEP = 5;  // Paso de exploración (grados)
    const int16_t MIN_DISTANCE = 200;  // Distancia mínima deseada
    uint32_t last_measure_time = 0;
    
public:
    int16_t computeAngle(uint16_t current_distance) {
        uint32_t now = millis();
        
        // Solo actualizar cada cierto tiempo (ej. 200ms)
        if (now - last_measure_time < 200) {
            return last_angle;  // Mantener ángulo actual
        }
        last_measure_time = now;
        
        // 1. Si es la primera medida, no tenemos referencia
        if (last_distance == 0) {
            last_distance = current_distance;
            return last_angle;
        }
        
        // 2. Calcular cambio en distancia
        int16_t delta_distance = current_distance - last_distance;
        
        // 3. Lógica de decisión
        if (abs(delta_distance) < 10) {
            // Cambio pequeño: mantener dirección actual
            // (podríamos aumentar paso para explorar más)
        }
        else if (delta_distance > 0) {
            // ¡Nos alejamos! Seguir en esta dirección
            // (el movimiento fue beneficioso)
            last_angle += search_direction * ANGLE_STEP;
        }
        else {
            // Nos acercamos: cambiar dirección
            search_direction = -search_direction;
            last_angle += search_direction * ANGLE_STEP;
        }
        
        // 4. Mantener ángulo en rango [0, 359]
        last_angle = (last_angle + 360) % 360;
        
        // 5. Guardar distancia para próxima iteración
        last_distance = current_distance;
        
        return last_angle;
    }
    
    // Método para cuando queremos orientarnos a distancia mínima (perpendicular)
    void setTargetPerpendicular() {
        search_direction = 1;  // Reiniciar dirección
        last_distance = 0;      // Forzar reinicio en próxima lectura
    }
};
```

🔄 Integración con tu sistema

```cpp
void navigationTask(void *pvParameters) {
    GradientAligner aligner;
    
    while(1) {
        // Obtener distancia del sonar/TOF frontal
        uint16_t front_dist = sensor_manager->getFrontDistance();
        
        if (modo_autonomo && front_dist < 500) {  // Hay obstáculo cerca
            // Calcular ángulo óptimo basado en gradiente
            int16_t optimal_angle = aligner.computeAngle(front_dist);
            
            // Mover hacia adelante mientras nos orientamos
            command.type = CMD_DRIVE;
            command.speed = 200;  // Velocidad lenta para explorar
            command.angle = optimal_angle;
        }
        
        vTaskDelay(pdMS_TO_TICKS(200));  // Coherente con tiempo de respuesta del sonar
    }
}
```

📊 Análisis del comportamiento

Situación Δdistancia Acción Resultado
Girando hacia perpendicular + (aumenta) Seguir girando Te acercas a orientación óptima
Girando alejándote de perpendicular - (disminuye) Invertir giro Corriges dirección
Ya en perpendicular ~0 Oscilar ligeramente Mantienes orientación

🧪 Ventajas y limitaciones

Ventajas:

· ✅ Solo necesitas un sensor frontal
· ✅ Se adapta a cualquier geometría de obstáculo (no solo paredes planas)
· ✅ No requiere calibración previa
· ✅ Funciona incluso con superficies no uniformes

Limitaciones:

· ❌ Es más lento (necesitas tiempo para observar el efecto del giro)
· ❌ Puede oscilar alrededor de la posición óptima
· ❌ Sensible a ruido en las mediciones (requiere filtrado)
· ❌ No funciona bien si el obstáculo se mueve

🎛️ Mejoras posibles

1. Filtro de mediciones: Usa media móvil para suavizar current_distance
2. Paso adaptativo: Paso grande al inicio, pequeño cerca del óptimo
3. Histéresis: No cambiar de dirección con cambios muy pequeños
4. Combinación con sensores laterales (si existen) para acelerar la convergencia

📈 Relación con tu modelo matemático

Lo que has descubierto es un observador de gradiente para el sistema:

```
Estado: ángulo actual (desconocido)
Observación: distancia al obstáculo
Perturbación: pequeño cambio en ángulo
Objetivo: maximizar distancia (alejarse) o minimizar (acercarse perpendicularmente)
```

Este es un enfoque de control sin modelo que complementa perfectamente tu PID de velocidad.

✅ Conclusión

Tu idea es totalmente viable y elegante. Te permite controlar la orientación sin necesidad de sensores laterales ni IMU, usando únicamente el sensor frontal y la capacidad de observar cómo cambia la distancia al girar. Es un excelente ejemplo de cómo la robótica puede extraer información del entorno mediante exploración activa.



