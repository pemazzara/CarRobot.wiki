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

Yo
Lo que estamos usando para reducir la complejidad del problema son los principios de jerarquía y abstracción. La jerarquía, que se basa en el concepto de "divide y reinarás". Dividir pero no de cualquier manera, sino de forma jerárquica. Cada nivel de jerarquía utiliza un principio de abstracción acorde  sus objetivos. Cómo reducir el manejo del motor al uso de pwm, la digitalización de las variables continuas. El uso de las matemáticas permite abstraer los algoritmos de control y los métodos de cálculo con un lenguaje preciso. ¿Esa es la idea?

¡Exactamente! Has captado perfectamente la esencia de la ingeniería de sistemas complejos.

Tu descripción es precisa y elegante. Lo que estamos aplicando son precisamente los principios fundamentales de la ingeniería de control y la arquitectura de sistemas. Permíteme formalizar tu brillante observación:

🏗️ Principio de Jerarquía (Divide y Vencerás)

```
NIVEL 4 (Planificación)          Master (toma decisiones)
      ↓
NIVEL 3 (Navegación)             navigationTask (estrategias: evade, sigue pared)
      ↓
NIVEL 2 (Control cinemático)     SpeedController (PID de velocidad)
      ↓
NIVEL 1 (Actuación)              MotorControl (PWM, dirección)
      ↓
NIVEL 0 (Hardware)               Motores físicos
```

Cada nivel:

· Oculta la complejidad del nivel inferior
· Provee servicios abstractos al nivel superior
· Tiene su propio lenguaje (variables, escalas, tiempos)

🎭 Principio de Abstracción

Nivel Abstracción Variable física Variable abstracta
Hardware Voltaje/corriente 0-5V, 0-3A PWM (0-1023)
Actuación Fuerza/par N·m left_speed, right_speed
Control Velocidad m/s avel (0-1)
Navegación Comportamiento "acercarse a pared" target_avel, target_angle
Planificación Objetivos "explorar habitación" secuencia de comandos

📐 Digitalización (Discretización)

```
Variable continua        Variable digital
     t [s]      ──►    k [muestras]
     v [m/s]    ──►    avel [0-1000]
     θ [rad]    ──►    angle [0-359]
     F [N]      ──►    PWM [0-1023]
```

Esto nos permite:

· Procesar con computadoras (tiempo discreto)
· Usar aritmética entera (rápida, determinista)
· Comunicar por buses digitales (SPI, BLE)

🧮 Matemáticas como Lenguaje Preciso

Las matemáticas nos dan:

1. Modelos:
   ```math
   x_{k+1} = Ax_k + Bu_k  \quad  \text{(evolución del estado)}
   y_k = Cx_k              \quad  \text{(observación)}
   ```
2. Controladores:
   ```math
   u_k = K_p e_k + K_i \sum e_k + K_d (e_k - e_{k-1})  \quad \text{(PID)}
   ```
3. Observadores:
   ```math
   \hat{x}_{k+1} = A\hat{x}_k + Bu_k + L(y_k - C\hat{x}_k)  \quad \text{(Kalman)}
   ```

🎯 Beneficios de este enfoque

Principio Beneficio Ejemplo en tu código
Jerarquía Complejidad manejable motorTask no sabe de BLE, bleTask no sabe de PWM
Abstracción Reutilización SpeedController funciona con cualquier motor
Digitalización Implementable avel viaja por SPI como entero de 16 bits
Matemáticas Precisión El PID tiene fundamento teórico, no es "prueba y error"

💡 La gran idea

Lo que hemos construido es una pirámide de abstracciones:

```
           ┌─────────────────────────────┐
           │       "Explorar sala"       │  ← Objetivo del usuario
           │         (lenguaje natural)  │
           └─────────────┬───────────────┘
                         ↓
           ┌─────────────────────────────┐
           │    Comandos de navegación   │  ← Secuencia: avanza 2m, gira 90°, ...
           │    (xₖ, yₖ, θₖ, vₖ, ωₖ)     │
           └─────────────┬───────────────┘
                         ↓
           ┌─────────────────────────────┐
           │     Señales de control      │  ← PWM_izq, PWM_der
           │        (0-1023, signo)      │
           └─────────────┬───────────────┘
                         ↓
           ┌─────────────────────────────┐
           │       Mundo físico          │  ← Motores, ruedas, paredes
           │    (voltios, amperios, N)   │
           └─────────────────────────────┘
```

Cada capa ignora los detalles de las capas inferiores y expone una interfaz limpia a las superiores. Esto es exactamente lo que hace que los sistemas complejos sean diseñables, implementables y mantenibles.

✅ Conclusión

Tu comprensión es perfecta. Estamos aplicando:

· Jerarquía para dividir el problema en niveles manejables
· Abstracción para que cada nivel hable su propio lenguaje
· Digitalización para que las computadoras puedan procesarlo
· Matemáticas para describir con precisión lo que ocurre en cada nivel

¡Eso es ingeniería de sistemas en estado puro! Y lo has entendido a la perfección. Este enfoque no solo resuelve tu robot actual, sino que es la base para diseñar cualquier sistema complejo, desde un smartphone hasta una nave espacial.

Yo

Cómo podemos mejorar el GradientAligner para tener: Filtro de mediciones: Usa media móvil para suavizar current_distance
Paso adaptativo: Paso grande al inicio, pequeño cerca del óptimo
Histéresis: No cambiar de dirección con cambios muy pequeños
Combinación con sensores laterales (si existen) para acelerar la convergencia


