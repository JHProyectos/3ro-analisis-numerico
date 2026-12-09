# Parcial 2 de 2026 — resuelto y comparado con los simulacros

Enunciado original: `parcial-2-2026.jpeg`. Tomado el 25/11/2026.

[TOC]

---

## Qué tan cerca estuvieron los simulacros

**Tres de los cuatro ejercicios cayeron dentro de lo preparado.** El cuarto se fue del
alcance anunciado.

| Ej. del parcial | Qué pedía | ¿Estaba preparado? |
|---|---|---|
| **1** — tres sistemas en TD, hallar $h[n]$ | respuesta al impulso, sin condiciones iniciales | **Sí**, punto 3 y Ej. 1 de los tres simulacros |
| **2** — $h(t)=5e^{-4t}u(t)$, entrada $\frac{1}{2}e^{j4t}$ | valor propio, salida amplificada y desfasada | **Sí**, punto 4 y Ej. 4 de los tres simulacros |
| **3** — diente de sierra, $a_k$, espectros, forma cosenoidal | serie de Fourier + **espectros** | **Parcial**: la serie sí, los espectros no |
| **4** — teoría de métodos numéricos | FLOP, pivoteo parcial, **métodos para EDO** | **Parcial**: los dos primeros sí, el tercero no |

### Lo que salió mejor de lo esperado

- **El Ej. 3 es casi el Ej. 3 del simulacro 1.** Ahí pusimos un diente de sierra
  $x(t)=t$ con $T=2$; el parcial puso un diente de sierra $x(t)=t$ con $T=2\pi$. Misma
  señal, misma integración por partes, mismos $a_k$ imaginarios puros.
- **El Ej. 2 es casi el Ej. 4 del simulacro 2.** Ahí dimos $h(t)=4e^{-2t}u(t)$ y pedimos
  la permanente; el parcial dio $h(t)=5e^{-4t}u(t)$. Idéntico, y además el parcial usó la
  exponencial compleja directa, que es el caso **más fácil** de los tres que practicamos
  (no hay que convertir a coseno ni a seno).
- **La Ec. (7.11) cayó**, tal como el profe había marcado, y encima con la fórmula
  impresa en el enunciado.
- **El pivoteo parcial y el conteo de FLOP** eran dos de las cinco preguntas del Ej. 5
  del simulacro 3.

### Los dos huecos reales

**1. Los espectros de magnitud y fase (Ej. 3c).** Es la sección **7.4**, que era el
**punto 6 del plan y quedó sin hacer**. El parcial lo pidió explícitamente: graficar
$\lvert a_k\rvert$ y $\theta_k$ contra $k$, de $k=-5$ a $k=5$. No es difícil una vez que
tenés los $a_k$, pero había que saber que la magnitud es **par** y la fase **impar**, y
que el eje horizontal es $k$ (armónica), no el tiempo.

**2. Los métodos para resolver EDO (Ej. 4c).** Esto **no estaba en el alcance
anunciado**. La foto del pizarrón decía "capítulo 9, secciones 1, 2, 3, 4, 6 y 7". Euler,
Heun y Runge-Kutta son la **Parte 7 de Chapra, capítulos 25 y 26** — otra parte del libro
entera. Es la lección más cara de este parcial: **el alcance escrito no agotó lo que
entró**.

### Lo que preparamos de más y no cayó

Conviene anotarlo para no sobredimensionarlo en el recuperatorio:

- **Convolución discreta** (todo el punto 2 y el Ej. 2 de los tres simulacros). El parcial
  pidió $h[n]$, que es el insumo de la convolución, pero **nunca hizo convolucionar nada**.
- **Entrada cero, estado cero y respuesta total en TD.** No apareció: el Ej. 1 no da
  condiciones iniciales.
- **Estabilidad $\lvert z\rvert<1$.** No la pidió en ningún lado.
- **Chapra 9.3 (mal condicionamiento) y 9.6 (Newton-Raphson multidimensional).** Nada,
  pese a estar en el alcance escrito.

> **El patrón que deja:** el parcial fue **más corto y más mecánico** de lo que
> practicamos. Pide resultados directos ($h[n]$, $a_k$, un gráfico) y no pide ni
> justificaciones de límites de sumatoria ni análisis de estabilidad. Los simulacros
> eran más difíciles que el parcial, que es el error correcto de cometer.

