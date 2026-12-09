# Simulacro 5 — Resolución

> No abrir hasta haber resuelto `simulacro-5.md`.

Puntaje sugerido: 25 puntos cada ejercicio. Aprobás con 60.

[TOC]

---

## 1) Respuesta al impulso de tres sistemas

### a) $y[n] = x[n+1] - x[n] + 4x[n-2]$

No recursivo: los coeficientes de la entrada son directamente $h[n]$.

$$\boxed{\,h[n] = \delta[n+1] - \delta[n] + 4\,\delta[n-2]\,}$$

$$h[n] = \{\,1,\ -1,\ 0,\ 4\,\} \quad \text{para } n = -1,\,0,\,1,\,2$$

**Este sistema es no causal.** Tiene una muestra en $n=-1$, o sea que responde **un
instante antes** de que llegue el impulso, porque la salida depende de $x[n+1]$, un valor
futuro de la entrada. Sigue siendo estable (FIR: la suma $\sum\lvert h[n]\rvert = 6$ es
finita), pero no es realizable en tiempo real.

### b) $y[n] - y[n-1] + 0{,}24\,y[n-2] = x[n]$

$$y[n] = y[n-1] - 0{,}24\,y[n-2] + x[n]$$

Con el impulso de entrada ($x \to \delta$, $y \to h$):

$$h[n] = h[n-1] - 0{,}24\,h[n-2] + \delta[n]$$

| $n$ | $h[n-1]$ | $-0{,}24\,h[n-2]$ | $\delta[n]$ | $h[n]$ |
|---|---|---|---|---|
| 0 | $0$ | $0$ | $1$ | $\mathbf{1}$ |
| 1 | $1$ | $0$ | $0$ | $\mathbf{1}$ |
| 2 | $1$ | $-0{,}24$ | $0$ | $\mathbf{0{,}76}$ |
| 3 | $0{,}76$ | $-0{,}24$ | $0$ | $\mathbf{0{,}52}$ |
| 4 | $0{,}52$ | $-0{,}1824$ | $0$ | $\mathbf{0{,}3376}$ |

**Ecuación característica.** Pasando a adelantos ($y[n+2]-y[n+1]+0{,}24y[n] = x[n+2]$):

$$z^2 - z + 0{,}24 = 0 \ \Longrightarrow\ z = \frac{1 \pm \sqrt{1-0{,}96}}{2} = \frac{1\pm 0{,}2}{2}$$

$$z_1 = 0{,}6, \qquad z_2 = 0{,}4$$

Dos raíces **reales y distintas**, las dos con módulo menor que 1 ⟹ **estable**.

**Forma general:** $h[n] = \big(A(0{,}6)^n + B(0{,}4)^n\big)u[n]$. Con los dos primeros
valores de la tabla:

$$n=0:\ A + B = 1 \qquad n=1:\ 0{,}6A + 0{,}4B = 1$$

Sustituyendo $B = 1-A$ en la segunda: $0{,}6A + 0{,}4 - 0{,}4A = 1 \Rightarrow 0{,}2A = 0{,}6$.

$$A = 3, \qquad B = -2$$

$$\boxed{\,h[n] = \big[3(0{,}6)^n - 2(0{,}4)^n\big]u[n]\,}$$

**Verificación:**

| $n$ | $3(0{,}6)^n$ | $-2(0{,}4)^n$ | Suma | Tabla |
|---|---|---|---|---|
| 2 | $1{,}08$ | $-0{,}32$ | $0{,}76$ | $0{,}76$ ✓ |
| 3 | $0{,}648$ | $-0{,}128$ | $0{,}52$ | $0{,}52$ ✓ |
| 4 | $0{,}3888$ | $-0{,}0512$ | $0{,}3376$ | $0{,}3376$ ✓ |

### c) $y[n] + 0{,}81\,y[n-2] = x[n-1]$

$$y[n] = -0{,}81\,y[n-2] + x[n-1]$$

$$h[n] = -0{,}81\,h[n-2] + \delta[n-1]$$

