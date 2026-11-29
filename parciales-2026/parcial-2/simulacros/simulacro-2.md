# Simulacro 2 — Parcial 2 (Análisis Numérico 2026)

Misma estructura que el simulacro 1, con los casos que faltaban: **raíz doble** en
tiempo discreto, convolución por **tabla de productos**, **pulso par** en Fourier
y **varias armónicas** en el valor propio.

**Tiempo sugerido: 100 minutos, sin mirar apuntes.**
La resolución está en `simulacro-2-resuelto.md` — no abrirlo hasta terminar.

---

## 1) Ecuación en diferencias de segundo orden

Un sistema discreto lineal e invariante en el tiempo está descrito por

$$y[n+2] - y[n+1] + 0{,}25\,y[n] = x[n]$$

con condiciones iniciales $y[-1] = 2$ e $y[-2] = -4$.

- **a)** Escriba la ecuación característica y halle sus raíces. ¿Qué tipo de
  raíces son?
- **b)** ¿El sistema es estable? Justifique, y explique por qué el factor $n$ que
  aparece en la solución no contradice su respuesta.
- **c)** Determine la respuesta de entrada cero, $y_{zi}[n]$.
- **d)** Determine la respuesta al impulso $h[n]$ **por el método de la sección
  5.5** (Ecs. 5.34, 5.35 y 5.41), y verifíquela recursando la ecuación.

---

## 2) Convolución discreta por tabla de productos

Dadas

$$x[n] = \{\,1,\ 2,\ 3,\ 1\,\} \quad \text{para } n = -1,\,0,\,1,\,2$$
$$h[n] = \{\,2,\ -1,\ 1\,\} \quad \text{para } n = 0,\,1,\,2$$

- **a)** Prediga el **rango de índices** de $y[n] = x[n] * h[n]$ y cuántas
  muestras va a tener, **antes** de calcular nada.
- **b)** Calcule $y[n]$ por tabla de productos.
- **c)** Verifique con la suma de amplitudes.

---

## 3) Serie de Fourier de un pulso periódico par

Sea $x(t)$ periódica de período $T = 6$, definida en un período por

$$x(t) = \begin{cases} 1, & |t| < 1\\[2pt] 0, & 1 < |t| < 3\end{cases}$$

- **a)** Halle $\omega_0$ y $a_0$ (este último **sin integrar**, por
  interpretación).
- **b)** Calcule los coeficientes $a_k$ y escríbalos en forma de **sinc**.
- **c)** Indique, usando la tabla de simetrías, qué propiedad deben tener los
  $a_k$ y verifíquelo.
- **d)** Escriba la señal en la **forma cosenoidal, Ec. (7.11)**.
- **e)** Calcule los primeros cinco coeficientes y verifique la serie en $t = 0$.

---

## 4) Valor propio con varias armónicas

Un sistema tiene respuesta al impulso

$$h(t) = 4e^{-2t}u(t)$$

y se le aplica la entrada

$$x(t) = 3 + 2\cos(2t)$$

- **a)** Obtenga $H(s)$ y verifique la estabilidad.
- **b)** Determine el valor propio correspondiente a **cada** armónica de la
  entrada. ¿Cuántos hay?
- **c)** Escriba la respuesta permanente $y(t)$.
- **d)** Explique por qué el término constante **también** se ve afectado por el
  sistema y cuál es su valor propio.

---

## 5) Teoría — Chapra, capítulo 9

- **a)** Enumere y explique brevemente las **tres dificultades** que la sección
  9.3 señala para los métodos de eliminación.
- **b)** ¿Por qué el determinante, por sí solo, no alcanza para decidir si un
  sistema está mal condicionado? ¿Qué se hace para arreglarlo?
- **c)** ¿Cómo se calcula el determinante aprovechando la eliminación de Gauss?
  Escriba la fórmula y explique cada factor.
- **d)** El libro dice que los coeficientes $a_{ij}$ son las *propiedades del
  sistema*, los $b_i$ las *funciones forzadas* y los $x_i$ la *respuesta*.
  Explique esa interpretación.
- **e)** ¿Cuáles son las **dos desventajas** del método de Newton-Raphson para
  multiecuaciones y qué alternativa propone el libro para cada una?
