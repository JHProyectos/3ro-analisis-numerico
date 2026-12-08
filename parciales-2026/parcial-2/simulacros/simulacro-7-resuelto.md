# Simulacro 7 — Resolución

> No abrir hasta haber resuelto `simulacro-7.md`.

Puntaje sugerido: 25 puntos cada ejercicio. Aprobás con 60.

[TOC]

---

## 1) Respuesta al impulso de tres sistemas

### a) $y[n] = x[n] - 2x[n-2] + x[n-5]$

No recursivo: la salida depende solo de la entrada. Los coeficientes de la entrada **son**
$h[n]$, sin ninguna cuenta.

$$\boxed{\,h[n] = \delta[n] - 2\delta[n-2] + \delta[n-5]\,}$$

$$h[n] = \{\,1,\ 0,\ -2,\ 0,\ 0,\ 1\,\} \quad \text{para } n = 0,1,2,3,4,5$$

**Los ceros del medio cuentan.** El sistema es un FIR de **seis muestras de largo**
($n=0$ hasta $n=5$), aunque solo tres sean distintas de cero. Al escribir la secuencia hay
que poner los ceros de $n=1$, $n=3$ y $n=4$: si los salteás, la secuencia queda corrida y
cualquier convolución posterior sale mal.

**La ganancia de continua es cero:**

$$\sum_n h[n] = 1 - 2 + 1 = 0$$

O sea que si entra una constante, sale cero. Este sistema **borra la componente de
continua**. Es la diferencia con los FIR de los simulacros 4 y 6, donde los coeficientes
eran todos positivos y la ganancia daba un número grande.

FIR de largo finito, por lo tanto **estable** siempre: una suma finita de términos finitos
no puede divergir.

### b) $y[n] - y[n-1] = x[n]$

Despejo la salida actual:

$$y[n] = y[n-1] + x[n]$$

Y recurso con $x[n] = \delta[n]$ y reposo inicial ($h[n] = 0$ para $n<0$):

| $n$ | $h[n-1]$ | $\delta[n]$ | $h[n]$ |
|---|---|---|---|
| 0 | $0$ | $1$ | $\mathbf{1}$ |
| 1 | $1$ | $0$ | $\mathbf{1}$ |
| 2 | $1$ | $0$ | $\mathbf{1}$ |
| 3 | $1$ | $0$ | $\mathbf{1}$ |

No decae nunca: el impulso entra una vez, se guarda, y queda guardado para siempre.

$$\boxed{\,h[n] = u[n]\,}$$

**Qué hace este sistema: es un acumulador.** Suma todo lo que entró hasta el momento. Es
el equivalente discreto de un integrador.

$$y[n] = \sum_{m=-\infty}^{n} x[m]$$

**Y acá está lo que hay que ver.** La ecuación característica es

$$z - 1 = 0 \ \Longrightarrow\ z = 1$$

con $\lvert z\rvert = 1$: el polo cae **justo sobre** la circunferencia unitaria, ni
adentro ni afuera. El sistema **no es estable**:

$$\sum_{n=0}^{\infty} \lvert h[n]\rvert = 1 + 1 + 1 + \cdots = \infty$$

Se lo llama **marginalmente estable**. No explota como lo haría un polo con
$\lvert z\rvert>1$ — la respuesta al impulso se queda quieta en uno, no crece —, pero
alcanza con una entrada acotada para que la salida se vaya a infinito: con $x[n] = u[n]$,
la salida es $y[n] = n+1$, una rampa que no para de crecer. Es el contraejemplo clásico
de que **acotada la entrada no implica acotada la salida** si el polo toca la
circunferencia.

### c) $y[n] + 0{,}6\,y[n-1] - 0{,}16\,y[n-2] = x[n]$

$$y[n] = -0{,}6\,y[n-1] + 0{,}16\,y[n-2] + x[n]$$

Recurso con el impulso y reposo inicial:

