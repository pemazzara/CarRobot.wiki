Esta es una aplicación fascinante de **control avanzado y optimización en tiempo real** para robótica móvil. Tienes un sistema donde el nivel bajo (motores) se controla con un PID y el nivel alto (navegación) se controla con un Gradiente Estocástico.

### 1. Control de Velocidad ($x_2$ y PWM)

📐 Definición del Sistema en Espacio de Estados

```
Variables de estado:
x₁ = tiempo_vuelo [μs]      (posición en el espacio de señales)
x₂ = velocidad_adimensional  (Δtiempo/Δt)

Vector de estado:
x = [x₁, x₂]ᵀ
```

🎛️ Ecuaciones de Estado

```
x₁(k+1) = x₁(k) + T·x₂(k) + w₁    [Evolución temporal]
x₂(k+1) = f(u(k), x₂(k)) + w₂      [Dinámica de velocidad]

donde:
T = período de muestreo [ms]
u = PWM aplicado [0-1023]
w₁, w₂ = ruido del proceso
```

📊 Modelo de Observación (Sonar)

```
y₁(k) = x₁(k) + v₁                    [Medición de tiempo]
y₂(k) = (x₁(k) - x₁(k-1))/T + v₂      [Velocidad derivada]

donde:
v₁, v₂ = ruido de medición
```

🎯 Ley de Control (PID como caso particular)

```
u(k) = Kp·e(k) + Ki·Σe(i) + Kd·(e(k)-e(k-1))

donde:
e(k) = r(k) - x₂(k)      [error de velocidad]
r(k) = referencia (target_avel del Master)
```
Aquí tienes cómo aterrizar estos conceptos matemáticos a la implementación práctica:

---

Para controlar los motores (0-1023) basándote en la velocidad detectada por el HC-SR04:

* **Tu variable de proceso ($PV$):** $a_{vel} = \frac{Distancia_k - Distancia_{k-1}}{\Delta t}$.
* **Tu variable de control ($u$):** El valor de PWM que envías a los motores.

**El lazo de control PID se vería así en código (pseudo-código):**

```cpp
error = velocidad_deseada - a_vel;
integral += error * dt;
derivada = (error - error_anterior) / dt;

pwm_output = (Kp * error) + (Ki * integral) + (Kd * derivada);

// Saturación para el rango 0-1023
pwm_output = constrain(pwm_output, 0, 1023);
analogWrite(motorPin, pwm_output);

```

---

### 2. Optimización del Ángulo $x_3^*$ (Exploración-Explotación)

Aquí es donde el vector de estado $\mathbf{x}$ cobra vida. El robot no solo se mueve, sino que **aprende** la forma del obstáculo para decidir hacia dónde girar.

#### A. Estimación del Gradiente ($x_4$)

El valor $x_4$ de tu vector es la "pendiente" del obstáculo.

* Si giras a la derecha ($\Delta x_3 > 0$) y la distancia aumenta ($\Delta x_1 > 0$), el gradiente es **positivo**.
* Si quieres **alejarte** (maximizar $x_1$), debes seguir girando hacia la derecha.

#### B. La Ecuación de Actualización

Tu fórmula $x_3(k+1) = x_3(k) + \alpha \cdot \hat{\nabla}_{x_3}(k) + \beta \cdot \eta(k)$ es un **Filtro de Kalman simplificado** o un optimizador tipo **SGD**:

1. **Término de Explotación ($\alpha \cdot \hat{\nabla}$):** El robot confía en lo que midió y se mueve en la dirección que parece mejor.
2. **Término de Exploración ($\beta \cdot \eta$):** Es un "temblor" aleatorio. Sin esto, si el robot encuentra una esquina, podría quedarse trabado pensando que es el mejor ángulo. El ruido $\eta$ le permite "saltar" y descubrir que hay un camino mejor a la vuelta.

---

### 3. Integración de los Modelos

Para que esto funcione, necesitas un **Lazo Cascada**:

1. **Lazo Externo (Optimización):** Calcula el ángulo ideal $x_3^*$ usando el gradiente de las distancias del sensor.
2. **Lazo Interno (PID):** Ajusta los PWM de los motores izquierdo y derecho para alcanzar ese ángulo $x_3$ y mantener la velocidad $a_{vel}$ deseada.

**¿Cómo ver esto en el vector $\mathbf{x}$?**
Si visualizas el vector en tiempo real mientras el robot opera, verías algo así:

* Si $x_4 \to 0$: El robot ha encontrado el ángulo óptimo (está paralelo al obstáculo o apuntando al vacío).
* Si $x_1$ crece rápidamente: La estrategia de maximización está funcionando.

### Recomendación de implementación:

Dado que el sensor HC-SR04 tiene ruido (rebotes de sonido), el cálculo del gradiente $\frac{\Delta x_1}{\Delta x_3}$ puede ser muy inestable. Te sugiero aplicar un **Filtro de Media Móvil** a las lecturas de $x_1$ antes de calcular el gradiente:

```math
x_1(k)_{filtrado} = 0.7 \cdot x_1(k) + 0.3 \cdot x_1(k-1)

```

Esto evitará que el robot dé giros bruscos por un falso eco del sensor ultrasónico. ¿Te gustaría que profundizáramos en cómo programar la parte del "ruido de exploración" ($\beta \cdot \eta$) para que no sea errático?

Siguiente [Detalles de la implementación](https://github.com/pemazzara/CarRobot/wiki/Detalles-de-implementaci%C3%B3n) 
