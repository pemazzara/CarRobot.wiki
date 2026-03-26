Welcome to the CarRobot>  wiki!
# Proyecto para controlar un carro robótico  

## OBJETIVO
Queremos controlar un carro de dos ruedas a través de las variables PWM, que regula la velocidad de los motores (en consecuencia su ángulo de giro) y la medida de los tiempos de vuelo de las ondas generadas por un sensor ultrasónico.
Usamos la teoría de modelos. La realidad tiene dimensiones, pero nuestro modelo se basa en números puros. Por ejemplo, estamos usando PWM en lugar de corriente en los motores y esa corriente es la que determina la velocidad de giro. 

## METODOLOGIA
Lo que estamos usando para reducir la complejidad del problema son los principios de jerarquía y abstracción. La jerarquía, que se basa en el concepto de "divide y reinarás". Dividir pero no de cualquier manera, sino de forma jerárquica. Cada nivel de jerarquía utiliza un principio de abstracción acorde a sus objetivos, como reducir el manejo del motor al uso de pwm o la digitalización de las variables continuas su computación. El uso de las matemáticas permite abstraer los algoritmos de control y los métodos de cálculo con un lenguaje preciso. 
Esta es la esencia de la ingeniería de sistemas complejos.
Lo que estamos aplicando son precisamente los principios fundamentales de la ingeniería de control y la arquitectura de sistemas. Permíteme formalizar los objetivos:

### 🏗️ Principio de Jerarquía (Divide y Vencerás)

NIVEL 4 (Planificación)          Master (toma decisiones)
      ↓
NIVEL 3 (Navegación)             navigationTask (estrategias: evade, sigue pared)
      ↓
NIVEL 2 (Control cinemático)     SpeedController (PID de velocidad)
      ↓
NIVEL 1 (Actuación)              MotorControl (PWM, dirección)
      ↓
NIVEL 0 (Hardware)               Motores físicos

Cada nivel:
· Oculta la complejidad del nivel inferior
· Provee servicios abstractos al nivel superior
· Tiene su propio lenguaje (variables, escalas, tiempos)

### 🎭 Principio de Abstracción
De todos los atributos de un objeto sólo se consideran los que son más relevantes a un nivel dado de descripción.
Nivel Abstracción  Variable física                     Variable abstracta
Hardware           Voltaje/corriente 0-5V, 0-3A        PWM (0-1023)
Actuación          Fuerza/par N·m                      left_speed, right_speed
Control            Velocidad m/s                       avel (0-1)
Navegación         Comportamiento "acercarse a pared"  target_avel, target_angle
Planificación      "explorar habitación"               secuencia de comandos

### 📐 Digitalización (Discretización)

Variable continua        Variable digital
     t [s]      ──►    k [muestras]
     v [m/s]    ──►    avel [0-1000]
     θ [rad]    ──►    angle [0-359]
     F [N]      ──►    PWM [0-1023]

Esto nos permite:
· Procesar con computadoras (tiempo discreto)
· Usar aritmética entera (rápida, determinista)
· Comunicar por buses digitales (SPI, BLE)

## 🧮 Matemáticas como Lenguaje Preciso

Las matemáticas nos dan:

1. Modelos:
   ```math
   x_{k+1} = Ax_k + Bu_k  \quad  \text{(evolución del estado)}
   y_k = Cx_k              \quad  \text{(observación)}
   ```
2. Controladores:
   ```math
   u_k = K_p e_k + K_i \sum e_k + K_d (e_k - e_{k-1})  \quad \text{(PID)}
O la transformada z:
$$G_c(z) = K_p + K_i \frac{z}{z-1} + K_d \frac{z-1}{z}$$

   ```
3. Observadores:
   ```math
   \hat{x}_{k+1} = A\hat{x}_k + Bu_k + L(y_k - C\hat{x}_k)  \quad \text{(Kalman)}
   ```
🎯 Beneficios de este enfoque en el código

**Jerarquía**       Complejidad manejable: motorTask no sabe de BLE, bleTask no sabe de PWM
**Abstracción**       Reutilización SpeedController funciona con cualquier motor
**Digitalización**    Implementable avel viaja por SPI como entero de 16 bits
**Matemáticas**       Precisión El PID tiene fundamento teórico, no es "prueba y error"

💡 ### La idea

Lo que construimos es una pirámide de abstracciones:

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

Estamos aplicando:

· Jerarquía para dividir el problema en niveles manejables
· Abstracción para que cada nivel hable su propio lenguaje
· Digitalización para que las computadoras puedan procesarlo
· Matemáticas para describir con precisión lo que ocurre en cada nivel

Esto es lo que se encara en ingeniería de sistemas.
Este enfoque no solo resuelve este robot actual, sino que es la base para diseñar cualquier sistema complejo, desde un smartphone hasta una nave espacial.

Siguiente [Etapas de desarrollo](https://github.com/pemazzara/CarRobot/wiki/Etapas-de-Desarrollo#-primera-etapa):  
[Próxima página](https://github.com/pemazzara/CarRobot/wiki/Dise%C3%B1o-Estructurado) 
https://github.com/pemazzara/CarRobot/wiki/Dise%C3%B1o-Estructurado