| $n$ | $-0{,}6\,h[n-1]$ | $0{,}16\,h[n-2]$ | $\delta[n]$ | $h[n]$ |
|---|---|---|---|---|
| 0 | $0$ | $0$ | $1$ | $\mathbf{1}$ |
| 1 | $-0{,}6$ | $0$ | $0$ | $\mathbf{-0{,}6}$ |
| 2 | $0{,}36$ | $0{,}16$ | $0$ | $\mathbf{0{,}52}$ |
| 3 | $-0{,}312$ | $-0{,}096$ | $0$ | $\mathbf{-0{,}408}$ |

Los signos alternan, pero las magnitudes no decaen parejo: eso avisa que hay **dos modos**
mezclados, uno positivo y uno negativo.

**La forma cerrada.** Reescribo con adelantos para armar la característica:

$$z^2 + 0{,}6z - 0{,}16 = 0$$

$$z = \frac{-0{,}6 \pm \sqrt{0{,}36 + 0{,}64}}{2} = \frac{-0{,}6 \pm 1}{2}$$

$$z_1 = 0{,}2 \qquad z_2 = -0{,}8$$

Dos raíces **reales, distintas y de signo opuesto**. Entonces

$$h[n] = \left[\,C_1\,(0{,}2)^n + C_2\,(-0{,}8)^n\,\right] u[n]$$

Impongo los dos primeros valores que ya calculé:

$$h[0] = C_1 + C_2 = 1$$

$$h[1] = 0{,}2\,C_1 - 0{,}8\,C_2 = -0{,}6$$

De la primera, $C_1 = 1 - C_2$. Reemplazando en la segunda:

$$0{,}2 - 0{,}2\,C_2 - 0{,}8\,C_2 = -0{,}6 \ \Longrightarrow\ C_2 = 0{,}8 \ \Longrightarrow\ C_1 = 0{,}2$$

$$h[n] = \left[\,0{,}2\,(0{,}2)^n + 0{,}8\,(-0{,}8)^n\,\right] u[n]$$

Y como $0{,}2\,(0{,}2)^n = (0{,}2)^{n+1}$ y $0{,}8\,(-0{,}8)^n = -(-0{,}8)^{n+1}$, queda
más corto:

$$\boxed{\,h[n] = \left[\,(0{,}2)^{n+1} - (-0{,}8)^{n+1}\,\right] u[n]\,}$$

**Verificación en $n=3$:** $(0{,}2)^4 - (-0{,}8)^4 = 0{,}0016 - 0{,}4096 = -0{,}408$ ✓

**Qué modo manda.** El modo de $-0{,}8$ pesa cuatro veces más que el de $0{,}2$ al
arrancar ($C_2 = 0{,}8$ contra $C_1 = 0{,}2$) y además decae mucho más despacio. Para
$n$ grande, $h[n]$ es prácticamente $-(-0{,}8)^{n+1}$: una exponencial decreciente que
**cambia de signo en cada muestra**. El modo de $0{,}2$ se apaga en tres o cuatro muestras.

Las dos raíces tienen $\lvert z\rvert < 1$ ⟹ **estable**.

**Control por la ganancia de continua:**

$$\sum_{n=0}^{\infty} h[n] = \frac{0{,}2}{1-0{,}2} + \frac{0{,}8}{1+0{,}8} = 0{,}25 + 0{,}4\overline{4} = 0{,}6944$$

Y desde la ecuación en diferencias, con entrada constante $x$ y salida estabilizada en
$y$: $y + 0{,}6y - 0{,}16y = x \Rightarrow 1{,}44\,y = x \Rightarrow y = 0{,}6944\,x$ ✓

---

## 2) Respuesta a una exponencial compleja

> $h(t) = 4e^{-3t}u(t)$, entrada $x(t) = 2e^{-j3t}$.

### Paso 1 — Función de transferencia

De la forma $h(t) = Ke^{-at}u(t)$ sale directo $H(s) = K/(s+a)$:

$$H(s) = \frac{4}{s+3}$$