---

## Ejercicio 1 — Respuesta al impulso de tres sistemas en TD

> Dados los siguientes sistemas LTI en tiempo discreto, hallar para cada sistema $h[n]$.

**Antes de arrancar: el enunciado está escrito con atrasos.** Todos los sistemas vienen
en la forma $\sum a_k\,y[n-k]$, que es la convención de la Ec. (5.44). Si vas a usar el
método del libro de la sección 5.5 (Ecs. 5.34, 5.35 y 5.41), **primero hay que reescribir
con adelantos**, porque la Ec. (5.35) usa el $a_N$ del adelanto más alto. Para estos tres
sistemas conviene el camino corto: **recursar con $x[n]=\delta[n]$ y reposo inicial**.

El reposo inicial ($y[n]=0$ para $n<0$) es lo que *define* a $h[n]$: es la respuesta del
sistema al impulso **sin energía almacenada**, o sea pura respuesta de estado cero.

### a) $y[n] = x[n] - 2x[n-2] + x[n-3]$

Este es **no recursivo** (FIR): la salida no depende de salidas anteriores. Entonces
$h[n]$ sale de reemplazar $x$ por $\delta$ y listo, sin recursión:

$$h[n] = \delta[n] - 2\,\delta[n-2] + \delta[n-3]$$

$$\boxed{\,h[n] = \{\,1,\ 0,\ -2,\ 1\,\}\ \text{ para } n = 0,1,2,3\,}$$

> **La regla general:** en un sistema no recursivo, los coeficientes de la entrada
> **son** la respuesta al impulso. $h[n]$ tiene longitud finita, igual al retardo máximo
> más uno: acá 4 muestras.

### b) $y[n] + 2\,y[n-1] = x[n] + x[n-1]$

Recursivo. Se despeja la salida actual:

$$y[n] = -2\,y[n-1] + x[n] + x[n-1]$$

Con $x[n]=\delta[n]$ la salida pasa a llamarse $h[n]$, y con reposo inicial $h[n]=0$
para $n<0$. Conviene escribir la ecuación ya reemplazada, así no se mezclan las letras:

$$h[n] = -2\,h[n-1] + \delta[n] + \delta[n-1]$$

| $n$ | $-2h[n-1]$ | $\delta[n]$ | $\delta[n-1]$ | $h[n]$ |
|---|---|---|---|---|
| 0 | $-2(0)=0$ | $1$ | $0$ | $\mathbf{1}$ |
| 1 | $-2(1)=-2$ | $0$ | $1$ | $\mathbf{-1}$ |
| 2 | $-2(-1)=2$ | $0$ | $0$ | $\mathbf{2}$ |
| 3 | $-2(2)=-4$ | $0$ | $0$ | $\mathbf{-4}$ |
| 4 | $-2(-4)=8$ | $0$ | $0$ | $\mathbf{8}$ |

Desde $n=1$ en adelante no entra nada por la entrada y el sistema evoluciona con su modo
natural, multiplicándose por $-2$ en cada paso. La ecuación característica, pasando a
adelantos ($y[n+1]+2y[n]=x[n+1]+x[n]$), es

$$z + 2 = 0 \ \Longrightarrow\ z = -2$$

así que el modo es $(-2)^n$. La cola arranca en $h[1]=-1$:

$$h[n] = -(-2)^{\,n-1} \quad \text{para } n \ge 1$$

$$\boxed{\,h[n] = \delta[n] - (-2)^{\,n-1}u[n-1]\,}$$

**Forma compacta equivalente.** Como $-(-2)^{n-1} = \tfrac{1}{2}(-2)^n$, se puede escribir
todo junto:

$$h[n] = \tfrac{1}{2}\,\delta[n] + \tfrac{1}{2}\,(-2)^n\,u[n]$$

Verificación: en $n=0$ da $\tfrac12+\tfrac12=1$ ✓; en $n=1$, $\tfrac12(-2)=-1$ ✓; en
$n=2$, $\tfrac12(4)=2$ ✓. Las dos formas son correctas; la primera es más transparente.

**Verificación por el método del libro** (Ecs. 5.34, 5.35 y 5.41). Reescrito con
adelantos, $N=1$, $a_1=1$, $a_0=2$, $b_1=1$, $b_0=1$:

