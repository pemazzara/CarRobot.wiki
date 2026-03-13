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
Pasar de código C++ a ecuaciones de estado y luego a la **Transformada Z** es como pasar de ver la anatomía de un músculo a entender la física del movimiento. En el dominio $Z$, dejamos de ver "pasos de tiempo" para ver **estabilidad, polos y ceros**.

Para convertir tus ecuaciones de diferencia, aplicaremos la propiedad de desplazamiento temporal: $\mathcal{Z}\{x(k+1)\} = zX(z)$ (asumiendo condiciones iniciales nulas para obtener la función de transferencia).

---

### 1. Evolución de la Distancia ($x_1$)

Esta ecuación describe un **integrador discreto**. Representa cómo la velocidad ($x_2$) acumulada en el tiempo $T$ modifica la posición o distancia.

**Ecuación original:**
$x_1(k+1) = x_1(k) + T \cdot x_2(k)$

**Transformada Z:**


$$zX_1(z) = X_1(z) + T \cdot X_2(z)$$

$$X_1(z)(z - 1) = T \cdot X_2(z)$$

$$\frac{X_1(z)}{X_2(z)} = \frac{T}{z - 1}$$

> **Interpretación:** Tienes un polo en $z = 1$. Esto confirma que el sistema es un integrador puro. En el plano complejo, estar justo en el círculo unitario significa que el sistema "recuerda" todo el historial (la distancia es la suma de las velocidades).

---

### 2. Dinámica de Velocidad ($x_2$)

Aquí es donde vive tu `updateRamping()`. Para que la función $f(u(k), x_2(k))$ sea procesable en Z, debemos linealizarla. El modelo más común para un motor DC con rampa (filtro de primer orden) es:
$x_2(k+1) = a \cdot x_2(k) + b \cdot u(k)$

Donde:

* $a = e^{-T/\tau}$ (siendo $\tau$ la constante de tiempo mecánica).
* $b = K(1 - a)$ (siendo $K$ la ganancia del motor).

**Transformada Z:**


$$zX_2(z) = aX_2(z) + bU(z)$$

$$X_2(z)(z - a) = bU(z)$$

$$\frac{X_2(z)}{U(z)} = \frac{b}{z - a}$$

---

### 3. El Sistema Completo (Transferencia Total)

Si combinamos ambas, obtenemos la relación directa entre el **PWM ($u$)** que envía el Master y la **Distancia ($x_1$)** que mide el sensor:

$$G(z) = \frac{X_1(z)}{U(z)} = \frac{b \cdot T}{(z - 1)(z - a)}$$

---

### ¿Qué nos dice esto para tu código?

1. **Estabilidad:** Para que tu robot no se vuelva loco (oscilaciones divergentes), el polo de la velocidad $a$ debe estar dentro del círculo unitario ($|a| < 1$). Como tu rampa asegura que $x_2$ cambie suavemente, estás forzando que $a$ sea un valor cercano a 1 (por ejemplo 0.95), lo que da suavidad pero respuesta lenta.
2. **El Efecto de $T$:** Si cambias tu `vTaskDelay(20ms)` a `10ms`, tu $T$ se reduce a la mitad. En el dominio Z, esto mueve los polos. Si no ajustas las constantes en tu código, el robot se sentirá el doble de "nervioso".
3. **Ruido ($w_1, w_2$):** En la transformada Z, el ruido se trata como una entrada estocástica. Tu **filtro de media móvil** en el `GradientAligner` es, en realidad, un filtro notch/paso-bajo que en el dominio Z añade ceros para cancelar las frecuencias altas del ruido $w$.

### El siguiente paso lógico

Ahora que tienes la función de transferencia $G(z)$, podrías calcular el **Margen de Fase** de tu sistema. Esto te diría exactamente cuántos grados de "retraso" (latencia del sensor + tiempo de procesamiento SPI) puede aguantar tu robot antes de empezar a oscilar frente a una pared.

¿Te gustaría que calculáramos cómo afecta el **filtro de media móvil** (que añade un retraso de $N/2$ muestras) a la estabilidad de este sistema en el dominio Z?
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
