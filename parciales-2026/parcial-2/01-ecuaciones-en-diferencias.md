# Punto 1 — Ecuaciones en diferencias y secuencias

[TOC]

**Libro:** Mata Hernández, cap. 5, secciones 5.1 a 5.3 (pp. 171–179 del libro, 178–186 del PDF).

**Mitad:** Señales. Entra en el recuperatorio del P2 como **práctica**.

> **Aviso:** este es el tema en el que el profe se equivocó en clase. Si algo de tus apuntes no coincide con lo que está acá, **manda el libro**. Todo lo de este archivo está verificado contra el PDF.

## 1. La idea en una frase

En tiempo continuo, un sistema se modela con una **ecuación diferencial**: relaciona $y(t)$ con sus derivadas. En tiempo discreto, se modela con una **ecuación en diferencias**: relaciona $y[n]$ con sus valores **anteriores** ($y[n-1]$, $y[n-2]$, …) y con la entrada ($x[n]$, $x[n-1]$, …).

La derivada mide "cuánto cambia en un instante". En discreto no hay instantes infinitamente cercanos: solo hay **muestras**, así que se compara una muestra con la anterior.

## 2. El cambio de notación

| Tiempo continuo (caps. 3–4) | Tiempo discreto (cap. 5) |
|---|---|
| $t$ real, cualquier valor | $n$ entero: $\ldots, -1, 0, 1, 2, \ldots$ |
| $y(t)$, paréntesis | $y[n]$, **corchetes** |
| $x(t)$ entrada | $x[n]$ entrada |
| $\delta(t)$ impulso | $\delta[n]$ impulso unitario (delta de Kronecker) |
| $u(t)$ escalón | $u[n]$ escalón unitario discreto o **secuencia unitaria** |
| $y'(t)$ derivada | $y[n-1]$ valor anterior (retardo) |
| ecuación diferencial | ecuación en diferencias |
| $\int$ integral | $\sum$ sumatoria |
| condición inicial $y(0^-)$ | condiciones iniciales $y[-1]$, $y[-2]$, … |

Los corchetes importan: en la hoja, escribir $y(n)$ en vez de $y[n]$ mezcla los dos mundos.

## 3. Qué es una ecuación en diferencias (5.2)

El libro la presenta con un ejemplo de la vida real: el **promedio de utilidades de los últimos 100 días** de una empresa. Ec. (5.1):

$$y[n] = \frac{1}{100}\left(x[n] + x[n-1] + \cdots + x[n-99]\right) = 0.01\sum_{m=0}^{99} x[n-m]$$

Para cada día suma 100 valores. Pero el promedio de mañana se parece mucho al de hoy: solo entra el dato nuevo y sale el más viejo. De ahí el libro obtiene la Ec. (5.2):

$$y[n] = y[n-1] + \frac{1}{100}\left(x[n] - x[n-100]\right)$$

Hace lo mismo con muchas menos cuentas.

### Recursiva vs no recursiva

Ese par de ecuaciones muestra la clasificación más importante:

| | Ec. (5.1) | Ec. (5.2) |
|---|---|---|
| ¿De qué depende $y[n]$? | solo de la **entrada** | de la entrada **y de salidas anteriores** |
| Nombre | **no recursiva** | **recursiva** |
| ¿Necesita condiciones iniciales? | no | sí |

El libro lo dice con estas palabras: la (5.1) *"no es una ecuación recursiva ya que los valores de la secuencia de la salida dependen únicamente de valores de la secuencia de la entrada"*.

Un sistema descrito por una ecuación recursiva es **dinámico** (tiene memoria): la salida depende de su propia historia.

### Orden

El **orden** es la diferencia entre el mayor y el menor corrimiento de $y$.

- $y[n] - 0.5\,y[n-1] = x[n]$ → va de $n$ a $n-1$ → **1er orden**.
- $v[n+2] - 3v[n+1] + v[n] = 0$ (Ejemplo 5.1, la red escalera) → va de $n+2$ a $n$ → **2º orden**.

Hace falta **una condición inicial por cada orden**, igual que en continuo.

### Lineal, coeficientes constantes o variables

- **Lineal:** $y$ y $x$ aparecen sin potencias, productos entre sí ni funciones raras.
- **Coeficientes constantes:** los números que multiplican a $y[n-k]$ no dependen de $n$. Es el caso del parcial: el que se resuelve en la sección 5.5 (punto 3 del plan).
- **Coeficientes variables:** el Ejemplo 5.2, ordenaciones de $k$ elementos, da $y[n] = (k-n+1)\,y[n-1]$. Es lineal y homogénea, pero el coeficiente cambia con $n$.

