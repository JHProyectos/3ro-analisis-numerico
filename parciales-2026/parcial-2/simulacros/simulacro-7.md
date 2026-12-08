# Simulacro 7 — molde del parcial real

Mismo formato que los simulacros 4, 5 y 6: **cuatro ejercicios**, resultados directos,
sin justificaciones de límites de sumatoria ni análisis de estabilidad.

Los casos nuevos, que no aparecen en ningún otro simulacro: un **acumulador** (polo justo
sobre la circunferencia unitaria), **raíces reales de signo opuesto**, una entrada de
**frecuencia negativa**, y en Fourier un pulso de **ciclo de trabajo un cuarto**, que no
es par ni impar y cuya fase no vale ni cero ni $\pm\pi/2$.

**Tiempo sugerido: 90 minutos, sin apuntes.**
La resolución está en `simulacro-7-resuelto.md`.

---

## 1) Respuesta al impulso de tres sistemas en tiempo discreto

Dados los siguientes sistemas LTI en tiempo discreto, hallar para cada sistema $h[n]$:

- **a)** $y[n] = x[n] - 2x[n-2] + x[n-5]$
- **b)** $y[n] - y[n-1] = x[n]$
- **c)** $y[n] + 0{,}6\,y[n-1] - 0{,}16\,y[n-2] = x[n]$

---

## 2) Respuesta a una exponencial compleja

La respuesta al impulso de un sistema viene dada por $h(t) = 4e^{-3t}u(t)$. Determine la
respuesta del sistema a la señal de entrada $x(t) = 2e^{\,-j3t}$, y exprésela en la forma
de la entrada amplificada y desfasada.

---

## 3) Serie de Fourier de un pulso con ciclo de trabajo un cuarto

Considere la señal periódica $x(t)$ de período $T = 4$ definida en un período por

$$x(t) = \begin{cases} 2, & 0 < t < 1 \\[2pt] 0, & 1 < t < 4 \end{cases}$$

Determine:

- **a)** El período y la frecuencia angular.
- **b)** Los coeficientes $a_k$ para la serie exponencial de Fourier. Escríbalos como un
  número real multiplicado por una exponencial compleja.
- **c)** Grafique $\lvert a_k\rvert$ vs $k$ y la fase $\theta_k$ vs $k$, desde $k = -5$
  hasta $k = 5$.
- **d)** Escriba la representación de $x(t)$ mediante una sumatoria de cosenos hasta el
  quinto armónico, usando

$$x(t) = a_0 + 2\sum_{k=1}^{\infty}\lvert a_k\rvert\cos(k\omega_0 t + \theta_k)$$

---

## 4) Preguntas sobre métodos numéricos

Responda brevemente:

- **a)** En el método de **Euler**, el tamaño del paso no decide solamente la exactitud:
  también decide la **estabilidad**. Explique por qué y escriba la condición que debe
  cumplir el paso.
- **b)** ¿En qué caso la **eliminación de Gauss** se detiene por una **división entre
  cero**? ¿Cómo lo resuelve el **pivoteo parcial**?
- **c)** ¿Qué es una **ecuación rígida**? ¿Por qué obliga a usar métodos **implícitos**?
