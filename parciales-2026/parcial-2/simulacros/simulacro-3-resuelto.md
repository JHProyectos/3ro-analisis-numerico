# Simulacro 3 — Resolución

> No abrir hasta haber resuelto `simulacro-3.md`.

Puntaje sugerido: 20 puntos cada ejercicio. Aprobás con 60.

[TOC]

---

## 1) Ecuación en diferencias con raíces complejas

$$y[n+2] + 0{,}25\,y[n] = x[n], \qquad y[-1] = 2, \quad y[-2] = 0$$

### a) Ecuación característica y raíces

Suponiendo $y_{zi}[n] = z^n$ en la homogénea y cancelando $z^n$:

$$z^2 + 0{,}25 = 0 \ \Longrightarrow\ z^2 = -0{,}25 \ \Longrightarrow\ z = \pm\,0{,}5\,j$$

(Notar que **falta el término en $z$**: el coeficiente de $y[n+1]$ es cero.)

En forma polar, para $z_1 = 0{,}5j$:

$$\rho = \lvert z\rvert = 0{,}5, \qquad \theta = \angle z = \frac{\pi}{2}$$

$$\boxed{\,z_{1,2} = 0{,}5\,e^{\pm j\pi/2}\,}$$

Son **imaginarias puras conjugadas**.

### b) Estabilidad

$$\lvert z\rvert = 0{,}5 < 1 \ \Longrightarrow\ \textbf{estable}$$

El lugar geométrico que decide es el **círculo unitario del plano $z$**: el
sistema es estable si **todas** las raíces caen en su **interior**. Las de acá
están sobre el eje imaginario pero a distancia $0{,}5$ del origen, o sea bien
adentro.

> **El error clásico sería mirar $\operatorname{Re}(z)$**, que acá vale **cero**,
> y concluir que el sistema es marginalmente estable. En tiempo discreto la parte
> real **no dice nada**: lo único que importa es la magnitud. (En continuo, en
> cambio, un par de polos sobre el eje imaginario sí sería marginal.)

### c) Forma general para raíces complejas

Agrupando el par conjugado en la Ec. (5.30), con $z_{1,2} = \rho\,e^{\pm j\theta}$:

$$y_{zi}[n] = \rho^{\,n}\big(A\cos(\theta n) + B\sin(\theta n)\big)$$

| Parámetro | Qué controla |
|---|---|
| $\rho = \lvert z\rvert$ | la **envolvente**: decide si la oscilación decae ($\rho<1$), se mantiene ($\rho=1$) o crece ($\rho>1$) |
| $\theta = \angle z$ | la **frecuencia** de la oscilación, en radianes por muestra |

Es el análogo exacto del caso continuo
$e^{\sigma t}(A\cos\omega t + B\sin\omega t)$: allá la envolvente la daba
$\operatorname{Re}(s)$ y acá la da $\lvert z\rvert$. **Ése es exactamente el
cambio del criterio de estabilidad.**

Acá, con $\rho = 0{,}5$ y $\theta = \pi/2$:

$$y_{zi}[n] = (0{,}5)^n\left(A\cos\frac{\pi n}{2} + B\sin\frac{\pi n}{2}\right)$$

### d) Las constantes

Paso 1. Evaluar en $n = -1$, con $(0{,}5)^{-1} = 2$, $\cos(-\pi/2) = 0$ y
$\sin(-\pi/2) = -1$:

$$y_{zi}[-1] = 2\big(A\cdot 0 + B\cdot(-1)\big) = -2B = 2 \ \Longrightarrow\ B = -1$$

Paso 2. Evaluar en $n = -2$, con $(0{,}5)^{-2} = 4$, $\cos(-\pi) = -1$ y
$\sin(-\pi) = 0$:

$$y_{zi}[-2] = 4\big(A\cdot(-1) + B\cdot 0\big) = -4A = 0 \ \Longrightarrow\ A = 0$$

$$\boxed{\,y_{zi}[n] = -(0{,}5)^n\sin\!\left(\frac{\pi n}{2}\right)\,}$$

**Verificación recursando.** De la ecuación homogénea, $y[n+2] = -0{,}25\,y[n]$:

