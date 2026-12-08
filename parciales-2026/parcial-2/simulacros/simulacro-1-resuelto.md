# Simulacro 1 — Resolución

> No abrir hasta haber resuelto `simulacro-1.md`.

Puntaje sugerido: 20 puntos cada ejercicio. Aprobás con 60.

[TOC]

---

## 1) Ecuación en diferencias de primer orden

$$y[n] - 0{,}4\,y[n-1] = x[n], \qquad y[-1] = 5, \qquad x[n] = u[n]$$

### a) Ecuación característica y estabilidad

Paso 1. Pasar a la forma con **adelantos**, que es la de la Ec. (5.25).
Reemplazando $n \to n+1$:

$$y[n+1] - 0{,}4\,y[n] = x[n+1]$$

Paso 2. Suponer $y_{zi}[n] = z^n$ en la homogénea:

$$z^{n+1} - 0{,}4\,z^n = 0 \ \Longrightarrow\ z^n(z - 0{,}4) = 0$$

Como $z^n \ne 0$, la **ecuación característica** es

$$z - 0{,}4 = 0 \ \Longrightarrow\ z = 0{,}4$$

Paso 3. **Estabilidad:** $|z| = 0{,}4 < 1$, la raíz cae **dentro del círculo
unitario** ⟹ el sistema es **estable**.

> No confundir con el criterio continuo: acá no se mira $\operatorname{Re}(z)$
> sino **la magnitud**.

### b) Respuesta de entrada cero

Paso 1. Por la Ec. (5.30), con una sola raíz:

$$y_{zi}[n] = C\,(0{,}4)^n$$

Paso 2. Imponer la condición inicial en $n = -1$:

$$y_{zi}[-1] = C\,(0{,}4)^{-1} = \frac{C}{0{,}4} = 2{,}5\,C = 5 \ \Longrightarrow\ C = 2$$

$$\boxed{\,y_{zi}[n] = 2\,(0{,}4)^n\,}$$

Chequeo: $y_{zi}[-1] = 2/0{,}4 = 5$ ✓. Y $y_{zi}[0] = 2$.

### c) Respuesta al impulso

Paso 1. Despejar de la forma con atrasos, con $x[n] = \delta[n]$ y reposo
($h[-1] = 0$):

$$h[n] = 0{,}4\,h[n-1] + \delta[n]$$

Paso 2. Recursar:

| $n$ | Cuenta | $h[n]$ |
|---|---|---|
| 0 | $0{,}4(0) + 1$ | $1$ |
| 1 | $0{,}4(1)$ | $0{,}4$ |
| 2 | $0{,}4(0{,}4)$ | $0{,}16$ |
| 3 | $0{,}4(0{,}16)$ | $0{,}064$ |

Paso 3. El patrón es una geométrica de razón $0{,}4$:

$$\boxed{\,h[n] = (0{,}4)^n\,u[n]\,}$$

> **Regla rápida para primer orden:** si la ecuación es
> $y[n] - a\,y[n-1] = x[n]$, entonces $h[n] = a^n u[n]$. Es el análogo discreto
> de $h(t) = e^{-at}u(t)$ del capítulo 3.

### d) Respuesta de estado cero

Paso 1. Plantear la suma de convolución, Ec. (5.19):

$$y_{zs}[n] = \sum_{m=-\infty}^{\infty} x[m]\,h[n-m] = \sum_{m=-\infty}^{\infty} u[m]\,(0{,}4)^{\,n-m}u[n-m]$$

Paso 2. **Justificar los límites.** De $u[m]$ sale $m \ge 0$; de $u[n-m]$ sale
$m \le n$. La intersección es $0 \le m \le n$, y para $n < 0$ queda **vacía** —
de ahí sale el $u[n]$ del resultado.

$$y_{zs}[n] = \sum_{m=0}^{n} (0{,}4)^{\,n-m}$$

Paso 3. Cambio de variable $k = n-m$ (cuando $m$ va de 0 a $n$, $k$ va de $n$ a 0,
o sea el mismo conjunto):

$$y_{zs}[n] = \sum_{k=0}^{n} (0{,}4)^k = \frac{1 - (0{,}4)^{\,n+1}}{1 - 0{,}4}$$