| $n$ | $-0{,}81\,h[n-2]$ | $\delta[n-1]$ | $h[n]$ |
|---|---|---|---|
| 0 | $0$ | $\delta[-1]=0$ | $\mathbf{0}$ |
| 1 | $0$ | $\delta[0]=1$ | $\mathbf{1}$ |
| 2 | $-0{,}81(0)$ | $0$ | $\mathbf{0}$ |
| 3 | $-0{,}81(1)$ | $0$ | $\mathbf{-0{,}81}$ |
| 4 | $-0{,}81(0)$ | $0$ | $\mathbf{0}$ |
| 5 | $-0{,}81(-0{,}81)$ | $0$ | $\mathbf{0{,}6561}$ |

**Ecuación característica.** Con adelantos, $y[n+2] + 0{,}81y[n] = x[n+1]$:

$$z^2 + 0{,}81 = 0 \ \Longrightarrow\ z = \pm\,0{,}9\,j$$

Par **complejo conjugado**, en forma polar $\rho = 0{,}9$, $\theta = \pi/2$. Como
$\rho < 1$, el sistema es **estable**: oscila amortiguado.

> Ojo: $\operatorname{Re}(z) = 0$ y aun así es estable. En tiempo discreto lo que decide
> es la **magnitud**, no la parte real: la frontera es el círculo unitario.

**Forma general para un par complejo**, corrida un lugar porque la respuesta arranca en
$n=1$ (la entrada entra como $x[n-1]$):

$$h[n] = \rho^{\,n-1}\big(A\cos\theta(n-1) + B\sin\theta(n-1)\big)u[n-1]$$

- $n=1$: $\rho^0(A\cos 0 + B\sin 0) = A = 1 \Rightarrow A = 1$
- $n=2$: $0{,}9\,(A\cos\tfrac{\pi}{2} + B\sin\tfrac{\pi}{2}) = 0{,}9B = 0 \Rightarrow B = 0$

$$\boxed{\,h[n] = (0{,}9)^{\,n-1}\cos\!\left(\frac{\pi(n-1)}{2}\right)u[n-1]\,}$$

**Verificación:**

- $n=3$: $(0{,}81)\cos\pi = -0{,}81$ ✓
- $n=5$: $(0{,}9)^4\cos 2\pi = 0{,}6561$ ✓
- $n=7$: $(0{,}9)^6\cos 3\pi = -0{,}5314$, y la recursión da $-0{,}81(0{,}6561) = -0{,}5314$ ✓

```grafico
tipo: barras
titulo: h[n] del sistema c), oscilacion amortiguada

n, h[n]
0, 0
1, 1
2, 0
3, -0.81
4, 0
5, 0.6561
6, 0
7, -0.5314
```

El período de la oscilación es $2\pi/\theta = 4$ muestras: el patrón de signos
$0,\,+,\,0,\,-$ se repite cada cuatro.

---

## 2) Respuesta a una exponencial compleja

$$h(t) = 2e^{-3t}u(t), \qquad x(t) = 3e^{\,j4t}$$

### Paso 1 — Función de transferencia

$$H(s) = \int_0^{\infty} 2e^{-3\tau}e^{-s\tau}d\tau = \frac{2}{s+3}$$

Polo en $s=-3$ ⟹ **estable**.

### Paso 2 — Valor propio en $\omega_0 = 4$

$$H(j4) = \frac{2}{3+j4}$$

Acá aparece el triángulo $3$-$4$-$5$:

$$\lvert 3+j4\rvert = \sqrt{9+16} = 5, \qquad \angle(3+j4) = \arctan\frac{4}{3} = 0{,}9273 \ \text{rad} = 53{,}13^\circ$$

Primer cuadrante, arcotangente directo.

$$\lvert H(j4)\rvert = \frac{2}{5} = 0{,}4, \qquad \angle H(j4) = -0{,}9273 \ \text{rad} = -53{,}13^\circ$$

$$\boxed{\,H(j4) = 0{,}4\,e^{-j\,0{,}9273}\,}$$

### Paso 3 — Respuesta

$$y(t) = 3\,H(j4)\,e^{j4t} = 3(0{,}4)e^{-j0{,}9273}e^{j4t}$$

$$\boxed{\,y(t) = 1{,}2\,e^{\,j(4t - 0{,}9273)} = 1{,}2\,e^{\,j(4t - 53{,}13^\circ)}\,}$$

### En la forma pedida

