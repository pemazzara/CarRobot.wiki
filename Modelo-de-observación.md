Esto es el cierre del círculo. Al formalizar el **Modelo de Observación** y la **Ley de Control**, pasamos de tener un robot que "reacciona" a uno que "se comporta" bajo principios de la teoría de control.

Aquí tienes la interpretación matemática y física de cómo estas ecuaciones viven en tu código:

---

### 1. Modelo de Observación en el Dominio Z

Tu modelo de observación nos dice cómo los sensores "ven" el estado interno $\mathbf{x}$.

#### La Medición de Distancia ($y_1$)

Es una identidad directa. En el dominio Z:


$$Y_1(z) = X_1(z)$$


Físicamente, esto es lo que devuelve tu sonar o TOF. Es el valor "crudo" más el ruido $v_1$.

#### La Velocidad Derivada ($y_2$)

Esta es la aproximación de la velocidad basada en el cambio de distancia. En el dominio Z, la derivada discreta se representa como:


$$Y_2(z) = \frac{1 - z^{-1}}{T} X_1(z)$$

> **El problema del ruido:** Matemáticamente, el término $(1 - z^{-1})$ es un filtro de paso alto. Esto significa que cualquier ruido de alta frecuencia en la distancia ($v_1$) se **amplifica** enormemente al calcular la velocidad. Por eso en tu código del `GradientAligner` el filtro de media móvil no es un lujo, es una necesidad matemática para que $y_2$ no sea puro ruido.

---

### 2. La Ley de Control: El PID en Z

Tu ley de control $u(k)$ es lo que calcula el `SpeedController`. Al pasarla a la transformada Z, obtenemos la **Función de Transferencia del Controlador $C(z)$**:

$$C(z) = K_p + \frac{K_i}{1 - z^{-1}} + K_d(1 - z^{-1})$$

Si lo reordenamos para ver los polos y ceros:


$$C(z) = \frac{(K_p + K_i + K_d)z^2 - (K_p + 2K_d)z + K_d}{z(z - 1)}$$

* **El polo en $z = 1$:** Es el integrador ($K_i$). Asegura que el error de velocidad en estado estacionario sea **cero**. Si el robot debe ir a 200 mm/s, el integrador se encargará de que llegue exactamente a esa velocidad aunque haya fricción.
* **El polo en $z = 0$:** Es el efecto del término derivativo, que mira al pasado inmediato para anticiparse.

---

### 3. Interpretación en la Arquitectura Master-Slave

¿Cómo se "reparte" esta matemática entre tus dos microcontroladores?

| Concepto | Ubicación | Implementación en tu código |
| --- | --- | --- |
| **Referencia $r(k)$** | **Master** | Es el `command.speed` que calculas en la `navigationTask`. |
| **Error $e(k)$** | **Slave** | La diferencia entre `target_speed` y la velocidad medida. |
| **Salida $u(k)$** | **Slave** | El PWM final que se envía a `applyHardwarePWM`. |
| **Observación $y(k)$** | **Slave $\to$ Master** | El paquete SPI que contiene `distance` y `a_vel`. |

---

### 4. La "Trampa" del Modelo

Hay un detalle sutil en tu modelo de observación:

> `y₂(k) = (x₁(k) - x₁(k-1))/T`

Si el **Slave** calcula la velocidad derivando la distancia del sonar, y el **Master** también intenta calcularla para su navegación, podrías tener una discrepancia si sus tiempos de muestreo ($T$) no están perfectamente sincronizados.

**Recomendación:** Confía siempre en la $y_2$ calculada por el Slave (que tiene el tiempo real de los sensores) y trátala como una verdad absoluta en el Master.

---

### 5. ¿Hacia dónde vamos ahora?

Con el modelo de observación y la ley de control definidos, tu robot ya no solo evita obstáculos; ahora puedes predecir **cuándo** va a chocar basándote en la velocidad de aproximación ($a_{vel}$).

Esto nos permite implementar un **Freno Regenerativo Virtual**: si el error $e(k)$ es muy grande y negativo (te acercas demasiado rápido), el término $K_d$ del PID detectará esa "aceleración de choque" y aplicará un PWM inverso antes de que el Master siquiera se de cuenta.

¿Te gustaría que ajustáramos los valores de **$K_p, K_i, K_d$** teóricos basándonos en el peso de tu robot y la potencia de tus motores, o prefieres que te dé un método de **sintonización empírica** (paso a paso) para hacerlo directamente sobre el chasis?

Sería el paso final para que tu vector de estado $\mathbf{x}$ sea perfecto.