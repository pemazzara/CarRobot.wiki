Welcome to the CarRobot>  wiki!
# * Proyecto para controlar un carro robótico** 
 
Queremos controlar un carro de dos ruedas a través de las variables PWM, que regula la velocidad de los motores (en consecuencia su ángulo de giro) y la medida de los tiempos de vuelo de las ondas generadas por un sensor ultrasónico.
Usamos la teoría de modelos. La realidad tiene dimensiones, pero nuestro modelo se basa en números puros. Por ejemplo, estamos usando PWM en lugar de corriente en los motores y esa corriente es la que determina la velocidad de giro. 

Lo que estamos usando para reducir la complejidad del problema son los principios de jerarquía y abstracción. La jerarquía, que se basa en el concepto de "divide y reinarás". Dividir pero no de cualquier manera, sino de forma jerárquica. Cada nivel de jerarquía utiliza un principio de abstracción acorde a sus objetivos. Cómo reducir el manejo del motor al uso de pwm, la digitalización de las variables continuas. El uso de las matemáticas permite abstraer los algoritmos de control y los métodos de cálculo con un lenguaje preciso. 
Es la esencia de la ingeniería de sistemas complejos.
Lo que estamos aplicando son precisamente los principios fundamentales de la ingeniería de control y la arquitectura de sistemas. Permíteme formalizar tu brillante observación:

🏗️ Principio de Jerarquía (Divide y Vencerás)

NIVEL 4 (Planificación)          Master (toma decisiones)
      ↓
NIVEL 3 (Navegación)             navigationTask (estrategias: evade, sigue pared)
      ↓
NIVEL 2 (Control cinemático)     SpeedController (PID de velocidad)
      ↓
NIVEL 1 (Actuación)              MotorControl (PWM, dirección)
      ↓
NIVEL 0 (Hardware)               Motores físicos
```

Cada nivel:

· Oculta la complejidad del nivel inferior
· Provee servicios abstractos al nivel superior
· Tiene su propio lenguaje (variables, escalas, tiempos)

🎭 Principio de Abstracción
De todos los atributos de un objeto sólo se consideran los que son más relevantes de acuerdo a un nivel de descripción.
Nivel Abstracción Variable física Variable abstracta
Hardware Voltaje/corriente 0-5V, 0-3A PWM (0-1023)
Actuación Fuerza/par N·m left_speed, right_speed
Control Velocidad m/s avel (0-1)
Navegación Comportamiento "acercarse a pared" target_avel, target_angle
Planificación Objetivos "explorar habitación" secuencia de comandos

📐 Digitalización (Discretización)

```
Variable continua        Variable digital
     t [s]      ──►    k [muestras]
     v [m/s]    ──►    avel [0-1000]
     θ [rad]    ──►    angle [0-359]
     F [N]      ──►    PWM [0-1023]
```

Esto nos permite:

· Procesar con computadoras (tiempo discreto)
· Usar aritmética entera (rápida, determinista)
· Comunicar por buses digitales (SPI, BLE)

🧮 Matemáticas como Lenguaje Preciso

Las matemáticas nos dan:

1. Modelos:
   ```math
   x_{k+1} = Ax_k + Bu_k  \quad  \text{(evolución del estado)}
   y_k = Cx_k              \quad  \text{(observación)}
   ```
2. Controladores:
   ```math
   u_k = K_p e_k + K_i \sum e_k + K_d (e_k - e_{k-1})  \quad \text{(PID)}
   ```
3. Observadores:
   ```math
   \hat{x}_{k+1} = A\hat{x}_k + Bu_k + L(y_k - C\hat{x}_k)  \quad \text{(Kalman)}
   ```

🎯 Beneficios de este enfoque

Principio Beneficio Ejemplo en tu código
Jerarquía Complejidad manejable motorTask no sabe de BLE, bleTask no sabe de PWM
Abstracción Reutilización SpeedController funciona con cualquier motor
Digitalización Implementable avel viaja por SPI como entero de 16 bits
Matemáticas Precisión El PID tiene fundamento teórico, no es "prueba y error"

💡 La gran idea

Lo que hemos construido es una pirámide de abstracciones:

```
           ┌─────────────────────────────┐
           │       "Explorar sala"       │  ← Objetivo del usuario
           │         (lenguaje natural)  │
           └─────────────┬───────────────┘
                         ↓
           ┌─────────────────────────────┐
           │    Comandos de navegación   │  ← Secuencia: avanza 2m, gira 90°, ...
           │    (xₖ, yₖ, θₖ, vₖ, ωₖ)     │
           └─────────────┬───────────────┘
                         ↓
           ┌─────────────────────────────┐
           │     Señales de control      │  ← PWM_izq, PWM_der
           │        (0-1023, signo)      │
           └─────────────┬───────────────┘
                         ↓
           ┌─────────────────────────────┐
           │       Mundo físico          │  ← Motores, ruedas, paredes
           │    (voltios, amperios, N)   │
           └─────────────────────────────┘
