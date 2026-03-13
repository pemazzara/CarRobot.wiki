Ecuaciones claves del sistema:

### 1. El Controlador PID: $G_c(z)$ (El Cerebro)

Esta es la regla que decide cuánto "esfuerzo" aplicar según el error detectado.

$$G_c(z) = K_p + K_i \frac{z}{z-1} + K_d \frac{z-1}{z}$$

* **$K_p$ (Proporcional):** El "ahora". Reacciona al error actual de forma directa.
* **$K_i \frac{z}{z-1}$ (Integral):** El "pasado". El término $\frac{z}{z-1}$ actúa como un **acumulador**. En el mundo discreto, esto suma todos los errores anteriores para eliminar el error de estado estacionario (que el sistema llegue exactamente a donde quieres).
* **$K_d \frac{z-1}{z}$ (Derivativo):** El "futuro". El término $\frac{z-1}{z}$ es esencialmente una **resta entre el valor actual y el anterior**. Predice hacia dónde va el error para frenar el sistema y evitar que se pase de largo (sobreimpulso).

---

### 2. El Modelo de la Planta: $G_p(z)$ (El Cuerpo)

Es la representación matemática de lo que quieres controlar (un motor, un brazo robótico, un sensor de temperatura).

$$G_p(z) = \frac{b_1 z + b_2}{z^2 + a_1 z + a_2}$$

* **Segundo Orden ($z^2$):** Significa que el sistema tiene "inercia" o dos elementos que almacenan energía. Por ejemplo, en un motor, sería la posición y la velocidad.
* **Los coeficientes $a$ y $b$:** Definen la personalidad de la planta. Determinan qué tan rápido responde y si tiende a oscilar naturalmente.
* **El dominio $z$:** Recuerda que $z^{-1}$ representa un **retraso de un paso de muestreo**. Una ecuación con $z^2$ necesita conocer los dos estados anteriores para calcular el siguiente.

---

### 3. Ecuación Característica: $1 + G_c(z)G_p(z) = 0$ (El Destino)

Esta es la parte más crítica. Cuando cierras el lazo (retroalimentación), el comportamiento del sistema ya no depende solo de la planta o del control por separado, sino de su combinación.

* **¿Por qué igual a cero?** Los valores de $z$ que resuelven esta ecuación son los **polos del sistema en lazo cerrado**.
* **La Regla de Oro de la Estabilidad:** Para que tu sistema no se vuelva loco y "explote" (inestabilidad), todas las soluciones ($z$) de esta ecuación deben vivir **dentro del círculo unitario** en el plano complejo.

> **Traducción rápida:** Si al resolver $1 + G_c(z)G_p(z) = 0$ obtienes un valor de $|z| > 1$, tu sistema es inestable. Si ajustas tus $K_p, K_i, K_d$ correctamente, "empujas" esos valores dentro del círculo para que el control sea suave y preciso.

---

### Resumen de la interacción

1. El **Error** entra al PID ($G_c$).
2. El PID envía una señal de **Control** a la planta ($G_p$).
3. La **Salida** de la planta se resta del objetivo para generar un nuevo error.
4. La **Ecuación Característica** define si este ciclo se estabiliza o se rompe.

Lo que necesitamos saber es cómo se calculan los valores de $K_p, K_i, K_d$ para que el sistema sea estable, y ver cómo pasar esto a código de programación.

Siguiente [Modelo matemático](https://github.com/pemazzara/CarRobot/wiki/Modelo-matem%C3%A1tico) 
