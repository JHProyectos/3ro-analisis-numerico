# Simulacro 7 — práctica extendida, NO es el molde del parcial

> **Ojo con este archivo.** Está escrito con el **formato viejo de cinco ejercicios** y
> con el **alcance anunciado** en el pizarrón, no con lo que el parcial realmente tomó.
> Se armó antes de conocer el enunciado del 25/11. El molde verdadero son los
> **simulacros 4, 5 y 6**: cuatro ejercicios, más mecánicos, con espectros de Fourier y
> teoría de EDO.

Sirve igual, y mucho, como **práctica más exigente**: pide justificaciones, convolución
discreta, estabilidad y respuesta total con condiciones iniciales, que son cosas que el
parcial no pidió pero están dentro del alcance y podrían volver.

**Tiempo sugerido: 2 horas, sin mirar apuntes.** La resolución está en el archivo resuelto
de este mismo simulacro: no abrirla hasta terminar.

Puntaje sugerido: 20 puntos por ejercicio. Se aprueba con 60.

---

## 1) Ecuación en diferencias

Un sistema discreto está descrito por

$$y[n] - 0.75\,y[n-1] + 0.125\,y[n-2] = x[n]$$

con condiciones iniciales $y[-1] = 1$ e $y[-2] = 0$, y entrada $x[n] = u[n]$.

- **a)** Calcule $y[0]$, $y[1]$ e $y[2]$ por iteración.
- **b)** Obtenga la respuesta de entrada cero $y_{zi}[n]$.
- **c)** Obtenga la respuesta al impulso $h[n]$ en forma cerrada.
- **d)** Obtenga la respuesta de estado cero $y_{zs}[n]$.
- **e)** Escriba la respuesta total e indique sus componentes transitoria y permanente. Verifique con el inciso a).
- **f)** ¿Es estable el sistema? Justifique.

---

## 2) Convolución discreta

Sean

$$x[n] = \delta[n+1] + 2\,\delta[n] - \delta[n-2] \qquad h[n] = \delta[n] - \delta[n-1] + 3\,\delta[n-2]$$

- **a)** Calcule $y[n] = x[n] * h[n]$ y expréselo como suma de deltas.
- **b)** Verifique el valor de $y[2]$ por el método gráfico (reflejar y desplazar), mostrando qué productos intervienen.
- **c)** ¿Se puede calcular esta convolución con la sumatoria $\sum_{m=0}^{n}$? Justifique.
- **d)** ¿El sistema con respuesta al impulso $h[n]$ es causal? ¿Es estable? Justifique.

---

## 3) Serie de Fourier

Sea $x(t)$ la señal periódica de período $T = 2$ definida en un período por

$$x(t) = \begin{cases} 2 & 0 < t < 1 \\ 0 & 1 < t < 2 \end{cases}$$

- **a)** Determine $\omega_0$ y $a_0$.
- **b)** Calcule los coeficientes $a_k$ de la serie exponencial.
- **c)** Escriba la serie en la forma cosenoidal, Ec. (7.11), mostrando las tres primeras armónicas no nulas.
- **d)** Escriba la serie en la forma trigonométrica, Ec. (7.16). Explique, a partir de una simetría de la señal, por qué no aparecen cosenos.
- **e)** ¿A qué valor converge la serie en $t = 0$? Justifique.

---

## 4) Función propia y valor propio

Un sistema LIT continuo está descrito por

$$\frac{d^2y}{dt^2} + 2\frac{dy}{dt} + 2y = 2x(t)$$

- **a)** Defina función propia y valor propio de un sistema LIT. Obtenga $H(s)$.
- **b)** Calcule la respuesta en estado permanente a la entrada $x(t) = e^{j\sqrt{2}\,t}$.
- **c)** Calcule la respuesta en estado permanente a la entrada $x(t) = 4 + 3\cos\!\left(\sqrt{2}\,t + \dfrac{\pi}{6}\right)$.
- **d)** ¿Por qué se puede hablar de "respuesta en estado permanente" en este sistema? ¿Qué pasaría si el sistema fuera inestable?

---

## 5) Teoría — Eliminación de Gauss (Chapra, cap. 9)

Responda en forma breve y precisa.

- **a)** ¿Qué es un sistema mal condicionado? ¿En qué se diferencia de un sistema singular? ¿Cómo se ve cada uno en forma gráfica para un sistema de 2×2?
- **b)** Dado el sistema
  $$4x_1 + 2x_2 = 6 \qquad 2x_1 + 1.01\,x_2 = 3.01$$
  1. Calcule el determinante sin escalar y escalando las ecuaciones. ¿Qué concluye?
  2. Resuélvalo por eliminación de Gauss.
  3. Resuélvalo de nuevo cambiando $3.01$ por $3.02$. Interprete.
- **c)** Explique el pivoteo parcial. ¿Por qué reduce el error de redondeo? ¿Por qué casi no se usa el pivoteo completo?
- **d)** ¿Qué es el escalamiento? ¿Por qué se recomienda usarlo solo como criterio de pivoteo?
- **e)** Describa el método de Newton-Raphson para sistemas de ecuaciones no lineales. ¿Qué sistema lineal se resuelve en cada iteración? Mencione sus dos desventajas principales.
- **f)** Compare la eliminación de Gauss con el método de Gauss-Jordan. ¿Cuál se prefiere y por qué?
