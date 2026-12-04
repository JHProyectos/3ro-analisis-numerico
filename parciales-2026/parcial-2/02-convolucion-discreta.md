# Punto 2 — Respuesta al impulso y suma de convolución

[TOC]

**Libro:** Mata Hernández, sección 5.4 (pp. 180–187 del libro, 187–194 del PDF), más los Ejemplos 5.6 y 5.12 de la sección 5.5.

**Mitad:** Señales. Entra como **práctica**, y es el tema del capítulo 5 que más probablemente caiga: los parciales de 2025 ya traían convolución discreta con deltas.

**Prerrequisito:** la sección 7 del punto 1 (toda secuencia es una suma de deltas).

## 1. La respuesta al impulso $h[n]$

Ec. (5.15): si al sistema **en reposo** (condiciones iniciales nulas) se le aplica $\delta[n]$, lo que sale es la **respuesta al impulso** $h[n]$.

Es el "ADN" del sistema en discreto, igual que $h(t)$ en continuo: conociendo $h[n]$ se puede calcular la respuesta a **cualquier** entrada.

### Cómo se obtiene $h[n]$ de una ecuación en diferencias

La forma más directa es la del punto 1: **iterar con $x[n] = \delta[n]$** y condiciones iniciales cero. El libro lo hace así en el Ejemplo 5.6, con

$$y[n] + 3y[n-1] + 2y[n-2] = x[n] + x[n-1]$$

Despejando, $h[n] = -3h[n-1] - 2h[n-2] + \delta[n] + \delta[n-1]$, con $h[-1] = h[-2] = 0$:

| $n$ | cuenta | $h[n]$ |
|---|---|---|
| 0 | $-3(0) - 2(0) + 1 + 0$ | 1 |
| 1 | $-3(1) - 2(0) + 0 + 1$ | −2 |
| 2 | $-3(-2) - 2(1) + 0 + 0$ | 4 |
| 3 | $-3(4) - 2(-2)$ | −8 |
| 4 | $-3(-8) - 2(4)$ | 16 |

El patrón es claro: $h[n] = (-2)^n\,u[n]$. Es lo que da el libro.

La forma cerrada general, sin adivinar el patrón, se obtiene con la ecuación característica: es el punto 3.

## 2. De dónde sale la suma de convolución

Es un razonamiento de tres renglones, y conviene saberlo porque puede caer como pregunta.

1. Toda entrada es una suma de deltas (propiedad de muestreo, Ec. 5.12):
   $x[n] = \sum_m x[m]\,\delta[n-m]$
2. Si el sistema es **invariante en el tiempo**, a $\delta[n-m]$ responde con $h[n-m]$: la misma respuesta, corrida.
3. Si es **lineal**, a $x[m]\,\delta[n-m]$ responde con $x[m]\,h[n-m]$, y a la suma responde con la suma.

Resultado, Ec. (5.19), la **suma de convolución**:

$$y_{zs}[n] = \sum_{m=-\infty}^{\infty} x[m]\,h[n-m] = x[n] * h[n]$$

Dicho en palabras: **cada palito de la entrada dispara una copia de $h$, corrida a su lugar y escalada por su altura; la salida es la suma de todas esas copias.**

Lo que sale es la respuesta de **estado cero**, porque $h$ se definió con el sistema en reposo.

### Es conmutativa

Ec. (5.20): haciendo el cambio $l = n - m$,

$$x[n] * h[n] = \sum_{m} x[n-m]\,h[m] = h[n] * x[n]$$

En la práctica: **reflejá y desplazá la secuencia más simple**, la que tenga menos muestras o una forma más fácil.

## 3. Los límites de la sumatoria (acá está el error clásico)

La fórmula general va de $-\infty$ a $+\infty$. Los límites "lindos" aparecen solo cuando se cumplen ciertas condiciones, y el libro las dice una por una:

| Condición | Límites | Ec. |
|---|---|---|
| Caso general (LIT) | $\sum_{m=-\infty}^{\infty}$ | (5.19) |
| Sistema **causal**: $h[n] = 0$ para $n < 0$ | $\sum_{m=-\infty}^{n}$ | (5.18) |
| Causal **y** entrada que empieza en $n = 0$ | $\sum_{m=0}^{n}$ | (5.22) |