$$\boxed{\,y_{zs}[n] = \frac{5}{3}\left(1 - (0{,}4)^{\,n+1}\right)u[n]\,}$$

Chequeos:

- $y_{zs}[0] = \tfrac{5}{3}(1 - 0{,}4) = \tfrac{5}{3}(0{,}6) = 1$ ✓ — tiene que
  valer $h[0]\,x[0] = 1$, y además **$y_{zs}[0]$ arranca del reposo**.
- $y_{zs}[1] = \tfrac{5}{3}(1 - 0{,}16) = \tfrac{5}{3}(0{,}84) = 1{,}4$ ✓
  ($= 1 + 0{,}4$).
- $y_{zs}[\infty] = \tfrac{5}{3} \approx 1{,}667 = \dfrac{1}{1-0{,}4}$, que es la
  **ganancia de continua** del sistema ✓.

### e) Respuesta total, transitoria y permanente

Paso 1. Sumar, Ec. (5.26):

$$y[n] = 2(0{,}4)^n + \frac{5}{3}\left(1 - (0{,}4)^{\,n+1}\right), \qquad n \ge 0$$

Paso 2. Simplificar. Como $(0{,}4)^{n+1} = 0{,}4\,(0{,}4)^n$:

$$\frac{5}{3}\cdot 0{,}4\,(0{,}4)^n = \frac{2}{3}(0{,}4)^n$$

$$y[n] = 2(0{,}4)^n - \frac{2}{3}(0{,}4)^n + \frac{5}{3}$$

$$\boxed{\,y[n] = \frac{4}{3}(0{,}4)^n + \frac{5}{3}, \qquad n \ge 0\,}$$

Paso 3. Separar:

| Componente | Expresión | Por qué |
|---|---|---|
| **Transitoria** | $\tfrac{4}{3}(0{,}4)^n$ | tiende a cero cuando $n \to \infty$ |
| **Permanente** | $\tfrac{5}{3}$ | no es cero cuando $n \to \infty$ |

### Chequeo final del ejercicio

Recursando la ecuación original directamente:

$$y[0] = 0{,}4\,y[-1] + x[0] = 0{,}4(5) + 1 = 3$$
$$y[1] = 0{,}4(3) + 1 = 2{,}2$$

Y con la fórmula: $y[0] = \tfrac{4}{3} + \tfrac{5}{3} = 3$ ✓ y
$y[1] = \tfrac{4}{3}(0{,}4) + \tfrac{5}{3} = 0{,}5\overline{3} + 1{,}6\overline{6} = 2{,}2$ ✓

**Siempre hacé este chequeo:** dos o tres pasos de recursión contra la fórmula
cerrada. Es la verificación más barata del ejercicio.

---

## 2) Convolución discreta

$$x[n] = 2\delta[n+1] - \delta[n] + \delta[n-2], \qquad h[n] = \delta[n] + 3\delta[n-1]$$

### Paso 1 — correr la entrada

$x[n-1]$ es $x$ **atrasada** una muestra: cada corrimiento sube en 1.

$$x[n-1] = 2\delta[n] - \delta[n-1] + \delta[n-3]$$

> **Control de signo.** Reemplazando $n \to n-1$ en $\delta[n+1]$ queda
> $\delta[n-1+1] = \delta[n]$. Se corre **hacia la derecha**.

Posiciones de $x[n-1]$: $0$ (amplitud $2$), $1$ (amplitud $-1$), $3$ (amplitud $1$).
Posiciones de $h$: $0$ (amplitud $1$), $1$ (amplitud $3$).

### Paso 2 — los seis productos

Amplitudes se multiplican, posiciones se suman:

| $p$ | $A$ | $q$ | $B$ | $p+q$ | $A\cdot B$ |
|---|---|---|---|---|---|
| $0$ | $2$ | $0$ | $1$ | $0$ | $2$ |
| $0$ | $2$ | $1$ | $3$ | $1$ | $6$ |
| $1$ | $-1$ | $0$ | $1$ | $1$ | $-1$ |
| $1$ | $-1$ | $1$ | $3$ | $2$ | $-3$ |
| $3$ | $1$ | $0$ | $1$ | $3$ | $1$ |
| $3$ | $1$ | $1$ | $3$ | $4$ | $3$ |

