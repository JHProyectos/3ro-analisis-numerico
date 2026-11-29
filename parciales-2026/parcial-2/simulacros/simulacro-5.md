# Simulacro 5 — molde del parcial real

Mismo formato que el simulacro 4. Los casos nuevos: **$h[n]$ no causal**, **raíces
reales distintas**, **raíces complejas**, y un **pulso par** en Fourier (coeficientes
reales, no imaginarios).

**Tiempo sugerido: 90 minutos, sin apuntes.**
La resolución está en `simulacro-5-resuelto.md`.

---

## 1) Respuesta al impulso de tres sistemas en tiempo discreto

Dados los siguientes sistemas LTI en tiempo discreto, hallar para cada sistema $h[n]$:

- **a)** $y[n] = x[n+1] - x[n] + 4x[n-2]$
- **b)** $y[n] - y[n-1] + 0{,}24\,y[n-2] = x[n]$
- **c)** $y[n] + 0{,}81\,y[n-2] = x[n-1]$

---

## 2) Respuesta a una exponencial compleja

La respuesta al impulso de un sistema viene dada por $h(t) = 2e^{-3t}u(t)$. Determine la
respuesta del sistema a la señal de entrada $x(t) = 3e^{\,j4t}$, y exprésela en la forma
de la entrada amplificada y desfasada.

---

## 3) Serie de Fourier de un pulso periódico par

Considere la señal periódica $x(t)$ de período $T = 4$ definida en un período por

$$x(t) = \begin{cases} 1, & \lvert t\rvert < 1 \\[2pt] 0, & 1 < \lvert t\rvert < 2 \end{cases}$$

Determine:

- **a)** El período y la frecuencia angular.
- **b)** Los coeficientes $a_k$ para la serie exponencial de Fourier. Escríbalos en
  forma de **sinc**.
- **c)** Grafique $\lvert a_k\rvert$ vs $k$ y la fase $\theta_k$ vs $k$, desde $k=-5$
  hasta $k=5$.
- **d)** Escriba la representación de $x(t)$ mediante una sumatoria de cosenos hasta el
  quinto armónico, usando

$$x(t) = a_0 + 2\sum_{k=1}^{\infty}\lvert a_k\rvert\cos(k\omega_0 t + \theta_k)$$

---

## 4) Preguntas sobre métodos numéricos

Responda brevemente:

- **a)** Explique en qué consiste el **método de Heun** para resolver una EDO. ¿Qué
  significa que sea un método **predictor-corrector** y qué ventaja tiene sobre Euler?
- **b)** Explique en qué consiste el **escalamiento** de un sistema de ecuaciones. ¿Qué
  cosa del problema modifica y qué cosa no?
- **c)** El método de **Newton-Raphson para sistemas de ecuaciones no lineales** resuelve
  un sistema de ecuaciones en cada iteración. ¿Por qué ese sistema es **lineal** si el
  problema original no lo era?
