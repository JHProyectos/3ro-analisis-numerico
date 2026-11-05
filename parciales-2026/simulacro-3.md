# Simulacro 3 — Recuperatorio Parcial 1 (Análisis Numérico 2026)

Mismos 4 tipos que `parcial-1.jpeg`, números nuevos.
**Tiempo sugerido: 90 minutos, sin mirar apuntes.**
La resolución está en `simulacro-3-resuelto.md` — no abrirlo hasta terminar.

---

## 1)

Considere un sistema cuya entrada $x(t)$ y salida $y(t)$ satisfacen la ecuación
diferencial de primer orden:

$$
\frac{dy(t)}{dt} + 2y(t) = x(t)
$$

con $y(0^{-}) = 0$. Para la entrada $x(t) = \left(2e^{-2t} + 3e^{t}\right)u(t)$,
determine:

- **a)** La respuesta de entrada cero.
- **b)** La respuesta de estado cero.
- **c)** La respuesta total del sistema.
- **d)** Indique las componentes permanente y transitoria de la respuesta total.

---

## 2)

Un sistema tiene una respuesta al impulso dada por $h(t) = 4e^{-t}u(t)$. Obtenga la
expresión analítica de la respuesta de estado cero del sistema utilizando el **método
gráfico de la convolución** cuando la entrada es el pulso:

$$
x(t) = u(t-1) - u(t-4)
$$

Dibuje esquemáticamente e indique las regiones de superposición.

---

## 3)

Resuelva la siguiente ecuación diferencial empleando la transformada de Laplace:

$$
\frac{d^{2}y(t)}{dt^{2}} + 5\frac{dy(t)}{dt} + 6y(t) = \delta(t)
$$

Considere las siguientes condiciones: $y(0) = 1$, $\dfrac{dy}{dt}(0) = -1$.

---

## 4)

Responda brevemente las siguientes preguntas:

- **a)** ¿Qué es la ecuación característica de un sistema y qué relación tiene con los
  polos de $H(s)$?
- **b)** Si las condiciones iniciales son nulas, ¿qué ocurre con la respuesta de entrada
  cero y con la respuesta total?
- **c)** ¿Por qué aparece un término de la forma $t\,e^{-at}$ en la salida cuando la
  entrada contiene la misma exponencial que el modo natural del sistema?