### Paso 3 — agrupar

Sólo el índice $1$ se repite: $6 + (-1) = 5$.

$$\boxed{\,y[n] = 2\delta[n] + 5\delta[n-1] - 3\delta[n-2] + \delta[n-3] + 3\delta[n-4]\,}$$

```grafico
tipo: barras
titulo: y[n] = x[n-1] * h[n]

n, y[n]
0, 2
1, 5
2, -3
3, 1
4, 3
```

### Verificaciones

**Rango.** $x[n-1]$ vive en $[0,\,3]$ y $h$ en $[0,\,1]$, así que $y$ tiene que
vivir en $[0+0,\ 3+1] = [0,\,4]$ ✓. Son 5 posiciones, y contando los huecos
interiores $N_x + N_h - 1 = 4 + 2 - 1 = 5$ ✓.

**Suma de amplitudes.**

$$\sum_n x[n-1] = 2 - 1 + 1 = 2, \qquad \sum_n h[n] = 1 + 3 = 4$$

El producto es $8$, y $\sum_n y[n] = 2 + 5 - 3 + 1 + 3 = 8$ ✓.

---

## 3) Serie de Fourier de una señal periódica

$$x(t) = t \ \text{ para } 0 < t < 2, \qquad T = 2$$

Es un **diente de sierra**: sube de 0 a 2 y vuelve a caer.

### a) Frecuencia fundamental

$$\omega_0 = \frac{2\pi}{T} = \frac{2\pi}{2} = \pi \ \ \text{rad/s}$$

### b) Coeficientes espectrales

**El término constante.** Por la ecuación de análisis con $k = 0$:

$$a_0 = \frac{1}{T}\int_0^T x(t)\,dt = \frac{1}{2}\int_0^2 t\,dt = \frac{1}{2}\cdot\frac{t^2}{2}\Big|_0^2 = \frac{1}{2}\cdot 2 = 1$$

**Interpretación:** $a_0$ es el **valor medio** de la señal. Una rampa de 0 a 2
promedia 1 ✓ — se puede responder sin integrar.

**Los $a_k$ con $k \ne 0$.** Ec. (7.9):

$$a_k = \frac{1}{T}\int_0^T x(t)\,e^{-jk\omega_0 t}\,dt = \frac{1}{2}\int_0^2 t\,e^{-jk\pi t}\,dt$$

Por partes, con $u = t$ y $dv = e^{-jk\pi t}dt$:

$$\int_0^2 t\,e^{-jk\pi t}dt = \left[\frac{t\,e^{-jk\pi t}}{-jk\pi}\right]_0^2 + \frac{1}{jk\pi}\int_0^2 e^{-jk\pi t}dt$$

Paso clave: $e^{-jk\pi \cdot 2} = e^{-j2k\pi} = 1$ para todo $k$ entero. Entonces
la segunda integral se anula:

$$\int_0^2 e^{-jk\pi t}dt = \left[\frac{e^{-jk\pi t}}{-jk\pi}\right]_0^2 = \frac{1 - 1}{-jk\pi} = 0$$

y queda sólo el primer término:

$$\int_0^2 t\,e^{-jk\pi t}dt = \frac{2 \cdot 1}{-jk\pi} - 0 = \frac{2}{-jk\pi} = \frac{2j}{k\pi}$$

(usando $\dfrac{1}{-j} = j$). Por lo tanto:

$$\boxed{\,a_0 = 1, \qquad a_k = \frac{j}{k\pi} \ \ (k \ne 0)\,}$$

**Chequeo de simetría hermítica.** Como $x(t)$ es real, tiene que cumplirse
$a_{-k} = \overline{a_k}$:

$$a_{-k} = \frac{j}{-k\pi} = -\frac{j}{k\pi} = \overline{\left(\frac{j}{k\pi}\right)} \ \checkmark$$