$$y(t) = \underbrace{0{,}4}_{\text{factor}}\times\underbrace{3e^{j4t}}_{x(t)}\ \text{, desfasada } -53{,}13^\circ$$

La misma exponencial compleja, con la amplitud reducida al **40 %** y la fase atrasada
$53{,}13^\circ$. Acá el sistema **atenúa** bien claramente, porque $\omega = 4$ está por
encima de la frecuencia del polo ($3$): es un pasabajos y la entrada está en la zona de
caída.

**Chequeo:** $H(0) = 2/3 = 0{,}667$, y $0{,}4 < 0{,}667$ ✓ — la ganancia cayó respecto de
la de continua, como corresponde.

---

## 3) Serie de Fourier de un pulso periódico par

### a) Período y frecuencia angular

$$\boxed{\,T = 4 \ \text{s}, \qquad \omega_0 = \frac{2\pi}{T} = \frac{\pi}{2} \ \text{rad/s}\,}$$

### b) Los coeficientes $a_k$

**El valor medio, sin integrar.** El pulso vale 1 durante un ancho de 2 (de $-1$ a $1$)
dentro de un período de 4:

$$\boxed{a_0 = \frac{\text{ancho}}{T} = \frac{2}{4} = 0{,}5}$$

**Para $k\ne0$**, la integral solo corre donde la señal no es cero:

$$a_k = \frac{1}{T}\int_{-1}^{1} e^{-jk\omega_0 t}\,dt = \frac{1}{4}\left[\frac{e^{-jk\omega_0 t}}{-jk\omega_0}\right]_{-1}^{1} = \frac{1}{4}\cdot\frac{e^{-jk\omega_0} - e^{\,jk\omega_0}}{-jk\omega_0}$$

Por Euler, $e^{-j\alpha} - e^{\,j\alpha} = -2j\sin\alpha$:

$$a_k = \frac{1}{4}\cdot\frac{-2j\sin(k\omega_0)}{-jk\omega_0} = \frac{1}{4}\cdot\frac{2\sin(k\omega_0)}{k\omega_0} = \frac{\sin(k\omega_0)}{2\,k\omega_0}$$

Con $\omega_0 = \pi/2$, o sea $k\omega_0 = k\pi/2$:

$$\boxed{\,a_k = \frac{\sin(k\pi/2)}{k\pi}\,}$$

**En forma de sinc**, que es como conviene dejarlo:

$$a_k = \frac{1}{2}\cdot\frac{\sin(k\pi/2)}{k\pi/2} = \frac{1}{2}\,\operatorname{sinc}\!\left(\frac{k\pi}{2}\right)$$

**Controles:**

- En $k\to0$ la sinc tiende a 1, así que $a_k \to 1/2$, que es justo el $a_0$ calculado
  por interpretación ✓ La fórmula **cubre también el $k=0$** por continuidad.
- Los coeficientes son **reales**, que es lo que la tabla de simetrías predice para una
  señal **real y par** ✓ (y esta lo es: $x(-t) = x(t)$).
- Son **pares**: $a_{-k} = a_k$ ✓
- **Las armónicas pares se anulan**, porque $\sin(k\pi/2) = 0$ para $k$ par. Eso es
  propio de un pulso cuyo ancho es exactamente la mitad del período: los ceros de la sinc
  caen justo sobre esas armónicas.

**Valores:**

$$a_1 = \frac{1}{\pi} = 0{,}3183, \quad a_2 = 0, \quad a_3 = -\frac{1}{3\pi} = -0{,}1061, \quad a_4 = 0, \quad a_5 = \frac{1}{5\pi} = 0{,}0637$$

Notar que $a_3$ sale **negativo**: $\sin(3\pi/2) = -1$. Eso es lo que la sinc hace al
cruzar el cero y pasar al lóbulo siguiente.

### c) Espectros de magnitud y fase

Como los $a_k$ son **reales**, la fase solo puede valer $0$ (coeficiente positivo) o
$\pm\pi$ (coeficiente negativo):

| $k$ | $-5$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $a_k$ | 0,064 | 0 | $-0{,}106$ | 0 | 0,318 | 0,500 | 0,318 | 0 | $-0{,}106$ | 0 | 0,064 |
| $\lvert a_k\rvert$ | 0,064 | 0 | 0,106 | 0 | 0,318 | 0,500 | 0,318 | 0 | 0,106 | 0 | 0,064 |
| $\theta_k$ | 0 | — | $-\pi$ | — | 0 | 0 | 0 | — | $+\pi$ | — | 0 |

