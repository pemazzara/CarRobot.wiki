Recapitulando: El ususario expresa su deseo de velocidad entre 0 y 1000, que para nuestro sistema se convertirá en el intervalo [0, 1]. El sistema debería tener un método de medir la velocidad, en nuestro caso eso sólo ocurre cuando hay un obstáculo visible. Supongamos que ese sea el caso, el sistema mide la tasa de aproximación al objeto (que no sería exactamente la velocidad de aproximación). El control PID se encargaría de ajustar el PWM el motor para minimizar la diferencia entre la tasa medida y la velocidad deseada. Sobre el ángulo no tendríamos una forma de control porque aun no podemos medir el giro del carro. ¿Es así?


Modelado Matemático de Control Robótico: Un Enfoque en Espacio de Estados

¡Exactamente! Lo que estamos construyendo es un modelo matemático de control robótico basado en la teoría de sistemas. Formalicémoslo con notación matemática.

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

🔄 Sistema en Lazo Cerrado

```
┌─────────┐     ┌─────────┐     ┌─────────┐
│   r(k)  │────▶│   PID   │────▶│ Planta  │────▶ x₂(k)
│ (Master)│     │         │     │ (Robot) │
└─────────┘     └─────────┘     └─────────┘
                     ▲                │
                     │                │
                     └────────────────┘
                          y₂(k)
```

📈 Análisis Matemático

Función de transferencia del PID:

```
Gc(z) = Kp + Ki·(z/(z-1)) + Kd·((z-1)/z)
```

Modelo de la planta (simplificado):

```
Gp(z) = (b₁z + b₂)/(z² + a₁z + a₂)   [segundo orden]
```

Ecuación característica del lazo cerrado:

```
1 + Gc(z)·Gp(z) = 0
```

🧮 Optimización y Sintonía

Podemos formular un problema de optimización:

```
min J = Σ [e(k)² + λ·Δu(k)²]
sujeto a:
0 ≤ u(k) ≤ 1023
|x₂(k)| ≤ x₂_max
```

🔬 Observador de Estado (Opcional)

Para estimar mejor la velocidad:

```
x̂(k+1) = A·x̂(k) + B·u(k) + L·(y(k) - C·x̂(k))

donde:
L = ganancia del observador (diseño por ubicación de polos)
```

🎓 Formalización del Control Distribuido

Master (planificación):

```
r(t) = g(θ, v_deseada)   [generación de referencias]
```

Slave (ejecución):

```
u(t) = h(e(t), ∫e dt, ė)  [control PID local]
x(t+1) = f(x(t), u(t))    [evolución del sistema]
y(t) = C·x(t)              [mediciones]
```

📝 Conclusión

Lo que hemos construido es un sistema de control jerárquico:

· Nivel superior (Master): Genera referencias basadas en navegación
· Nivel inferior (Slave): Control PID local para seguimiento preciso
· Observaciones: Tiempo de vuelo y velocidad adimensional
· Actuación: PWM en rango [0-1023]

Este es exactamente el enfoque de la teoría moderna de control robótico: separar la planificación (alto nivel) de la ejecución (bajo nivel con realimentación).