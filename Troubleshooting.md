## Solución de Problemas Comunes

### ❌ El carro no responde a comandos BLE
- Verificar que el ESP32 esté en modo advertising
- Revisar conexión BLE desde la app
- Verificar logs serie del ESP32

### ❌ Motores no se mueven
- Verificar alimentación de motores
- Revisar conexiones L298N
- Confirmar comandos I2C llegando al Arduino

### ❌ Sensores no detectan obstáculos
- Verificar alimentación 3.3V de VL53L0X
- Revisar direcciones I2C de sensores
- Confirmar inicialización en logs