| $n$ | Recursión | Resultado | Fórmula |
|---|---|---|---|
| 0 | $-0{,}25\,y[-2] = -0{,}25(0)$ | $0$ | $-(1)\sin 0 = 0$ ✓ |
| 1 | $-0{,}25\,y[-1] = -0{,}25(2)$ | $-0{,}5$ | $-(0{,}5)\sin\tfrac{\pi}{2} = -0{,}5$ ✓ |
| 2 | $-0{,}25\,y[0] = 0$ | $0$ | $-(0{,}25)\sin\pi = 0$ ✓ |
| 3 | $-0{,}25\,y[1] = -0{,}25(-0{,}5)$ | $0{,}125$ | $-(0{,}125)\sin\tfrac{3\pi}{2} = +0{,}125$ ✓ |
| 4 | $-0{,}25\,y[2] = 0$ | $0$ | $0$ ✓ |
| 5 | $-0{,}25\,y[3] = -0{,}03125$ | $-0{,}03125$ | $-(0{,}03125)(1)$ ✓ |

```grafico
tipo: barras
titulo: y_zi[n] = -(0,5)^n sen(pi n / 2)

n, y_zi[n]
0, 0
1, -0.5
2, 0
3, 0.125
4, 0
5, -0.03125
6, 0
7, 0.0078125
```

Oscila con signo alternado y amplitud decreciente: **una oscilación amortiguada**,
que es lo que corresponde a un par complejo con $\rho < 1$.

### e) Período de la oscilación

$$\theta = \frac{\pi}{2} \ \text{rad/muestra} \ \Longrightarrow\
N = \frac{2\pi}{\theta} = \frac{2\pi}{\pi/2} = \boxed{4 \ \text{muestras}}$$

Se ve en la tabla: el patrón de signos es $0,\,-,\,0,\,+$ y se repite cada 4.

---

## 2) Convolución con `h[n]` no causal

$$x[n] = u[n] - u[n-4], \qquad h[n] = \delta[n+2] + \delta[n] - \delta[n-1]$$

### a) ¿Es causal?

**No.** $h[n]$ tiene una muestra en $n = -2$, o sea que **el sistema responde dos
instantes antes de que llegue el impulso**. Un sistema causal exige $h[n] = 0$
para $n < 0$.

### b) Rango de índices

$x[n] = u[n] - u[n-4]$ vale 1 en $n = 0, 1, 2, 3$ — **ojo: llega hasta $n=3$, no
hasta 4.**

| Señal | Soporte | Posiciones |
|---|---|---|
| $x[n]$ | $[0,\,3]$ | 4 |
| $h[n]$ | $[-2,\,1]$ | 4 (contando el hueco en $n=-1$) |

$$\text{Rango de } y: \ [\,0 + (-2),\ \ 3 + 1\,] = [-2,\ 4], \qquad N_x + N_h - 1 = 4+4-1 = 7$$

Y $[-2, 4]$ tiene 7 posiciones ✓.

### c) Cálculo

Como $h$ es una suma de tres deltas, conviene la forma
$y[n] = \sum_k h[k]\,x[n-k]$, que convierte cada delta en una copia corrida de
$x$:

$$y[n] = h[-2]\,x[n+2] + h[0]\,x[n] + h[1]\,x[n-1]$$

$$\boxed{\,y[n] = x[n+2] + x[n] - x[n-1]\,}$$

Los tres soportes:

| Término | Vale 1 cuando |
|---|---|
| $x[n+2]$ | $0 \le n+2 \le 3 \ \Rightarrow\ -2 \le n \le 1$ |
| $x[n]$ | $0 \le n \le 3$ |
| $-x[n-1]$ | $1 \le n \le 4$ (aporta $-1$) |

Tabla, sumando columna por columna:

| $n$ | $x[n+2]$ | $x[n]$ | $-x[n-1]$ | $y[n]$ |
|---|---|---|---|---|
| $-2$ | $1$ | $0$ | $0$ | $1$ |
| $-1$ | $1$ | $0$ | $0$ | $1$ |
| $0$ | $1$ | $1$ | $0$ | $2$ |
| $1$ | $1$ | $1$ | $-1$ | $1$ |
| $2$ | $0$ | $1$ | $-1$ | $0$ |
| $3$ | $0$ | $1$ | $-1$ | $0$ |
| $4$ | $0$ | $0$ | $-1$ | $-1$ |

