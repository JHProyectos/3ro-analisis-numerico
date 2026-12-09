# Recuperatorio del Parcial 2 de 2026 — resuelto

Enunciado original: `recuperatorioa-parcial-2.jpeg`. Tomado el 9/12/2026.

[TOC]

---

## Qué tan cerca estuvo el material

**Los cuatro ejercicios estaban cubiertos.** Esta vez no hubo nada fuera del alcance: fue
el mismo molde que el Parcial 2, con un solo cambio en el ejercicio 1.

| Ej. | Qué pedía | ¿Dónde estaba? |
|---|---|---|
| **1** — $y[n]$ desde los gráficos de $x[n]$ y $h[n]$, sin convolución | linealidad + invariancia: cada delta de la entrada produce una copia de $h$ | Hablado 02, sección 4 (el atajo de las deltas) y la parte "desde cero" de la suma de convolución |
| **2** — $h(t)=4e^{-3t}u(t)$, entrada $\frac12 e^{j4t}$ | función propia: salida amplificada y desfasada | Hablado 04. **Calcado** del Ej. 2 del Parcial 2 |
| **3** — diente de sierra desplazada, $b_k$, espectros, forma cosenoidal y trigonométrica | propiedad de desplazamiento + espectros + Ecs. (7.11) y (7.16) | Hablados 05 y 06. Misma señal que el Ej. 3 del Parcial 2 |
| **4** — teoría | mal condicionamiento · eliminación de Gauss · métodos para EDO | Hablados 07 y 08 |

**Lo nuevo respecto del Parcial 2:**

- **El Ej. 1 dio $h[n]$ dibujada** en vez de pedir sacarla de una ecuación en diferencias, y
  pidió la **salida**. Es la convolución, pero hecha "a la manera de la definición": partir
  la entrada en deltas y sumar ecos.
- **El Ej. 3 agregó la propiedad de desplazamiento en el tiempo**: no había que calcular
  ninguna integral, los $a_k$ venían dados.
- **El Ej. 3d usó la forma trigonométrica con resta** y $C_k = 2\operatorname{Im}\{b_k\}$, que
  es la convención "vía la fase" (Ecs. 7.12–7.13). Como la fórmula venía impresa, alcanzaba
  con seguirla. El hablado 05 tiene las dos convenciones en una tabla.
- **El Ej. 4 preguntó Chapra 9.3** (mal condicionamiento), que en el Parcial 2 no había caído.

---

## Ejercicio 1 — salida desde la definición de $h[n]$

> Dadas las gráficas de $x[n]$ y $h[n]$, determinar $y[n]$ aplicando la definición de
> $h[n]$ (sin usar la técnica de convolución).

**Paso 1 — leer los gráficos.**

- $x[n]$: vale $1$ en $n=2$, $-1$ en $n=4$ y $0$ en todo lo demás.
- $h[n]$: vale $1$ en $n=0,1,2,3$, $-1$ en $n=4,5$ y $0$ en todo lo demás.

**Paso 2 — escribir la entrada como suma de deltas** (propiedad de muestreo: cada muestra
es una delta corrida a su lugar, multiplicada por su valor):

$$x[n] = \delta[n-2] - \delta[n-4]$$

**Paso 3 — aplicar la definición de $h[n]$.** Por definición, $h[n]$ es la salida cuando la
entrada es $\delta[n]$ con el sistema en reposo. Si el sistema es lineal e invariante:

- **Invariancia:** si la entrada es $\delta[n-k]$, la salida es $h[n-k]$ (el eco sale
  corrido lo mismo que el golpe).
- **Linealidad:** si la entrada se multiplica por un número, la salida también; y la
  salida de una suma es la suma de las salidas.

Entonces:

$$\delta[n-2] \ \to\ h[n-2] \qquad\qquad -\delta[n-4] \ \to\ -h[n-4]$$

$$y[n] = h[n-2] - h[n-4]$$

**Paso 4 — sumar muestra por muestra.** $h[n-2]$ es $h$ corrida 2 lugares (ocupa de
$n=2$ a $n=7$); $h[n-4]$ es $h$ corrida 4 lugares (ocupa de $n=4$ a $n=9$).