**Los $a_k$ son imaginarios puros.** Eso dice la tabla de simetrías que la señal
es **impar respecto de su valor medio** — y efectivamente, $x(t) - 1$ es una
rampa impar alrededor de $t = 1$.

### c) Coeficientes trigonométricos y la Ec. (7.16)

Por los puentes (ver `../resumenes-hablados/05-serie-de-fourier.md`):

$$b_k = 2\operatorname{Re}\{a_k\} = 2(0) = 0$$
$$c_k = -2\operatorname{Im}\{a_k\} = -2\cdot\frac{1}{k\pi} = -\frac{2}{k\pi}$$

**Verificación por integral directa**, Ec. (7.14):

$$c_k = \frac{2}{T}\int_0^T x(t)\sin(k\omega_0 t)\,dt = \int_0^2 t\,\sin(k\pi t)\,dt$$

Con $\displaystyle\int t\sin(at)dt = -\frac{t\cos(at)}{a} + \frac{\sin(at)}{a^2}$ y
$a = k\pi$:

$$c_k = \left[-\frac{t\cos(k\pi t)}{k\pi} + \frac{\sin(k\pi t)}{(k\pi)^2}\right]_0^2
= -\frac{2\cos(2k\pi)}{k\pi} + 0 = -\frac{2}{k\pi} \ \checkmark$$

Y $b_k$ por integral:

$$b_k = \int_0^2 t\cos(k\pi t)\,dt = \left[\frac{t\sin(k\pi t)}{k\pi} + \frac{\cos(k\pi t)}{(k\pi)^2}\right]_0^2 = 0 + \frac{1}{(k\pi)^2} - \frac{1}{(k\pi)^2} = 0 \ \checkmark$$

**La serie en forma trigonométrica**, Ec. (7.16), recordando que
$b_0/2 = a_0 = 1$:

$$x(t) = \frac{b_0}{2} + \sum_{k=1}^{\infty}\big[b_k\cos(k\omega_0 t) + c_k\sin(k\omega_0 t)\big]$$

$$\boxed{\,x(t) = 1 - \frac{2}{\pi}\sum_{k=1}^{\infty}\frac{1}{k}\sin(k\pi t)\,}$$

Desarrollada:

$$x(t) = 1 - \frac{2}{\pi}\left[\sin(\pi t) + \frac{1}{2}\sin(2\pi t) + \frac{1}{3}\sin(3\pi t) + \dots\right]$$

> **La trampa del $b_0$.** El término constante de la Ec. (7.16) es $b_0/2$, no
> $b_0$. Como $b_0 = 2a_0$, da lo mismo escribir $a_0$ directamente — pero si
> ponés $b_0$ sin dividir, el valor medio te queda al doble.

### d) Verificación en `t = 0,5`

La señal vale $x(0{,}5) = 0{,}5$. La serie:

$$1 - \frac{2}{\pi}\left[\sin\!\tfrac{\pi}{2} + \tfrac{1}{2}\sin\pi + \tfrac{1}{3}\sin\tfrac{3\pi}{2} + \tfrac{1}{4}\sin 2\pi + \tfrac{1}{5}\sin\tfrac{5\pi}{2} + \dots\right]$$

$$= 1 - \frac{2}{\pi}\left[1 + 0 - \frac{1}{3} + 0 + \frac{1}{5} - 0 - \frac{1}{7} + \dots\right]$$

El corchete es la **serie de Leibniz**, que vale $\pi/4$:

$$= 1 - \frac{2}{\pi}\cdot\frac{\pi}{4} = 1 - \frac{1}{2} = 0{,}5 \ \checkmark$$

### e) Qué pasa en `t = 1`

En $t = 1$ la señal es continua (vale 1), así que no hay nada raro: todos los
senos valen $\sin(k\pi) = 0$ y la serie devuelve $1$ ✓.

**El salto está en $t = 0$ y $t = 2$** (los extremos del período), donde $x$ pasa
de 2 a 0. Ahí todos los senos también se anulan y la serie devuelve $1$, que es
justamente

$$\frac{x(0^-) + x(0^+)}{2} = \frac{2 + 0}{2} = 1$$