### Forma con adelantos o con retardos

El Ejemplo 5.1 está escrito **hacia adelante** ($v[n+2]$, $v[n+1]$, $v[n]$). La mayoría de los ejercicios están **hacia atrás** ($y[n]$, $y[n-1]$, $y[n-2]$). Es la misma ecuación: reemplazando $n \to n-2$:

$$v[n+2] - 3v[n+1] + v[n] = 0 \quad\Longleftrightarrow\quad v[n] - 3v[n-1] + v[n-2] = 0$$

Para resolver recursivamente conviene siempre la forma con retardos y **despejar $y[n]$**.

En el Ejemplo 5.1, además, $n$ no es tiempo sino **posición** (el número de nodo). El libro lo aclara: la variable independiente de una ecuación en diferencias no tiene por qué ser el tiempo.

## 4. Resolución recursiva (iterativa)

Es el método más directo. Lo usa el libro en los Ejemplos 5.2 y 5.3 y lo llama **forma recursiva**. Pasos:

1. Escribir la ecuación con retardos y **despejar $y[n]$**.
2. Anotar las condiciones iniciales ($y[-1]$, $y[-2]$, …) y la entrada muestra por muestra.
3. Calcular $y[0]$, después $y[1]$, después $y[2]$… Cada valor usa los ya calculados.

Su limitación, que el libro también señala: da los números de a uno, **no da una fórmula cerrada**. Para eso está la sección 5.5 (punto 3).

### Ejemplo A — 1er orden, con entrada escalón

> Resolver $y[n] - 0.5\,y[n-1] = x[n]$ con $x[n] = u[n]$ e $y[-1] = 4$. Calcular $y[0]$ a $y[3]$.

**Paso 1 — Despejar.**

$$y[n] = 0.5\,y[n-1] + x[n]$$

**Paso 2 — Datos.** $y[-1] = 4$. Como $x[n] = u[n]$: $x[0] = x[1] = x[2] = \ldots = 1$.

**Paso 3 — Iterar.**

| $n$ | cuenta | $y[n]$ |
|---|---|---|
| 0 | $0.5 \cdot y[-1] + x[0] = 0.5 \cdot 4 + 1$ | **3** |
| 1 | $0.5 \cdot y[0] + x[1] = 0.5 \cdot 3 + 1$ | **2.5** |
| 2 | $0.5 \cdot y[1] + x[2] = 0.5 \cdot 2.5 + 1$ | **2.25** |
| 3 | $0.5 \cdot y[2] + x[3] = 0.5 \cdot 2.25 + 1$ | **2.125** |

**Chequeo:** los valores se acercan a 2. Si la salida se estabiliza en un valor $y_\infty$, entonces $y_\infty = 0.5\,y_\infty + 1$, que da $y_\infty = 2$. Coincide. En el punto 3 vas a ver que la fórmula cerrada es $y[n] = 2 + 0.5^n$, que da justo 3, 2.5, 2.25, 2.125.

### Ejemplo B — 2º orden, con entrada retardada

> Resolver $y[n] - y[n-1] + 0.25\,y[n-2] = x[n-1]$ con $x[n] = \delta[n]$ y el sistema en reposo ($y[-1] = y[-2] = 0$). Calcular $y[0]$ a $y[5]$.

**Paso 1 — Despejar.**

$$y[n] = y[n-1] - 0.25\,y[n-2] + x[n-1]$$

**Paso 2 — Datos.** $y[-1] = y[-2] = 0$. La entrada es $\delta[n]$, así que $x[0] = 1$ y todas las demás muestras valen 0. **Ojo:** la ecuación usa $x[n-1]$, así que el 1 de la entrada aparece recién al calcular $y[1]$.

**Paso 3 — Iterar.**

| $n$ | cuenta | $y[n]$ |
|---|---|---|
| 0 | $0 - 0.25 \cdot 0 + x[-1] = 0 - 0 + 0$ | **0** |
| 1 | $0 - 0.25 \cdot 0 + x[0] = 0 - 0 + 1$ | **1** |
| 2 | $1 - 0.25 \cdot 0 + x[1] = 1 - 0 + 0$ | **1** |
| 3 | $1 - 0.25 \cdot 1 + 0$ | **0.75** |
| 4 | $0.75 - 0.25 \cdot 1 + 0$ | **0.5** |
| 5 | $0.5 - 0.25 \cdot 0.75 + 0$ | **0.3125** |