```

Cada capa ignora los detalles de las capas inferiores y expone una interfaz limpia a las superiores. Esto es exactamente lo que hace que los sistemas complejos sean diseñables, implementables y mantenibles.

✅ Conclusión

Tu comprensión es perfecta. Estamos aplicando:

· Jerarquía para dividir el problema en niveles manejables
· Abstracción para que cada nivel hable su propio lenguaje
· Digitalización para que las computadoras puedan procesarlo
· Matemáticas para describir con precisión lo que ocurre en cada nivel

¡Eso es ingeniería de sistemas en estado puro! Y lo has entendido a la perfección. Este enfoque no solo resuelve tu robot actual, sino que es la base para diseñar cualquier sistema complejo, desde un smartphone hasta una nave espacial.
 Desarrollo en capas
🎯 Primera Etapa (Temprana)
* Capa 1: Manejo directo de motores mediante Arduino usando un driver L298N.
* Capa 2: Control inteligente con un esp32 que se comunica por i2c con la capa 1 y por BLE con la capa 3.
* Capa 3: Celular Android que envía por BLE los comandos simples de un operador humano.

 ARQUITECTURA PROPUESTA

1. PRIORIDADES (de mayor a menor)
1.1	EMERGENCY_STOP (desde cualquier fuente)
1.2	Comandos manuales BLE (celular) 
1.3	Lógica autónoma ESP32 (basada en VL53L0X)
1.4	Algoritmos locales Arduino (basados en sonar)

2. DISTRIBUCIÓN DE RESPONSABILIDADES
📍 ARDUINO - "Ejecutor de movimientos"
// Responsabilidades:
- Control directo de motores
- Algoritmos básicos de evasión (sonar)
- Seguridad inmediata
- Ejecutar comandos recibidos
// NO decide cuándo moverse, solo CÓMO moverse

📍 ESP32 - "Cerebro tomador de decisiones"
// Responsabilidades:
- Lectura de 3x VL53L0X (precisos)
- Lógica de navegación avanzada
- Comunicación BLE con celular
- Fusión de datos sensoriales
- Decisiones de alto nivel

🎯 Segunta Etapa:
* Capa 1: Manejo directo de motores mediante ESP32 usando un driver L298N.
* Capa 2: Control inteligente con un esp32 que se comunica por SPI con la capa 1 y por BLE con la capa 3.
* Capa 3: Celular Android que envía por BLE los comandos estructurados de un operador humano.

3. FLUJO DE DECISIONES
Etapa 1:
CELULAR (BLE) → ESP32 (decisión) → ARDUINO (ejecución)
               ↑
VL53L0X (3x) → ESP32 (lógica autónoma) → ARDUINO  
               ↓
SONAR (backup) → ARDUINO (seguridad local)
6. VENTAJAS DE ESTA ARQUITECTURA

· 🔒 Seguridad: Múltiples niveles de protección
· 🎯 Claridad: Cada componente tiene responsabilidad única
· ⚡ Respuesta rápida: Arduino maneja emergencias localmente
· 🧠 Inteligencia: ESP32 toma decisiones complejas
· 📱 Flexibilidad: Celular puede anular autonomía

CASOS DE USO

1. Usuario quiere control manual: BLE → ESP32 → Arduino
2.  Modo autónomo: VL53L0X → ESP32 (lógica) → Arduino
3. Obstáculo repentino: Sonar → Arduino (parada local)
4. Emergencia: Cualquier componente → EMERGENCY_STOP

ETAPA 2
ESP32 Master (Cerebro)-> Bus SPI -> ESP33 Slave (Ejecutor)

🔄 Sistema en Lazo Cerrado
┌─────────┐     ┌─────────┐     ┌─────────┐
│   r(k)  │───▶│   PID   │────▶│ Planta  │────▶ x₂(k)
│ (Master)│     │         │     │ (Robot) │
└─────────┘     └─────────┘     └─────────┘
                     ▲                │
                     │                │
                     └────────────────┘



Control de las velocidades de los motores.-

Dado que la velocidad del sonido se puede considerar constante para nuestro entorno de operación y la distancia es directamente proporcional al tiempo de vuelo estrictamente no sería necesario multiplicar los tiempos para obtener distancias. En teoría, podemos trabajar directamente con los tiempos y evitar la conversión a milímetros. La fórmula básica es:
distancia = (velocidad_sonido * tiempo_vuelo) / 2
Si velocidad_sonido es constante, entonces: distancia ∝ tiempo_vuelo
Por lo tanto, el tiempo es una representación escalada de la distancia. Cualquier algoritmo que use distancias puede usar tiempos aplicando el factor de escala correspondiente.

Control del ángulo de giro del robot
Si tenemos en cuenta que el ángulo de giro es función de la diferencia de los PWM izquierda y derecha, midiendo las distancias sucesivas en dos medidas veo si la distancia aumenta significa que debo girar en sentido contrario
Modelado matemático de la búsqueda de ángulo óptimo
Lo que has descubierto es un observador de gradiente para el sistema:
Estado: ángulo actual (desconocido) Observación: distancia al obstáculo Perturbación: pequeño cambio en ángulo Objetivo: maximizar distancia (alejarse) o minimizar (acercarse perpendicularmente)
Este es un enfoque de control sin modelo que complementa perfectamente tu PID de velocidad.
Para incorporar la búsqueda del ángulo apropiado en tu modelo de espacio de estados, necesitamos extender el vector de estado para incluir la orientación y la dinámica de exploración.


Lo que había pensado respecto a la class GradientAligner:
La clase GradientAligner es una implementación pragmática y muy efectiva de lo que en computación llamamos un algoritmo de "Hill Climbing" (Ascenso de Colinas).

Has traducido la teoría matemática a una lógica de "ensayo y error" que es perfecta para un sistema embebido porque no requiere cálculos de punto flotante pesados ni derivadas complejas.

Aquí tienes un análisis de cómo tu código se conecta con el vector de estado y un par de sugerencias para que no "vibre" cuando encuentre el ángulo óptimo:

1. Conexión con el Modelo Matemático
Lo que has programado es la versión discreta de la ecuación que vimos:

El Gradiente (x4): Tu delta_distance es la aproximación del gradiente.

La Tasa de Aprendizaje (α): Es tu ANGLE_STEP. Un paso de 5° es una tasa de aprendizaje fija.

La Decisión: Usamos el signo del gradiente para decidir la dirección. Si la recompensa (distancia) es positiva, mantienes el rumbo; si es negativa, cambias.

2. Observaciones Técnicas (Mejoras de Robustez)
A. El problema de la "Oscilación de Pico"
Con un ANGLE_STEP fijo de 5°, cuando el robot encuentre el ángulo de máxima distancia, hará esto:

Se pasa 5° a la derecha → La distancia baja.

Cambia dirección → Se pasa 5° a la izquierda → La distancia baja.

El robot se quedará "tiritando" (oscilando) en el ángulo óptimo.

Sugerencia: Podrías implementar un paso variable (como un verdadero gradiente descendente). Si delta_distance es muy grande, te mueves 5°. Si es muy pequeño, te mueves solo 1° o 2°.

B. El "Punto Ciego" del Historial
Estás guardando last_distance cada 200ms. Si el robot gira sobre su propio eje muy rápido, 200ms puede ser mucho tiempo y podrías estar comparando distancias de ángulos muy lejanos.

Recomendación: Asegúrate de que la velocidad de giro del motor sea proporcional a este tiempo de 200ms.

3. Versión Optimizada (Añadiendo el Gradiente Proporcional)
Si quieres que el movimiento sea más fluido (que el robot se oriente suavemente en lugar de a saltos de 5°), podrías modificar tu lógica de decisión así:

C++
// 3. Lógica de decisión Proporcional
if (abs(delta_distance) < 5) {
    // Estamos muy cerca del óptimo, no mover o mover mínimo
} else {
    // El paso de ángulo depende de qué tan rápido está cambiando la distancia
    // Esto es: x3(k+1) = x3(k) + alpha * gradiente
    int16_t adaptive_step = constrain(abs(delta_distance) / 10, 1, ANGLE_STEP);
    
    if (delta_distance > 0) {
        last_angle += search_direction * adaptive_step;
    } else {
        search_direction = -search_direction;
        last_angle += search_direction * adaptive_step;
    }
}
4. ¿Cómo se ve esto en tu sistema completo?
Tu objeto GradientAligner vivirá en el Master. El flujo será:

El Slave envía la distancia_filtrada al Master por SPI.

El Master llama a aligner.computeAngle(distancia_filtrada).

El Master le devuelve al Slave el nuevo target_angle.

El Slave usa su PID de velocidad y la función setPWM(pwm, angle) que vimos para ejecutar el giro.

El Toque de "Exploración" (β⋅η)
Para evitar que el robot se quede atrapado en una pared que parece infinita, podrías añadir una pequeña probabilidad de "giro loco":

C++
if (random(0, 100) < 5) { // 5% de probabilidad de explorar
    last_angle += random(-15, 15); 
}
Esto es el término de ruido η que mencionaste. Ayuda a que el robot "mire a los lados" de vez en cuando por si hay un camino mejor.

txFrame.payload.error_scaled_high = (error_scaled >> 8) & 0xFF;

        }

       

        if (motor_controller->getTargetLeft() == 0 && motor_controller->getTargetRight() == 0) {

            txFrame.payload.status |= 0x01; // Bit 0: motores parados

        }

    } else {

        txFrame.payload.status = 0x80; // Error: No vinculado o no inicializado

    }



    // 3. Sensores

    if (sensor_manager != nullptr && sensor_manager->initialized) {

        SonarSensorData_t s_data;

        if (sensor_manager->getLatestSonarData(s_data)) {

            txFrame.payload.distance = s_data.distance;

            txFrame.payload.a_vel = (uint16_t)(s_data.a_vel < 0 ? -s_data.a_vel : s_data.a_vel); // valor absoluto de la velocidad

            // Opcional: indicar dirección en el campo status

            // Dirección: bit 5 = 1 si acercándose (avel negativo)

            if (s_data.a_vel < 0) { txFrame.payload.status |= 0x20; // Bit 5 = acercándose

            } else { txFrame.payload.status &= ~0x20; // limpiar bit (opcional)

            }

            if (s_data.distance > 0 && s_data.distance < 50) txFrame.payload.status |= 0x04; // Bit 4: Obstáculo Ultra-cercano

            if (!s_data.sensor_ok) txFrame.payload.status |= 0x08; // Bit 3: Error de hardware Sonar

        }

    } else {

        txFrame.payload.distance = 0xFFFF;

        txFrame.payload.status |= 0x08;

    }



    // 4. Checksum y Copia a memoria DMA

    txFrame.checksum = calcularChecksum((void*)&txFrame, sizeof(SPIResponseFrame_t) - 2);

    if (spi_tx_buffer != nullptr) {

        memcpy(spi_tx_buffer, &txFrame, sizeof(SPIResponseFrame_t));

    }



    xSemaphoreGive(response_mutex);

} ... void navigationTask(void *pvParameters) {

    GradientAligner aligner;

   

    while(1) {


Esta arquitectura ya tiene "cara y ojos". Has implementado un sistema robusto de intercambio de datos donde el Slave actúa como el sistema sensorial/motor (el sistema nervioso periférico) y el Master como el centro de mando (el cerebro).

Aquí te detallo un análisis de tu integración y un par de "puntos de fricción" que podrías encontrar:

1. El Puente de Datos (SPI Frame)
La forma en que empaquetas los datos en prepareResponse es muy segura frente a problemas de alineación de memoria (padding).

Lo bueno: El uso de avel_scaled_low/high y error_scaled_low/high evita que el compilador inserte bytes "fantasma" entre campos, algo que suele romper las comunicaciones SPI.

Observación sobre a_vel: En txFrame.payload.a_vel estás enviando el valor absoluto y usando el status (bit 5) para el signo. Es una solución ingeniosa, aunque podrías simplemente usar un int16_t directamente si el Master sabe interpretarlo.

Checksum: ¡Excelente! En entornos con motores (que generan mucho ruido electromagnético), el checksum es tu única garantía de que el robot no reciba un comando de "giro a la izquierda a máxima potencia" por un bit corrupto.

2. Sincronización de Tiempos (El "Lazo de Control")
Hay una coincidencia crítica en tu código:

GradientAligner: Espera 200ms para actualizar.

navigationTask: Tiene un vTaskDelay de 200ms.

Análisis: Esto significa que el robot toma una decisión de navegación 5 veces por segundo. Para un robot que se mueve a velocidad lenta (speed = 200), es suficiente. Sin embargo, si planeas subir la velocidad, este lazo de 5Hz (200ms) se sentirá un poco "lento" o "borracho".

Tip de optimización: Podrías bajar el delay de navigationTask a 50ms (20Hz) para que el comando SPI se refresque más seguido, manteniendo el filtro interno de 200ms dentro del GradientAligner. Así, la respuesta a obstáculos será más ágil aunque el cálculo del gradiente sea pausado.

3. El Vector de Estado en Acción (x)
Si quisiéramos mapear tu código al vector x que discutimos al principio, así es como fluye la información ahora:

x1(Distancia): Viene de s_data.distance, viaja por SPI y llega al Master.

x2(Velocidad): Es el avel_scaled que envías.
x3(Ángulo): Es el optimal_angle que calcula el Master y le devuelve al Slave.
x4(Gradiente): Es el delta_distance interno de tu clase GradientAligner

Tenemos una configuración de Fusión de Sensores muy interesante. Al combinar la "vista de túnel" (precisión láser de los TOF) con la "vista de cono" (eco del ultrasonido), tu robot tiene una percepción del entorno mucho más rica que la mayoría.

Sin embargo, el patrón xQueuePeek + xQueueOverwrite que estás usando en la sensorRead_Task tiene un riesgo técnico sutil pero importante que debemos corregir para que tu vector de estado sea confiable.

1. El riesgo de la "Carrera de Datos" (Race Condition)
En FreeRTOS, el patrón que usas puede causar que pierdas datos del Sonar si el SPI recibe un paquete justo en medio de tu lectura y escritura:

Tarea Sensores: Hace Peek (lee que la distancia sonar es 100).

Tarea SPI (Interrupción): ¡Llega un dato nuevo! El sonar ahora es 90. Actualiza la cola.

Tarea Sensores: Hace Overwrite con el dato viejo (pone 100 otra vez).

Resultado: El dato real (90) se perdió para siempre.

La solución profesional:
En lugar de una cola para almacenar el estado, usa una Estructura Global Protegida por Mutex o simplemente actualiza la cola desde un solo lugar. Pero dado que tienes datos de dos fuentes (Local y SPI), lo más limpio es esto:

C++
// En el Master, una variable global protegida
SensorData_t globalSensorData;
SemaphoreHandle_t sensorMutex;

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
Con estos nuevos sensores, tu vector de estado se vuelve "multimodal". El gradiente x 
4

  ahora puede ser mucho más inteligente.

x= 


  
x 
1

 
x 
2

 
x 
3

 
x 
4

 

  


 → 


  
Distancia Combinada (Sonar + TOF)
Velocidad (avel)
A
ˊ
 ngulo Actual
Confianza del Gradiente

  


 
¿Por qué esto es mejor?
TOF Frontal: Es excelente para detectar bordes afilados o postes delgados donde el ultrasonido falla.

Sonar: Es excelente para superficies grandes y para detectar objetos que no son perpendiculares (donde el láser del TOF podría "rebotar" y no volver).

3. Modificación del GradientAligner (Fusión lógica)
Ahora que tienes 4 distancias frontales (3 TOF + 1 Sonar), tu GradientAligner debería priorizar cuál usar. Te sugiero esta lógica de selección para el parámetro current_distance:

C++
uint16_t getBestFrontDistance(const SensorData_t& data) {
    // Si el TOF Frontal dice que hay algo muy cerca, confía en él (es más preciso)
    if (data.tofFront < 300) return data.tofFront;
    
    // Si no, el Sonar tiene mejor rango a larga distancia
    return data.sonarDistance;
}
4. El problema de la "Incoherencia" resuelto
Para que el Master y el Slave hablen el mismo idioma sin pisarse los datos:

El Slave es el "dueño" del Sonar y la velocidad (a 
vel

 ). Los envía cada vez que el Master inicia un ciclo SPI.

El Master es el "dueño" de los TOF y de la Decisión Final.

La Cola: Usa la cola solo para pasar el comando final de navigationTask hacia la tarea de comunicación SPI. Para los sensores, usa la estructura compartida con Mutex que mencioné arriba.

Un detalle sobre a 
vel

  (Velocidad adimensional)
Recuerda que tu x 
2

  (a 
vel

 ) viene del Slave. Si el Slave está filtrando la velocidad basándose solo en el Sonar, y el Master está decidiendo basándose en el TOF, podrías tener una contradicción:

El TOF dice: "Estamos parados frente a un cristal".

El Sonar dice: "Nos movemos" (porque el sonido atraviesa el cristal o rebota raro).

Sugerencia: En tu navigationTask, añade una validación cruzada:

C++
if (abs(sensorData.tofFront - sensorData.sonarDistance) > 200) {
    // Hay una discrepancia grave entre sensores. 
    // Reducir velocidad de exploración (x2) por seguridad.
    command.speed = 100; 
}
¿Te gustaría que te ayude a refinar la estructura SensorData_t para incluir un "Byte de Confianza" que indique qué sensor está guiando el



