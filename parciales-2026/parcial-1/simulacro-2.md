# Simulacro — Recuperatorio Parcial 1 (Análisis Numérico 2026)

Mismos 4 tipos que `parcial-1.jpeg`, números distintos otra vez.
**Tiempo sugerido: 90 minutos, sin mirar apuntes.**
La resolución está en `simulacro-2-resuelto.md` — no abrirlo hasta terminar.

---

## 1)

Considere un sistema cuya entrada `x(t)` y salida `y(t)` satisfacen la ecuación
diferencial de primer orden:

    dy(t)/dt + 4 y(t) = x(t)

con `y(0⁻) = 3`. Para la entrada `x(t) = (3e^{t} − 2e^{−3t}) u(t)`, determine:

- **a)** La respuesta de entrada cero.
- **b)** La respuesta de estado cero.
- **c)** La respuesta total del sistema.
- **d)** Indique las componentes permanente y transitoria de la respuesta total.

---

## 2)

Un sistema tiene una respuesta al impulso dada por `h(t) = 3e^{−2t} u(t)`. Obtenga la
expresión analítica de la respuesta de estado cero del sistema utilizando el **método
gráfico de la convolución** cuando la entrada es el pulso:

    x(t) = u(t − 2) − u(t − 5)

Dibuje esquemáticamente e indique las regiones de superposición.

---

## 3)

Resuelva la siguiente ecuación diferencial empleando la transformada de Laplace:

    d²y(t)/dt² + 2 dy(t)/dt + 5 y(t) = δ(t)

Considere las siguientes condiciones: `y(0) = 2`, `dy/dt (0) = 1`.

---

## 4)

Responda brevemente las siguientes preguntas:

- **a)** ¿Qué es la función de transferencia `H(s)` de un sistema LTI y cómo se obtiene
  a partir de la ecuación diferencial que describe al sistema?
- **b)** ¿Qué relación hay entre los polos de `H(s)` y la estabilidad BIBO del sistema?
- **c)** ¿Por qué la respuesta de entrada cero se calcula resolviendo la ecuación
  homogénea, y no con `Y(s) = H(s)X(s)`?
