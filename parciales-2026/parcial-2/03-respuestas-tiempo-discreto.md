# Punto 3 — Entrada cero, estado cero y estabilidad en tiempo discreto

[TOC]

**Libro:** Mata Hernández, secciones 5.5 y 5.6 (pp. 188–205 del libro, 195–212 del PDF).

**Mitad:** Señales. Entra como **práctica**. Es el tipo 1 del Parcial 1 (entrada cero, estado cero, total), traducido a discreto.

**Prerrequisitos:** punto 1 (iteración) y punto 2 (convolución y serie geométrica).

## 1. La idea: es el capítulo 3, pero con sumas

Todo lo que hiciste en el Parcial 1 con ecuaciones diferenciales tiene su versión discreta, con la misma lógica:

| | Continuo (caps. 3–4) | Discreto (cap. 5) |
|---|---|---|
| Respuesta total | $y = y_{zi} + y_{zs}$ | $y[n] = y_{zi}[n] + y_{zs}[n]$, Ec. (5.26) |
| Se supone que $y_{zi}$ es… | $e^{st}$ | $z^n$ |
| Ecuación característica en… | $s$ | $z$ |
| Modo natural | $C\,e^{s_1 t}$ | $C\,(z_1)^n$ |
| $y_{zs}$ por… | integral de convolución | suma de convolución |
| Condiciones iniciales | $y(0^-)$, $y'(0^-)$ | $y[-1]$, $y[-2]$ |
| Estable si… | $\mathrm{Re}(s_i) < 0$ | $\lvert z_i \rvert < 1$ |

**Ojo con la última fila:** el criterio de estabilidad **cambia**. Es la confusión más común del tema (sección 6).

## 2. Respuesta de entrada cero $y_{zi}[n]$

Es lo que hace el sistema **sin entrada**, solo por sus condiciones iniciales. Satisface la ecuación **homogénea** (lado derecho igual a 0), Ec. (5.27).

### Paso a paso

1. **Ecuación característica.** Se supone $y_{zi}[n] = z^n$ y se reemplaza. Atajo: cada $y[n-k]$ se cambia por $z^{N-k}$, donde $N$ es el orden.

   $$y[n] + a_1 y[n-1] + a_2 y[n-2] = \ldots \;\Longrightarrow\; z^2 + a_1 z + a_2 = 0$$

   El libro llama a sus raíces **valores característicos**, Ec. (5.29).

2. **Forma de la solución**, según las raíces:

   | Raíces | $y_{zi}[n]$ | Ec. |
   |---|---|---|
   | distintas $z_1, z_2$ | $C_1 (z_1)^n + C_2 (z_2)^n$ | (5.30) |
   | doble $z_1 = z_2$ | $(C_1\,n + C_2)(z_1)^n$ | (5.31) |
   | complejas $z = r\,e^{\pm j\theta}$ | $r^n\left(A\cos\theta n + B\sin\theta n\right)$ | — |

   La fila de las complejas no está escrita así en el libro, pero sale de la (5.30) con Euler, igual que en continuo.

3. **Constantes.** Se imponen las condiciones iniciales $y[-1]$, $y[-2]$, …

   Como $y_{zs}[n] = 0$ para $n < 0$ (el sistema arranca en reposo y la entrada empieza en $n = 0$), **toda la condición inicial le toca a $y_{zi}$**:

   $$y_{zi}[-1] = y[-1], \qquad y_{zi}[-2] = y[-2]$$

   Es la misma regla que en continuo con $y(0^-)$. El libro las impone sobre la respuesta total (Ejemplo 5.13), que da lo mismo por esta razón.

### Ejemplo 1 — Cerrar el Ejemplo A del punto 1

> $y[n] - 0.5\,y[n-1] = x[n]$, $x[n] = u[n]$, $y[-1] = 4$. Hallar $y_{zi}$, $y_{zs}$ y la total.

**Paso 1 — Ecuación característica.** $z - 0.5 = 0 \Rightarrow z_1 = 0.5$.

**Paso 2 — Forma.** $y_{zi}[n] = C\,(0.5)^n$.

**Paso 3 — Constante.** $y_{zi}[-1] = C\,(0.5)^{-1} = 2C = 4 \Rightarrow C = 2$.