$$y[n] = \delta[n+2] + \delta[n+1] + 2\delta[n] + \delta[n-1] - \delta[n-4]$$

### d) Verificación y gráfico

$$\sum_n x[n] = 4, \qquad \sum_n h[n] = 1 + 1 - 1 = 1$$

Producto: $4$. Y

$$\sum_n y[n] = 1 + 1 + 2 + 1 + 0 + 0 - 1 = 4 \ \checkmark$$

El rango $[-2, 4]$ coincide con lo predicho ✓. (Las muestras en $n=2$ y $n=3$
valen cero, pero **cuentan como posiciones** del rango: el soporte tiene huecos
interiores.)

```grafico
tipo: barras
titulo: y[n] = x[n] * h[n], con h no causal

n, y[n]
-2, 1
-1, 1
0, 2
1, 1
2, 0
3, 0
4, -1
```

### e) Por qué no se puede plantear la suma desde `m = 0`

Porque **el límite $m \ge 0$ no sale de la nada: sale de que la entrada arranque
en $n=0$, y el límite $m \le n$ sale de que el sistema sea causal.** Acá:

- La entrada **sí** arranca en $n=0$, así que $m \ge 0$ estaría bien para $x[m]$.
- Pero el sistema **no es causal**: $h[n-m]$ no se anula para $m > n$, porque
  $h$ tiene una muestra en $-2$. Concretamente, $h[n-m] \ne 0$ hasta
  $n - m = -2$, o sea hasta $m = n+2$.

El límite superior correcto es $m \le n+2$, no $m \le n$. Poner
$\sum_{m=0}^{n}$ **borra las contribuciones de $m = n+1$ y $m = n+2$**, que son
reales, y el resultado sale mal — en particular se perderían las muestras de
$y[-2]$ y $y[-1]$, que existen justamente porque el sistema es no causal.

> **Es el mismo error de la hoja `Parcial/ejercicio4-rec2.jpg`**, documentado en
> `../resumenes-hablados/02-convolucion-discreta.md`. Los límites se **deducen intersecando soportes**,
> nunca se escriben de memoria.

---

## 3) Serie de Fourier de una señal impar

$$x(t) = t \ \text{ para } -1 < t < 1, \qquad T = 2$$

Es un **diente de sierra impar**: sube de $-1$ a $1$ y salta de vuelta.

### a) Frecuencia fundamental y simetría

$$\omega_0 = \frac{2\pi}{T} = \frac{2\pi}{2} = \pi \ \ \text{rad/s}$$

**Simetría: la señal es real e impar**, porque $x(-t) = -t = -x(t)$ en todo el
intervalo.

Según la tabla de simetrías (Tabla 7.1), una señal **real e impar** tiene
coeficientes $a_k$ **imaginarios puros e impares**: $a_{-k} = -a_k$, y
$\operatorname{Re}\{a_k\} = 0$.

Consecuencias inmediatas, que conviene anotar **antes** de integrar:

- $a_0 = 0$ (el valor medio de una señal impar es cero).
- $b_k = 2\operatorname{Re}\{a_k\} = 0$: **no hay cosenos** en la serie.
- Toda la serie es de **senos**.

### b) Los coeficientes `c_k` y la Ec. (7.16)

Por la Ec. (7.14):

$$c_k = \frac{2}{T}\int_{-T/2}^{T/2} x(t)\sin(k\omega_0 t)\,dt = \frac{2}{2}\int_{-1}^{1} t\,\sin(k\pi t)\,dt$$

El integrando $t\sin(k\pi t)$ es **par** (impar por impar), así que se puede
integrar en medio período y duplicar:

$$c_k = 2\int_0^1 t\,\sin(k\pi t)\,dt$$

Con $\displaystyle\int t\sin(at)\,dt = -\frac{t\cos(at)}{a} + \frac{\sin(at)}{a^2}$
y $a = k\pi$:

$$c_k = 2\left[-\frac{t\cos(k\pi t)}{k\pi} + \frac{\sin(k\pi t)}{(k\pi)^2}\right]_0^1
= 2\left[-\frac{\cos(k\pi)}{k\pi} + 0\right] = -\frac{2\cos(k\pi)}{k\pi}$$

Y como $\cos(k\pi) = (-1)^k$:

$$\boxed{\,c_k = \frac{2(-1)^{k+1}}{k\pi}\,}$$