| $n$ | $h[n-2]$ | $h[n-4]$ | $y[n] = h[n-2] - h[n-4]$ |
|---|---|---|---|
| 0, 1 | $0$ | $0$ | $0$ |
| 2 | $1$ | $0$ | $\mathbf{1}$ |
| 3 | $1$ | $0$ | $\mathbf{1}$ |
| 4 | $1$ | $1$ | $\mathbf{0}$ |
| 5 | $1$ | $1$ | $\mathbf{0}$ |
| 6 | $-1$ | $1$ | $\mathbf{-2}$ |
| 7 | $-1$ | $1$ | $\mathbf{-2}$ |
| 8 | $0$ | $-1$ | $\mathbf{1}$ |
| 9 | $0$ | $-1$ | $\mathbf{1}$ |
| 10 en adelante | $0$ | $0$ | $0$ |

$$\boxed{\,y[n] = \delta[n-2] + \delta[n-3] - 2\,\delta[n-6] - 2\,\delta[n-7] + \delta[n-8] + \delta[n-9]\,}$$

**Chequeos:**

- **Extremos:** $x$ ocupa de $2$ a $4$ y $h$ de $0$ a $5$, así que $y$ tiene que ocupar de
  $2+0=2$ a $4+5=9$ ✓.
- **Sumas:** la suma de $y$ es $1+1-2-2+1+1 = 0$, y tiene que ser (suma de $x$)·(suma de
  $h$) $= 0 \cdot 2 = 0$ ✓.

> **Qué significa "sin usar la técnica de convolución".** Que no hay que armar la
> sumatoria $\sum x[m]\,h[n-m]$ ni reflejar y desplazar. El resultado es el mismo que daría
> la convolución, pero se llega razonando con la **definición** de $h[n]$ y las dos
> propiedades. Conviene escribir las dos propiedades en la hoja: es lo que el enunciado
> quiere ver.

---

## Ejercicio 2 — salida amplificada y desfasada

> $h(t) = 4e^{-3t}u(t)$. Determinar la respuesta a $x(t) = \frac12 e^{j4t}$, expresada como
> la entrada amplificada y desfasada.

**Paso 1 — la función de transferencia.** La exponencial compleja es función propia de los
sistemas LTI: sale la misma exponencial, multiplicada por $H(s)$ evaluada en $s=j4$.

$$H(s) = \int_0^{\infty} 4e^{-3t}e^{-st}\,dt = \frac{4}{s+3}$$

**Paso 2 — evaluar en $s = j4$.**

$$H(j4) = \frac{4}{3 + j4}$$

$$\lvert H(j4)\rvert = \frac{4}{\sqrt{3^2+4^2}} = \frac{4}{5} = 0{,}8$$

$$\angle H(j4) = 0 - \arctan\frac{4}{3} = -0{,}9273 \text{ rad} = -53{,}13°$$

**Paso 3 — la salida.** Magnitud multiplica, fase suma:

$$y(t) = H(j4)\,x(t) = 0{,}8\,e^{-j0{,}9273}\cdot\frac12 e^{j4t}$$

$$\boxed{\,y(t) = 0{,}4\,e^{\,j(4t - 0{,}9273)}\,}$$

La entrada sale **multiplicada por $0{,}8$** (atenuada: amplitud de $0{,}5$ a $0{,}4$) y
**desfasada $-53{,}13°$** (atrasada).

**Chequeo:** $H(0) = \frac43$ tiene que coincidir con el área de $h$:
$\int_0^\infty 4e^{-3t}dt = \frac43$ ✓.

---

## Ejercicio 3 — la diente de sierra desplazada

> $x(t)$ periódica con $\tau = 2\pi$, $a_0 = \pi$, $a_k = \frac{j}{k}$ para $k\ne0$.
> Señal desplazada $x_1(t) = x(t - \tau/2)$.

**Datos que salen del enunciado:** $\omega_0 = \frac{2\pi}{\tau} = 1$ y el corrimiento es
$t_0 = \frac{\tau}{2} = \pi$.

