# Simulacro — Recuperatorio Parcial 1 (Análisis Numérico 2026)

Mismos 4 tipos que `parcial-1.jpeg`, números distintos.
**Tiempo sugerido: 90 minutos, sin mirar apuntes.**
La resolución está en `simulacro-1-resuelto.md` — no abrirlo hasta terminar.

---

## 1)

Considere un sistema cuya entrada `x(t)` y salida `y(t)` satisfacen la ecuación
diferencial de primer orden:

    dy(t)/dt + 3 y(t) = x(t)

con `y(0⁻) = −1`. Para la entrada `x(t) = (4e^{2t} + e^{−t}) u(t)`, determine:

- **a)** La respuesta de entrada cero.
- **b)** La respuesta de estado cero.
- **c)** La respuesta total del sistema.
- **d)** Indique las componentes permanente y transitoria de la respuesta total.

---

## 2)

Un sistema tiene una respuesta al impulso dada por `h(t) = 2e^{−3t} u(t)`. Obtenga la
expresión analítica de la respuesta de estado cero del sistema utilizando el **método
gráfico de la convolución** cuando la entrada es el pulso:

    x(t) = u(t − 1) − u(t − 3)

Dibuje esquemáticamente e indique las regiones de superposición.

---

## 3)

Resuelva la siguiente ecuación diferencial empleando la transformada de Laplace:

    d²y(t)/dt² + 6 dy(t)/dt + 13 y(t) = δ(t)

Considere las siguientes condiciones: `y(0) = 1`, `dy/dt (0) = 0`.

---

## 4)

Responda brevemente las siguientes preguntas:

- **a)** ¿Qué significa que un sistema sea BIBO estable, y cómo se determina a partir
  de `H(s)`?
- **b)** ¿Por qué la respuesta de estado cero de un sistema puede calcularse como
  `x(t) * h(t)`? ¿Qué propiedades del sistema lo permiten?
- **c)** ¿Qué diferencia hay entre la respuesta natural y la respuesta forzada?
  ¿Coincide siempre esa separación con la de transitoria y permanente? Justifique.