Valores: $c_1 = \dfrac{2}{\pi}$, $c_2 = -\dfrac{1}{\pi}$, $c_3 = \dfrac{2}{3\pi}$,
$c_4 = -\dfrac{1}{2\pi}$, …

**La serie en forma trigonométrica**, Ec. (7.16), con $b_k = 0$ y $b_0/2 = a_0 = 0$:

$$x(t) = \sum_{k=1}^{\infty} c_k\sin(k\omega_0 t)$$

$$\boxed{\,x(t) = \frac{2}{\pi}\sum_{k=1}^{\infty}\frac{(-1)^{k+1}}{k}\sin(k\pi t)
= \frac{2}{\pi}\left[\sin(\pi t) - \tfrac{1}{2}\sin(2\pi t) + \tfrac{1}{3}\sin(3\pi t) - \dots\right]\,}$$

> **Usar la Ec. (7.16) con el signo $+$ junto con la Ec. (7.14)**, que es la
> pareja consistente. El libro tiene un problema de signo en esa página: si se
> mezcla con la definición vía la fase (Ecs. 7.12–7.13), la serie sale invertida.
> Está desarrollado en `../resumenes-hablados/05-serie-de-fourier.md`.

### c) Los `a_k` por los puentes

$$a_k = \tfrac{1}{2}\big(b_k - j\,c_k\big) = \tfrac{1}{2}\big(0 - j\,c_k\big) = -\frac{j\,c_k}{2}$$

$$a_k = -\frac{j}{2}\cdot\frac{2(-1)^{k+1}}{k\pi} = \frac{j\,(-1)^{k}}{k\pi}$$

$$\boxed{\,a_0 = 0, \qquad a_k = \frac{j\,(-1)^k}{k\pi}\,}$$

Son **imaginarios puros** ✓, como predijo la simetría. Y son impares:

$$a_{-k} = \frac{j(-1)^{-k}}{-k\pi} = -\frac{j(-1)^{k}}{k\pi} = -a_k \ \checkmark$$

**Verificación por integración directa de $a_1$:**

$$a_1 = \frac{1}{T}\int_{-1}^{1} t\,e^{-j\pi t}\,dt = \frac{1}{2}\int_{-1}^{1} t\big[\cos(\pi t) - j\sin(\pi t)\big]dt$$

- $t\cos(\pi t)$ es **impar** ⟹ su integral en $[-1,1]$ es **cero**.
- $t\sin(\pi t)$ es **par** ⟹ su integral vale $2\int_0^1 t\sin(\pi t)dt = 2/\pi$
  (calculado arriba con $k=1$).

$$a_1 = \frac{1}{2}\big(0 - j\cdot\tfrac{2}{\pi}\big) = -\frac{j}{\pi}$$

Y la fórmula da $a_1 = \dfrac{j(-1)^1}{\pi} = -\dfrac{j}{\pi}$ ✓

> **El truco de la paridad ahorra la mitad del trabajo.** Partir $e^{-jk\omega_0t}$
> en coseno menos $j$ por seno y descartar la mitad impar es más rápido y menos
> propenso a error que integrar por partes la exponencial completa.

### d) Verificación en `t = 0,5`

La señal vale $x(0{,}5) = 0{,}5$. La serie:

$$\frac{2}{\pi}\left[\sin\tfrac{\pi}{2} - \tfrac{1}{2}\sin\pi + \tfrac{1}{3}\sin\tfrac{3\pi}{2} - \tfrac{1}{4}\sin 2\pi + \tfrac{1}{5}\sin\tfrac{5\pi}{2} - \dots\right]$$

$$= \frac{2}{\pi}\left[1 - 0 - \frac{1}{3} - 0 + \frac{1}{5} - 0 - \frac{1}{7} + \dots\right]$$

El corchete es la **serie de Leibniz**, igual a $\pi/4$:

$$= \frac{2}{\pi}\cdot\frac{\pi}{4} = \frac{1}{2} = 0{,}5 \ \checkmark$$

### e) Convergencia en `t = 1`

En $t = 1$ la señal tiene un **salto**: viniendo por la izquierda tiende a $1$, y
por la derecha arranca el período siguiente en $-1$.

Todos los senos de la serie valen $\sin(k\pi) = 0$, así que la serie devuelve
**cero**. Y efectivamente:

