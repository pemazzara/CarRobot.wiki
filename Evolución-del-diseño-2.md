Yo
en términos de las variables de estado: Variables de estado:
x₁ = tiempo_vuelo [μs]      (posición en el espacio de señales)
x₂ = velocidad_adimensional  (Δtiempo/Δt)

Vector de estado:
x = [x₁, x₂]ᵀ ¿Cómo se modelaria matemáticamente la búsqueda del ángulo apropiado?
```

Modelado matemático de la búsqueda de ángulo óptimo

Para incorporar la búsqueda del ángulo apropiado en tu modelo de espacio de estados, necesitamos extender el vector de estado para incluir la orientación y la dinámica de exploración. Aquí tienes una formulación matemática rigurosa:

📐 Vector de estado extendido




```math
\mathbf{x} = \begin{bmatrix} 
x_1 & \text{(tiempo de vuelo)} \\
x_2 & \text{(velocidad adimensional)} \\
x_3 & \text{(ángulo actual)} \\
x_4 & \text{(gradiente estimado)}
\end{bmatrix}^T
```

🔄 Ecuaciones de evolución

```math
\begin{align}
x_1(k+1) &= x_1(k) + T\cdot x_2(k) + w_1 \\
x_2(k+1) &= f(x_2(k), u_{pwm}(k)) + w_2 \\
x_3(k+1) &= x_3(k) + u_{giro}(k) + w_3 \\
x_4(k+1) &= \frac{x_1(k) - x_1(k-1)}{x_3(k) - x_3(k-1)} + w_4 \quad \text{(gradiente)}
\end{align}
```

🎯 Ecuación de observación

```math
y(k) = x_1(k) + v_1  \quad \text{(medición del sonar)}
```

📊 Modelo de búsqueda de ángulo óptimo

El objetivo es encontrar el ángulo  x_3^*  que maximice el tiempo de vuelo  x_1  (alejarse del obstáculo) o lo minimice (acercarse perpendicularmente). Matemáticamente:

```math
x_3^* = \arg\max_{x_3} \mathbb{E}[x_1 | x_3]
```

🔍 Estrategia de exploración-explota

Podemos modelar la búsqueda como un proceso de optimización basada en gradiente estocástico:

1. Estimación del gradiente local:
   ```math
   \hat{\nabla}_{x_3}(k) = \frac{x_1(k) - x_1(k-1)}{x_3(k) - x_3(k-1)} \approx \frac{\Delta x_1}{\Delta x_3}
   ```
   Esto es exactamente tu idea de medir cómo cambia la distancia al girar.
2. Actualización del ángulo (gradiente ascendente/descendente):
   ```math
   x_3(k+1) = x_3(k) + \alpha \cdot \hat{\nabla}_{x_3}(k) + \beta \cdot \eta(k)
   ```
   donde:
   ·  \alpha  = tasa de aprendizaje (qué tan rápido sigues el gradiente)
   ·  \beta \cdot \eta(k)  = término de exploración (ruido para evitar óptimos locales)
3. Para perpendicularidad (distancia mínima): usar gradiente descendente
4. Para alejarse (distancia máxima): usar gradiente ascendente

🧮 Modelo completo en espacio de estados

```math
\begin{cases}
\mathbf{x}(k+1) = \mathbf{x}(k) + \mathbf{u}(k) + \mathbf{w}(k) \\
y(k) = \mathbf{H}\mathbf{x}(k) + v(k)
\end{cases}
```

con:

·  \mathbf{u}(k) = [T\cdot x_2(k), f(x_2,u_{pwm}), u_{giro}, 0]^T 
·  \mathbf{H} = [1, 0, 0, 0]  (solo medimos tiempo de vuelo)

📈 Interpretación de las variables

Variable Significado Rango típico
 x_1  Distancia (tiempo de vuelo) 115-23500 μs
 x_2  Velocidad adimensional -1.0 a 1.0
 x_3  Ángulo actual 0-359°
 x_4  Gradiente estimado negativo = acercándose al girar

🎛️ Ley de control para búsqueda de ángulo

```math
u_{giro}(k) = \gamma \cdot \text{signo}(x_4(k)) \cdot \min(|\text{ANGLE\_STEP}|, |x_4(k) \cdot K|)
```

donde:

·  \gamma  = +1 para maximizar distancia, -1 para minimizar
·  K  = ganancia de conversión gradiente → giro

🔄 Algoritmo completo

```math
\begin{align}
x_4(k) &\approx \frac{x_1(k) - x_1(k-1)}{x_3(k) - x_3(k-1) + \epsilon} \\
x_3(k+1) &= x_3(k) + \gamma \cdot \alpha \cdot \tanh(x_4(k)) + \beta \cdot \mathcal{N}(0,1) \\
x_1(k+1) &= x_1(k) + T\cdot x_2(k) + \text{(efecto del giro)}
\end{align}
```

📊 Matriz de covarianza del sistema

Para un filtro de Kalman (opcional), definiríamos:

```math
\mathbf{Q} = \begin{bmatrix}
\sigma_{w_1}^2 & 0 & 0 & 0 \\
0 & \sigma_{w_2}^2 & 0 & 0 \\
0 & 0 & \sigma_{w_3}^2 & 0 \\
0 & 0 & 0 & \sigma_{w_4}^2
\end{bmatrix}, \quad
\mathbf{R} = [\sigma_v^2]
```

🧪 Ejemplo numérico

Supongamos que estás girando hacia la izquierda:

·  x_3(k) = 90° ,  x_3(k-1) = 85°  →  \Delta x_3 = -5° 
·  x_1(k) = 1000\mu s ,  x_1(k-1) = 950\mu s  →  \Delta x_1 = +50\mu s 

Entonces:

```math
x_4(k) \approx \frac{50}{-5} = -10 \ \mu s/°
```

Interpretación: girar izquierda aumenta la distancia (gradiente negativo). Para perpendicular (distancia mínima), querríamos ir en dirección contraria.

✅ Conclusión

Este modelo matemático formaliza tu idea intuitiva:

· El gradiente  x_4  se estima a partir de observaciones sucesivas
· La ley de control usa ese gradiente para actualizar el ángulo
· El sistema navega hacia el óptimo (máximo o mínimo de distancia) mediante exploración activa

Es una formulación elegante que combina:

· Estimación de gradiente (derivada numérica)
· Control adaptativo (búsqueda del óptimo)
· Exploración estocástica (para robustez)

¿Te gustaría que desarrolláramos algún aspecto específico, como la implementación en código o la sintonía de los parámetros  \alpha, \beta, \gamma ?
