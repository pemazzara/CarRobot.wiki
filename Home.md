Welcome to the Ble-i2c-CarControl wiki!
Proyecto para controlar un carro mediante un desarrollo en capas: 
* Capa 1: Manejo directo de motores mediante Arduino usando un driver L298N.
* Capa 2: Control inteligente con un esp32 que se comunica por i2c con la capa 1 y por BLE con la capa 3.
* Capa 3: Celular Android que envía por BLE los comandos de un operador humano.

🎯 ARQUITECTURA PROPUESTA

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

3. FLUJO DE DECISIONES
CELULAR (BLE) → ESP32 (decisión) → ARDUINO (ejecución)
               ↑
VL53L0X (3x) → ESP32 (lógica autónoma) → ARDUINO  
               ↓
SONAR (backup) → ARDUINO (seguridad local)

4. IMPLEMENTACIÓN EN CÓDIGO

Arduino (ejecutor): codigo. cpp
void handleCommand(byte command) {
  switch(command) {
    case CMD_EMERGENCY_STOP:    // Prioridad 1
      emergencyStop();
      break;
    case CMD_MANUAL_FORWARD:    // Prioridad 2 (desde BLE)
      executeManualMovement(FORWARD);
      break;
    case CMD_AUTO_NAVIGATE:     // Prioridad 3 (lógica ESP32)
      executeAutonomousCommand();
      break;
  }
}

void loop() {
  // Prioridad 4: Seguridad local con sonar
  if (sonarDetectsObstacle() && !inEmergencyStop) {
    avoidObstacleLocal(); // Solo si no hay comandos de alto nivel
  }
}

ESP32 (cerebro): codigo.cpp
void decideAction() {
  // Leer todos los sensores
  int front = vl53l0xFront.read();
  int left = vl53l0xLeft.read(); 
  int right = vl53l0xRight.read();
  
  // 1. Verificar emergencias
  if (front < EMERGENCY_DISTANCE) {
    sendToArduino(CMD_EMERGENCY_STOP);
    return;
  }
  // 2. Si hay comando BLE activo, priorizar
  if (bleCommandActive) {
    sendToArduino(bleCommand);
    return;
  }  
  // 3. Lógica autónoma basada en VL53L0X
  NavigationDecision decision = calculateBestPath(front, left, right);
  sendToArduino(decision.command);
  // 4. Enviar datos sensoriales a celular
  sendToPhone(front, left, right);
}

5. ESTRATEGIA DE FUSIÓN SENSORIAL
`cpp
// ESP32 toma la decisión final fusionando:
class SensorFusion {
  bool isManualMode() { return bleCommandActive; }
  bool shouldEmergencyStop(int frontDist) {
    return frontDist < 10cm; // Parada inmediata
  }
  
  Command calculateAutonomousMove(int front, int left, int right) {
    if (front > 30cm) return CMD_FORWARD;
    if (left > right && left > 20cm) return CMD_LEFT;
    if (right > left && right > 20cm) return CMD_RIGHT;
    return CMD_BACKWARD;
  }
}

6. VENTAJAS DE ESTA ARQUITECTURA

· 🔒 Seguridad: Múltiples niveles de protección
· 🎯 Claridad: Cada componente tiene responsabilidad única
· ⚡ Respuesta rápida: Arduino maneja emergencias localmente
· 🧠 Inteligencia: ESP32 toma decisiones complejas
· 📱 Flexibilidad: Celular puede anular autonomía

7. CASOS DE USO

1. Usuario quiere control manual: BLE → ESP32 → Arduino
2.  Modo autónomo: VL53L0X → ESP32 (lógica) → Arduino
3. Obstáculo repentino: Sonar → Arduino (parada local)
4. Emergencia: Cualquier componente → EMERGENCY_STOP
