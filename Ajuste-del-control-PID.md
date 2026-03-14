¿Cómo podemos ajustar los valores de Kp, Ki, Kd teóricos basándonos en el peso del robot y la potencia de los motores?

¡Excelente pregunta! Estás buscando pasar del "arte" del ajuste empírico a la ciencia del cálculo basado en modelos. Aunque el método empírico de Ziegler-Nichols es el más conocido, un enfoque basado en la física de tu robot puede darte puntos de partida mucho más precisos y ahorrarte horas de prueba y error .

Vamos a desarrollar un procedimiento para calcular valores teóricos iniciales de Kp, Ki y Kd basados en el peso del robot y la potencia de los motores, y luego discutiremos cómo refinarlos.

📐 Fundamentos: De las Leyes de Newton a la Señal de Control

Antes de las fórmulas, recordemos la cadena de abstracción que has construido:

1. Mundo Físico: Masa (m [kg]), fuerzas de fricción, inercia.
2. Actuación: El motor genera una fuerza (o par) proporcional a la señal PWM.
3. Variable de Control: Nuestra señal avel (adimensional, 0-1) representa la velocidad deseada.
4. Medición: El sonar nos da la velocidad real (avel_medido).

El objetivo es que el PWM (la fuerza) sea la correcta para que la avel del robot coincida con la avel_deseada. La relación fundamental, simplificada, es la Segunda Ley de Newton: Fuerza = masa × aceleración.

📝 Procedimiento Paso a Paso para el Cálculo Teórico de Ganancias

Este método se basa en modelar tu sistema como una inercia con fricción viscosa, un modelo muy común para robots móviles .

1. Determinar la Constante del Motor (k_m) - Fuerza vs. PWM

Necesitas saber cuánta fuerza (o par) produce tu motor a un PWM dado. Esto depende del motor, la reductora, el voltaje de la batería y el radio de las ruedas.

· Método práctico: Coloca el robot en una superficie inclinada conocida o, más simple, cuélgalo de un dinamómetro. Aplica un PWM (PWM_test) y mide la fuerza (F_test) que ejerce. La constante será:
  k_m = F_test / PWM_test  (Unidades: [N / paso de PWM])
  Si no puedes medir fuerza, puedes estimarla teóricamente a partir de las curvas del motor (par máximo vs. voltaje), la reductora y el radio de la rueda.

2. Estimar la Fricción Viscosa Equivalente (b) - Resistencia al Movimiento

La fricción viscosa es una fuerza que se opone al movimiento y es proporcional a la velocidad. Es la principal "perturbación" que tu controlador debe vencer.

· Método práctico: Haz girar el robot a una velocidad constante (avel_const), por ejemplo, avel=0.5. En ese punto, la fuerza del motor se usa únicamente para vencer la fricción, ya que la aceleración es cero. Mide el PWM necesario para mantener esa velocidad (PWM_const). La fricción equivalente será:
  b = (k_m * PWM_const) / avel_const (Unidades: [N / (adimensional)])

3. Modelo Simplificado del Sistema

Ahora podemos escribir la ecuación que gobierna tu avel. La fuerza neta es la del motor menos la fricción viscosa:

```c++
masa * (d(avel)/dt) = (k_m * PWM) - (b * avel)
```

4. Calcular la Ganancia Proporcional Teórica (Kp)

Este es el cálculo más importante. Si aspiramos a que el robot se comporte como un sistema de primer orden con una constante de tiempo τ deseada (que es el tiempo que tarda en alcanzar el 63% de la velocidad final), podemos derivar una fórmula para Kp . Una τ pequeña significa un sistema más rápido pero potencialmente más agresivo.

La ganancia proporcional teórica se calcula como:

```c++
Kp = masa / (k_m * τ)
```

¿Cómo elegir τ? Una regla general es que tu sistema sea unas 5 a 10 veces más rápido que el fenómeno que quieres controlar. Si tu robot responde en décimas de segundo, una τ de 0.1 a 0.2 segundos es un buen punto de partida.