- Ec. (5.35) con $N=1$: la única condición es $y_{zi}[0] = 1/a_N = 1$.
- $y_{zi}[n] = D(-2)^n$ con $y_{zi}[0]=1 \Rightarrow D=1$, o sea $y_{zi}[n]=(-2)^n$.
- Ec. (5.34): $h_f[n] = y_{zi}[n-1]\,u[n-1] = (-2)^{n-1}u[n-1]$.
- Ec. (5.41): $h[n] = b_0h_f[n] + b_1h_f[n+1] = (-2)^{n-1}u[n-1] + (-2)^{n}u[n]$.

En $n=0$: $0+1=1$ ✓. En $n=1$: $1-2=-1$ ✓. En $n=2$: $-2+4=2$ ✓. **Coincide.**

> **Dato al margen:** $\lvert z\rvert = 2 > 1$, así que este sistema es **inestable** y
> $h[n]$ crece sin límite. El parcial no lo preguntó, pero es lo que explica que la tabla
> se vaya a $8, -16, 32,\dots$

### c) $y[n] - 0{,}5\,y[n-2] = 2x[n] - x[n-2]$

Se despeja:

$$y[n] = 0{,}5\,y[n-2] + 2x[n] - x[n-2]$$

Con $x[n]=\delta[n]$ y reposo inicial:

$$h[n] = 0{,}5\,h[n-2] + 2\,\delta[n] - \delta[n-2]$$

| $n$ | $0{,}5\,h[n-2]$ | $2\delta[n]$ | $-\delta[n-2]$ | $h[n]$ |
|---|---|---|---|---|
| 0 | $0{,}5(0)=0$ | $2$ | $0$ | $\mathbf{2}$ |
| 1 | $0{,}5(0)=0$ | $0$ | $0$ | $\mathbf{0}$ |
| 2 | $0{,}5(2)=1$ | $0$ | $-1$ | $\mathbf{0}$ |
| 3 | $0{,}5(0)=0$ | $0$ | $0$ | $\mathbf{0}$ |
| 4 | $0{,}5(0)=0$ | $0$ | $0$ | $\mathbf{0}$ |

**Se corta en $n=2$ y no vuelve nunca.**

$$\boxed{\,h[n] = 2\,\delta[n]\,}$$

**La fila $n=2$ es la clave del ejercicio.** El modo natural aporta $+1$ y el término
$-x[n-2]$ de la entrada aporta $-1$: **se cancelan exactamente**. A partir de ahí la
recursión se alimenta solo de ceros.

**Verificación directa, sin recursar.** Si el sistema fuera simplemente $y[n]=2x[n]$,
¿cumple la ecuación? Reemplazando:

$$y[n] - 0{,}5\,y[n-2] = 2x[n] - 0{,}5\cdot 2x[n-2] = 2x[n] - x[n-2] \ \checkmark$$

Es **idénticamente igual** al lado derecho. O sea que el sistema es, lisa y llanamente,
**un amplificador de ganancia 2**: lo que la ecuación en diferencias disfraza de sistema
de segundo orden con memoria, en realidad no tiene memoria ninguna.

> **Por qué pasa:** la parte recursiva y la parte de la entrada tienen los mismos
> coeficientes salvo un factor 2 ($1,\,-0{,}5$ contra $2,\,-1$). Es una **cancelación
> completa** entre el polo y el cero del sistema. Si en el parcial te sale una tabla que
> se hace cero y se queda en cero, no es un error de cuenta: buscá esta proporcionalidad.

---

## Ejercicio 2 — Valor propio con entrada exponencial compleja

> $h(t) = 5e^{-4t}u(t)$, $x(t) = \tfrac{1}{2}e^{j4t}$. Determinar la respuesta y
> expresarla en la forma de la entrada amplificada y desfasada.

### Paso 1 — La función de transferencia

Como dan $h(t)$ y no la ecuación diferencial, $H(s)$ sale de la integral (Ec. 7.3):

$$H(s) = \int_{-\infty}^{\infty} h(\tau)e^{-s\tau}d\tau = \int_0^{\infty} 5e^{-4\tau}e^{-s\tau}d\tau
= 5\int_0^{\infty} e^{-(s+4)\tau}d\tau$$

$$= 5\left[\frac{e^{-(s+4)\tau}}{-(s+4)}\right]_0^{\infty} = 5\left(0 + \frac{1}{s+4}\right)$$

