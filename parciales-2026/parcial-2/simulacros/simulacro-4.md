# Simulacro 4 — molde del parcial real

**Estructura calcada del Parcial 2 del 25/11/2026** (`../parcial-tomado/parcial-2-2026.jpeg`): cuatro
ejercicios, no cinco. A diferencia de los simulacros 1 a 3, acá no se piden
justificaciones ni análisis de estabilidad: se piden **resultados**.

**Tiempo sugerido: 90 minutos, sin apuntes.**
La resolución está en `simulacro-4-resuelto.md`.

---

## 1) Respuesta al impulso de tres sistemas en tiempo discreto

Dados los siguientes sistemas LTI en tiempo discreto, hallar para cada sistema $h[n]$:

- **a)** $y[n] = 3x[n] + x[n-1] - 2x[n-4]$
- **b)** $y[n] - 0{,}25\,y[n-1] = x[n] - 2x[n-1]$
- **c)** $y[n] + 0{,}2\,y[n-1] = 5x[n] + x[n-1]$

---

## 2) Respuesta a una exponencial compleja

La respuesta al impulso de un sistema viene dada por $h(t) = 3e^{-2t}u(t)$. Determine la
respuesta del sistema a la señal de entrada $x(t) = 2e^{\,j2t}$, y exprésela en la forma
de la entrada amplificada y desfasada.

---

## 3) Serie de Fourier de una señal cuadrada

Considere la señal periódica $x(t)$ de período $T = 2\pi$ definida en un período por

$$x(t) = \begin{cases} 1, & 0 < t < \pi \\[2pt] -1, & \pi < t < 2\pi \end{cases}$$

Determine:

- **a)** El período y la frecuencia angular.
- **b)** Los coeficientes $a_k$ para la serie exponencial de Fourier.
- **c)** Grafique $\lvert a_k\rvert$ vs $k$ y la fase $\theta_k$ vs $k$, desde $k = -5$
  hasta $k = 5$.
- **d)** Escriba la representación de $x(t)$ mediante una sumatoria de cosenos hasta el
  quinto armónico. Recuerde que

$$x(t) = a_0 + 2\sum_{k=1}^{\infty}\lvert a_k\rvert\cos(k\omega_0 t + \theta_k)$$

---

## 4) Preguntas sobre métodos numéricos

Responda brevemente:

- **a)** Explique en qué consiste el **método de Euler** para resolver una ecuación
  diferencial ordinaria. Escriba su fórmula y diga cuál es su principal limitación.
- **b)** ¿Qué es un **sistema mal condicionado**? ¿Cómo se relaciona con el valor del
  determinante y por qué el determinante solo no alcanza para detectarlo?
- **c)** ¿Cuántas operaciones requiere aproximadamente el método de **Gauss-Jordan**
  comparado con la eliminación de Gauss? ¿Cuál conviene usar y por qué?