### a) Los coeficientes $b_k$ y los espectros

**Procedimiento: propiedad de desplazamiento en el tiempo.** Si $x(t)$ tiene coeficientes
$a_k$, entonces $x(t-t_0)$ tiene coeficientes

$$b_k = a_k\,e^{-jk\omega_0 t_0}$$

**Justificación.** Se escribe la serie de $x$ y se reemplaza $t$ por $t - t_0$:

$$x(t-t_0) = \sum_k a_k\,e^{jk\omega_0(t-t_0)} = \sum_k \underbrace{\left(a_k\,e^{-jk\omega_0 t_0}\right)}_{b_k} e^{jk\omega_0 t}$$

Lo que queda adelante de cada $e^{jk\omega_0 t}$ es el nuevo coeficiente. Desplazar no
cambia **la magnitud** (la exponencial tiene módulo 1), solo agrega **fase**.

**Aplicado acá:** $e^{-jk\cdot1\cdot\pi} = (-1)^k$, entonces:

$$b_0 = a_0 = \pi \qquad\qquad b_k = \frac{j\,(-1)^k}{k}, \quad k \ne 0$$

$b_0$ no cambia porque desplazar no cambia el valor medio.

**Tabla de $k=-5$ a $k=5$:**

| $k$ | $b_k$ | $\lvert b_k\rvert$ | $\theta_k$ |
|---|---|---|---|
| $-5$ | $j/5$ | $0{,}2$ | $+\pi/2$ |
| $-4$ | $-j/4$ | $0{,}25$ | $-\pi/2$ |
| $-3$ | $j/3$ | $0{,}333$ | $+\pi/2$ |
| $-2$ | $-j/2$ | $0{,}5$ | $-\pi/2$ |
| $-1$ | $j$ | $1$ | $+\pi/2$ |
| $0$ | $\pi$ | $\pi$ | $0$ |
| $1$ | $-j$ | $1$ | $-\pi/2$ |
| $2$ | $j/2$ | $0{,}5$ | $+\pi/2$ |
| $3$ | $-j/3$ | $0{,}333$ | $-\pi/2$ |
| $4$ | $j/4$ | $0{,}25$ | $+\pi/2$ |
| $5$ | $-j/5$ | $0{,}2$ | $-\pi/2$ |

Cómo sale la fase: un imaginario puro positivo ($+j$ por algo positivo) está a $+\pi/2$; uno
negativo, a $-\pi/2$. Para $k>0$: $\theta_k = (-1)^k\,\frac{\pi}{2}$.

**Controles:** la magnitud es **par** ($\lvert b_{-k}\rvert = \lvert b_k\rvert$) y la fase
**impar** ($\theta_{-k} = -\theta_k$), como corresponde a una señal real ✓. Las magnitudes
son las mismas que las de $a_k$ ($1/\lvert k\rvert$): el desplazamiento no las tocó ✓.

```grafico
tipo: barras
titulo: Espectro de magnitud de b_k
min: 0

k, magnitud
-5, 0.2
-4, 0.25
-3, 0.333
-2, 0.5
-1, 1
0, 3.1416
1, 1
2, 0.5
3, 0.333
4, 0.25
5, 0.2
```

```grafico
tipo: barras
titulo: Espectro de fase de b_k
unidad: rad

k, fase
-5, 1.5708
-4, -1.5708
-3, 1.5708
-2, -1.5708
-1, 1.5708
0, 0
1, -1.5708
2, 1.5708
3, -1.5708
4, 1.5708
5, -1.5708
```

En la hoja se dibujan como **líneas verticales** (rayas) en cada $k$ entero: el espectro
es discreto. La fase va alternando $-\pi/2$, $+\pi/2$ del lado positivo y al revés del
negativo.

### b) Forma cosenoidal, cinco armónicos

$$x_1(t) \cong b_0 + 2\sum_{k=1}^{5}\lvert b_k\rvert\cos(k\omega_0 t + \theta_k)$$

