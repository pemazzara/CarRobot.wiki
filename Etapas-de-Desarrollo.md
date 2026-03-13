## 🎯 Primera Etapa
En una primera instancia desarrollamos una aplicación simple como para un juego.

* Capa 1: Manejo directo de motores mediante Arduino usando un driver L298N.
* Capa 2: Control inteligente con un esp32 que se comunica por i2c con la capa 1 y por BLE con la capa 3.
* Capa 3: Celular Android que envía por BLE los comandos simples de un operador humano.

 ### ARQUITECTURA PROPUESTA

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

CASOS DE USO

1. Usuario quiere control manual: BLE → ESP32 → Arduino
2.  Modo autónomo: VL53L0X → ESP32 (lógica) → Arduino
3. Obstáculo repentino: Sonar → Arduino (parada local)
4. Emergencia: Cualquier componente → EMERGENCY_STOP

FLUJO DE DECISIONES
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


## 🎯 Segunta Etapa: Robot tipo industrial.
* Capa 1: Manejo directo de motores mediante ESP32 usando un driver L298N.
* Capa 2: Control inteligente con un esp32 que se comunica por SPI con la capa 1 y por BLE con la capa 3.
* Capa 3: Celular Android que envía por BLE los comandos estructurados de un operador humano.

ESP32 Master (Cerebro)-> Bus SPI -> ESP33 Slave (Ejecutor)

Siguiente [Concepto Matematico](https://github.com/pemazzara/CarRobot/wiki/Concepto-Matematico) 

