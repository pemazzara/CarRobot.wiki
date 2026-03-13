Representación del Vector de Estado
En notación matemática limpia, tu vector se ve así:

$$\mathbf{x} = \begin{bmatrix}
x_1 & \text{(tiempo de vuelo)} \
x_2 & \text{(velocidad adimensional)} \
x_3 & \text{(ángulo actual)} \
x_4 & \text{(gradiente estimado)}
\end{bmatrix}^T$$


El vector x es el vector de estado de un sistema dinámico (probablemente de control aeroespacial o de optimización de trayectorias).
Grafana: Si este vector viene de un sistema en tiempo real (un dron o un simulador), Grafana es excelente para crear un dashboard con indicadores de aguja para el ángulo y series temporales para el resto.

3. Para Análisis Matemático Rápido
WolframAlpha / Mathematica: Si solo quieres ver el comportamiento teórico de la función que define a x, puedes meter las ecuaciones directamente para obtener retratos de fase.
¿Cómo se suele representar esto visualmente?
Para que un humano lo entienda de un vistazo, no se mira el vector crudo, sino su comportamiento:

Variable	Tipo de Visualización
x 
1

  (Tiempo)	Eje horizontal (X) en casi todos los gráficos.
x 
2

  y x 
3

 	Un gráfico de Trayectoria o Retrato de Fase.
x 
4

  (Gradiente)	Un mapa de calor o un vector (flecha) que indica la dirección de cambio.
Nota rápida: Si estás intentando visualizar la optimización (el gradiente x 
4

 ), lo más útil suele ser un gráfico de convergencia, donde ves cómo ese valor tiende a cero a medida que el tiempo de vuelo o la velocidad se ajustan al valor óptimo.

Representación del Vector de Estado
En notación matemática limpia, tu vector se ve así:

$$\mathbf{x} = \begin{bmatrix}
x_1 & \text{(tiempo de vuelo)} \
x_2 & \text{(velocidad adimensional)} \
x_3 & \text{(ángulo actual)} \
x_4 & \text{(gradiente estimado)}
\end{bmatrix}^T$$

¿Qué significa esto en "cristiano"?
Para que no tengas que descifrar la fórmula, aquí tienes el desglose directo de qué es cada componente de tu variable x:

x 
1

 : Es el cronómetro, cuánto tiempo lleva el objeto en el aire.

x 
2

 : Es la velocidad, pero "normalizada" (sin unidades complejas, probablemente comparada con una velocidad de referencia).

x 
3

 : La inclinación o dirección actual del objeto (el "pitch" o el ángulo de trayectoria).

x 
4

 : Una estimación de hacia dónde está cambiando el sistema (el gradiente), usado para corregir el rumbo.

Dato clave: El símbolo  
T
  al final significa Transpuesta. En matemáticas, los vectores suelen escribirse de arriba hacia abajo (en columna), pero para ahorrar espacio en los libros se escriben de lado (en fila) y se les pone esa T para indicar que, técnicamente, "deberían estar de pie".
Para explicar estos tres pilares del control digital, lo mejor es verlos como una conversación entre el "cerebro" (el controlador), el "cuerpo" (la planta) y el "equilibrio" (la ecuación característica).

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