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