Con $b_0 = \pi$, $\omega_0 = 1$, $\lvert b_k\rvert = 1/k$ y la fase de la tabla:

$$x_1(t) \cong \pi + 2\cos\!\left(t - \tfrac{\pi}{2}\right) + \cos\!\left(2t + \tfrac{\pi}{2}\right) + \tfrac23\cos\!\left(3t - \tfrac{\pi}{2}\right) + \tfrac12\cos\!\left(4t + \tfrac{\pi}{2}\right) + \tfrac25\cos\!\left(5t - \tfrac{\pi}{2}\right)$$

(El coeficiente de cada coseno es $2\lvert b_k\rvert = 2/k$.)

### c) Coeficientes de la serie trigonométrica

Con la definición del enunciado, $B_k = 2\operatorname{Re}\{b_k\}$ y
$C_k = 2\operatorname{Im}\{b_k\}$. Como todos los $b_k$ ($k \ne 0$) son imaginarios puros:

$$B_k = 0 \qquad\qquad C_k = 2\cdot\frac{(-1)^k}{k}$$

| $k$ | $B_k$ | $C_k$ |
|---|---|---|
| 1 | $0$ | $-2$ |
| 2 | $0$ | $1$ |
| 3 | $0$ | $-2/3$ |
| 4 | $0$ | $1/2$ |
| 5 | $0$ | $-2/5$ |

Y el término constante sigue siendo $b_0 = \pi$.

### d) Forma trigonométrica y comparación

$$x_1(t) \cong b_0 + \sum_{k=1}^{5}\left[B_k\cos(kt) - C_k\sin(kt)\right]$$

Como $B_k = 0$, queda solo $-C_k\sin(kt)$:

$$\boxed{\,x_1(t) \cong \pi + 2\sin t - \sin 2t + \tfrac23\sin 3t - \tfrac12\sin 4t + \tfrac25\sin 5t\,}$$

**Demostración de que b) y d) son iguales.** Se transforma cada coseno de b) en seno:

- **$k$ par** (fase $+\pi/2$): con la identidad del enunciado,
  $\cos(\alpha + \pi/2) = -\sin\alpha$. Entonces
  $\cos(2t+\frac{\pi}{2}) = -\sin 2t$ y $\frac12\cos(4t+\frac{\pi}{2}) = -\frac12\sin 4t$.
- **$k$ impar** (fase $-\pi/2$): $\cos(\alpha - \pi/2) = \sin\alpha$ (el coseno es par:
  $\cos(\alpha-\frac{\pi}{2}) = \cos(\frac{\pi}{2}-\alpha) = \sin\alpha$). Entonces
  $2\cos(t-\frac{\pi}{2}) = 2\sin t$, $\frac23\cos(3t-\frac{\pi}{2}) = \frac23\sin 3t$ y
  $\frac25\cos(5t-\frac{\pi}{2}) = \frac25\sin 5t$.

Reemplazando en b) queda término a término la expresión de d) ✓.

**En general:** $2\lvert b_k\rvert\cos(kt+\theta_k) = 2\operatorname{Re}\{b_k e^{jkt}\} = B_k\cos kt - C_k\sin kt$,
que es por qué las dos formas tienen que coincidir siempre.

**Chequeo con la señal.** $x_1(t) = x(t-\pi)$. En $t=0$: $x_1(0) = x(-\pi) = x(\pi) = \pi$,
y la serie da $\pi$ (todos los senos valen cero) ✓. En $t = \pi/2$:
$x_1 = x(-\pi/2) = x(3\pi/2) = 3\pi/2$, y la serie completa da
$\pi + 2\left(1 - \frac13 + \frac15 - \dots\right) = \pi + 2\cdot\frac{\pi}{4} = \frac{3\pi}{2}$ ✓
(serie de Leibniz).

---

## Ejercicio 4 — teoría de métodos numéricos

### a) Matriz mal condicionada