$$\boxed{\,H(s) = \frac{5}{s+4}\,}$$

El límite superior se anula porque $\operatorname{Re}(s+4)>0$; el polo está en $s=-4$, con
parte real negativa, así que **el sistema es estable** y la respuesta permanente existe.

### Paso 2 — El valor propio a la frecuencia de la entrada

La entrada es $\tfrac12 e^{j4t}$, o sea $\omega_0 = 4$. Hay que evaluar $H(s)$ en
$s = j\omega_0 = j4$:

$$H(j4) = \frac{5}{j4+4} = \frac{5}{4+j4}$$

**Magnitud:**

$$\lvert 4+j4\rvert = \sqrt{16+16} = \sqrt{32} = 4\sqrt{2} \approx 5{,}6569$$

$$\lvert H(j4)\rvert = \frac{5}{4\sqrt{2}} = \frac{5\sqrt{2}}{8} \approx 0{,}8839$$

**Fase.** El denominador $4+j4$ está en el **primer cuadrante** (parte real y parte
imaginaria positivas e iguales), así que el arcotangente sale directo:

$$\angle(4+j4) = \arctan\frac{4}{4} = \arctan(1) = \frac{\pi}{4} = 45^\circ$$

Como el numerador es real positivo, la fase de $H$ es la del denominador **cambiada de
signo**:

$$\angle H(j4) = -\frac{\pi}{4} = -45^\circ$$

$$\boxed{\,H(j4) = \frac{5\sqrt{2}}{8}\,e^{-j\pi/4} \approx 0{,}8839\,e^{-j45^\circ}\,}$$

En forma rectangular, por si la querés: $H(j4) = \tfrac{5}{8}(1-j) = 0{,}625 - 0{,}625j$.

### Paso 3 — La respuesta

Esto es la **propiedad de función propia** (Ec. 7.2): una exponencial compleja entra y
sale la misma exponencial compleja, multiplicada por un número:

$$e^{j\omega_0 t} \ \longrightarrow\ H(j\omega_0)\,e^{j\omega_0 t}$$

Por linealidad, el $\tfrac12$ de la entrada pasa de largo:

$$y(t) = \tfrac{1}{2}\,H(j4)\,e^{j4t} = \tfrac{1}{2}\cdot\frac{5\sqrt{2}}{8}e^{-j\pi/4}\,e^{j4t}$$

$$\boxed{\,y(t) = \frac{5\sqrt{2}}{16}\,e^{\,j(4t - \pi/4)} \approx 0{,}4419\,e^{\,j(4t-45^\circ)}\,}$$

### En la forma pedida: entrada amplificada y desfasada

$$y(t) = \underbrace{0{,}8839}_{\text{factor de amplitud}}\times\ \underbrace{\tfrac12 e^{j4t}}_{x(t)}\ \text{, desfasada } \underbrace{-45^\circ}_{\text{retardo de fase}}$$

Dicho en palabras: **la salida es la misma señal que la entrada, con la amplitud
multiplicada por $0{,}8839$ y la fase atrasada $45^\circ$.** La forma de onda no cambia —
sigue siendo una exponencial compleja de frecuencia 4— y eso es exactamente lo que
significa que $e^{j\omega t}$ sea una función propia del sistema.

Ojo con la palabra "amplificada" del enunciado: el factor es **menor que 1**, así que en
rigor la señal se **atenúa** un 11,6 %. Tiene sentido: el sistema es un pasabajos con
polo en $-4$, y $\omega=4$ ya está justo en la frecuencia de corte, donde la ganancia cae
a $1/\sqrt2$ de la de continua.

**Chequeo con la ganancia de continua:** $H(0) = 5/4 = 1{,}25$. Y
$\lvert H(j4)\rvert = 1{,}25/\sqrt{2} = 0{,}8839$ ✓ — exactamente el factor $1/\sqrt2$ que
corresponde a evaluar un polo simple en $\omega$ igual a la magnitud del polo.

---

## Ejercicio 3 — Serie de Fourier del diente de sierra

> Señal periódica de la figura: una rampa que sube de $0$ a $2\pi$ y cae de golpe, con
> saltos en $t = 0,\ 2\pi,\ 4\pi,\dots$

De la figura se lee el período definido por