$$\frac{x(1^-) + x(1^+)}{2} = \frac{1 + (-1)}{2} = 0 \ \checkmark$$

**Por las condiciones de Dirichlet**, en un punto de discontinuidad de salto la
serie converge al **promedio de los límites laterales**. La señal cumple las tres
condiciones (absolutamente integrable en un período, número finito de máximos y
mínimos, número finito de discontinuidades finitas), así que la serie converge en
todo punto.

```grafico
tipo: lineas
titulo: Magnitud del espectro, |a_k|

k, |a_k|
1, 0.3183
2, 0.1592
3, 0.1061
4, 0.0796
5, 0.0637
6, 0.0531
```

Decae como $1/k$, lo típico de una señal **con saltos**. (Si la señal fuera
continua y sólo tuviera quiebres en la derivada —una triangular, por ejemplo— el
espectro decaería como $1/k^2$.)

---

## 4) Valor propio con entrada senoidal

$$\frac{d^2y}{dt^2} + 2\frac{dy}{dt} + 10\,y = 10\,x, \qquad x(t) = 3\sin(3t)$$

### a) Función de transferencia y polos

Suponiendo $y(t) = H(s)e^{st}$, con $dy/dt = H(s)se^{st}$ y
$d^2y/dt^2 = H(s)s^2e^{st}$, y sustituyendo con $x(t) = e^{st}$:

$$H(s)\,(s^2 + 2s + 10)\,e^{st} = 10\,e^{st} \ \Longrightarrow\ \boxed{\,H(s) = \frac{10}{s^2+2s+10}\,}$$

**Polos:**

$$s = \frac{-2 \pm \sqrt{4 - 40}}{2} = \frac{-2 \pm \sqrt{-36}}{2} = \frac{-2 \pm 6j}{2} = -1 \pm 3j$$

Los dos tienen $\operatorname{Re}(s) = -1 < 0$ ⟹ **estable** ✓, así que existe
respuesta permanente.

### b) Valor propio

Paso 1. Pasar a $j\omega$, recordando $(j\omega)^2 = -\omega^2$:

$$H(j\omega) = \frac{10}{(10 - \omega^2) + j2\omega}$$

Paso 2. Evaluar en $\omega_0 = 3$:

$$H(j3) = \frac{10}{(10 - 9) + j6} = \frac{10}{1 + j6}$$

Paso 3. Magnitud y fase. El denominador está en el **primer cuadrante** (parte
real y parte imaginaria positivas), así que el arcotangente de la calculadora
sirve tal cual:

$$\lvert 1 + 6j\rvert = \sqrt{1 + 36} = \sqrt{37} \approx 6{,}0828$$

$$\angle(1+6j) = \arctan\!\left(\frac{6}{1}\right) = \arctan(6) = 1{,}4056 \ \text{rad} \approx 80{,}54^\circ$$

Como el numerador es real positivo, $\angle H = -\angle D$:

$$\boxed{\,H(j3) = \frac{10}{\sqrt{37}}\;e^{-j\,1{,}4056} \approx 1{,}6440\,e^{-j\,80{,}54^\circ}\,}$$

### c) Respuesta permanente

$$y(t) = 3\cdot\frac{10}{\sqrt{37}}\,\sin\!\big(3t - 1{,}4056\big)$$

$$\frac{30}{\sqrt{37}} = \frac{30\sqrt{37}}{37} \approx 4{,}9320$$

$$\boxed{\,y(t) = \frac{30}{\sqrt{37}}\,\sin\!\left(3t - 1{,}4056\right) \approx 4{,}932\,\sin(3t - 80{,}54^\circ)\,}$$

### Por qué la receta sirve igual con un seno

Porque **un seno es un coseno corrido**:

$$\sin(\omega_0 t) = \cos\!\left(\omega_0 t - \frac{\pi}{2}\right)$$

Si se aplica la receta sobre esa forma:

$$y(t) = 3\lvert H\rvert\cos\!\left(3t - \frac{\pi}{2} + \angle H\right)
= 3\lvert H\rvert\sin\!\left(3t + \angle H\right)$$

porque volver a sumar $\pi/2$ convierte el coseno de nuevo en seno. **El $-\pi/2$
entra y sale, así que se cancela.**