### Paso 2 — Valor propio en $\omega_0 = -3$

**Acá está el detalle de este ejercicio: la frecuencia es negativa.** La entrada es
$e^{-j3t}$, o sea $e^{j\omega_0 t}$ con $\omega_0 = -3$. Hay que evaluar en
$s = j\omega_0 = -j3$, no en $+j3$:

$$H(-j3) = \frac{4}{-j3 + 3} = \frac{4}{3 - j3}$$

Magnitud y ángulo del denominador:

$$\lvert 3 - j3\rvert = \sqrt{9+9} = 3\sqrt{2} \approx 4{,}2426$$

$$\angle(3 - j3) = \arctan\frac{-3}{3} = -\frac{\pi}{4}$$

Como el denominador divide, su magnitud divide y su ángulo **se resta**:

$$\lvert H(-j3)\rvert = \frac{4}{3\sqrt2} = \frac{2\sqrt2}{3} \approx 0{,}9428$$

$$\angle H(-j3) = 0 - \left(-\frac{\pi}{4}\right) = +\frac{\pi}{4}$$

**El ángulo salió positivo.** Con una frecuencia positiva este sistema atrasaría la señal;
con la frecuencia negativa la adelanta. No es un error de signo: es la propiedad de que
la magnitud de $H(j\omega)$ es **par** y su ángulo es **impar**. Si querés verificarlo,
$H(j3) = 4/(3+j3)$ tiene la misma magnitud y ángulo $-\pi/4$, o sea que
$H(-j3)$ es el conjugado de $H(j3)$.

### Paso 3 — Respuesta

La exponencial compleja es función propia: sale la misma exponencial multiplicada por el
valor propio.

$$y(t) = 2 \cdot H(-j3)\,e^{-j3t} = 2\cdot\frac{2\sqrt2}{3}\,e^{j\pi/4}\,e^{-j3t}$$

$$\boxed{\,y(t) = \frac{4\sqrt2}{3}\,e^{\,j(-3t + \pi/4)} \approx 1{,}886\,e^{\,j(-3t+\pi/4)}\,}$$

### En la forma pedida

| Qué le pasó a la entrada… | cuánto… |
|---|---|
| amplitud multiplicada por… | $\lvert H\rvert = 2\sqrt2/3 \approx 0{,}943$ |
| fase desplazada en… | $\angle H = +\pi/4$, o sea **adelanto** de 45° |
| frecuencia… | **no cambia**: sigue siendo $-3$ |

La amplitud pasó de $2$ a $4\sqrt2/3 \approx 1{,}886$: el sistema **atenúa** un poco,
porque a esta frecuencia ya está fuera de su banda de paso. En continua la ganancia sería
$H(0) = 4/3 \approx 1{,}33$.

---

## 3) Serie de Fourier de un pulso con ciclo de trabajo un cuarto

### a) Período y frecuencia angular

$$T = 4 \qquad\Longrightarrow\qquad \omega_0 = \frac{2\pi}{T} = \frac{\pi}{2}$$

### b) Los coeficientes $a_k$

**El término de continua** es el valor medio: un pulso de altura $2$ y ancho $1$ dentro de
un período de $4$.

$$a_0 = \frac{1}{T}\int_0^{T} x(t)\,dt = \frac{1}{4}\int_0^1 2\,dt = \frac{2}{4} = \frac{1}{2}$$

**Los demás.** La integral solo corre de $0$ a $1$, porque afuera la señal vale cero:

$$a_k = \frac{1}{4}\int_0^1 2\,e^{-jk\pi t/2}\,dt = \frac{1}{2}\int_0^1 e^{-jk\pi t/2}\,dt$$

$$a_k = \frac{1}{2}\left[\frac{e^{-jk\pi t/2}}{-jk\pi/2}\right]_0^1 = \frac{e^{-jk\pi/2} - 1}{-jk\pi} = \frac{1 - e^{-jk\pi/2}}{jk\pi}$$

