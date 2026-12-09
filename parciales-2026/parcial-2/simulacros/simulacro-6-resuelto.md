# Simulacro 6 — Resolución

> No abrir hasta haber resuelto `simulacro-6.md`.

Puntaje sugerido: 25 puntos cada ejercicio. Aprobás con 60.

[TOC]

---

## 1) Respuesta al impulso de tres sistemas

### a) $y[n] = x[n] + x[n-1] + x[n-2] + x[n-3]$

No recursivo. Los coeficientes de la entrada son $h[n]$:

$$\boxed{\,h[n] = \delta[n] + \delta[n-1] + \delta[n-2] + \delta[n-3]\,}$$

$$h[n] = \{\,1,\ 1,\ 1,\ 1\,\} \quad \text{para } n = 0,1,2,3$$

**Qué hace este sistema:** suma las últimas cuatro muestras de la entrada. Es un
**promedio móvil sin normalizar**; si se dividiera por 4 sería el promedio propiamente
dicho. Es el filtro suavizador más simple que existe: atenúa las variaciones rápidas y
deja pasar las lentas.

$$\sum_n h[n] = 4 \ \Longrightarrow\ \text{ganancia de continua} = 4$$

FIR de 4 muestras, por lo tanto **estable** siempre.

### b) $y[n] - 0{,}8\,y[n-1] = 3x[n]$

$$y[n] = 0{,}8\,y[n-1] + 3x[n]$$

Con el impulso de entrada ($x \to \delta$, $y \to h$):

$$h[n] = 0{,}8\,h[n-1] + 3\,\delta[n]$$

| $n$ | $0{,}8\,h[n-1]$ | $3\delta[n]$ | $h[n]$ |
|---|---|---|---|
| 0 | $0$ | $3$ | $\mathbf{3}$ |
| 1 | $0{,}8(3) = 2{,}4$ | $0$ | $\mathbf{2{,}4}$ |
| 2 | $0{,}8(2{,}4)$ | $0$ | $\mathbf{1{,}92}$ |
| 3 | $0{,}8(1{,}92)$ | $0$ | $\mathbf{1{,}536}$ |

Después del impulso inicial, cada muestra es $0{,}8$ veces la anterior: es una
exponencial decreciente pura.

$$\boxed{\,h[n] = 3\,(0{,}8)^n\,u[n]\,}$$

Ecuación característica: $z - 0{,}8 = 0 \Rightarrow z = 0{,}8$, con
$\lvert z\rvert < 1$ ⟹ **estable**.

**Control por la ganancia de continua:**

$$\sum_{n=0}^{\infty} h[n] = 3\sum_{n=0}^{\infty}(0{,}8)^n = \frac{3}{1-0{,}8} = 15$$

Y de la ecuación en diferencias, si la entrada es constante $x$ y la salida se
estabiliza en $y$: $y - 0{,}8y = 3x \Rightarrow 0{,}2y = 3x \Rightarrow y = 15x$ ✓

### c) $y[n] - y[n-1] + 0{,}25\,y[n-2] = x[n-1]$

$$y[n] = y[n-1] - 0{,}25\,y[n-2] + x[n-1]$$

$$h[n] = h[n-1] - 0{,}25\,h[n-2] + \delta[n-1]$$

| $n$ | $h[n-1]$ | $-0{,}25\,h[n-2]$ | $\delta[n-1]$ | $h[n]$ |
|---|---|---|---|---|
| 0 | $0$ | $0$ | $\delta[-1]=0$ | $\mathbf{0}$ |
| 1 | $0$ | $0$ | $\delta[0]=1$ | $\mathbf{1}$ |
| 2 | $1$ | $0$ | $0$ | $\mathbf{1}$ |
| 3 | $1$ | $-0{,}25$ | $0$ | $\mathbf{0{,}75}$ |
| 4 | $0{,}75$ | $-0{,}25$ | $0$ | $\mathbf{0{,}5}$ |
| 5 | $0{,}5$ | $-0{,}1875$ | $0$ | $\mathbf{0{,}3125}$ |

**Ecuación característica.** Con adelantos, $y[n+2] - y[n+1] + 0{,}25y[n] = x[n+1]$:

$$z^2 - z + 0{,}25 = 0 \ \Longrightarrow\ (z - 0{,}5)^2 = 0 \ \Longrightarrow\ z = 0{,}5 \ \text{(doble)}$$

**Raíz repetida.** La forma general lleva el factor $n$ que exige la Ec. (5.31):