**De dónde sale cada límite:**

- $x[m] = 0$ para $m < 0$ (la entrada arranca en 0) → **el límite inferior es 0**.
- $h[n-m] = 0$ cuando $n - m < 0$, o sea cuando $m > n$ (sistema causal) → **el límite superior es $n$**.

Es exactamente lo mismo que en continuo, donde $u(\tau)$ y $u(t-\tau)$ daban $0 \le \tau \le t$.

> **Regla:** antes de escribir $\sum_{m=0}^{n}$, verificá que la entrada empiece en $n=0$ **y** que $h$ sea causal. Si alguna de las dos falla, esos límites están mal y perdés términos.

Es justo lo que pasó en `Parcial/ejercicio4-rec2.jpg`, que se rehace en la sección 6.

## 4. Los cuatro métodos

Todos dan lo mismo. Elegí según cómo venga el enunciado:

| Si te dan… | Usá |
|---|---|
| secuencias como **suma de deltas** (pocas muestras) | **método de las deltas** o **tabla** |
| secuencias dibujadas, o te piden "gráficamente" | **convolución gráfica** |
| fórmulas cerradas como $a^n u[n]$ | **sustitución directa** (sumatoria analítica) |

### Método 1 — Con deltas (el más rápido para el parcial)

Una sola regla, que sale de la propiedad de muestreo:

$$\delta[n-a] * \delta[n-b] = \delta[n-(a+b)]$$

Es decir: **los corrimientos se suman**. Y como la convolución es distributiva, se multiplica "todos contra todos", igual que en $(a+b)(c+d)$.

Casos particulares útiles:

- $x[n] * \delta[n] = x[n]$: la delta es el neutro.
- $x[n] * \delta[n-k] = x[n-k]$: convolucionar con una delta corrida **corre la señal**.

Ojo con el signo: $\delta[n+2] = \delta[n-(-2)]$, así que su corrimiento es $-2$. Por ejemplo, $\delta[n+2] * \delta[n-1] = \delta[n-(-2+1)] = \delta[n+1]$.

### Método 2 — Tabla (multiplicación "sin acarreo")

Para dos secuencias finitas. Es como multiplicar números a mano, pero sin llevarse nada.

1. Escribir las muestras de $x$ en una fila y las de $h$ en otra, con sus índices.
2. Multiplicar cada muestra de $h$ por toda la fila de $x$, corriendo un lugar cada vez.
3. Sumar por columnas.
4. **Ubicar los índices:**
   - la salida **arranca** en $n_{\text{inicio}} = n_{\text{inicio},x} + n_{\text{inicio},h}$;
   - tiene **$L_x + L_h - 1$ muestras**.

**Chequeo gratis:** la suma de todas las muestras de $y$ es igual a (suma de $x$) × (suma de $h$). Detecta casi cualquier error de cuentas en diez segundos.

### Método 3 — Gráfico (reflejar, desplazar, multiplicar, sumar)

El que el libro llama así en el Ejemplo 5.5. Para cada $n$:

1. Dibujar $x[m]$ en el eje $m$.
2. **Reflejar** $h$: $h[-m]$.
3. **Desplazar** $n$ lugares: $h[n-m]$. Si $n > 0$ se corre a la derecha.
4. **Multiplicar** muestra a muestra donde las dos se superponen.
5. **Sumar** esos productos: eso es $y[n]$.

El Ejemplo 5.5 lo hace con $h[n] = u[n]$ y $x[n] = n\,u[n]$. Para cada $n$, $h[n-m]$ es un "peine" de unos desde $m = n$ hacia la izquierda, que tapa las muestras $x[0], \ldots, x[n]$:

| $n$ | productos que quedan | $y_{zs}[n]$ |
|---|---|---|
| 0 | $0 \cdot 1$ | 0 |
| 1 | $0 \cdot 1 + 1 \cdot 1$ | 1 |
| 2 | $0 + 1 + 2$ | 3 |
| 3 | $0 + 1 + 2 + 3$ | 6 |

Y en general, $y_{zs}[n] = \dfrac{n(n+1)}{2}\,u[n]$.

### Método 4 — Sustitución directa (sumatoria analítica)

Para señales con fórmula. Se reemplaza en la Ec. (5.19), se usan los escalones para fijar los límites y se resuelve la suma.