**Ahora el paso que conviene saber de memoria**, porque es el mismo del Ejemplo 7.6 y el
del diente de sierra: sacar factor común la mitad del exponente para que aparezca un seno.

$$1 - e^{-j\theta} = e^{-j\theta/2}\left(e^{j\theta/2} - e^{-j\theta/2}\right) = e^{-j\theta/2}\cdot 2j\sin\frac{\theta}{2}$$

Con $\theta = k\pi/2$, la mitad es $k\pi/4$:

$$a_k = \frac{e^{-jk\pi/4}\cdot 2j\,\sin(k\pi/4)}{jk\pi}$$

La $j$ se cancela arriba y abajo:

$$\boxed{\,a_k = \frac{2\sin(k\pi/4)}{k\pi}\;e^{-jk\pi/4}\,}$$

Que es exactamente lo que pedía el enunciado: **un número real por una exponencial
compleja**. Llamemos $S_k$ al factor real:

$$S_k = \frac{2\sin(k\pi/4)}{k\pi}$$

**Dos chequeos antes de seguir.**

Primero, el límite en $k\to 0$: como $\sin(k\pi/4) \approx k\pi/4$ para $k$ chico, queda
$S_k \to 2(k\pi/4)/(k\pi) = 1/2$, que es el $a_0$ que calculamos aparte ✓

Segundo, **la forma general del pulso**. Para un pulso de altura $A$ y ancho $\tau$ que
arranca en $t=0$ dentro de un período $T$:

$$a_k = \frac{A\tau}{T}\cdot\frac{\sin(k\omega_0\tau/2)}{k\omega_0\tau/2}\cdot e^{-jk\omega_0\tau/2}$$

Con $A=2$, $\tau=1$, $T=4$: el primer factor da $1/2$, y $k\omega_0\tau/2 = k\pi/4$ ✓
La exponencial es el **desplazamiento**: el pulso no está centrado en el origen sino
corrido media anchura a la derecha, y ese corrimiento es toda la fase.

**Los ceros del espectro.** $S_k = 0$ cuando $\sin(k\pi/4)=0$, o sea cuando $k$ es
**múltiplo de 4**. Eso es consecuencia directa del ciclo de trabajo: ancho $\tau = T/4$
pone ceros cada 4 armónicas. En el simulacro 5, con ciclo de trabajo un medio, los ceros
caían cada 2.

### c) Espectros de magnitud y fase

Los valores, de $k=-5$ a $k=5$:

| $k$ | $-5$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $S_k$ | $-0{,}0900$ | 0 | 0,1501 | 0,3183 | 0,4502 | 0,5 | 0,4502 | 0,3183 | 0,1501 | 0 | $-0{,}0900$ |
| $\lvert a_k\rvert$ | 0,0900 | 0 | 0,1501 | 0,3183 | 0,4502 | 0,5 | 0,4502 | 0,3183 | 0,1501 | 0 | 0,0900 |
| $\theta_k$ | $+\pi/4$ | — | $+3\pi/4$ | $+\pi/2$ | $+\pi/4$ | 0 | $-\pi/4$ | $-\pi/2$ | $-3\pi/4$ | — | $-\pi/4$ |

**De dónde sale cada fase.** Mientras $S_k$ es positivo, la fase es la del exponente y
nada más: $\theta_k = -k\pi/4$. Por eso $k=1,2,3$ dan $-\pi/4$, $-\pi/2$ y $-3\pi/4$: una
recta que baja.

**En $k=5$ se rompe la recta**, y es lo que más se cobra en este ejercicio. Ahí
$\sin(5\pi/4)$ es **negativo**, así que $S_5 < 0$. Un número real negativo aporta $\pi$ de
fase:

$$a_5 = S_5\,e^{-j5\pi/4} = \lvert S_5\rvert\,e^{j\pi}e^{-j5\pi/4} = \lvert S_5\rvert\,e^{-j\pi/4}$$

O sea $\theta_5 = -\pi/4$, no $-5\pi/4$. La recta de fase se quiebra cada vez que el
espectro cruza un cero.