$$x(t) = t \quad \text{para } 0 < t < 2\pi$$

### a) Período y frecuencia angular

El patrón se repite cada $2\pi$ (los saltos están en $-2\pi,\ 0,\ 2\pi,\ 4\pi$):

$$\boxed{\,T = 2\pi \ \text{s} \qquad \omega_0 = \frac{2\pi}{T} = \frac{2\pi}{2\pi} = 1 \ \text{rad/s}\,}$$

Que $\omega_0$ dé exactamente 1 simplifica todo lo que sigue: las armónicas quedan en
$k\omega_0 = k$.

### b) Los coeficientes $a_k$

$$a_k = \frac{1}{T}\int_{T} x(t)\,e^{-jk\omega_0 t}\,dt = \frac{1}{2\pi}\int_0^{2\pi} t\,e^{-jkt}\,dt$$

**El término constante, $k=0$**, se calcula aparte porque la exponencial vale 1:

$$a_0 = \frac{1}{2\pi}\int_0^{2\pi} t\,dt = \frac{1}{2\pi}\left[\frac{t^2}{2}\right]_0^{2\pi}
= \frac{1}{2\pi}\cdot\frac{4\pi^2}{2} = \boxed{\pi}$$

Control por interpretación: $a_0$ es el **valor medio** de la señal, y el promedio de una
rampa que va de $0$ a $2\pi$ es $\pi$ ✓. No hacía falta integrar.

**Para $k \ne 0$**, integración por partes con $u=t$ y $dv = e^{-jkt}dt$, de donde
$v = \dfrac{e^{-jkt}}{-jk}$:

$$\int_0^{2\pi} t\,e^{-jkt}dt = \left[\frac{t\,e^{-jkt}}{-jk}\right]_0^{2\pi} - \int_0^{2\pi}\frac{e^{-jkt}}{-jk}\,dt$$

**Primer término.** En $t=2\pi$, $e^{-jk2\pi} = 1$ para todo $k$ entero (es una vuelta
entera). En $t=0$ el factor $t$ anula todo:

$$\left[\frac{t\,e^{-jkt}}{-jk}\right]_0^{2\pi} = \frac{2\pi}{-jk} - 0 = \frac{j2\pi}{k}$$

usando $\dfrac{1}{-j} = j$.

**Segundo término.** La integral de la exponencial sobre un período entero es cero:

$$\int_0^{2\pi} e^{-jkt}dt = \left[\frac{e^{-jkt}}{-jk}\right]_0^{2\pi} = \frac{1-1}{-jk} = 0$$

Entonces:

$$a_k = \frac{1}{2\pi}\cdot\frac{j2\pi}{k} = \frac{j}{k}$$

$$\boxed{\,a_0 = \pi, \qquad a_k = \frac{j}{k} \ \ (k \ne 0)\,}$$

**Control por simetría.** La señal no es par ni impar tal como está (tiene el valor medio
$\pi$ encima), pero si le restás ese valor medio, $x(t)-\pi$ **sí** es impar respecto del
centro del período. Por eso los $a_k$ con $k\ne0$ salen **imaginarios puros**, que es lo
que la tabla de simetrías predice para una señal real e impar ✓

**Control reconstruyendo la serie.** Agrupando $k$ con $-k$:

$$a_k e^{jkt} + a_{-k}e^{-jkt} = \frac{j}{k}e^{jkt} - \frac{j}{k}e^{-jkt} = \frac{j}{k}\big(e^{jkt}-e^{-jkt}\big) = \frac{j}{k}\cdot 2j\sin kt = -\frac{2\sin kt}{k}$$

$$x(t) = \pi - 2\sum_{k=1}^{\infty}\frac{\sin kt}{k}$$

que es la serie clásica del diente de sierra ✓. Evaluada en $t=\pi$ da $\pi-0=\pi$, y la
señal en $t=\pi$ vale efectivamente $\pi$ ✓

### c) Los espectros de magnitud y fase

$$\lvert a_k\rvert = \left\lvert\frac{j}{k}\right\rvert = \frac{1}{\lvert k\rvert}\ (k\ne0), \qquad \lvert a_0\rvert = \pi$$

Para la fase, hay que mirar **en qué eje cae** cada coeficiente:

