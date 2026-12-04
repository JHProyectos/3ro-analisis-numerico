# Simulacro 3 — Parcial 2 (Análisis Numérico 2026)

El más exigente de los tres. Cubre lo que faltaba: **raíces complejas** en tiempo
discreto, convolución con **respuesta al impulso no causal**, señal **impar** en
Fourier y entrada **senoidal** (no cosenoidal) en el valor propio.

**Tiempo sugerido: 100 minutos, sin mirar apuntes.**
La resolución está en `simulacro-3-resuelto.md` — no abrirlo hasta terminar.

---

## 1) Ecuación en diferencias con raíces complejas

Un sistema discreto lineal e invariante en el tiempo está descrito por

$$y[n+2] + 0{,}25\,y[n] = x[n]$$

con condiciones iniciales $y[-1] = 2$ e $y[-2] = 0$.

- **a)** Escriba la ecuación característica y halle sus raíces. Exprésalas en
  forma polar.
- **b)** ¿El sistema es estable? Justifique **y nombre el lugar geométrico** que
  decide la respuesta.
- **c)** Escriba la forma general de $y_{zi}[n]$ para raíces complejas conjugadas,
  identificando qué controla la envolvente y qué controla la oscilación.
- **d)** Determine $y_{zi}[n]$ con las condiciones iniciales dadas y verifique
  recursando.
- **e)** ¿Cuál es el período de la oscilación, en muestras?

---

## 2) Convolución con `h[n]` no causal

Dadas

$$x[n] = u[n] - u[n-4], \qquad h[n] = \delta[n+2] + \delta[n] - \delta[n-1]$$

- **a)** ¿El sistema es causal? Justifique.
- **b)** Prediga el rango de índices de $y[n] = x[n] * h[n]$.
- **c)** Calcule $y[n]$ aprovechando el atajo de las deltas.
- **d)** Verifique con la suma de amplitudes y grafique.
- **e)** Explique por qué en este ejercicio **no** se puede plantear
  $\sum_{m=0}^{n}$.

---

## 3) Serie de Fourier de una señal impar

Sea $x(t)$ periódica de período $T = 2$, definida en un período por

$$x(t) = t, \qquad -1 < t < 1$$

- **a)** Halle $\omega_0$ y clasifique la simetría de la señal. ¿Qué predice la
  tabla de simetrías sobre los $a_k$?
- **b)** Calcule los coeficientes $c_k$ por la Ec. (7.14) y escriba la serie en la
  forma de la **Ec. (7.16)**.
- **c)** Obtenga los $a_k$ de la serie exponencial a partir de los $c_k$, usando
  los puentes, y verifique uno de ellos por integración directa.
- **d)** Verifique la serie en $t = 0{,}5$.
- **e)** ¿A qué valor converge la serie en $t = 1$? Justifique.

---

## 4) Valor propio con entrada senoidal

Un sistema continuo está descrito por

$$\frac{d^2y(t)}{dt^2} + 2\frac{dy(t)}{dt} + 10\,y(t) = 10\,x(t)$$

y la entrada es

$$x(t) = 3\sin(3t)$$

- **a)** Obtenga $H(s)$ y verifique la estabilidad calculando los polos.
- **b)** Determine el valor propio a la frecuencia de la entrada, en magnitud y
  fase.
- **c)** Escriba la respuesta permanente. **Justifique por qué la receta de
  "magnitud multiplica, fase suma" sirve igual con un seno que con un coseno.**
- **d)** El sistema, ¿amplifica o atenúa a esta frecuencia? Relacione el
  resultado con la ubicación de los polos.

---

## 5) Teoría — Chapra, capítulo 9

- **a)** ¿Por qué el pivoteo parcial busca el elemento de **mayor valor
  absoluto** y no simplemente uno distinto de cero?
- **b)** Si el determinante de un sistema es **exactamente cero**, ¿qué se puede
  afirmar sobre sus soluciones? ¿Cómo se ve eso en la interpretación gráfica?
- **c)** ¿Para qué sirve el **escalamiento** y qué cosa del problema **no**
  modifica?
- **d)** En el método de Newton-Raphson multidimensional, el problema original es
  no lineal. ¿Por qué el sistema de la Ec. (9.35) que se resuelve en cada
  iteración **sí** es lineal?
- **e)** ¿Cuántas operaciones de punto flotante (FLOP) requiere aproximadamente la
  eliminación de Gauss para un sistema de $n$ ecuaciones? ¿Qué consecuencia práctica
  tiene eso al duplicar el número de ecuaciones?