$$y_{zi}[n] = 2\,(0.5)^n$$

**Paso 4 — Estado cero.** Ya se hizo por convolución en el punto 2 (sección 4, método 4): $y_{zs}[n] = (2 - 0.5^n)\,u[n]$.

**Paso 5 — Total.**

$$y[n] = 2\,(0.5)^n + 2 - (0.5)^n = 2 + (0.5)^n, \quad n \ge 0$$

**Chequeo:** da $3, 2.5, 2.25, 2.125$, exactamente lo que dio la iteración del punto 1. ✔

## 3. Respuesta al impulso $h[n]$ en forma cerrada

En el punto 2, $h[n]$ salía iterando y **adivinando el patrón**. Acá sale sin adivinar.

### Método práctico (recomendado)

La idea: después del impulso, la entrada vale 0, así que $h[n]$ evoluciona **libre**, con los mismos modos que $y_{zi}$. Solo cambian las constantes.

1. **Forma:** la misma que $y_{zi}$, con otras constantes. Por ejemplo, $h[n] = A(z_1)^n + B(z_2)^n$.
2. **Iterar** con $x[n] = \delta[n]$ y reposo, para sacar tantos valores como el orden $N$: $h[0]$, $h[1]$, …
3. **Ajustar** las constantes con esos valores.
4. Multiplicar por $u[n]$.

> **Cuidado** si la entrada tiene más retardos que la salida (en $x[n-M]$ con $M \ge N$): los primeros valores de $h$ no siguen la forma general y van aparte, como deltas. En los ejercicios típicos ($M < N$) no pasa.

### Ejemplo 2 — Cerrar el Ejemplo B del punto 1 (raíz doble)

> $y[n] - y[n-1] + 0.25\,y[n-2] = x[n-1]$. Hallar $h[n]$ en forma cerrada.

En el punto 1, iterando, salió $h = 0, 1, 1, 0.75, 0.5, 0.3125, \ldots$

**Paso 1 — Ecuación característica.**

$$z^2 - z + 0.25 = 0 \;\Longrightarrow\; (z - 0.5)^2 = 0 \;\Longrightarrow\; z_1 = z_2 = 0.5$$

**Paso 2 — Forma (raíz doble).** $h[n] = (A\,n + B)(0.5)^n$.

**Paso 3 — Valores iterados.** Del punto 1: $h[0] = 0$ y $h[1] = 1$.

**Paso 4 — Ajustar.**

- $h[0] = B = 0$
- $h[1] = (A + 0)(0.5) = 1 \Rightarrow A = 2$

$$h[n] = 2n\,(0.5)^n\,u[n]$$

**Chequeo:** $h[3] = 6 \cdot 0.125 = 0.75$ ✔ y $h[5] = 10/32 = 0.3125$ ✔. Coincide con la iteración del punto 1.

### El método del libro (por si lo piden "como el libro")

El libro usa un camino más largo, con la ecuación escrita **con adelantos**, $\sum a_m y[n+m] = \sum b_m x[n+m]$:

1. Escribir $y_{zi}[n]$ con constantes $D_m$.
2. Imponer las condiciones (5.35): $y_{zi}[0] = \cdots = y_{zi}[N-2] = 0$ e $y_{zi}[N-1] = 1/a_N$.
3. Armar $h_f[n] = y_{zi}[n-1]\,u[n-1]$, Ec. (5.34): es la respuesta a la excitación $x_f[n] = \delta[n]$.
4. Sacar $h[n] = \sum_m b_m\,h_f[n+m]$, Ec. (5.41).

En el Ejemplo 5.10, con $z^2 + 3z + 2 = 0$ ($z_1 = -1$, $z_2 = -2$), sale $D_1 = 1$, $D_2 = -1$ y $h_f[n] = \left[(-1)^{n-1} - (-2)^{n-1}\right]u[n-1]$. En el 5.11, con $x_f[n] = x[n+2] + x[n+1]$, queda $h[n] = h_f[n+2] + h_f[n+1] = (-2)^n\,u[n]$.

Da lo mismo que iterar (Ejemplo 5.6, punto 2). **Usá el práctico**, salvo que te pidan este explícitamente.