- Si $k>0$: $a_k = j/k$ es **imaginario positivo** ⟹ $\theta_k = +\pi/2$.
- Si $k<0$: $a_k = j/k$ con $k$ negativo es **imaginario negativo** ⟹ $\theta_k = -\pi/2$.
- Si $k=0$: $a_0 = \pi$ es real positivo ⟹ $\theta_0 = 0$.

| $k$ | $-5$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $\lvert a_k\rvert$ | 0,200 | 0,250 | 0,333 | 0,500 | 1,000 | **3,142** | 1,000 | 0,500 | 0,333 | 0,250 | 0,200 |
| $\theta_k$ | $-\frac{\pi}{2}$ | $-\frac{\pi}{2}$ | $-\frac{\pi}{2}$ | $-\frac{\pi}{2}$ | $-\frac{\pi}{2}$ | $0$ | $+\frac{\pi}{2}$ | $+\frac{\pi}{2}$ | $+\frac{\pi}{2}$ | $+\frac{\pi}{2}$ | $+\frac{\pi}{2}$ |

```grafico
tipo: barras
titulo: Espectro de magnitud |a_k|

k, |a_k|
-5, 0.2
-4, 0.25
-3, 0.3333
-2, 0.5
-1, 1
0, 3.1416
1, 1
2, 0.5
3, 0.3333
4, 0.25
5, 0.2
```

```grafico
tipo: barras
titulo: Espectro de fase (radianes)
unidad: rad

k, fase
-5, -1.5708
-4, -1.5708
-3, -1.5708
-2, -1.5708
-1, -1.5708
0, 0
1, 1.5708
2, 1.5708
3, 1.5708
4, 1.5708
5, 1.5708
```

**Las dos propiedades que hay que nombrar al entregar el gráfico:**

1. **La magnitud es par**: $\lvert a_{-k}\rvert = \lvert a_k\rvert$. El dibujo es
   simétrico respecto del eje vertical.
2. **La fase es impar**: $\theta_{-k} = -\theta_k$. El dibujo es antisimétrico.

Las dos juntas son la **simetría hermítica**, y valen para **cualquier señal real**:
$a_{-k} = \overline{a_k}$. Si en el parcial te sale un espectro de magnitud que no es
simétrico, la cuenta está mal.

Detalle de lectura: la magnitud decae como $1/\lvert k\rvert$, que es el decaimiento
típico de una señal **con saltos**. El salto de altura $2\pi$ en cada período es lo que
hace que las armónicas mueran tan despacio.

### d) Representación por suma de cosenos hasta el quinto armónico

El enunciado da la fórmula, que es la **Ec. (7.11)** del libro:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty}\lvert a_k\rvert\cos(k\omega_0 t + \theta_k)$$

Reemplazando $a_0 = \pi$, $\omega_0 = 1$, $\lvert a_k\rvert = 1/k$ y
$\theta_k = +\pi/2$ (los $k$ de la suma son todos positivos), y truncando en $k=5$:

$$x(t) \approx \pi + 2\sum_{k=1}^{5}\frac{1}{k}\cos\!\left(kt + \frac{\pi}{2}\right)$$

$$\boxed{\,x(t) \approx \pi + 2\cos\!\left(t+\tfrac{\pi}{2}\right) + \cos\!\left(2t+\tfrac{\pi}{2}\right) + \tfrac{2}{3}\cos\!\left(3t+\tfrac{\pi}{2}\right) + \tfrac{1}{2}\cos\!\left(4t+\tfrac{\pi}{2}\right) + \tfrac{2}{5}\cos\!\left(5t+\tfrac{\pi}{2}\right)\,}$$

**Control.** Con $\cos(\alpha + \pi/2) = -\sin\alpha$, esto es

$$x(t) \approx \pi - 2\left[\sin t + \tfrac{1}{2}\sin 2t + \tfrac{1}{3}\sin 3t + \tfrac{1}{4}\sin 4t + \tfrac{1}{5}\sin 5t\right]$$

que es exactamente la serie clásica truncada en 5 que obtuvimos en el inciso b ✓

Evaluando en $t = \pi/2$ (donde la señal vale $\pi/2 \approx 1{,}5708$):

$$\pi - 2\left[1 + 0 - \tfrac13 + 0 + \tfrac15\right] = \pi - 2(0{,}8667) = 3{,}1416 - 1{,}7333 = 1{,}408$$

