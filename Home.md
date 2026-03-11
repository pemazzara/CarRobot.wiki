Welcome to the CarRobot>  wiki!
Proyecto para controlar un carro mediante un desarrollo en capas: 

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

Queremos controlar un carro de dos ruedas a través de las variables PWM, que regula la velocidad de los motores (en consecuencia su ángulo de giro) y la medida de los tiempos de vuelo de las ondas generadas por un sensor ultrasónico.
Usamos la teoría de modelos. La realidad tiene dimensiones, pero nuestro modelo se basa en números puros. Por ejemplo, estamos usando PWM en lugar de corriente en los motores y esa corriente es la que determina la velocidad de giro. 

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