**Por las condiciones de Dirichlet**, en un punto de discontinuidad la serie
converge al **promedio de los límites laterales**, no al valor que la función
tenga ahí. El diente de sierra cumple las tres condiciones (es absolutamente
integrable en un período, tiene un número finito de máximos y mínimos, y un
número finito de discontinuidades finitas), así que la serie converge en todo
punto.

```grafico
tipo: lineas
titulo: Magnitud del espectro, |a_k|
unidad: —

k, |a_k|
0, 1
1, 0.3183
2, 0.1592
3, 0.1061
4, 0.0796
5, 0.0637
```

El espectro decae como $1/k$, que es lo típico de una señal **con
discontinuidades de salto**.

---

## 4) Valor propio y respuesta permanente

$$\frac{d^2y}{dt^2} + 3\frac{dy}{dt} + 2y = 2x, \qquad x(t) = 5\cos\!\left(2t - \frac{\pi}{4}\right)$$

### a) Función de transferencia

Paso 1. Suponer $y(t) = H(s)e^{st}$ y derivar:

$$y = H(s)e^{st}, \qquad \frac{dy}{dt} = H(s)\,s\,e^{st}, \qquad \frac{d^2y}{dt^2} = H(s)\,s^2 e^{st}$$

Paso 2. Sustituir, con $x(t) = e^{st}$:

$$H(s)s^2e^{st} + 3H(s)s\,e^{st} + 2H(s)e^{st} = 2e^{st}$$

Paso 3. Sacar $e^{st}$ de factor común (nunca es cero) y despejar:

$$H(s)\,(s^2 + 3s + 2) = 2 \ \Longrightarrow\ \boxed{\,H(s) = \frac{2}{s^2+3s+2}\,}$$

### b) Estabilidad

$$s^2 + 3s + 2 = (s+1)(s+2) \ \Longrightarrow\ s_1 = -1, \quad s_2 = -2$$

Los dos polos tienen $\operatorname{Re}(s) < 0$ ⟹ **estable**.

> **Por qué hay que verificarlo.** Sin estabilidad, $y_{zi}(t)$ no tiende a cero
> y **no existe la respuesta permanente**: todo el método del capítulo 7 se cae.
> Es la hipótesis, no un adorno.

### c) Valor propio

Paso 1. Pasar a $j\omega$:

$$H(j\omega) = \frac{2}{(j\omega)^2 + 3j\omega + 2} = \frac{2}{(2-\omega^2) + j3\omega}$$

(Recordar que $(j\omega)^2 = -\omega^2$.)

Paso 2. Evaluar en $\omega_0 = 2$:

$$H(j2) = \frac{2}{(2-4) + j6} = \frac{2}{-2 + j6}$$

Paso 3. Magnitud:

$$\lvert -2 + j6\rvert = \sqrt{4 + 36} = \sqrt{40} = 2\sqrt{10} \approx 6{,}3246$$

$$\lvert H(j2)\rvert = \frac{2}{2\sqrt{10}} = \frac{1}{\sqrt{10}} \approx 0{,}3162$$

Paso 4. **Fase — acá está la trampa.** El denominador es $-2 + j6$: parte real
**negativa** y parte imaginaria positiva, o sea **segundo cuadrante**. La
calculadora, con $\arctan(6/(-2)) = \arctan(-3)$, devuelve $-1{,}2490$ rad, que
está en el cuarto cuadrante: **está mal por $\pi$**. El ángulo correcto es

$$\angle(-2+j6) = \pi - \arctan\!\left(\frac{6}{2}\right) = \pi - \arctan(3) = 3{,}1416 - 1{,}2490 = 1{,}8926 \ \text{rad}$$

Como el numerador es real positivo, $\angle H = -\angle D$:

$$\boxed{\,H(j2) = \frac{1}{\sqrt{10}}\;e^{-j\,1{,}8926} \approx 0{,}3162\,e^{-j\,108{,}43^\circ}\,}$$

### d) Respuesta permanente

Por la receta — **la magnitud multiplica, la fase se suma**:

$$y(t) = 5\cdot\frac{1}{\sqrt{10}}\cos\!\left(2t - \frac{\pi}{4} - 1{,}8926\right)$$