$$h[n] = (A + Bn)(0{,}5)^n$$

Con los valores de la tabla:

- $n=1$: $(A+B)(0{,}5) = 1 \Rightarrow A + B = 2$
- $n=2$: $(A+2B)(0{,}25) = 1 \Rightarrow A + 2B = 4$

Restando: $B = 2$, y entonces $A = 0$.

$$h[n] = 2n(0{,}5)^n u[n] = \boxed{\,n\,(0{,}5)^{\,n-1}u[n]\,}$$

**Verificación:**

| $n$ | $n(0{,}5)^{n-1}$ | Tabla |
|---|---|---|
| 3 | $3(0{,}25) = 0{,}75$ | $0{,}75$ ✓ |
| 4 | $4(0{,}125) = 0{,}5$ | $0{,}5$ ✓ |
| 5 | $5(0{,}0625) = 0{,}3125$ | $0{,}3125$ ✓ |
| 6 | $6(0{,}03125) = 0{,}1875$ | $0{,}1875$ ✓ |

```grafico
tipo: barras
titulo: h[n] con raiz doble en z = 0,5

n, h[n]
0, 0
1, 1
2, 1
3, 0.75
4, 0.5
5, 0.3125
6, 0.1875
7, 0.109375
```

> **El factor $n$ no vuelve inestable al sistema.** Crece, sí, pero linealmente, mientras
> que $(0{,}5)^n$ decae exponencialmente, y **la exponencial siempre gana**. El sistema
> es estable porque $\lvert z\rvert = 0{,}5 < 1$, y se ve en el gráfico: la respuesta
> sube hasta $n=2$ y después cae a cero. Lo único que hace el factor $n$ es retrasar el
> comienzo de la caída.

---

## 2) Respuesta a una exponencial compleja

$$h(t) = 6e^{-t}u(t), \qquad x(t) = 2e^{\,j\sqrt3\,t}$$

### Paso 1 — Función de transferencia

$$H(s) = \int_0^{\infty} 6e^{-\tau}e^{-s\tau}d\tau = \frac{6}{s+1}$$

Polo en $s = -1$ ⟹ **estable**.

### Paso 2 — Valor propio en $\omega_0 = \sqrt3$

$$H(j\sqrt3) = \frac{6}{1 + j\sqrt3}$$

El denominador es el complejo clásico del triángulo de $30$-$60$-$90$:

$$\lvert 1 + j\sqrt3\rvert = \sqrt{1+3} = 2, \qquad \angle(1+j\sqrt3) = \arctan\frac{\sqrt3}{1} = \frac{\pi}{3} = 60^\circ$$

$$\lvert H\rvert = \frac{6}{2} = 3, \qquad \angle H = -\frac{\pi}{3} = -60^\circ$$

$$\boxed{\,H(j\sqrt3) = 3\,e^{-j\pi/3}\,}$$

### Paso 3 — Respuesta

$$y(t) = 2\,H(j\sqrt3)\,e^{j\sqrt3 t} = 2\cdot 3\,e^{-j\pi/3}e^{j\sqrt3 t}$$

$$\boxed{\,y(t) = 6\,e^{\,j(\sqrt3\,t - \pi/3)}\,}$$

### En la forma pedida

$$y(t) = \underbrace{3}_{\text{amplificación}}\times\underbrace{2e^{j\sqrt3 t}}_{x(t)}\ \text{, desfasada } -60^\circ$$

La misma exponencial compleja, con la amplitud **triplicada** y la fase atrasada
$60^\circ$. Acá el sistema sí **amplifica**: la frecuencia de la entrada ($\sqrt3 \approx
1{,}73$) está cerca del polo ($1$), y la ganancia de continua es $H(0) = 6$, bien grande.

> **Dato histórico:** la combinación $\lvert H\rvert$ entero con $\angle H = -\pi/3$ y
> entrada $e^{j\sqrt3 t}$ es exactamente el molde del ejercicio 3 de un parcial viejo de
> 2025 (ver "Discrepancias conocidas" en el `CLAUDE.md`). Allá el sistema era
> $H(s) = 8/(s^2+2s+5)$, que evaluado en $s=j\sqrt3$ también da $\angle = -\pi/3$. No es
> casualidad: los números de $30$-$60$-$90$ son los que dejan fases redondas.

---

## 3) Serie de Fourier de una señal triangular

### a) Período y frecuencia angular