**Qué significa.** Un sistema está mal condicionado cuando **un cambio pequeño en los
coeficientes (o en los términos independientes) produce un cambio grande en la
solución**. Gráficamente, en $2\times2$, las dos rectas se cortan con un ángulo muy chico:
casi paralelas, y es difícil decir dónde se cruzan. Equivale a que el **determinante sea
cercano a cero** — pero "cercano a cero" solo tiene sentido después de **escalar** (llevar
el mayor elemento de cada renglón a 1), porque multiplicar una ecuación por una constante
cambia el determinante sin cambiar la solución.

**Cómo afecta la precisión.** Los errores de redondeo equivalen a pequeños cambios en los
coeficientes; en un sistema mal condicionado esos cambios chicos se amplifican en errores
grandes de la solución, y se pierden cifras significativas. Además, **sustituir la
solución en las ecuaciones no alcanza como verificación**: una solución bastante errónea
puede satisfacerlas casi exactamente. Remedios: usar más cifras significativas, pivoteo, y
escalar para detectarlo.

### b) La etapa de eliminación del método de Gauss

**En qué consiste.** Es la **eliminación hacia adelante**: se trabaja sobre la matriz
aumentada $[A\,|\,b]$ y, columna por columna, se usa el elemento de la diagonal (el
**pivote** $a_{kk}$) para anular todos los elementos que están debajo de él. Para cada
renglón $i$ debajo del pivote:

$$f = \frac{a_{ik}}{a_{kk}}, \qquad \text{renglón}_i \leftarrow \text{renglón}_i - f\cdot\text{renglón}_k$$

(la operación también se aplica a $b_i$).

**Objetivo de las operaciones elementales.** Transformar el sistema en uno **triangular
superior equivalente**: tiene las mismas soluciones (las operaciones elementales no las
cambian), pero ahora la última ecuación tiene una sola incógnita, y el sistema se resuelve
por **sustitución hacia atrás**, de la última incógnita a la primera. El costo de la
eliminación es del orden de $\frac{2n^3}{3}$ operaciones, la parte más cara del método.

### c) Métodos para resolver EDO

Todos resuelven $\frac{dy}{dx} = f(x,y)$ con valor inicial, avanzando de a pasos de tamaño
$h$ con la forma general "valor nuevo = valor viejo + pendiente · $h$". Se diferencian en
**cómo estiman la pendiente**.

- **Euler:** usa la pendiente al **inicio** del intervalo:
  $y_{i+1} = y_i + f(x_i, y_i)\,h$. Es el más simple, de primer orden (error global
  proporcional a $h$).
- **Heun:** **predice** con Euler, calcula la pendiente en el extremo predicho, y
  **corrige** usando el **promedio** de las dos pendientes:
  $y_{i+1} = y_i + \frac{f(x_i,y_i) + f(x_{i+1}, y^0_{i+1})}{2}\,h$. Segundo orden.
- **Runge-Kutta de 4º orden (RK4):** evalúa **cuatro pendientes** dentro del intervalo
  ($k_1$ al inicio, $k_2$ y $k_3$ en el medio, $k_4$ al final) y las promedia con pesos
  $1, 2, 2, 1$: $y_{i+1} = y_i + \frac{h}{6}(k_1 + 2k_2 + 2k_3 + k_4)$. Cuarto orden: es
  el más usado por su precisión.

Con dos bien explicados alcanza para lo que pide el enunciado ("al menos dos").

---

## Lecciones para lo que venga

- **El molde se repitió.** Ej. 2 (función propia) y Ej. 4c (EDO) cayeron igual que en el
  Parcial 2. Ej. 3 volvió a ser la diente de sierra con espectros y forma cosenoidal.
- **El Ej. 1 rota sobre el capítulo 5:** primero pidieron $h[n]$ de una ecuación, ahora la
  salida desde $h[n]$. La idea de fondo en los dos es la misma: qué es $h[n]$ y cómo se
  arma la salida con deltas.
- **Las propiedades de la serie de Fourier entran.** Esta vez, desplazamiento en el
  tiempo. Las otras del hablado 06 (inversión, derivación, escalamiento) son candidatas.
- **Las dos convenciones de la forma trigonométrica importan:** el enunciado puede traer
  cualquiera de las dos. Seguir siempre la que esté impresa.