Como la entrada fue $\delta[n]$ con el sistema en reposo, esta secuencia es la **respuesta al impulso $h[n]$**. Es el tema del punto 2.

**Chequeo:** después del impulso la salida decrece hacia 0, lo esperable de un sistema estable al que dejan de excitar.

## 5. El impulso unitario $\delta[n]$ (5.3)

Ec. (5.6) del libro:

$$\delta[n] = \begin{cases} 1 & n = 0 \\ 0 & n \neq 0 \end{cases}$$

Desplazado, Ec. (5.7): $\delta[n-m]$ vale 1 en $n = m$ y 0 en el resto. Por ejemplo, $\delta[n-3]$ es un solo palito de altura 1 en $n = 3$.

El libro la llama **delta de Kronecker** y aclara que viene de $\delta_k[nT]$, simplificando con un tiempo entre muestras $T = 1$.

### La diferencia con $\delta(t)$ (pregunta de examen)

| | $\delta(t)$ continuo | $\delta[n]$ discreto |
|---|---|---|
| Valor en el origen | **no tiene valor**: no es una función común, es una distribución con área 1 | **vale 1**, un número común |
| Cómo se define | por su área: $\int \delta(t)\,dt = 1$ | punto por punto |
| ¿Se puede dibujar exacto? | no, se dibuja una flecha | sí, un palito de altura 1 |

En discreto el impulso es mucho más simple: es una secuencia como cualquier otra.

## 6. El escalón unitario $u[n]$ y la rampa $r[n]$

Ec. (5.8) y (5.9):

$$u[n] = \begin{cases} 1 & n \geq 0 \\ 0 & n < 0 \end{cases} \qquad u[n-m] = \begin{cases} 1 & n \geq m \\ 0 & n < m \end{cases}$$

Ojo con el $\geq$: **$u[0] = 1$**. En continuo, el valor de $u(t)$ justo en $t=0$ no importaba. En discreto sí importa, porque $n=0$ es una muestra entera.

La **rampa unitaria discreta**, Ec. (5.13) y (5.14):

$$r[n] = n\,u[n] \quad\Longrightarrow\quad r[0] = 0,\; r[1] = 1,\; r[2] = 2,\; \ldots$$

### Cómo se relacionan $\delta[n]$ y $u[n]$

Es el mismo par que en continuo, pero cambiando integral por suma y derivada por resta:

| | Continuo | Discreto | Ec. del libro |
|---|---|---|---|
| del impulso al escalón | $u(t) = \int_{-\infty}^{t} \delta(\tau)\,d\tau$ | $u[n] = \sum_{m=0}^{\infty} \delta[n-m]$ | (5.10) |
| del escalón al impulso | $\delta(t) = \dfrac{du(t)}{dt}$ | $\delta[n] = u[n] - u[n-1]$ | (5.11) |

La (5.11) se ve muestra por muestra: $u[n]$ y $u[n-1]$ son iguales en todos lados salvo en $n = 0$, donde $u[0] = 1$ y $u[-1] = 0$. La resta deja un único 1 en el origen: eso es $\delta[n]$.

## 7. Toda secuencia es una suma de deltas (propiedad de muestreo)

Esta es **la idea que hace funcionar todo el capítulo 5**. Ec. (5.12):

$$x[n] = \sum_{m=-\infty}^{\infty} x[m]\,\delta[n-m] = \cdots + x[-1]\,\delta[n+1] + x[0]\,\delta[n] + x[1]\,\delta[n-1] + \cdots$$

Dicho en criollo: una secuencia es una fila de palitos, y cada palito es una delta desplazada a su lugar y multiplicada por su altura.

En el punto 2 se usa así: si sabés la respuesta del sistema a **una** delta ($h[n]$), por linealidad sabés la respuesta a **cualquier** entrada, sumando una copia de $h$ por cada palito. Eso es la suma de convolución.

### Ejemplo C — pasar de palitos a deltas y a escalones

> La secuencia $x[n]$ vale $2$ en $n=-1$, $1$ en $n=0$, $1$ en $n=1$, $-1$ en $n=2$, y 0 en el resto. Escribirla con deltas.

Un término por cada palito distinto de cero:

$$x[n] = 2\,\delta[n+1] + \delta[n] + \delta[n-1] - \delta[n-2]$$

Para no equivocar el signo dentro del corchete: el palito en $n = k$ es $\delta[n-k]$. Si $k = -1$, queda $\delta[n-(-1)] = \delta[n+1]$.