**En $k=\pm4$ la fase no existe**, porque $a_k = 0$. En el gráfico se dibuja como cero,
pero en la hoja conviene escribir una raya y aclararlo: una fase de un número nulo no
significa nada.

**Para los $k$ negativos** no hace falta recalcular nada. Como $x(t)$ es **real**, vale
$a_{-k} = \overline{a_k}$, y de ahí:

$$\lvert a_{-k}\rvert = \lvert a_k\rvert \quad\text{(magnitud par)} \qquad \theta_{-k} = -\theta_k \quad\text{(fase impar)}$$

```grafico
tipo: barras
titulo: Espectro de magnitud

k, magnitud
-5, 0.0900
-4, 0
-3, 0.1501
-2, 0.3183
-1, 0.4502
0, 0.5
1, 0.4502
2, 0.3183
3, 0.1501
4, 0
5, 0.0900
```

```grafico
tipo: barras
titulo: Espectro de fase
unidad: rad

k, fase
-5, 0.7854
-4, 0
-3, 2.3562
-2, 1.5708
-1, 0.7854
0, 0
1, -0.7854
2, -1.5708
3, -2.3562
4, 0
5, -0.7854
```

**Cómo se lee este par de gráficos.** La magnitud es **simétrica respecto del eje
vertical** y la fase es **antisimétrica**: eso no es casualidad del ejercicio, es
obligatorio para toda señal real, y sirve de control. Si te da una magnitud que no es par,
revisá las cuentas antes de seguir.

La magnitud decae como $1/\lvert k\rvert$, porque la señal **tiene saltos**: es la misma
velocidad que la cuadrada del simulacro 4 y el diente de sierra del parcial, y mucho más
lenta que la triangular del simulacro 6, que decaía como $1/k^2$.

### d) Representación por cosenos hasta el quinto armónico

$$x(t) = a_0 + 2\sum_{k=1}^{\infty}\lvert a_k\rvert\cos(k\omega_0 t + \theta_k)$$

Con $\omega_0 = \pi/2$ y los cinco primeros armónicos:

$$x(t) \approx \frac{1}{2} + \frac{2\sqrt2}{\pi}\cos\!\left(\frac{\pi t}{2} - \frac{\pi}{4}\right) + \frac{2}{\pi}\cos\!\left(\pi t - \frac{\pi}{2}\right) + \frac{2\sqrt2}{3\pi}\cos\!\left(\frac{3\pi t}{2} - \frac{3\pi}{4}\right) + \frac{2\sqrt2}{5\pi}\cos\!\left(\frac{5\pi t}{2} - \frac{\pi}{4}\right)$$

En números:

$$x(t) \approx 0{,}5 + 0{,}9003\cos\!\left(\frac{\pi t}{2} - \frac{\pi}{4}\right) + 0{,}6366\cos\!\left(\pi t - \frac{\pi}{2}\right) + 0{,}3003\cos\!\left(\frac{3\pi t}{2} - \frac{3\pi}{4}\right) + 0{,}1801\cos\!\left(\frac{5\pi t}{2} - \frac{\pi}{4}\right)$$

**El cuarto armónico no aparece** porque $a_4 = 0$. No es un olvido: hay que decirlo.

**Verificación en el salto.** En $t=0$ la señal salta de $0$ a $2$, así que la serie tiene
que converger al punto medio, $1$:

$$0{,}5 + 0{,}9003(0{,}7071) + 0{,}6366(0) + 0{,}3003(-0{,}7071) + 0{,}1801(0{,}7071)$$

$$= 0{,}5 + 0{,}6366 + 0 - 0{,}2124 + 0{,}1273 = 1{,}052$$

Con solo cinco armónicos, cerca de $1$ ✓ La diferencia es el **fenómeno de Gibbs**: cerca
de una discontinuidad la suma parcial se pasa, y el sobrepico no se achica por más
armónicos que agregues.