La herramienta que casi siempre hace falta es la **serie geométrica finita**:

$$\sum_{m=0}^{n} a^m = \frac{1 - a^{n+1}}{1 - a} \qquad (a \neq 1)$$

**Ejemplo.** $h[n] = 0.5^n\,u[n]$ y $x[n] = u[n]$.

**Paso 1 — Plantear.**

$$y_{zs}[n] = \sum_{m=-\infty}^{\infty} u[m]\;0.5^{\,n-m}\,u[n-m]$$

**Paso 2 — Límites.** $u[m]$ exige $m \ge 0$; $u[n-m]$ exige $m \le n$. Queda $0 \le m \le n$, que solo tiene términos si $n \ge 0$: de ahí sale el $u[n]$ del resultado.

**Paso 3 — Sacar lo que no depende de $m$.**

$$y_{zs}[n] = \sum_{m=0}^{n} 0.5^{\,n}\,0.5^{-m} = 0.5^{\,n}\sum_{m=0}^{n} 2^m$$

Es el mismo truco que en continuo, cuando se separaba $e^{-a(t-\tau)} = e^{-at}\,e^{a\tau}$.

**Paso 4 — Serie geométrica con $a = 2$.**

$$\sum_{m=0}^{n} 2^m = \frac{1 - 2^{n+1}}{1 - 2} = 2^{n+1} - 1$$

**Paso 5 — Resultado.**

$$y_{zs}[n] = 0.5^{\,n}\left(2^{n+1} - 1\right) = \left(2 - 0.5^{\,n}\right)u[n]$$

**Chequeo:** $y_{zs}[0] = 2 - 1 = 1$, que es $x[0]\,h[0] = 1 \cdot 1$. Y $y_{zs}[1] = 2 - 0.5 = 1.5 = h[0] + h[1]$. Coincide.

Este sistema es el del Ejemplo A del punto 1: $y[n] - 0.5y[n-1] = x[n]$. Allá, con $y[-1] = 4$, la salida total era $2 + 0.5^n$. Ahora tenemos la parte de estado cero, $2 - 0.5^n$, así que la de entrada cero tiene que ser $2 \cdot 0.5^n$. En el punto 3 se verifica.

## 5. Ejemplo resuelto por tabla

> $x[n] = \delta[n] + 2\delta[n-1] + 3\delta[n-2]$ y $h[n] = \delta[n] - \delta[n-1]$. Hallar $y[n] = x[n] * h[n]$.

**Paso 1 — Muestras e índices.**

- $x$: valores $1, 2, 3$ en $n = 0, 1, 2$ → arranca en 0, $L_x = 3$.
- $h$: valores $1, -1$ en $n = 0, 1$ → arranca en 0, $L_h = 2$.
- Salida: arranca en $0 + 0 = 0$ y tiene $3 + 2 - 1 = 4$ muestras ($n = 0$ a $3$).

**Paso 2 — Tabla.**

| | $n=0$ | $n=1$ | $n=2$ | $n=3$ |
|---|---|---|---|---|
| $x$ por $h[0] = 1$ | 1 | 2 | 3 | |
| $x$ por $h[1] = -1$, corrido 1 | | −1 | −2 | −3 |
| **suma = $y[n]$** | **1** | **1** | **1** | **−3** |

**Resultado:** $y[n] = \delta[n] + \delta[n-1] + \delta[n-2] - 3\delta[n-3]$.

**Chequeo:** $\sum x = 6$, $\sum h = 0$, y $\sum y = 1 + 1 + 1 - 3 = 0 = 6 \cdot 0$. ✔

Este $h$ calcula $x[n] - x[n-1]$: la diferencia entre muestras seguidas. Se ve en el resultado: $1-0$, $2-1$, $3-2$, $0-3$.

## 6. Rehacer bien `Parcial/ejercicio4-rec2.jpg`

Es un ejercicio de un recuperatorio de 2025. La hoja que está en la carpeta **llega a un resultado equivocado**, y conviene ver por qué, porque es el error típico del tema.

> **Enunciado:** $x[n] = \delta[n] + 2\delta[n-1] - \delta[n-3]$ y $h[n] = 2\delta[n+1] + 2\delta[n-1]$. Hallar $y[n] = x[n+2] * h[n]$.