$$\frac{5}{\sqrt{10}} = \frac{5\sqrt{10}}{10} = \frac{\sqrt{10}}{2} \approx 1{,}5811$$

$$-\frac{\pi}{4} - 1{,}8926 = -0{,}7854 - 1{,}8926 = -2{,}6780 \ \text{rad}$$

$$\boxed{\,y(t) = \frac{\sqrt{10}}{2}\cos\!\left(2t - 2{,}6780\right) \approx 1{,}581\cos(2t - 153{,}4^\circ)\,}$$

### Chequeos

- **La frecuencia no cambió:** entró $2$ rad/s, salió $2$ rad/s ✓. Eso es lo que
  significa "función propia".
- **Ganancia de continua:** $H(0) = 2/2 = 1$. A $\omega = 2$ el sistema atenúa a
  $0{,}316$: es un **pasabajos**, coherente con polos reales en $-1$ y $-2$ ✓.
- **La fase se atrasó** más de $90°$: con dos polos, el atraso tiende a $180°$ a
  alta frecuencia, y $108°$ está en camino ✓. Si te hubiera dado un adelanto,
  el error es el cuadrante.

---

## 5) Teoría — Chapra, capítulo 9

### a) Por qué "simple" y qué puede fallar

Se le llama **simple** porque durante la eliminación hacia adelante y la
sustitución hacia atrás **no se toma ninguna precaución**: se divide por el
elemento de la diagonal tal como viene. La dificultad es que ese elemento, el
**pivote**, puede ser **cero** (división entre cero) o **muy cercano a cero**
(error de redondeo enorme, porque el factor $f = a_{ik}/a_{kk}$ se dispara).

Ejemplo del libro (sección 9.3.1), donde falla en el primer paso:

$$\begin{aligned}
2x_2 + 3x_3 &= 8\\
4x_1 + 6x_2 + 7x_3 &= -3\\
2x_1 + x_2 + 6x_3 &= 5
\end{aligned}$$

Acá $a_{11} = 0$, así que la normalización del primer renglón divide entre cero.
**El sistema tiene solución** — el problema es del método, no del sistema. Se
arregla con **pivoteo** (sección 9.4.2): intercambiar renglones.

### b) Sistemas mal condicionados

Un sistema es **mal condicionado** cuando un cambio pequeño en uno o más
coeficientes provoca un cambio **grande** en la solución. (Bien condicionado es
lo contrario: cambio chico → cambio chico.) Geométricamente, las rectas se cortan
con un ángulo muy chico y es difícil ver dónde.

**Relación con el determinante:** si las pendientes son casi iguales,
$a_{11}a_{22} \approx a_{12}a_{21}$, o sea

$$a_{11}a_{22} - a_{12}a_{21} \approx 0$$

que es el determinante. **Un sistema mal condicionado tiene determinante cercano
a cero.** Si vale exactamente cero, el sistema es **singular**: no tiene solución
o tiene infinitas.

**Por qué sustituir no alcanza** — el Ejemplo 9.6 del libro:

$$x_1 + 2x_2 = 10, \qquad 1{,}1x_1 + 2x_2 = 10{,}4$$

da $(4,\,3)$. Cambiando $1{,}1$ por $1{,}05$, la solución salta a $(8,\,1)$.
Sustituyendo la solución **errónea** $(8,\,1)$ en el sistema original:

$$8 + 2(1) = 10 \ \checkmark \qquad 1{,}1(8) + 2(1) = 10{,}8 \ \text{contra } 10{,}4$$

La primera ecuación da exacto y la segunda falla por poco: **la prueba de error
es lo bastante cercana como para hacer creer que la solución es buena**. Por eso
en sistemas mal condicionados la sustitución no es garantía.

**Y hay un problema extra: el escalamiento.** El determinante se puede inflar
multiplicando ecuaciones por una constante, sin cambiar la solución. En el
Ejemplo 9.7, el mismo sistema mal condicionado pasa de $D = -0{,}2$ a $D = -20$
al multiplicar por 10. La forma de sacarle ese efecto es **escalar** para que el
elemento máximo de cada renglón sea 1: ahí el determinante queda $-0{,}05$,
chico, y la comparación recupera sentido.