```grafico
tipo: barras
titulo: Espectro de magnitud |a_k|

k, |a_k|
-5, 0.0637
-4, 0
-3, 0.1061
-2, 0
-1, 0.3183
0, 0.5
1, 0.3183
2, 0
3, 0.1061
4, 0
5, 0.0637
```

```grafico
tipo: barras
titulo: Espectro de fase (radianes)
unidad: rad

k, fase
-5, 0
-4, 0
-3, -3.1416
-2, 0
-1, 0
0, 0
1, 0
2, 0
3, 3.1416
4, 0
5, 0
```

**Dos observaciones que conviene escribir:**

1. **La magnitud es par y la fase es impar** (simetría hermítica), como en toda señal
   real.
2. **Detalle de la fase en $k = \pm3$.** El coeficiente es un número real negativo, y un
   real negativo se puede escribir como $\lvert a\rvert e^{j\pi}$ o
   $\lvert a\rvert e^{-j\pi}$: **son el mismo número**, porque $e^{j\pi} = e^{-j\pi} = -1$.
   Se elige el signo que haga la fase **impar** ($+\pi$ para $k=3$, $-\pi$ para $k=-3$),
   para que el gráfico muestre la antisimetría. No es un resultado distinto, es una
   convención de dibujo.

**El decaimiento.** La envolvente es la sinc, que decae como $1/\lvert k\rvert$ — otra
vez lo típico de una señal **con saltos**.

### d) Representación por cosenos hasta el quinto armónico

$$x(t) = a_0 + 2\sum_{k=1}^{5}\lvert a_k\rvert\cos(k\omega_0 t + \theta_k)$$

Con $a_0 = 0{,}5$, $\omega_0 = \pi/2$, y las armónicas pares nulas:

$$x(t) \approx 0{,}5 + 2\left[0{,}3183\cos\frac{\pi t}{2} + 0{,}1061\cos\!\left(\frac{3\pi t}{2}+\pi\right) + 0{,}0637\cos\frac{5\pi t}{2}\right]$$

$$\boxed{\,x(t) \approx 0{,}5 + 0{,}6366\cos\frac{\pi t}{2} - 0{,}2122\cos\frac{3\pi t}{2} + 0{,}1273\cos\frac{5\pi t}{2}\,}$$

(el $+\pi$ de fase en la tercera armónica se absorbió como un signo menos, ya que
$\cos(\alpha+\pi) = -\cos\alpha$)

**Controles.**

En $t=0$, donde la señal vale $1$:

$$0{,}5 + 0{,}6366 - 0{,}2122 + 0{,}1273 = 1{,}0517$$

Se pasa un 5 %: es el **fenómeno de Gibbs**, el sobrepico que aparece cerca de los saltos
y que no desaparece agregando armónicas.

En $t=2$, el centro del tramo donde la señal vale $0$ (los tres cosenos valen $-1$):

$$0{,}5 - 0{,}6366 + 0{,}2122 - 0{,}1273 = -0{,}0517$$

Simétrico del anterior respecto del valor medio $0{,}5$ ✓ — como tiene que ser, porque la
señal es simétrica entre sus dos niveles.

---

## 4) Teoría

### a) El método de Heun

**La idea.** Euler estima la pendiente **solo al principio** del intervalo y la supone
constante. Si la solución tiene curvatura, eso se aparta. Heun corrige **promediando dos
pendientes**: la del principio y la del final del intervalo.

El problema es que la pendiente al final depende de $y_{i+1}$, que es justamente lo que
no se conoce todavía. De ahí los dos pasos:

**Predictor** — se estima el valor final con Euler:

$$y^0_{i+1} = y_i + f(t_i,y_i)\,h$$

**Corrector** — se evalúa la pendiente en ese valor estimado, se promedia con la
inicial, y se rehace el paso:

$$\boxed{\,y_{i+1} = y_i + \frac{f(t_i,y_i) + f(t_{i+1},\,y^0_{i+1})}{2}\,h\,}$$

