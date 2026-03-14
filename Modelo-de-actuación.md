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
bajo que en el dominio Z añade ceros para cancelar las frecuencias altas del ruido $w$.

### El siguiente paso lógico

Ahora que tienes la función de transferencia $G(z)$, podrías calcular el **Margen de Fase** de tu sistema. Esto te diría exactamente cuántos grados de "retraso" (latencia del sensor + tiempo de procesamiento SPI) puede aguantar tu robot antes de empezar a oscilar frente a una pared.

¿Te gustaría que calculáramos cómo afecta el **filtro de media móvil** (que añade un retraso de $N/2$ muestras) a la estabilidad de este sistema en el dominio Z?