## 4. Ejemplo completo de 2º orden

> $y[n] - 0.25\,y[n-2] = x[n]$, con $x[n] = u[n]$, $y[-1] = 0$, $y[-2] = 8$. Hallar $y_{zi}$, $h$, $y_{zs}$, la total, y separar transitoria y permanente.

**Paso 1 — Ecuación característica.**

$$z^2 - 0.25 = 0 \;\Longrightarrow\; z_1 = 0.5,\quad z_2 = -0.5$$

**Paso 2 — Entrada cero.** $y_{zi}[n] = C_1(0.5)^n + C_2(-0.5)^n$. Usando $(0.5)^{-1} = 2$ y $(0.5)^{-2} = 4$:

- $y_{zi}[-1] = 2C_1 - 2C_2 = 0$
- $y_{zi}[-2] = 4C_1 + 4C_2 = 8$

De la primera, $C_1 = C_2$; en la segunda, $8C_1 = 8$. Entonces $C_1 = C_2 = 1$:

$$y_{zi}[n] = (0.5)^n + (-0.5)^n$$

**Paso 3 — Respuesta al impulso.** Forma $h[n] = A(0.5)^n + B(-0.5)^n$. Iterando $h[n] = 0.25\,h[n-2] + \delta[n]$ en reposo: $h[0] = 1$, $h[1] = 0$.

- $A + B = 1$
- $0.5A - 0.5B = 0 \Rightarrow A = B$

Entonces $A = B = 0.5$:

$$h[n] = 0.5\left[(0.5)^n + (-0.5)^n\right]u[n]$$

**Paso 4 — Estado cero.** Con $x[n] = u[n]$, la convolución es la suma acumulada de $h$: $y_{zs}[n] = \sum_{m=0}^{n} h[m]$. Por serie geométrica:

$$\sum_{m=0}^{n} (0.5)^m = \frac{1 - 0.5^{n+1}}{0.5} = 2 - (0.5)^n$$

$$\sum_{m=0}^{n} (-0.5)^m = \frac{1 - (-0.5)^{n+1}}{1.5} = \frac{2}{3} + \frac{1}{3}(-0.5)^n$$

Sumando y multiplicando por $0.5$:

$$y_{zs}[n] = \left[\frac{4}{3} - 0.5\,(0.5)^n + \frac{1}{6}(-0.5)^n\right]u[n]$$

**Chequeo de $y_{zs}$:** $y_{zs}[0] = \frac{4}{3} - \frac{1}{2} + \frac{1}{6} = 1$, que es $x[0]\,h[0]$. ✔

**Paso 5 — Total.** Agrupando los modos:

$$y[n] = \frac{4}{3} + 0.5\,(0.5)^n + \frac{7}{6}(-0.5)^n, \quad n \ge 0$$

**Paso 6 — Chequeo contra la iteración.** De $y[n] = 0.25\,y[n-2] + 1$:

| $n$ | iteración | fórmula | |
|---|---|---|---|
| 0 | $0.25 \cdot 8 + 1 = 3$ | $\frac{4}{3} + \frac{1}{2} + \frac{7}{6} = 3$ | ✔ |
| 1 | $0.25 \cdot 0 + 1 = 1$ | $\frac{4}{3} + \frac{1}{4} - \frac{7}{12} = 1$ | ✔ |
| 2 | $0.25 \cdot 3 + 1 = 1.75$ | $\frac{4}{3} + \frac{1}{8} + \frac{7}{24} = 1.75$ | ✔ |

**Paso 7 — Transitoria y permanente.** Con la definición del libro (lo que tiende a 0 y lo que no):

- **Permanente:** $\dfrac{4}{3}$
- **Transitoria:** $0.5\,(0.5)^n + \dfrac{7}{6}(-0.5)^n$, que tiende a 0 porque $\lvert \pm 0.5 \rvert < 1$.

**Chequeo de la permanente:** si $y$ se estabiliza en $y_\infty$, entonces $y_\infty - 0.25\,y_\infty = 1$, que da $y_\infty = 4/3$. ✔

