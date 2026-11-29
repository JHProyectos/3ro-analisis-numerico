# Simulacro 6 — molde del parcial real

Mismo formato que los simulacros 4 y 5. Los casos nuevos: **promedio móvil**, **raíz
doble** en tiempo discreto, y una señal **continua** en Fourier (sin saltos), cuyo
espectro decae como $1/k^2$ en vez de $1/k$.

**Tiempo sugerido: 90 minutos, sin apuntes.**
La resolución está en `simulacro-6-resuelto.md`.

---

## 1) Respuesta al impulso de tres sistemas en tiempo discreto

Dados los siguientes sistemas LTI en tiempo discreto, hallar para cada sistema $h[n]$:

- **a)** $y[n] = x[n] + x[n-1] + x[n-2] + x[n-3]$
- **b)** $y[n] - 0{,}8\,y[n-1] = 3x[n]$
- **c)** $y[n] - y[n-1] + 0{,}25\,y[n-2] = x[n-1]$

---

## 2) Respuesta a una exponencial compleja

La respuesta al impulso de un sistema viene dada por $h(t) = 6e^{-t}u(t)$. Determine la
respuesta del sistema a la señal de entrada $x(t) = 2e^{\,j\sqrt{3}\,t}$, y exprésela en
la forma de la entrada amplificada y desfasada.

---

## 3) Serie de Fourier de una señal triangular

Considere la señal periódica $x(t)$ de período $T = 2$ definida en un período por

$$x(t) = \lvert t\rvert, \qquad -1 < t < 1$$

Determine:

- **a)** El período y la frecuencia angular.
- **b)** Los coeficientes $a_k$ para la serie exponencial de Fourier.
- **c)** Grafique $\lvert a_k\rvert$ vs $k$ y la fase $\theta_k$ vs $k$, desde $k=-5$
  hasta $k=5$. Compare la **velocidad de decaimiento** con la de una señal con saltos.
- **d)** Escriba la representación de $x(t)$ mediante una sumatoria de cosenos hasta el
  quinto armónico, usando

$$x(t) = a_0 + 2\sum_{k=1}^{\infty}\lvert a_k\rvert\cos(k\omega_0 t + \theta_k)$$

---

## 4) Preguntas sobre métodos numéricos

Responda brevemente:

- **a)** Explique en qué consiste el método de **Runge-Kutta de cuarto orden** y por qué
  es el más usado en la práctica.
- **b)** ¿Cómo se calcula el **determinante** de una matriz aprovechando la eliminación
  de Gauss? Escriba la fórmula y explique de dónde sale cada factor.
- **c)** ¿Cuál es la diferencia entre un método de **un paso** y uno de **pasos
  múltiples** para resolver EDO? Dé un ejemplo de cada uno.