$$\boxed{\,T = 2 \ \text{s}, \qquad \omega_0 = \frac{2\pi}{T} = \pi \ \text{rad/s}\,}$$

### b) Los coeficientes $a_k$

**El valor medio, sin integrar.** La señal es un triángulo que va de $0$ a $1$ y vuelve
a $0$; su promedio es la mitad de la altura:

$$\boxed{a_0 = 0{,}5}$$

**Para $k \ne 0$:**

$$a_k = \frac{1}{T}\int_{-1}^{1}\lvert t\rvert\,e^{-jk\pi t}\,dt = \frac{1}{2}\int_{-1}^{1}\lvert t\rvert\big[\cos(k\pi t) - j\sin(k\pi t)\big]dt$$

**El truco de la paridad**, que ahorra la mitad del trabajo:

- $\lvert t\rvert\cos(k\pi t)$ es **par** (par por par) ⟹ su integral vale el doble de la
  mitad derecha.
- $\lvert t\rvert\sin(k\pi t)$ es **impar** (par por impar) ⟹ su integral en $[-1,1]$ es
  **cero**.

$$a_k = \frac{1}{2}\cdot 2\int_0^1 t\cos(k\pi t)\,dt = \int_0^1 t\cos(k\pi t)\,dt$$

Con $\displaystyle\int t\cos(at)\,dt = \frac{t\sin(at)}{a} + \frac{\cos(at)}{a^2}$ y
$a = k\pi$:

$$a_k = \left[\frac{t\sin(k\pi t)}{k\pi} + \frac{\cos(k\pi t)}{(k\pi)^2}\right]_0^1$$

En $t=1$: $\dfrac{\sin(k\pi)}{k\pi} + \dfrac{\cos(k\pi)}{(k\pi)^2} = 0 + \dfrac{(-1)^k}{(k\pi)^2}$

En $t=0$: $0 + \dfrac{1}{(k\pi)^2}$

$$\boxed{\,a_k = \frac{(-1)^k - 1}{(k\pi)^2} = \begin{cases}\dfrac{-2}{(k\pi)^2}, & k \text{ impar}\\[8pt] 0, & k \text{ par},\ k\ne0\end{cases}\,}$$

**Controles:**

- Son **reales**, como corresponde a una señal **real y par** ✓
- Son **pares**: $a_{-k} = a_k$ ✓ (el $k$ aparece al cuadrado)
- Las armónicas **pares se anulan**, por la simetría de media onda del triángulo
  respecto de su valor medio.

**Valores:**

$$a_1 = -\frac{2}{\pi^2} = -0{,}2026, \quad a_3 = -\frac{2}{9\pi^2} = -0{,}0225, \quad a_5 = -\frac{2}{25\pi^2} = -0{,}0081$$

### c) Espectros y velocidad de decaimiento

| $k$ | $-5$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $a_k$ | $-0{,}0081$ | 0 | $-0{,}0225$ | 0 | $-0{,}2026$ | 0,5 | $-0{,}2026$ | 0 | $-0{,}0225$ | 0 | $-0{,}0081$ |
| $\lvert a_k\rvert$ | 0,0081 | 0 | 0,0225 | 0 | 0,2026 | 0,5 | 0,2026 | 0 | 0,0225 | 0 | 0,0081 |
| $\theta_k$ | $-\pi$ | — | $-\pi$ | — | $-\pi$ | 0 | $+\pi$ | — | $+\pi$ | — | $+\pi$ |

```grafico
tipo: barras
titulo: Espectro de magnitud |a_k|

k, |a_k|
-5, 0.0081
-4, 0
-3, 0.0225
-2, 0
-1, 0.2026
0, 0.5
1, 0.2026
2, 0
3, 0.0225
4, 0
5, 0.0081
```

```grafico
tipo: barras
titulo: Espectro de fase (radianes)
unidad: rad

k, fase
-5, -3.1416
-4, 0
-3, -3.1416
-2, 0
-1, -3.1416
0, 0
1, 3.1416
2, 0
3, 3.1416
4, 0
5, 3.1416
```

Como todos los $a_k$ con $k\ne0$ son **reales negativos**, la fase vale $\pi$ en todos
ellos; se le pone el signo que haga la fase **impar**, por la misma convención de dibujo
que en el simulacro 5.

**La comparación que pide el enunciado:**