**Verificación en el medio del tramo nulo.** En $t=2$ la señal vale $0$:

$$0{,}5 + 0{,}9003(-0{,}7071) + 0 + 0{,}3003(0{,}7071) + 0{,}1801(-0{,}7071)$$

$$= 0{,}5 - 0{,}6366 + 0 + 0{,}2124 - 0{,}1273 = -0{,}052$$

Cerca de $0$, y con el mismo error que el chequeo anterior pero cambiado de signo ✓

---

## 4) Teoría

### a) Euler: por qué el paso decide la estabilidad

**Respuesta modelo.**

El método de Euler avanza sobre la recta tangente: toma la pendiente en el punto donde
está parado y la extrapola un paso.

Para ver qué pasa con la estabilidad se usa la ecuación de prueba $y' = -a\,y$ con $a>0$,
cuya solución exacta es una exponencial decreciente que **tiende a cero**. Aplicando Euler
y sacando factor común:

$$y_{i+1} = y_i + (-a\,y_i)h = (1 - ah)\,y_i$$

**Eso que quedó es una ecuación en diferencias de primer orden**: el valor nuevo es una
constante por el valor viejo. Su valor característico es $z = 1 - ah$, y el criterio de
estabilidad en tiempo discreto exige que su módulo sea menor que uno:

$$\lvert 1 - ah\rvert < 1 \qquad\Longleftrightarrow\qquad 0 < h < \frac{2}{a}$$

**El despeje**, que conviene saber hacer y no solo citar: que el módulo sea menor que uno
quiere decir que $1-ah$ está entre $-1$ y $1$. De $1-ah > -1$ sale $h < 2/a$; de
$1-ah < 1$ sale $h > 0$.

**La conclusión.** Si el paso supera $2/a$, la solución numérica **crece sin límite**
aunque la verdadera tienda tranquilamente a cero. Y hay un caso intermedio: si el paso
está entre $1/a$ y $2/a$, el valor característico es negativo y la solución numérica
**oscila cambiando de signo** en cada paso, cosa que la verdadera no hace.

Dicho de una vez: **un método numérico convierte una ecuación diferencial en una ecuación
en diferencias, y la estabilidad del método es la estabilidad de esa ecuación en
diferencias.**

### b) División entre cero y pivoteo parcial

**Respuesta modelo.**

La eliminación hacia adelante calcula, en cada paso, el factor

$$f = \frac{a_{ik}}{a_{kk}}$$

donde $a_{kk}$ es el **pivote**. Si el pivote vale cero, el método **se cae**: hay que
dividir por cero. Pasa, por ejemplo, si el primer coeficiente de la primera ecuación es
cero, o si un coeficiente se vuelve cero durante la eliminación.

**Lo importante es que el sistema puede estar perfecto.** Puede tener solución única. El
problema no es el sistema: es **el orden en que están escritas las ecuaciones**. Por eso
el remedio es intercambiar filas.

**El pivoteo parcial** hace exactamente eso: antes de eliminar con la fila $k$, busca en
la **columna** $k$, **de la diagonal hacia abajo**, el elemento de **mayor valor
absoluto**, e intercambia ese renglón con el renglón $k$.

Tres detalles que se cobran si se dicen mal: se busca en la columna y no en el renglón; se
busca de la diagonal hacia abajo y no en toda la columna; y es por valor absoluto, no por
signo.

**Sirve para tres cosas, no una:**

1. **Evita la división entre cero.** Si abajo del pivote hay algún elemento no nulo, queda
   un pivote no nulo. Si toda la columna da cero, el sistema es **singular** y no hay nada
   que hacer.
2. **Reduce el error de redondeo**, y esta es la razón que hay que poder explicar: el
   pivote está en el **denominador** del factor. Un pivote chico da un factor enorme, y ese
   factor multiplica toda la fila pivote, errores de redondeo incluidos. Eligiendo el mayor
   de la columna, todos los factores quedan con módulo menor o igual a uno, y multiplicar
   un error por algo menor que uno lo **achica**.