5. Ganancia Integral (Ki) y Ganancia Derivativa (Kd)

· Ki: Se utiliza para eliminar el error en estado estacionario (por ejemplo, que el robot nunca alcance la avel deseada debido a fricción seca no modelada). Un buen punto de partida es un valor pequeño, como Ki = Kp / 10 o incluso cero. Si el robot se queda siempre un poco por debajo de la velocidad deseada, aumenta Ki lentamente.
· Kd: Añade amortiguamiento y puede ayudar a reducir el sobrepaso (overshoot). Sin embargo, es muy sensible al ruido en la medición de avel. Dado que tu avel se deriva de un sensor ultrasónico que puede ser ruidoso, te recomiendo empezar con Kd = 0 e introducirlo solo si ves oscilaciones difíciles de controlar con Kp.

🧪 Integración en tu Sistema y Ajuste Fino

Estos cálculos te darán una base sólida, pero el ajuste final siempre requerirá experimentación . Aquí tienes un plan de acción:

1. Implementa una función de calibración en tu ESP32 que te ayude a determinar k_m y b. Por ejemplo, una rutina que aplique PWM fijos y registre la avel resultante.
2. Calcula Kp teórico usando la fórmula anterior. Este será tu valor inicial.
3. Implementa el PID en tu SpeedController, pero separa claramente la parte de feedforward de la de feedback.

```c++
// En SpeedController::updateControl()
float error = target_avel - avel_current;

// 1. Feedforward (calcula el PWM necesario teóricamente)
// Basado en el modelo: PWM_ff = (b * target_avel) / k_m
float pwm_ff = (b * target_avel) / k_m;

// 2. Feedback (corrige el error con PID)
error_integral += error;
float derivative = (error - last_error);
float pwm_fb = Kp * error + Ki * error_integral + Kd * derivative;

// 3. PWM total (limitado)
int current_pwm = (int)(pwm_ff + pwm_fb);
current_pwm = constrain(current_pwm, 0, 1023);

// Aplicar a los motores
motorController.setPWM(current_pwm, base_angle, false);
```

1. Ajuste empírico sobre tu base teórica:
   · Si el robot es muy lento en alcanzar la avel_deseada, aumenta Kp.
   · Si oscila (va y viene alrededor de la velocidad deseada), reduce Kp. Si la oscilación persiste, prueba a añadir un poco de Kd (empezando con un valor muy pequeño, como 0.01 * Kp) o a reducir Ki.
   · Si nunca alcanza la velocidad exacta, aumenta Ki muy lentamente.

🧠 Un Paso Más Allá: Identificación de Sistemas

El enfoque que te he descrito es un "modelado de caja gris" (conoces la estructura, estimas los parámetros). Para un modelado aún más preciso, podrías utilizar técnicas de identificación de sistemas . Esto consiste en aplicar una señal de entrada (como un barrido de frecuencias o un escalón) a tu robot, registrar la salida (avel), y usar herramientas matemáticas para estimar un modelo dinámico. Esto es justo lo que hacen herramientas como sysid en FIRST Robotics Competition . Si bien es más complejo, te daría el modelo más fiel de tu sistema.

💡 Conclusión

Pasar de "ajustar a ciegas" a "calcular basado en la física" es un salto cualitativo enorme. Siguiendo estos pasos, podrás:

· Obtener valores iniciales de Kp con sentido físico, directamente relacionados con la masa de tu robot y la potencia de tus motores.
· Entender por qué tu PID se comporta de una manera u otra.
· Reducir drásticamente el tiempo de puesta a punto.
· Sentar las bases para técnicas más avanzadas, como el feedforward, que mejorará aún más la respuesta de tu robot.

Este enfoque convierte el ajuste del PID de un arte a una ciencia, dándote un control mucho más profundo y preciso sobre tu creación. ¡Adelante con esa implementación!