| Señal | Continuidad | Decaimiento de $\lvert a_k\rvert$ | $\lvert a_5\rvert / \lvert a_1\rvert$ |
|---|---|---|---|
| Cuadrada o diente de sierra | tiene **saltos** | $\sim 1/\lvert k\rvert$ | $1/5 = 0{,}20$ |
| **Triangular (esta)** | **continua**, quiebres solo en la derivada | $\sim 1/k^2$ | $1/25 = 0{,}04$ |

**La regla general:** cuanto **más suave** la señal, **más rápido** decae su espectro. Un
salto en la señal da $1/k$; un salto solo en la derivada (un quiebre, como acá) da
$1/k^2$; y así sucesivamente. Se ve en los números: la quinta armónica del triángulo
pesa apenas el 4 % de la primera, mientras que en una cuadrada pesaría el 20 %.

**Consecuencia práctica:** la serie del triángulo **converge mucho más rápido**, y
además **no tiene fenómeno de Gibbs**, porque Gibbs aparece solo en las discontinuidades
y esta señal no tiene ninguna.

### d) Representación por cosenos hasta el quinto armónico

$$x(t) = a_0 + 2\sum_{k=1}^{5}\lvert a_k\rvert\cos(k\omega_0 t + \theta_k)$$

Con $a_0 = 0{,}5$, $\omega_0 = \pi$, fase $\pi$ en todas las armónicas impares (que se
absorbe como un signo menos, ya que $\cos(\alpha+\pi) = -\cos\alpha$), y las pares nulas:

$$\boxed{\,x(t) \approx 0{,}5 - \frac{4}{\pi^2}\left[\cos(\pi t) + \frac{1}{9}\cos(3\pi t) + \frac{1}{25}\cos(5\pi t)\right]\,}$$

Numéricamente:

$$x(t) \approx 0{,}5 - 0{,}4053\cos(\pi t) - 0{,}0450\cos(3\pi t) - 0{,}0162\cos(5\pi t)$$

**Controles.**

En $t=0$, donde la señal vale $0$:

$$0{,}5 - 0{,}4053 - 0{,}0450 - 0{,}0162 = 0{,}0335$$

En $t=1$, donde la señal vale $1$ (los tres cosenos valen $-1$):

$$0{,}5 + 0{,}4053 + 0{,}0450 + 0{,}0162 = 0{,}9665$$

**Un error de apenas 3,3 % con solo tres armónicas**, contra el 5 a 10 % que daban la
cuadrada y el diente de sierra. Eso es el $1/k^2$ trabajando.

**Control exacto con la serie completa.** En $t=0$ la serie da

$$0{,}5 - \frac{4}{\pi^2}\sum_{k \text{ impar}}\frac{1}{k^2} = 0{,}5 - \frac{4}{\pi^2}\cdot\frac{\pi^2}{8} = 0{,}5 - 0{,}5 = 0 \ \checkmark$$

usando la suma conocida $\sum_{k\text{ impar}} 1/k^2 = \pi^2/8$. La serie converge
**exactamente** al valor de la señal, como corresponde a una función continua.

---

## 4) Teoría

### a) Runge-Kutta de cuarto orden

**La idea general de los Runge-Kutta.** Todos los métodos de un paso tienen la forma
$y_{i+1} = y_i + \phi h$, y lo único que cambia entre ellos es **cómo estiman la
pendiente $\phi$**. Euler usa una sola evaluación (la del principio); Heun promedia dos.
Los Runge-Kutta generalizan la idea: **evalúan la pendiente en varios puntos dentro del
intervalo y los combinan con pesos**, elegidos de modo que el resultado coincida con la
serie de Taylor hasta cierto orden.

**El de cuarto orden (RK4)** usa cuatro evaluaciones:

$$y_{i+1} = y_i + \frac{1}{6}\big(k_1 + 2k_2 + 2k_3 + k_4\big)h$$

donde

$$k_1 = f(t_i,\,y_i)$$
$$k_2 = f\!\left(t_i + \tfrac{h}{2},\ y_i + \tfrac{1}{2}k_1h\right)$$
$$k_3 = f\!\left(t_i + \tfrac{h}{2},\ y_i + \tfrac{1}{2}k_2h\right)$$
$$k_4 = f\!\left(t_i + h,\ y_i + k_3h\right)$$

En palabras: una pendiente **al principio** ($k_1$), dos **en el punto medio** ($k_2$ y
$k_3$, la segunda corrigiendo la primera) y una **al final** ($k_4$). El promedio
ponderado le da **doble peso a las dos del medio**, que son las que mejor representan el
intervalo.