Da $1{,}408$ contra el valor exacto $1{,}571$: un error del 10 %, razonable para cinco
armónicas en una señal con salto (la convergencia es lenta, justamente por el $1/k$).

---

## Ejercicio 4 — Teoría de métodos numéricos

### a) Cuántas FLOP requiere la eliminación de Gauss

$$\boxed{\,\text{Aproximadamente } \frac{2n^3}{3} \text{ FLOP}\,}$$

El desglose del libro (Tabla 9.1):

| Etapa | FLOP |
|---|---|
| Eliminación hacia adelante | $\dfrac{2n^3}{3} + O(n^2)$ |
| Sustitución hacia atrás | $n^2 + O(n)$ |
| **Total** | $\dfrac{2n^3}{3} + O(n^2)$ |

**Lo que hay que decir además del número:**

- **El esfuerzo se concentra casi todo en la eliminación hacia adelante.** La sustitución
  hacia atrás es de orden $n^2$, despreciable frente a $n^3$ cuando $n$ crece. Optimizar
  la sustitución no sirve de nada.
- **El costo crece con el cubo.** Duplicar el número de ecuaciones multiplica el trabajo
  por $2^3 = 8$. De ahí sale la observación del libro de que *"la cantidad de FLOP
  aumenta casi tres órdenes de magnitud por cada orden de aumento de la dimensión"*: pasar
  de $n=10$ a $n=100$ multiplica el trabajo por mil.
- Por eso, para muchos vectores $\{b\}$ conviene **LU** (se paga el $n^3$ una sola vez y
  cada $\{b\}$ nuevo cuesta $n^2$), y para sistemas grandes y dispersos conviene un
  método **iterativo** como Gauss-Seidel.

> **Cuidado con el factor 2.** El libro cuenta por separado las multiplicaciones/
> divisiones ($\approx n^3/3$) y las sumas/restas ($\approx n^3/3$), y **suma las dos**
> para llegar a $2n^3/3$. Si en algún apunte leés $n^3/3$, eso es solo la mitad del
> conteo. La conclusión del "×8 al duplicar $n$" es la misma con cualquiera de los dos.

### b) Qué es el pivoteo parcial y por qué conviene

**Qué es.** Antes de eliminar con el renglón $k$, se recorre la columna $k$ **desde la
fila $k$ hacia abajo**, se busca el elemento de **mayor valor absoluto**, y si no es el
que está en la diagonal, se **intercambian los dos renglones** para que ese elemento pase
a ser el pivote.

**Por qué conviene — dos razones, y hay que dar las dos:**

1. **Evita la división entre cero.** El método de Gauss simple divide por el pivote
   $a_{kk}$ al calcular el factor $f = a_{ik}/a_{kk}$. Si ese elemento es cero, el método
   se cae. Intercambiando renglones se consigue un pivote distinto de cero (si existe
   alguno; si toda la columna es cero, el sistema es singular).

2. **Reduce el error de redondeo**, que es la razón más importante. Si el pivote es chico
   comparado con los elementos de su columna, el factor $f$ sale **grande**, y al hacer
   $\text{fila}_i \leftarrow \text{fila}_i - f\cdot\text{fila}_k$ se restan números de
   magnitudes muy distintas: se **pierden cifras significativas**. Y como cada paso de la
   eliminación usa el resultado del anterior, ese error se **propaga** a todo lo que
   sigue. Elegir el elemento de mayor valor absoluto garantiza $\lvert f\rvert \le 1$, lo
   que acota la amplificación del error.

**Dos cosas más que suman en la respuesta:**

- Cada intercambio de renglones **cambia el signo del determinante**, de ahí el
  $(-1)^p$ de la fórmula $D = (-1)^p\,a_{11}a'_{22}a''_{33}\cdots$, donde $p$ es el número
  de intercambios.
- Si antes de comparar los coeficientes se **escalan** los renglones (normalizando cada
  uno por su elemento máximo), se evita elegir un pivote que parece grande solo porque
  toda su fila es grande.

### c) Métodos numéricos para resolver EDO

> **Atención: esto no estaba en el alcance anunciado.** Euler, Heun y Runge-Kutta son la
> **Parte 7 de Chapra (capítulos 25 y 26)**, no el capítulo 9. La foto del pizarrón decía
> "cap. 9, secciones 1, 2, 3, 4, 6 y 7". Queda como advertencia para el recuperatorio.