### Qué está mal en la hoja

La hoja usa $\sum_{m=0}^{n}$ y evalúa solo $m = 0, 1, 2$. Llega a $y[n] = -2\delta[n] - 2\delta[n-2]$.

Esos límites exigen que la entrada empiece en $n=0$ y que $h$ sea causal (sección 3). **Acá no se cumple ninguna de las dos:**

- $x[n+2]$ arranca en $n = -2$ (está corrida 2 lugares a la izquierda).
- $h[n]$ tiene una muestra en $n = -1$, así que **no es causal**.

Al cortar la suma en $m = 0$ se perdieron todas las muestras con índice negativo. Por eso faltan 3 de los 5 términos, y además el de $\delta[n]$ quedó con el valor equivocado.

### Paso 1 — Correr la entrada

$x[n+2]$ es $x$ con cada $n$ reemplazado por $n+2$:

$$x[n+2] = \delta[n+2] + 2\delta[n+1] - \delta[n-1]$$

(El $-\delta[n-3]$ pasa a $-\delta[n+2-3] = -\delta[n-1]$.) Esto la hoja lo hizo bien.

Llamemos $x'[n] = x[n+2]$. Sus muestras son $1, 2, 0, -1$ en $n = -2, -1, 0, 1$.

### Paso 2 — Método de las deltas, todos contra todos

Cada término de $x'$ por cada término de $h$, **sumando los corrimientos**:

| término de $x'$ | por $2\delta[n+1]$ | por $2\delta[n-1]$ |
|---|---|---|
| $\delta[n+2]$ | $2\delta[n+3]$ | $2\delta[n+1]$ |
| $2\delta[n+1]$ | $4\delta[n+2]$ | $4\delta[n]$ |
| $-\delta[n-1]$ | $-2\delta[n]$ | $-2\delta[n-2]$ |

### Paso 3 — Juntar términos iguales

El único que se repite es $\delta[n]$: $4 - 2 = 2$.

$$\boxed{\,y[n] = 2\delta[n+3] + 4\delta[n+2] + 2\delta[n+1] + 2\delta[n] - 2\delta[n-2]\,}$$

### Paso 4 — Verificación por tabla

- $x'$: $1, 2, 0, -1$ desde $n = -2$ ($L = 4$).
- $h$: $2, 0, 2$ desde $n = -1$ ($L = 3$).
- Salida: arranca en $-2 + (-1) = -3$ y tiene $4 + 3 - 1 = 6$ muestras ($n = -3$ a $2$).

| | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
|---|---|---|---|---|---|---|
| $x'$ por $h = 2$ | 2 | 4 | 0 | −2 | | |
| $x'$ por $h = 0$, corrido 1 | | 0 | 0 | 0 | 0 | |
| $x'$ por $h = 2$, corrido 2 | | | 2 | 4 | 0 | −2 |
| **$y[n]$** | **2** | **4** | **2** | **2** | **0** | **−2** |

Coincide. **Chequeo de sumas:** $\sum x' = 1 + 2 + 0 - 1 = 2$, $\sum h = 4$, y $\sum y = 2 + 4 + 2 + 2 + 0 - 2 = 8 = 2 \cdot 4$. ✔

(La hoja vieja daba $\sum y = -4$, que no es $8$: el chequeo la habría delatado en segundos.)

### Paso 5 — La lectura gráfica, de yapa

Como $h$ tiene muestras de valor 2 en $m = -1$ y $m = 1$, al reflejarlo y desplazarlo $h[n-m]$ tiene esas mismas dos muestras en $m = n+1$ y $m = n-1$. Entonces, para cualquier $n$:

$$y[n] = 2\,x'[n+1] + 2\,x'[n-1]$$

Por ejemplo, $y[0] = 2x'[1] + 2x'[-1] = 2(-1) + 2(2) = 2$. ✔ Es la idea del método gráfico, reducida a una fórmula.

## 7. Errores típicos