Igual que en continuo, este corte (transitoria / permanente) **no coincide** con el de entrada cero / estado cero: $y_{zs}$ tiene parte transitoria y parte permanente.

## 5. El ejemplo largo del libro (5.13)

El Ejemplo 5.13 hace lo mismo con una raíz doble y entrada rampa:

$$y[n+2] + 4y[n+1] + 4y[n] = x[n+2] - x[n+1], \quad x[n] = n\,u[n], \quad y[-2] = -1,\; y[-1] = 1$$

- Ecuación característica: $(z + 2)^2 = 0$, raíz doble $z = -2$, así que $y_{zi}[n] = C_1\,n(-2)^n + C_2(-2)^n$.
- Respuesta al impulso, Ec. (5.52): $h[n] = \frac{(-2)^n}{2}(3n + 2)\,u[n]$.
- Constantes: $C_1 = 2$, $C_2 = 0$.
- Primeros valores de la total: $0, -3, 13, -39, 105, -263$.

Sirve para ver el procedimiento completo, pero los números crecen porque $\lvert -2 \rvert > 1$: **el sistema es inestable**.

## 6. Estabilidad (5.6)

### Definición (BIBO)

Un sistema es estable si **toda entrada acotada produce una salida acotada**: si $\lvert x[n] \rvert < \infty$ para todo $n$, entonces $\lvert y[n] \rvert < \infty$ para todo $n$.

### Los tres criterios equivalentes del libro

1. **Por $h[n]$ — condición necesaria y suficiente, Ec. (5.57):** que sea **absolutamente sumable**,

   $$\sum_{k} \lvert h[k] \rvert < \infty$$

2. **Por las raíces:** todas las raíces de la ecuación característica cumplen $\lvert z_i \rvert < 1$, es decir, están **dentro del círculo unitario**.

3. **Por el comportamiento:** $h[n] \to 0$ cuando $n \to \infty$.

Si alguna raíz tiene $\lvert z \rvert = 1$ (y ninguna es mayor), el libro aclara que algunos autores lo llaman **marginalmente estable**.

### Por qué $\lvert z \rvert < 1$ y no $\mathrm{Re} < 0$

El modo natural es $(z_1)^n$. Una potencia $z^n$ tiende a 0 **solo si $\lvert z \rvert < 1$**, sin importar el signo.

- $z = -0.5$: $(-0.5)^n$ alterna de signo, pero se achica → **estable**.
- $z = -2$: $(-2)^n$ es negativo de parte real, pero explota (Ejemplo 5.6) → **inestable**.

Por eso **el criterio de continuo no sirve acá**: "raíz negativa" no significa "estable".

En continuo, el modo era $e^{st}$, y $e^{st} \to 0$ cuando $\mathrm{Re}(s) < 0$. Las dos reglas son la misma idea: el semiplano izquierdo de $s$ se corresponde con el interior del círculo unitario de $z$.

### Ejemplo 5.15 del libro — el acumulador

> $y[n+1] - y[n] = x[n+1]$. ¿Es estable?

- **Por raíces:** $z - 1 = 0 \Rightarrow z = 1$. No cumple $\lvert z \rvert < 1$. Inestable (marginal, según algunos autores).
- **Por $h$:** $h[n] = u[n]$, y $\sum \lvert u[k] \rvert = 1 + 1 + 1 + \cdots$ diverge. Inestable.
- **Con una entrada acotada:** $x[n] = u[n]$ da $y_{zs}[n] = (n+1)\,u[n]$, que crece sin límite. Inestable.

Los tres criterios coinciden, como tiene que ser.

### Causalidad (pregunta típica junto con estabilidad)

Un sistema es **causal** si $h[n] = 0$ para $n < 0$: no responde antes de que llegue el impulso.

Causalidad y estabilidad son **independientes**: puede haber cualquier combinación de las dos.

## 7. Errores típicos