### c) Pivoteo parcial

Antes de eliminar con el renglón $k$, se busca en la **columna $k$**, de la fila
$k$ hacia abajo, el elemento de **mayor valor absoluto**, y se **intercambian
renglones** para ponerlo como pivote.

Para qué sirve: evita el pivote nulo, y al hacer el pivote lo más grande posible
mantiene chicos los factores $f = a_{ik}/a_{kk}$, lo que **reduce la
propagación del error de redondeo**.

(Si además se intercambian **columnas**, es **pivoteo completo** — más potente,
pero hay que llevar la cuenta del reordenamiento de las incógnitas, y por eso
casi no se usa.)

**Efecto sobre el determinante.** El determinante se calcula como el producto de
la diagonal del sistema triangular (Cuadro 9.1), pero **cada intercambio de
renglones le cambia el signo**. Por eso:

$$D = (-1)^p\; a_{11}\,a'_{22}\,a''_{33}\cdots$$

donde $p$ es el **número de pivoteos** realizados. Olvidar el $(-1)^p$ es el
error típico.

### d) Gauss contra Gauss-Jordan

| | **Eliminación de Gauss** | **Gauss-Jordan** |
|---|---|---|
| Qué elimina | sólo **debajo** de la diagonal | **arriba y abajo** de la diagonal |
| Resultado | matriz **triangular superior** | matriz **identidad** |
| Diagonal | queda como quede | se normaliza a 1 |
| Hace falta sustituir hacia atrás | **sí** | **no**: las soluciones aparecen directamente en la columna de términos independientes |
| Esfuerzo de cálculo | menor | **~50 % más operaciones** |

**Conviene Gauss.** Gauss-Jordan parece más cómodo porque evita la sustitución
hacia atrás, pero el trabajo extra de eliminar también hacia arriba supera lo
que se ahorra. El libro lo usa sobre todo como paso conceptual hacia el cálculo
de la **matriz inversa**.

### e) Sistemas no lineales por Newton-Raphson multidimensional

Dado el sistema no lineal (Ec. 9.31)

$$f_1(x_1,\dots,x_n) = 0, \quad \dots, \quad f_n(x_1,\dots,x_n) = 0$$

se escribe para cada ecuación una **expansión en serie de Taylor** truncada en el
término lineal (Ec. 9.32), se iguala a cero el valor de cada función en la
iteración siguiente —que es lo que pasa en la raíz— y queda un **sistema lineal**
en las incógnitas $x_{i+1}$.

**La matriz $[Z]$ es el jacobiano** (Ec. 9.34): sus elementos son las derivadas
parciales $\partial f_k/\partial x_j$ evaluadas en la iteración actual.

$$[Z] = \begin{bmatrix}
\partial f_1/\partial x_1 & \cdots & \partial f_1/\partial x_n\\
\vdots & & \vdots\\
\partial f_n/\partial x_1 & \cdots & \partial f_n/\partial x_n
\end{bmatrix}$$

En cada iteración se resuelve el sistema **lineal** de la Ec. (9.35):

$$[Z]\{X_{i+1}\} = -\{F_i\} + [Z]\{X_i\}$$

**con eliminación de Gauss**, y se repite hasta converger. Ésa es la conexión del
capítulo: *un problema no lineal se resuelve resolviendo muchos sistemas
lineales*. Todo lo demás del capítulo 9 es la maquinaria para ese paso.

**Dos desventajas** que el libro señala:

1. **Evaluar $[Z]$ no suele ser fácil** — hay que derivar $n^2$ expresiones. Se
   evita con una variante que aproxima las derivadas por **diferencias finitas**.
2. **Necesita muy buenos valores iniciales** para converger. Como conseguirlos es
   difícil, una alternativa es reformular el sistema como **una sola función**
   (Ec. 9.36)

$$F(x) = \sum_{i=1}^{n}\big[f_i(x_1,\dots,x_n)\big]^2$$

   y **minimizarla**: los $x$ que la minimizan son la solución del sistema. Eso
   cae en regresión no lineal y se ataca con técnicas de optimización. Es más
   lento que Newton-Raphson, pero converge mejor.