**Por qué es el más usado:** tiene la **mejor relación entre exactitud y costo** para la
mayoría de los problemas de ingeniería. El error es de **cuarto orden**: reducir el paso
a la mitad reduce el error a **la dieciseisava parte** ($2^4$). Cuesta cuatro
evaluaciones de $f$ por paso, pero eso permite usar pasos mucho más grandes que Euler o
Heun para la misma exactitud, así que en total sale más barato. Y a diferencia de los
métodos de pasos múltiples, **arranca solo** (no necesita valores previos) y es fácil de
usar con paso variable.

### b) El determinante desde la eliminación de Gauss

**La idea:** la eliminación hacia adelante convierte la matriz en **triangular
superior**, y el determinante de una matriz triangular es simplemente **el producto de
su diagonal**. Como las operaciones de la eliminación no cambian el determinante, basta
con multiplicar la diagonal al final.

$$\boxed{\,D = (-1)^p\ a_{11}\,a'_{22}\,a''_{33}\cdots a^{(n-1)}_{nn}\,}$$

**De dónde sale cada factor:**

- Los $a_{11},\ a'_{22},\ a''_{33},\dots$ son los **pivotes**, o sea los elementos de la
  diagonal de la matriz triangular final. Las comas de arriba indican cuántas veces fue
  modificado cada elemento por la eliminación: $a'_{22}$ es el $a_{22}$ después del
  primer paso, $a''_{33}$ el $a_{33}$ después de dos pasos, y así.
- El $(-1)^p$ viene del **pivoteo**: $p$ es el número de **intercambios de renglones**
  que se hicieron. Cada intercambio **cambia el signo del determinante**, así que hay que
  llevar la cuenta y corregir al final.

**Por qué funciona:** la operación básica de la eliminación es
$\text{fila}_i \leftarrow \text{fila}_i - f\cdot\text{fila}_k$, que es sumarle a un
renglón un múltiplo de otro. Esa operación **no altera el determinante**. La única
operación que sí lo altera es el intercambio de renglones, y por eso es la única que hay
que compensar.

**Lo que esto hace barato:** calcular el determinante por la regla de los cofactores
cuesta del orden de $n!$ operaciones, que es inviable. Por eliminación de Gauss cuesta
$2n^3/3$, lo mismo que resolver el sistema, y de hecho **sale de regalo** si ya lo
estabas resolviendo.

**Para qué sirve:** si $D = 0$, el sistema es **singular** (sin solución o con
infinitas). Si $D$ es **cercano a cero** respecto de la escala de los coeficientes, el
sistema está **mal condicionado**.

### c) Un paso contra pasos múltiples

**Métodos de un paso.** Para calcular $y_{i+1}$ usan **únicamente** $y_i$: toda la
información que necesitan sale del punto actual, aunque evalúen $f$ varias veces dentro
del intervalo.

> *Ejemplos:* **Euler**, **Heun**, el del **punto medio**, y toda la familia
> **Runge-Kutta**.

**Métodos de pasos múltiples.** Para calcular $y_{i+1}$ usan además los valores **ya
calculados** en pasos anteriores: $y_{i-1}$, $y_{i-2}$, etc. Con esos puntos arman un
polinomio que aproxima a $f$ y lo integran, lo que permite estimar bien la pendiente
**reutilizando** evaluaciones viejas.

> *Ejemplos:* **Adams-Bashforth** (explícito, predictor) y **Adams-Moulton** (implícito,
> corrector), que se usan juntos como par predictor-corrector.

**La comparación:**

| | Un paso | Pasos múltiples |
|---|---|---|
| Información que usa | solo $y_i$ | $y_i,\ y_{i-1},\ y_{i-2},\dots$ |
| Evaluaciones nuevas de $f$ por paso | varias (RK4: cuatro) | pocas (a veces una) |
| ¿Arranca solo? | **sí** | **no**: necesita un método de un paso para los primeros valores |
| Cambiar el tamaño del paso | fácil | complicado (hay que recalcular el historial) |
| Costo por paso | mayor | menor |

**Cuándo conviene cada uno.** Los de pasos múltiples ganan cuando **$f$ es cara de
evaluar** y hay que dar **muchísimos pasos**, porque amortizan el trabajo. Los de un paso
ganan en todo lo demás: son más simples, arrancan solos y se adaptan sin problema a un
paso variable. Por eso **RK4 es el caballito de batalla** y los de pasos múltiples
quedan para los casos donde el costo de evaluar $f$ domina todo lo demás.