Dicho de otro modo: el sistema escala la amplitud y corre la fase **sin importar
desde qué referencia se mida la fase**. Lo único que hay que respetar es
**escribir la salida con la misma función que la entrada**: si entró seno, la
respuesta se escribe con seno; si entró coseno, con coseno. Mezclarlas es meter un
error de $90°$.

### d) ¿Amplifica o atenúa?

$$\lvert H(j3)\rvert = 1{,}644 > 1 \ \Longrightarrow\ \textbf{amplifica}$$

Comparado con la ganancia de continua $H(0) = 10/10 = 1$, el sistema **amplifica
un 64 %** a esta frecuencia.

**Relación con los polos.** Los polos están en $-1 \pm 3j$:

| Cantidad | Valor | Qué significa |
|---|---|---|
| Parte imaginaria | $\pm 3$ | frecuencia de oscilación natural |
| Parte real | $-1$ | amortiguamiento, **chico** comparado con 3 |
| Frecuencia natural $\omega_n = \sqrt{10}$ | $\approx 3{,}16$ | dónde está el pico de la respuesta |

Los polos están **cerca del eje imaginario** (parte real $-1$ contra parte
imaginaria $3$): es un sistema **poco amortiguado**, y por eso tiene un **pico de
resonancia** alrededor de $\omega \approx 3{,}16$. La entrada está en
$\omega = 3$, casi justo ahí, y por eso se amplifica.

> **El control conceptual:** polos cerca del eje imaginario ⟹ pico de resonancia
> ⟹ amplificación cerca de esa frecuencia. Polos reales y bien a la izquierda
> (como el $-1$ y $-2$ del simulacro 1) ⟹ nada de pico, atenúa monótonamente.

---

## 5) Teoría — Chapra, capítulo 9

### a) Por qué el pivote más grande y no cualquiera distinto de cero

Porque evitar la división entre cero es **sólo la mitad del problema**. La otra
mitad es el **error de redondeo**.

En la eliminación, cada fila se modifica con el factor

$$f = \frac{a_{ik}}{a_{kk}}$$

Si el pivote $a_{kk}$ es chico comparado con los elementos de su columna, $f$ sale
**grande**, y al hacer $\text{fila}_i \leftarrow \text{fila}_i - f\cdot\text{fila}_k$
se restan números de magnitudes muy distintas: **se pierden cifras
significativas**. Y como cada paso usa el resultado del anterior, ese error se
propaga a todos los pasos siguientes (sección 9.3.2).

Elegir el elemento de **mayor valor absoluto** hace que $|f| \le 1$ siempre, lo
que **acota la amplificación del error**. Un pivote apenas distinto de cero
evitaría la división por cero pero daría un resultado numéricamente inútil.

### b) Determinante exactamente cero

Si $D = 0$, el sistema es **singular**. Entonces:

- **No tiene solución**, o
- **tiene infinitas soluciones**.

Nunca tiene solución única.

**Interpretación gráfica** (figura 9.2 del libro, caso de dos ecuaciones): como

$$D = a_{11}a_{22} - a_{12}a_{21} = 0 \ \Longleftrightarrow\ \frac{a_{11}}{a_{12}} = \frac{a_{21}}{a_{22}}$$

las dos rectas tienen **exactamente la misma pendiente**. Hay dos casos:

| Caso | Gráfico | Soluciones |
|---|---|---|
| Rectas **paralelas** distintas | nunca se cortan | **ninguna** |
| Rectas **coincidentes** | son la misma recta | **infinitas** |

Y el caso de **mal condicionamiento** es el intermedio: pendientes *casi*
iguales, $D \approx 0$, las rectas se cortan pero con un ángulo tan chico que el
punto de intersección es visualmente —y numéricamente— ambiguo.

### c) El escalamiento

**Para qué sirve:** para sacarle al determinante (y a la comparación de
coeficientes) el efecto de la magnitud de las ecuaciones. Se normaliza cada
renglón de modo que **su elemento máximo valga 1**.

Sirve en dos frentes:

1. **Para juzgar el condicionamiento.** Sin escalar, el mismo sistema mal
   condicionado del Ejemplo 9.7 tiene $D = -0{,}2$ o $D = -20$ según por cuánto se
   lo haya multiplicado. Escalado, da $-0{,}05$ en los dos casos: ahora el
   número sí informa.
