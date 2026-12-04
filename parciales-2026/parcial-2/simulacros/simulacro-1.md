# Simulacro 1 — Parcial 2 (Análisis Numérico 2026)

Calcado de la proporción del alcance confirmado en `../temas-parcial-2.jpeg`:
cap. 5 y cap. 7 (1 a 4) de Mata Hernández como **práctica**, cap. 9 de Chapra
como **teoría**.

**Tiempo sugerido: 100 minutos, sin mirar apuntes.**
La resolución está en `simulacro-1-resuelto.md` — no abrirlo hasta terminar.

---

## 1) Ecuación en diferencias de primer orden

Un sistema discreto lineal e invariante en el tiempo está descrito por

$$y[n] - 0{,}4\,y[n-1] = x[n]$$

con condición inicial $y[-1] = 5$ y entrada $x[n] = u[n]$.

- **a)** Escriba la ecuación característica, halle su raíz y diga si el sistema
  es estable. Justifique.
- **b)** Determine la respuesta de entrada cero, $y_{zi}[n]$.
- **c)** Determine la respuesta al impulso, $h[n]$.
- **d)** Determine la respuesta de estado cero, $y_{zs}[n]$, por la suma de
  convolución.
- **e)** Escriba la respuesta total e indique sus componentes transitoria y
  permanente.

---

## 2) Convolución discreta

Dadas las secuencias

$$x[n] = 2\delta[n+1] - \delta[n] + \delta[n-2], \qquad h[n] = \delta[n] + 3\delta[n-1]$$

determine

$$y[n] = x[n-1] * h[n]$$

Exprese el resultado como suma de deltas, grafíquelo y **verifique el rango de
índices y la suma de amplitudes**.

---

## 3) Serie de Fourier de una señal periódica

Sea $x(t)$ la señal periódica de período $T = 2$ definida en un período por

$$x(t) = t, \qquad 0 < t < 2$$

- **a)** Halle la frecuencia fundamental $\omega_0$.
- **b)** Calcule el coeficiente $a_0$ y los coeficientes espectrales $a_k$ de la
  serie exponencial, Ec. (7.4).
- **c)** Obtenga los coeficientes $b_k$ y $c_k$ y escriba la señal en la **forma
  trigonométrica, Ec. (7.16)**.
- **d)** Verifique el resultado evaluando la serie en $t = 0{,}5$.
- **e)** ¿Qué valor devuelve la serie en $t = 1$, donde la señal tiene un salto?
  Justifique con las condiciones de Dirichlet.

---

## 4) Valor propio y respuesta permanente

Un sistema continuo está descrito por

$$\frac{d^2y(t)}{dt^2} + 3\frac{dy(t)}{dt} + 2y(t) = 2x(t)$$

- **a)** Obtenga la función de transferencia $H(s)$ sustituyendo $y(t) = H(s)e^{st}$
  y sus derivadas en la ecuación diferencial.
- **b)** Verifique que el sistema es estable.
- **c)** Determine el valor propio del sistema a la frecuencia de la entrada

$$x(t) = 5\cos\!\left(2t - \frac{\pi}{4}\right)$$

  expresándolo en magnitud y fase. **Cuidado con el cuadrante.**
- **d)** Escriba la respuesta permanente $y(t)$.

---

## 5) Teoría — Chapra, capítulo 9

Responda brevemente, con fundamento.

- **a)** ¿Por qué se llama *simple* a la eliminación de Gauss simple y qué
  dificultad concreta puede impedir que funcione? Dé un ejemplo de sistema donde
  falle.
- **b)** ¿Qué es un sistema **mal condicionado**? ¿Cómo se relaciona con el
  determinante y por qué sustituir la solución en las ecuaciones originales
  puede no alcanzar para detectarlo?
- **c)** ¿En qué consiste el **pivoteo parcial** y qué efecto tiene sobre el
  cálculo del determinante?
- **d)** ¿Cuál es la diferencia entre la eliminación de Gauss y el método de
  **Gauss-Jordan**? ¿Cuál conviene y por qué?
- **e)** ¿Cómo se resuelve un sistema de **ecuaciones no lineales** por el método
  de Newton-Raphson multidimensional? ¿Qué es la matriz $[Z]$ y qué sistema se
  resuelve en cada iteración?
