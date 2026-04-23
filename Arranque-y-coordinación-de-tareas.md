Al introducir la FSM del Slave, inicializada en READY para prueba:     currentState = SLAVE_STATE_READY;
    previousState = SLAVE_STATE_READY; ...     // Máquina de estados
    switch (currentState) {          case SLAVE_STATE_READY:
            // Leer sensores y actualizar datos de estado
            
            if(sonar->getLastSonarData(data)){
                lastDistance = data.distance;
                emergencyFlag = data.emergency;
                movingFlag = data.a_vel > 0.05f; // umbral de movimiento
                errorFlag = !data.sensor_ok;
            }; // Actualizar datos del sonar
            statusFlags = motorController->getMotorStatus();
            speedController.updateControl();
            // En READY, solo monitorear emergencias
            if (lastDistance < DISTANCIA_CRITICA_STOP) {
                transitionTo(SLAVE_STATE_EMERGENCY);
            }
            break; ... Este sería el punto en que arrancaría el control del motor. En la motorTask sólo tendría:         if (SPISlave::isCommandReady()) {
            ControlCommand_t cmd = SPISlave::getLastCommand();
            Serial.printf("✅ Cmd Listo: Type=%d, PWM: %d, Angle: %d\n", cmd.type, cmd.speed, cmd.angle);   
            speedController.setTargetFromMaster(cmd);
            last_valid_command_ms = now; // Actualizar cada vez que llega algo del Master
        }
                // --- ESTADO BASE ---
        if (fsm.getCurrentState() != SLAVE_STATE_READY) {
            motorController.setPWM(0, 90, true);
            continue; 
        }
        
        // --- WATCHDOG DE SEGURIDAD SPI ---
        if (now - last_valid_command_ms > 500) {
            motorController.setPWM(0, 0, true);
        }
        /*else {
            speedController.updateControl();
        } */             
    } ... El speedController, que se arrancaría desde la FSM: void SpeedController::updateControl() {
    
    //sonar.sonarUpdate();
    //sonar.getLastSonarData(data); // data es extern
    avel_current = data.a_vel; // Medir velocidad actual con el sonar
    float error = target_avel - avel_current;
    
    // Integral con anti-windup
    error_integral += error * CONTROL_PERIOD_S;
    error_integral = constrain(error_integral, -1000, 1000); // Límite anti-windup
    
    // PID
    //setCalibration(calibParams.K, calibParams.tau); // Asegurar que los parámetros estén actualizados
    float p_term = Kp * error;
    float i_term = Ki * error_integral;
    float correction = p_term + i_term;
    
    // Feedforward basado en el modelo
    float pwm_ff = target_avel / K_ff;  // PWM necesario teórico
    
    int current_pwm = (int)(pwm_ff + correction);
    current_pwm = constrain(current_pwm, 0, 1023);
    
    //motorController.applyKinematics(current_pwm, base_angle);
    motorController.setPWM(current_pwm, base_angle, false);
    
    last_error = error;
} ¿Es correcta esta cadena de acciones?
---
***

La estructura que planteas es **lógica y robusta**. Estás separando correctamente la **recepción de la orden** (SPI), la **supervisión del sistema** (FSM) y la **ejecución del algoritmo** (Controlador).

Aquí tienes el análisis de la cadena de acciones y un par de puntos críticos para que no te den problemas en la práctica:

---

### 1. La Cadena de Mando (Análisis)
La secuencia es correcta porque sigue el principio de **"Separación de Responsabilidades"**:

1.  **`motorTask` (El Mensajero):** Se encarga solo de la comunicación. Recibe el paquete SPI, actualiza el `target` en el controlador y refresca el timestamp del Watchdog. Es pasivo; no decide qué hacer, solo guarda la última instrucción.
2.  **`fsm.update()` (El Supervisor):** Aquí es donde reside la inteligencia. Si el estado es `READY`, permite que el controlador actúe. Si la distancia es crítica, cambia a `EMERGENCY`, lo cual automáticamente bloquea el paso en el siguiente ciclo.
3.  **`updateControl()` (El Ejecutor):** Calcula el error y aplica el PID + Feedforward.

---

### 2. Puntos Críticos a Revisar

#### A. El Dilema del Tiempo (Sampling Time)
Para que un PID funcione correctamente, el tiempo entre llamadas a `updateControl()` debe ser constante. 
* Si llamas a `updateControl()` dentro del `case SLAVE_STATE_READY` de la FSM, asegúrate de que esa FSM se ejecute en un bucle con un `vTaskDelay` o un timer fijo (ej. cada 20ms).
* **Riesgo:** Si el tiempo varía, el término Integral (`error_integral += error * CONTROL_PERIOD_S`) se vuelve inestable.

#### B. El "Hard Stop" en el Watchdog
En tu código tienes:
```cpp
if (now - last_valid_command_ms > 500) {
    motorController.setPWM(0, 0, true);
}
```
**Sugerencia:** En lugar de solo poner el PWM a 0, deberías forzar un cambio de estado en la FSM a `SLAVE_STATE_ERROR` o `EMERGENCY`. De lo contrario, tienes dos entidades peleándose por el motor: el Watchdog queriendo frenar y el `SpeedController` (dentro de la FSM) queriendo seguir en el siguiente ciclo.

#### C. Orden de ejecución en `motorTask`
El orden ideal para evitar "latigazos" en los motores sería:
1.  Verificar SPI y actualizar `target`.
2.  Ejecutar FSM (que internamente llama al controlador).
3.  Verificar Watchdog (como última medida de gracia antes de salir del bucle).

---

### 3. Refinamiento Sugerido
Para que la integración sea perfecta, podrías estructurar el bucle de la `motorTask` de esta forma:

```cpp
void motorTask(void *pv) {
    while(1) {
        uint32_t now = millis();

        // 1. RECEPCIÓN
        if (SPISlave::isCommandReady()) {
            ControlCommand_t cmd = SPISlave::getLastCommand();
            speedController.setTargetFromMaster(cmd);
            last_valid_command_ms = now;
        }

        // 2. SEGURIDAD (Watchdog de comunicación)
        if (now - last_valid_command_ms > 500) {
            fsm.transitionTo(SLAVE_STATE_ERROR); // La FSM se encarga de parar motores
        }

        // 3. EJECUCIÓN (La FSM decide si llama a speedController.updateControl())
        fsm.update(); 

        vTaskDelay(pdMS_TO_TICKS(20)); // Tiempo de muestreo constante para el PID
    }
}
```

---

### 4. Sobre el `SpeedController`
El uso de **Feedforward** (`pwm_ff = target_avel / K_ff`) es una excelente decisión. Ayuda a que el PID no tenga que trabajar tanto, ya que el motor recibe de entrada el voltaje aproximado que necesita para esa velocidad, y el PID solo corrige las no-linealidades o el rozamiento.



**Solo un detalle:** En `updateControl()`, asegúrate de que si `target_avel` es 0, reseteas también la `error_integral`. Si no, cuando el robot esté parado pero con un pequeño error acumulado, el motor podría "zumbar" intentando corregir algo que ya no tiene sentido.

¿Has comprobado si el valor de `K_ff` se mantiene constante en todo el rango de velocidades o tiende a variar cuando la batería baja?