**Qué significa predictor-corrector:** una primera fórmula **predice** un valor
aproximado (acá, Euler), y una segunda lo **corrige** usando información que solo se
podía obtener a partir de esa predicción. El corrector se puede además **iterar**,
reemplazando la estimación por el valor corregido y recalculando, hasta que el cambio sea
menor que una tolerancia.

**La ventaja sobre Euler:** el error pasa de **primer a segundo orden**. Reducir el paso
a la mitad reduce el error a la **cuarta parte**, no a la mitad. El precio es **dos
evaluaciones de $f$ por paso** en lugar de una, pero casi siempre compensa: con un paso
mucho más grande se consigue la misma exactitud.

### b) El escalamiento

**En qué consiste:** normalizar cada renglón del sistema dividiéndolo por su elemento de
**mayor valor absoluto**, de modo que el coeficiente máximo de cada ecuación pase a
valer 1.

**Qué NO modifica: la solución.** Multiplicar o dividir una ecuación entera por una
constante da la misma ecuación — es la misma recta, el mismo plano —, así que las
incógnitas no cambian. Tampoco cambia el **condicionamiento real** del problema.

**Qué sí modifica: el determinante**, y con él la utilidad de dos herramientas:

1. **Como indicador de mal condicionamiento.** Sin escalar, el determinante es un valor
   **relativo**, influido por la magnitud de los coeficientes: el mismo sistema puede dar
   $-0{,}2$ o $-20$ según por cuánto se hayan multiplicado sus ecuaciones. Escalado,
   el número pasa a ser comparable y sí informa sobre la condición.

2. **Como criterio de pivoteo.** Sin escalar, el pivoteo parcial puede elegir un elemento
   que parece grande solo porque **toda su fila** es grande, y no porque domine su
   ecuación. Comparando los coeficientes escalados se elige el pivote que de verdad
   manda en su renglón.

> **En la práctica** conviene **escalar solo para decidir** (qué renglón intercambiar, o
> si el sistema está mal condicionado) y hacer **la eliminación con los coeficientes
> originales**, para no introducir errores de redondeo adicionales al dividir.

### c) Por qué el sistema de Newton-Raphson es lineal

**Porque el método no resuelve el problema no lineal: lo reemplaza por una aproximación
lineal en cada iteración.**

El procedimiento es escribir la **serie de Taylor** de cada función $f_k$ alrededor del
punto actual $\{X_i\}$ y **truncarla en el término de primer orden**. Después se impone
que en la iteración siguiente las funciones valgan cero, que es lo que pasa en la raíz.
El resultado es

$$[Z]\{X_{i+1}\} = -\{F_i\} + [Z]\{X_i\}$$

donde $[Z]$ es la **matriz jacobiana**, la de las derivadas parciales
$\partial f_k/\partial x_j$.

**Dónde está la linealidad.** Todo lo que aparece en esa ecuación está **evaluado en el
punto actual** $\{X_i\}$: el jacobiano $[Z]$ y el vector $\{F_i\}$ son **números
conocidos** en esa iteración. Las únicas incógnitas son las $x_{k,i+1}$, y aparecen
**elevadas a la primera potencia y sin productos entre sí**. Eso es, por definición, un
sistema de ecuaciones lineales, y por eso se puede resolver con eliminación de Gauss.
Es la razón por la que el capítulo 9 es prerrequisito de esta sección.

**Dónde quedó la no linealidad.** No desapareció: **reaparece en que hay que iterar**.
El jacobiano y el vector de funciones **cambian en cada paso**, porque se evalúan en un
punto distinto. Geométricamente, el método reemplaza cada curva por su plano tangente en
el punto actual, resuelve ese problema lineal, se mueve al punto nuevo, y vuelve a
linealizar ahí. La solución verdadera se alcanza en el límite, no en un paso.

**Las dos desventajas que el libro señala**, por si las piden junto con esto:

1. Hay que **calcular las derivadas parciales** del jacobiano, lo que puede ser
   engorroso o directamente imposible si las funciones vienen de datos. Alternativa:
   aproximarlas por **diferencias finitas**.
2. Puede **diverger** si el valor inicial no es suficientemente bueno. Alternativa:
   usar primero un método más robusto, o replantear el problema como la **minimización**
   de $F(x) = \sum f_i^2$, que siempre tiene mínimo.