- **Usar $\mathrm{Re}(z) < 0$ como criterio de estabilidad.** En discreto es $\lvert z \rvert < 1$.
- Escribir la ecuación característica en $s$ o en $\lambda$. El libro usa **$z$**.
- Al imponer condiciones, olvidar que $(z)^{-1} = 1/z$: con $z = 0.5$, $(0.5)^{-1} = 2$, no $0.5$.
- Poner las condiciones iniciales en $y_{zs}$. Van **todas** en $y_{zi}$, porque $y_{zs}[n] = 0$ para $n < 0$.
- Con raíz doble, escribir $C_1 z^n + C_2 z^n$, que es un solo modo. Falta la $n$: $(C_1 n + C_2)\,z^n$.
- Para $h[n]$, ajustar las constantes con las condiciones iniciales del problema. $h$ siempre se calcula **en reposo**.
- Confundir transitoria / permanente con entrada cero / estado cero.

## 8. Ejercicios para practicar

1. $y[n] - 0.6\,y[n-1] = 0$ con $y[-1] = 5$. Hallar $y_{zi}[n]$.
2. Hallar $h[n]$ en forma cerrada para $y[n] - 0.3\,y[n-1] - 0.1\,y[n-2] = x[n]$.
3. Decidir si son estables:
   a) $y[n] - 1.2\,y[n-1] = x[n]$
   b) $y[n] + 0.25\,y[n-2] = x[n]$
   c) $y[n] - 2.5\,y[n-1] + y[n-2] = x[n]$
4. $y[n] - 0.5\,y[n-1] = x[n]$ con $x[n] = u[n]$ e $y[-1] = -2$. Hallar la respuesta total y verificar $y[0]$ y $y[1]$ iterando.
5. Problema 5.3 del libro. Para cada $h[n]$, decidir si el sistema es causal y si es estable:
   a) $(1/2)^n\,u[n]$
   b) $(0.99)^n\,u[n+3]$
   c) $(0.99)^n\,u[-n]$
   d) $4^n\,u[2-n]$

## 9. Respuestas

1. $z = 0.6$, $y_{zi}[n] = C(0.6)^n$. Con $y_{zi}[-1] = C/0.6 = 5$: $C = 3$. Queda $y_{zi}[n] = 3\,(0.6)^n$.
2. $z^2 - 0.3z - 0.1 = (z - 0.5)(z + 0.2) = 0$. Iterando en reposo: $h[0] = 1$, $h[1] = 0.3$. Con $A + B = 1$ y $0.5A - 0.2B = 0.3$ sale $A = 5/7$, $B = 2/7$:
   $h[n] = \left[\frac{5}{7}(0.5)^n + \frac{2}{7}(-0.2)^n\right]u[n]$.
   Chequeo: $h[2] = 0.3 \cdot 0.3 + 0.1 = 0.19$, y la fórmula da $\frac{1.25 + 0.08}{7} = 0.19$. ✔
3. a) $z = 1.2$ → **inestable**. b) $z^2 + 0.25 = 0 \Rightarrow z = \pm 0.5j$, $\lvert z \rvert = 0.5$ → **estable**. c) $z^2 - 2.5z + 1 = (z - 2)(z - 0.5)$ → la raíz $z = 2$ la hace **inestable**, aunque la otra esté adentro.
4. $y_{zi}$: $2C = -2 \Rightarrow C = -1$, así que $y_{zi}[n] = -(0.5)^n$. $y_{zs}[n] = 2 - (0.5)^n$ (punto 2). Total: $y[n] = 2 - 2(0.5)^n$. Iterando: $y[0] = 0.5(-2) + 1 = 0$ y $y[1] = 0.5 \cdot 0 + 1 = 1$; la fórmula da $2 - 2 = 0$ y $2 - 1 = 1$. ✔
5. a) Causal y estable ($\sum (1/2)^n = 2$). b) **No causal** (tiene muestras en $n = -3, -2, -1$) pero estable (la suma converge porque $0.99 < 1$). c) No causal e **inestable**: para $n \le 0$ queda $(0.99)^n = (1/0.99)^{\lvert n \rvert}$, que crece. d) No causal pero **estable**: para $n \le 2$, $4^n$ se achica hacia $n \to -\infty$ y la suma converge.

## Lo que sigue

**Punto 4: función propia y valor propio (7.1–7.2).** Cambiamos de capítulo: se vuelve a tiempo continuo, y aparece $H(j\omega_0)$, que es la $H(s)$ del Parcial 1 evaluada en $s = j\omega_0$.