> Escribir el pulso $p[n] = u[n] - u[n-4]$ con deltas.

$u[n]$ vale 1 desde $n = 0$; $u[n-4]$ vale 1 desde $n = 4$. La resta deja 1 en $n = 0, 1, 2, 3$:

$$p[n] = \delta[n] + \delta[n-1] + \delta[n-2] + \delta[n-3]$$

**Son 4 muestras, no 5.** La muestra $n = 4$ queda afuera porque ahí $u[n]$ y $u[n-4]$ valen 1 los dos. Es el error más común del tema: en continuo, $u(t) - u(t-4)$ es un pulso de ancho 4; en discreto, $u[n] - u[n-4]$ tiene 4 muestras, de 0 a 3.

## 8. Errores típicos

- Usar paréntesis $y(n)$ en vez de corchetes $y[n]$.
- Creer que $\delta[0]$ es "infinito" como $\delta(t)$. Vale **1**.
- Olvidar que $u[0] = 1$.
- Contar mal las muestras de un pulso: $u[n] - u[n-N]$ tiene **$N$ muestras**, de $0$ a $N-1$.
- Ubicar mal una delta: el palito en $n = -2$ es $\delta[n+2]$, no $\delta[n-2]$.
- En la iteración, no respetar los corrimientos de la entrada: con $x[n-1]$, el valor de $x[0]$ recién aparece en $y[1]$.
- Arrancar la iteración sin las condiciones iniciales: una ecuación de orden 2 necesita **dos** ($y[-1]$ e $y[-2]$).

## 9. Ejercicios para practicar

Hacelos a mano antes de mirar las respuestas.

1. Clasificá (recursiva o no, orden, coeficientes constantes o variables):
   a) $y[n] = x[n] - x[n-2]$
   b) $y[n] + 0.3\,y[n-1] - 0.1\,y[n-2] = 2x[n]$
   c) $y[n] = n\,y[n-1] + x[n]$
2. Resolvé recursivamente $y[n] = 0.8\,y[n-1] + x[n]$ con $x[n] = \delta[n]$ e $y[-1] = 0$. Calculá $y[0]$ a $y[3]$. ¿Qué forma general parece tener?
3. Resolvé recursivamente $y[n] - 0.5\,y[n-1] = x[n]$ con $x[n] = 0$ e $y[-1] = 2$. Calculá $y[0]$ a $y[3]$.
4. Escribí con deltas: $x[n] = u[n+2] - u[n-1]$.
5. Escribí con escalones la secuencia que vale 3 en $n = 1, 2, 3, 4, 5$ y 0 en el resto.
6. Explicá con tus palabras por qué $\delta[n] = u[n] - u[n-1]$.

## 10. Respuestas

1. a) No recursiva (solo entrada), orden 2 en la entrada, coeficientes constantes. b) Recursiva, **2º orden**, coeficientes constantes. c) Recursiva, 1er orden, **coeficientes variables** (el $n$ que multiplica a $y[n-1]$).
2. $y[0] = 1$, $y[1] = 0.8$, $y[2] = 0.64$, $y[3] = 0.512$. Forma general: $y[n] = 0.8^n\,u[n]$. Es la respuesta al impulso del sistema.
3. $y[0] = 1$, $y[1] = 0.5$, $y[2] = 0.25$, $y[3] = 0.125$. Es una respuesta de **entrada cero**: no hay entrada, todo sale de la condición inicial. Forma general: $y[n] = 0.5^n$.
4. $u[n+2]$ arranca en $n = -2$ y $u[n-1]$ arranca en $n = 1$. Quedan las muestras $n = -2, -1, 0$:
   $x[n] = \delta[n+2] + \delta[n+1] + \delta[n]$
5. $x[n] = 3\left(u[n-1] - u[n-6]\right)$. Chequeo: de 1 a 5 hay 5 muestras, y $u[n-1] - u[n-6]$ tiene $6 - 1 = 5$.
6. $u[n]$ y $u[n-1]$ coinciden en todas las muestras menos en $n = 0$: ahí $u[0] = 1$ y $u[-1] = 0$. La resta da 1 en $n = 0$ y 0 en todo lo demás, que es exactamente $\delta[n]$.

## Lo que sigue

**Punto 2: respuesta al impulso y suma de convolución (5.4).** Se apoya directo en la sección 7 de este archivo: la propiedad de muestreo es la que da la fórmula de la convolución.