2. **Para decidir el pivote.** Sin escalar, el pivoteo parcial puede elegir un
   elemento que parece grande sólo porque **toda su fila** es grande. Comparar
   los coeficientes escalados elige el pivote que de verdad domina su renglón.

**Qué NO modifica:** la **solución del sistema**. Multiplicar una ecuación por una
constante no la cambia —es la misma recta—, y por eso tampoco cambia el
condicionamiento real del problema. El libro lo dice explícito: *"la
multiplicación de una ecuación por una constante no tiene efecto en su
solución"*. Lo único que cambia es el **determinante**, que resulta ser un
indicador relativo y no absoluto.

### d) Por qué el sistema de la Ec. (9.35) es lineal

Porque **Newton-Raphson no resuelve el problema no lineal: lo reemplaza por una
aproximación lineal en cada iteración.**

Se escribe la **serie de Taylor** de cada $f_k$ alrededor del punto actual
$\{X_i\}$ y **se trunca en el término de primer orden** (Ec. 9.32). Después se
iguala a cero el valor de cada función en la iteración siguiente, que es lo que
pasa en la raíz. El resultado (Ec. 9.33) es

$$[Z]\{X_{i+1}\} = -\{F_i\} + [Z]\{X_i\}$$

y acá está la clave: **las únicas incógnitas son los $x_{k,i+1}$**, y aparecen
elevados a la primera potencia y sin productos entre sí. Todo lo demás —el
jacobiano $[Z]$ y el vector $\{F_i\}$— está **evaluado en el punto actual**, o sea
que son **números conocidos** en esa iteración.

Por eso se puede resolver con eliminación de Gauss, y por eso el capítulo 9 es
prerrequisito del método. La no linealidad **no desaparece**: reaparece en que
hay que **iterar**, porque $[Z]$ y $\{F_i\}$ cambian en cada paso. La curva se
reemplaza por su tangente, se resuelve el problema lineal, y se vuelve a
linealizar en el punto nuevo.

### e) El costo cúbico al duplicar las ecuaciones

> **Corregido el 29/11/2026.** Este inciso decía antes que el costo era $n^3/3$. El
> conteo del libro (Tabla 9.1) es **$2n^3/3$**: cuenta por separado las
> multiplicaciones/divisiones ($\approx n^3/3$) y las sumas/restas ($\approx n^3/3$), y
> **suma las dos**. El $n^3/3$ es solo la mitad. **Esta pregunta cayó textual en el
> parcial del 25/11.**

El costo de la eliminación de Gauss, según la Tabla 9.1:

| Etapa | FLOP |
|---|---|
| Eliminación hacia adelante | $\dfrac{2n^3}{3} + O(n^2)$ |
| Sustitución hacia atrás | $n^2 + O(n)$ |
| **Total** | $\dfrac{2n^3}{3} + O(n^2)$ |

Como el esfuerzo crece con el **cubo** de $n$, duplicar el número de ecuaciones
multiplica el trabajo por

$$\frac{2(2n)^3/3}{2n^3/3} = 2^3 = \boxed{8}$$

**Ocho veces más operaciones**, no el doble. El factor $2/3$ se cancela: la conclusión
no depende de la constante, solo del exponente.

| $n$ | FLOP aproximados ($2n^3/3$) |
|---|---|
| 10 | $\approx 667$ |
| 20 | $\approx 5\,333$ |
| 100 | $\approx 667\,000$ |
| 200 | $\approx 5{,}3$ millones |

Consecuencias prácticas:

- El **término cúbico domina** sobre los de orden $n^2$ (la sustitución hacia
  atrás), así que para sistemas grandes casi todo el tiempo se va en la
  eliminación hacia adelante. Optimizar la sustitución no sirve de nada.
- Por eso tiene sentido la **descomposición LU**: si hay que resolver con varios
  vectores $\{b\}$ distintos, se hace **una sola vez** el trabajo $2n^3/3$ y
  después cada $\{b\}$ nuevo cuesta sólo $n^2$. Con Gauss habría que repetir
  todo desde cero cada vez.
- Y por eso, para sistemas muy grandes, **dispersos y diagonalmente dominantes**,
  conviene un método **iterativo** como Gauss-Seidel, cuyo costo por iteración es
  del orden de $n^2$ y que no toca los ceros de la matriz.