- **Usar $\sum_{m=0}^{n}$ sin verificar** que la entrada arranque en 0 y que $h$ sea causal. Es el error de la hoja vieja.
- **Restar los corrimientos en vez de sumarlos:** $\delta[n-2] * \delta[n-3] = \delta[n-5]$, no $\delta[n-1]$.
- Equivocar el signo de las deltas adelantadas: $\delta[n+2]$ tiene corrimiento $-2$.
- En la tabla, **ubicar mal el índice de arranque**: es la suma de los índices de arranque, no siempre 0.
- **Contar mal la longitud:** son $L_x + L_h - 1$ muestras.
- Olvidar el $u[n]$ en un resultado analítico, o agregarlo sin justificarlo con los límites.
- No hacer el chequeo $\sum y = \sum x \cdot \sum h$, que es gratis.

## 8. Ejercicios para practicar

1. $x[n] = \delta[n] + \delta[n-1] + \delta[n-2]$ y $h[n] = x[n]$. Hallar $y = x * h$ y dibujarla.
2. $x[n] = \delta[n] - \delta[n-1]$ y $h[n] = 2\delta[n+1] + \delta[n] + 3\delta[n-1]$. Hallar $y$ por deltas y verificarlo por tabla.
3. $h[n] = 0.5^n\,u[n]$ y $x[n] = u[n] - u[n-3]$. Calcular $y[0]$ a $y[4]$ por el método gráfico.
4. $h[n] = (-1)^n\,u[n]$ y $x[n] = u[n]$. Hallar $y_{zs}[n]$ en forma cerrada.
5. Iterando, hallar los primeros cuatro valores de $h[n]$ para $y[n] - 0.5\,y[n-1] = x[n] + x[n-1]$.
6. Explicá con tus palabras por qué la suma de convolución da la respuesta de estado cero y no la total.

## 9. Respuestas

1. Muestras $1, 2, 3, 2, 1$ en $n = 0$ a $4$: $y[n] = \delta[n] + 2\delta[n-1] + 3\delta[n-2] + 2\delta[n-3] + \delta[n-4]$. Es un triángulo, como en continuo, donde pulso por pulso da triángulo. Chequeo: $3 \cdot 3 = 9 = 1+2+3+2+1$.
2. Por deltas: $\delta[n] * h = 2\delta[n+1] + \delta[n] + 3\delta[n-1]$ y $-\delta[n-1] * h = -2\delta[n] - \delta[n-1] - 3\delta[n-2]$. Sumando: $y[n] = 2\delta[n+1] - \delta[n] + 2\delta[n-1] - 3\delta[n-2]$. La salida arranca en $0 + (-1) = -1$ y tiene $2 + 3 - 1 = 4$ muestras. Chequeo: $\sum x = 0$ y $\sum y = 2 - 1 + 2 - 3 = 0$. ✔
3. $h$: $1, 0.5, 0.25, 0.125, 0.0625, \ldots$ y $x$: tres unos en $n = 0, 1, 2$. Entonces $y[0] = 1$, $y[1] = 1.5$, $y[2] = 1.75$, $y[3] = 0.5 + 0.25 + 0.125 = 0.875$, $y[4] = 0.25 + 0.125 + 0.0625 = 0.4375$. Mientras la entrada está prendida, la salida sube; cuando se apaga, decae.
4. $y_{zs}[n] = \sum_{m=0}^{n} (-1)^m$, que vale 1 si $n$ es par y 0 si es impar. Forma cerrada: $y_{zs}[n] = \dfrac{1 + (-1)^n}{2}\,u[n]$. También sale con la serie geométrica con $a = -1$: $\frac{1 - (-1)^{n+1}}{2}$, que es lo mismo.
5. $h[n] = 0.5\,h[n-1] + \delta[n] + \delta[n-1]$ con $h[-1] = 0$: $h[0] = 1$, $h[1] = 0.5 + 1 = 1.5$, $h[2] = 0.75$, $h[3] = 0.375$.
6. Porque $h[n]$ se define con el sistema **en reposo**. La suma de convolución arma la salida con copias de $h$, así que nunca incluye el efecto de condiciones iniciales no nulas. Esa parte es la respuesta de entrada cero, $y_{zi}[n]$, que se suma aparte. Es el punto 3: $y[n] = y_{zi}[n] + y_{zs}[n]$, Ec. (5.26).

## Lo que sigue

**Punto 3: entrada cero, estado cero y estabilidad en tiempo discreto (5.5–5.6).** Ahí aparece la ecuación característica en $z$, que da $h[n]$ en forma cerrada sin tener que adivinar el patrón, y la respuesta total.