El problema que resuelven todos: dada $\dfrac{dy}{dt} = f(t,y)$ con un valor inicial
$y(t_0)=y_0$, encontrar $y(t)$ avanzando de a pasos de tamaño $h$. Todos tienen la misma
forma general:

$$y_{i+1} = y_i + \phi\,h$$

donde $\phi$ es una **estimación de la pendiente** en el intervalo. Lo único que los
distingue es **cómo estiman esa pendiente**.

**Método de Euler** (o Euler hacia adelante). Usa la pendiente **al principio del
intervalo** y la supone constante en todo el paso:

$$y_{i+1} = y_i + f(t_i, y_i)\,h$$

Es el más simple y el más barato: una evaluación de $f$ por paso. Su defecto es que si la
solución tiene curvatura, la recta tangente se va cada vez más lejos: el error es de
primer orden, o sea que se reduce solo a la mitad cuando se reduce $h$ a la mitad.

**Método de Heun** (predictor-corrector). Corrige el defecto de Euler **promediando dos
pendientes**: la del principio y la del final del intervalo.

- *Predictor:* se estima el valor final con Euler, $y^0_{i+1} = y_i + f(t_i,y_i)h$.
- *Corrector:* se evalúa la pendiente ahí y se promedia con la inicial:

$$y_{i+1} = y_i + \frac{f(t_i,y_i) + f(t_{i+1},y^0_{i+1})}{2}\,h$$

Cuesta dos evaluaciones de $f$ por paso y el error pasa a ser de segundo orden.

**Método del punto medio.** En lugar de promediar los extremos, usa la pendiente **en el
centro del intervalo**: se avanza medio paso con Euler, se evalúa la pendiente ahí, y con
esa pendiente se da el paso completo. También de segundo orden.

**Métodos de Runge-Kutta.** Son la generalización de la idea: combinar varias
evaluaciones de la pendiente dentro del intervalo con pesos elegidos para que el
resultado coincida con la serie de Taylor hasta cierto orden. El más usado es el
**Runge-Kutta de cuarto orden (RK4)**, que combina cuatro pendientes:

$$y_{i+1} = y_i + \frac{1}{6}\big(k_1 + 2k_2 + 2k_3 + k_4\big)h$$

Cuesta cuatro evaluaciones por paso y el error es de cuarto orden. Es el estándar de la
práctica: la mejor relación entre exactitud y costo para la mayoría de los problemas.

**Métodos de pasos múltiples** (Adams-Bashforth, Adams-Moulton). Los anteriores son de
**un solo paso**: para calcular $y_{i+1}$ usan solo $y_i$. Los de pasos múltiples
aprovechan además los valores ya calculados $y_{i-1}, y_{i-2},\dots$ para estimar mejor la
pendiente, con menos evaluaciones nuevas de $f$. A cambio, necesitan arrancar con otro
método y son más complicados de implementar con paso variable.

**El criterio para elegir**, que es lo que vale la pena cerrar:

| Necesidad | Método |
|---|---|
| Entender el concepto, cálculo a mano | Euler |
| Mejor exactitud sin complicarse | Heun o punto medio |
| Uso general, el estándar | **RK4** |
| Muchísimos pasos y $f$ cara de evaluar | pasos múltiples |

---

## Lecciones para el recuperatorio

1. **El alcance escrito no agotó lo que entró.** Cayeron EDO, que son de otra parte del
   libro. **Preguntarle al profe si el recuperatorio mantiene el mismo alcance** y, si
   dice que sí, igual repasar Euler / Heun / RK4 por las dudas.
2. **La sección 7.4 (espectros) entró y no la habíamos cubierto.** Está resuelta en el
   Ej. 3c de acá, pero conviene el resumen propio.
3. **El parcial es más mecánico que los simulacros.** Pide resultados, no
   justificaciones. Pero practicar de más no hizo daño.
4. **El conteo de FLOP es $2n^3/3$, no $n^3/3$.** Error que teníamos en el simulacro 3 y
   que cayó textual en el parcial.
5. **Lo que no entró pero sigue en el alcance escrito:** convolución discreta, entrada
   cero / estado cero en TD, estabilidad $\lvert z\rvert<1$, Chapra 9.3 y 9.6. Puede
   aparecer en el recuperatorio.