3. **Ayuda en parte con el mal condicionamiento**, aunque no lo cura.

**No olvidar:** cada intercambio de renglones **cambia el signo del determinante**.

### c) Ecuaciones rígidas y métodos implícitos

**Respuesta modelo.**

Una ecuación es **rígida** cuando su solución tiene componentes que cambian **muy rápido**
junto con otros que cambian **muy lento**: por ejemplo, dos exponenciales, una que se
apaga en milésimas y otra que tarda varias unidades de tiempo.

**El problema.** La componente rapidísima desaparece casi al instante, así que después de
un ratito no influye en el resultado. Pero **por estabilidad** obliga a usar un paso
chiquísimo **durante todo el intervalo**, incluso cuando esa componente ya no existe. Es
como manejar a treinta por hora en toda la autopista porque los primeros diez metros
tenían un lomo de burro.

Y el paso adaptativo **no salva**, porque el límite no es de exactitud sino de
estabilidad: por suave que esté la solución, si agrandás el paso el método explota.

**La solución son los métodos implícitos.** Euler hacia atrás evalúa la pendiente en el
punto **nuevo** en vez del viejo:

$$y_{i+1} = y_i + f(x_{i+1},\,y_{i+1})\,h$$

Comparada con Euler común, la única diferencia son los subíndices de adentro de la $f$.
Para la ecuación de prueba, el valor característico pasa a ser $1/(1+ah)$, que tiene
módulo menor que uno **para cualquier paso positivo**: el método es
**incondicionalmente estable**.

**El precio**, porque siempre hay uno: la incógnita queda de los dos lados del igual, así
que en cada paso hay que resolver una ecuación — un sistema si hay varias variables, y con
Newton-Raphson si además es no lineal. Y Euler hacia atrás es de primer orden. El más
usado en la práctica para sistemas rígidos es el **método de Gear**, implícito y basado en
diferencias hacia atrás.

| En un método… | la pendiente se evalúa en… | y el paso… |
|---|---|---|
| **explícito** | el punto conocido | se calcula directo, pero la estabilidad depende de $h$ |
| **implícito** | el punto nuevo | exige resolver una ecuación, pero es estable con cualquier $h$ |

Explícitos: Euler, Heun, Runge-Kutta. Implícitos: Euler hacia atrás, Gear.

---

## Resumen de resultados

| Ejercicio | Resultado |
|---|---|
| 1a | $h[n] = \delta[n] - 2\delta[n-2] + \delta[n-5]$, ganancia de continua nula |
| 1b | $h[n] = u[n]$, acumulador, polo en $z=1$, no estable |
| 1c | $h[n] = \left[(0{,}2)^{n+1} - (-0{,}8)^{n+1}\right]u[n]$, estable |
| 2 | $y(t) = \frac{4\sqrt2}{3}e^{\,j(-3t+\pi/4)}$, atenúa 0,943 y adelanta $\pi/4$ |
| 3b | $a_k = \frac{2\sin(k\pi/4)}{k\pi}e^{-jk\pi/4}$, con $a_0 = 1/2$ |
| 3c | magnitud par, fase impar, ceros en $k$ múltiplo de 4, quiebre de fase en $k=\pm5$ |
| 3d | $0{,}5 + 0{,}9003\cos(\frac{\pi t}{2}-\frac{\pi}{4}) + 0{,}6366\cos(\pi t - \frac{\pi}{2}) + 0{,}3003\cos(\frac{3\pi t}{2}-\frac{3\pi}{4}) + 0{,}1801\cos(\frac{5\pi t}{2}-\frac{\pi}{4})$ |
| 4a | $\lvert 1-ah\rvert<1$, o sea $0 < h < 2/a$ |
| 4b | pivote nulo ⟹ se cae; pivoteo parcial busca el mayor de la columna hacia abajo |
| 4c | rígida = rápida y lenta juntas; implícitos son incondicionalmente estables |
