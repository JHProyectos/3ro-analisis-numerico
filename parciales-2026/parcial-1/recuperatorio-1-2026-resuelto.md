# Recuperatorio Parcial 1 — 2026 (10/09/26) — resuelto

Fuente del enunciado: `Recuperatorio-parcial-1.jpg`.

---

## 1) EDO de 1er orden con condición inicial no nula

$$
y' + 2y = x(t),\qquad y(0^{-}) = 1,\qquad x(t) = \left(3e^{4t} - 2e^{-t}\right)u(t)
$$

### a) Respuesta de entrada cero

Paso 1. Hacemos $x(t) = 0$. Queda la homogénea $y' + 2y = 0$.

Paso 2. Proponemos $y_{zi}(t) = C\,e^{st}$, reemplazamos y cancelamos $C\,e^{st}$:

$$
s + 2 = 0 \quad\implies\quad s = -2
$$

Paso 3. Imponemos la condición inicial en $t=0$ (donde $e^{0}=1$):

$$
y_{zi}(0) = C = y(0^{-}) = 1
$$

$$
\boxed{\,y_{zi}(t) = e^{-2t}\,u(t)\,}
$$

### b) Respuesta de estado cero — dos caminos

> **Acá es donde te trabaste.** Hay **dos formas** de resolverlo y dan exactamente lo mismo.
> El profesor te recomendó la **convolución** porque en este caso es más corta: no hace
> falta ni una fracción parcial. Dejo los dos, primero el de Laplace porque es el que
> veníamos practicando.

#### Camino A — Laplace ($Y_{zs} = H\cdot X$)

> El paso que te faltaba era simplemente **pasar la entrada al dominio de $s$** para poder
> multiplicar por $H(s)$. Es mecánico.

Paso 1. **Función de transferencia.** Transformamos la misma ecuación del enunciado, con
la condición inicial en cero:

$$
\begin{aligned}
sY(s) + 2Y(s) &= X(s) \\[4pt]
(s+2)\,Y(s) &= X(s) \\[4pt]
H(s) &= \frac{1}{s+2}
\end{aligned}
$$

Paso 2. **Transformada de la entrada.** Por linealidad, término por término, con
$\mathcal{L}\{e^{at}u(t)\} = \dfrac{1}{s-a}$:

| Término | $a$ | $\dfrac{1}{s-a}$ queda | Con su constante |
|---|---|---|---|
| $3e^{4t}u(t)$ | $+4$ | $\dfrac{1}{s-4}$ | $\dfrac{3}{s-4}$ |
| $-2e^{-t}u(t)$ | $-1$ | $\dfrac{1}{s+1}$ | $-\dfrac{2}{s+1}$ |

$$
X(s) = \frac{3}{s-4} - \frac{2}{s+1}
$$

> Recordá: **el signo del denominador es el opuesto al del exponente.** Exponente $+4$ da
> $s-4$; exponente $-1$ da $s-(-1) = s+1$.

Paso 3. Multiplicamos:

$$
Y_{zs}(s) = H(s)X(s) = \frac{3}{(s-4)(s+2)} - \frac{2}{(s+1)(s+2)}
$$

Paso 4. Fracciones parciales por valores convenientes, un término por vez.

**Primer término:** $3 = A(s+2) + B(s-4)$

- $s = 4$: $\ 3 = 6A \implies A = \tfrac{1}{2}$
- $s = -2$: $\ 3 = -6B \implies B = -\tfrac{1}{2}$

**Segundo término:** $-2 = C(s+2) + D(s+1)$

- $s = -1$: $\ -2 = C \implies C = -2$
- $s = -2$: $\ -2 = -D \implies D = 2$

Paso 5. Juntamos los dos residuos que caen en $s = -2$:

$$
-\frac{1}{2} + 2 = \frac{3}{2}
$$

$$
Y_{zs}(s) = \frac{1/2}{s-4} - \frac{2}{s+1} + \frac{3/2}{s+2}
$$

Paso 6. Antitransformamos:

$$
\boxed{\,y_{zs}(t) = \left[\frac{1}{2}e^{4t} - 2e^{-t} + \frac{3}{2}e^{-2t}\right]u(t)\,}
$$

**Chequeo:** en $t=0$ debe dar $0$ (es estado cero):

$$
\frac{1}{2} - 2 + \frac{3}{2} = 0 \quad\checkmark
$$

#### Camino B — convolución ($y_{zs} = x * h$)

**Este es el que te recomendó el profesor.** Se saltea las fracciones parciales: todo se
reduce a **integrar exponenciales**.

Paso 1. **Respuesta al impulso.** Es la antitransformada de $H(s)$:

$$
h(t) = \mathcal{L}^{-1}\left\{\frac{1}{s+2}\right\} = e^{-2t}u(t)
$$

> **Sin pasar por Laplace también sale:** en $y' + 2y = \delta(t)$ el impulso deja al sistema
> con $y(0^{+}) = 1$ y después desaparece, así que desde ahí evoluciona libre con su modo
> natural $e^{st} = e^{-2t}$. Para cualquier sistema de 1er orden $y' + a\,y = x$ vale
> $h(t) = e^{-at}u(t)$ — **memorizalo, te ahorra el Paso 1 entero.**

Paso 2. **Planteo de la convolución.**

$$
y_{zs}(t) = x(t)*h(t) = \int_{-\infty}^{\infty} x(\tau)\,h(t-\tau)\,d\tau
$$

Paso 3. **Límites de integración.** Los dos escalones recortan el intervalo:

| Factor | Su escalón | Condición sobre $\tau$ |
|---|---|---|
| $x(\tau)$ | $u(\tau)$ | $\tau \ge 0$ |
| $h(t-\tau)$ | $u(t-\tau)$ | $\tau \le t$ |

La intersección es $0 \le \tau \le t$, y **es vacía si $t < 0$**. De ahí sale el $u(t)$ del
resultado final: no se agrega "porque sí", se justifica acá.

Paso 4. **Armamos la integral** y sacamos afuera todo lo que no dependa de $\tau$:

$$
\begin{aligned}
y_{zs}(t) &= \int_{0}^{t} \left(3e^{4\tau} - 2e^{-\tau}\right)e^{-2(t-\tau)}\,d\tau \[4pt]
&= e^{-2t}\int_{0}^{t} \left(3e^{4\tau} - 2e^{-\tau}\right)e^{2\tau}\,d\tau \[4pt]
&= e^{-2t}\int_{0}^{t} \left(3e^{6\tau} - 2e^{\tau}\right)d\tau
\end{aligned}
$$

> **El truco que hace corto al método:** separar $e^{-2(t-\tau)} = e^{-2t}\,e^{2\tau}$. El
> factor $e^{-2t}$ es **constante respecto de $\tau$** y sale de la integral; el $e^{2\tau}$
> se junta con cada exponencial de la entrada y deja **una sola exponencial por término**.
> Los exponentes se suman: $4 + 2 = 6$ y $-1 + 2 = 1$.

Paso 5. **Integramos** término por término, con $\displaystyle\int e^{k\tau}d\tau = \frac{1}{k}e^{k\tau}$:

$$
\begin{aligned}
\int_{0}^{t}\left(3e^{6\tau} - 2e^{\tau}\right)d\tau
&= \left[\frac{3}{6}e^{6\tau} - \frac{2}{1}e^{\tau}\right]_{0}^{t} \[4pt]
&= \left(\frac{1}{2}e^{6t} - 2e^{t}\right) - \left(\frac{1}{2} - 2\right) \[4pt]
&= \frac{1}{2}e^{6t} - 2e^{t} + \frac{3}{2}
\end{aligned}
$$

> **No te olvides del límite inferior.** Ese $+\tfrac{3}{2}$ sale de evaluar en $\tau = 0$,
> y es justo el término que después hace que $y_{zs}(0) = 0$. Si lo perdés, el chequeo falla.

Paso 6. **Distribuimos el $e^{-2t}$** que había quedado afuera:

$$
\begin{aligned}
y_{zs}(t) &= e^{-2t}\left(\frac{1}{2}e^{6t} - 2e^{t} + \frac{3}{2}\right) \[4pt]
&= \frac{1}{2}e^{6t-2t} - 2e^{t-2t} + \frac{3}{2}e^{-2t}
\end{aligned}
$$

$$
\boxed{\,y_{zs}(t) = \left[\frac{1}{2}e^{4t} - 2e^{-t} + \frac{3}{2}e^{-2t}\right]u(t)\,}
$$

**Idéntico al Camino A** $\checkmark$ — y sin una sola fracción parcial.

**Chequeo:** en $t=0$ debe dar $0$: $\ \tfrac{1}{2} - 2 + \tfrac{3}{2} = 0$ $\checkmark$

#### Cuál conviene en el parcial

| Aspecto | Camino A (Laplace) | Camino B (convolución) |
|---|---|---|
| Hay que hallar | $H(s)$ **y** $X(s)$ | solo $h(t)$ |
| Trabajo pesado | fracciones parciales: 4 residuos y juntar los de $s=-2$ | una integral de exponenciales |
| Dónde se pifia | signos de $\dfrac{1}{s-a}$, residuos repetidos | límites de integración, límite inferior |
| ¿Antitransformar? | sí, término por término | **no hace falta** |
| Renglones | ~12 | ~6 |

**Regla práctica:**

- Sistema de **1er orden** + entrada **exponencial, escalón o suma de exponenciales**
  $\Rightarrow$ **convolución**. Es lo que pasó en este ejercicio.
- Sistema de **2º orden**, polos **complejos**, o denominador que no factoriza fácil
  $\Rightarrow$ **Laplace** (como el ejercicio 3: por convolución habría que integrar
  $e^{-2\tau}\sin\tau$ por partes dos veces).
- Si la entrada tiene **retardos** ($u(t-2)$, $\delta(t-1)$) $\Rightarrow$ Laplace, que los
  maneja con un simple $e^{-st_0}$.

### c) Respuesta total

Por linealidad, $y = y_{zi} + y_{zs}$. Solo se combina el término en $e^{-2t}$:
$1 + \tfrac{3}{2} = \tfrac{5}{2}$.

$$
\boxed{\,y(t) = \left[\frac{1}{2}e^{4t} - 2e^{-t} + \frac{5}{2}e^{-2t}\right]u(t)\,}
$$

**Chequeo 1 — condición inicial:** en $t=0$ debe dar $y(0^{-}) = 1$:

$$
\frac{1}{2} - 2 + \frac{5}{2} = 1 \quad\checkmark
$$

**Chequeo 2 — satisface la ecuación:**

$$
\begin{aligned}
y' &= 2e^{4t} + 2e^{-t} - 5e^{-2t} \\[4pt]
y' + 2y &= \left(2e^{4t} + 2e^{-t} - 5e^{-2t}\right) + \left(e^{4t} - 4e^{-t} + 5e^{-2t}\right) \\[4pt]
&= 3e^{4t} - 2e^{-t} = x(t) \quad\checkmark
\end{aligned}
$$

### d) Permanente y transitoria

Definición del libro (sección 3.4, p. 106): transitoria es la parte que **tiende a cero**
cuando $t\to\infty$; permanente es la que **no es cero** cuando $t\to\infty$.

| Término | $t \to \infty$ | Clasificación |
|---|---|---|
| $\tfrac{1}{2}e^{4t}$ | $\to \infty$ | permanente |
| $-2e^{-t}$ | $\to 0$ | transitoria |
| $\tfrac{5}{2}e^{-2t}$ | $\to 0$ | transitoria |

$$
\begin{aligned}
\text{Transitoria:}&\quad -2e^{-t} + \frac{5}{2}e^{-2t} \\[4pt]
\text{Permanente:}&\quad \frac{1}{2}e^{4t}
\end{aligned}
$$

> **Es la misma trampa de los simulacros 1 y 2:** el término $-2e^{-t}$ es **forzado pero
> transitorio** — viene de la entrada, no del sistema, y aun así decae. Y la permanente
> **crece sin límite**, porque la entrada contiene $e^{4t}$: el sistema es estable (polo en
> $-2$), pero la entrada no está acotada.

---

## 2) Convolución gráfica — **dos** regiones, no tres

$$
h(t) = 2e^{-2t}u(t),\qquad x(t) = e^{-t}u(t)
$$

> **Por qué te trabaste.** En los tres simulacros la entrada era un **pulso**
> $u(t-a)-u(t-b)$, que se apaga, y por eso salían **tres** regiones. Acá la entrada es una
> exponencial causal que **nunca se apaga**: una vez que empieza la superposición, ya no
> termina. Por eso hay **solo dos regiones**, y el ejercicio es más corto que los que
> practicaste. Si buscabas el tercer tramo, no existía.

Paso 1. Planteo:

$$
y(t) = \int_{-\infty}^{\infty} x(\tau)\,h(t-\tau)\,d\tau
$$

Paso 2. Soporte de cada factor:

- $x(\tau) = e^{-\tau}$ existe para $\tau \ge 0$ — **fija**, decae hacia la derecha.
- $h(t-\tau) = 2e^{-2(t-\tau)}$ existe para $\tau \le t$ — **reflejada**, decae hacia la
  izquierda desde $\tau = t$, y se desliza al mover $t$.

Paso 3. Las regiones. Intersectando $\tau \ge 0$ con $\tau \le t$:

| Región | Condición | Intersección |
|---|---|---|
| I | $t < 0$ | vacía |
| II | $t \ge 0$ | $0 \le \tau \le t$ |

**Región I — $t<0$:** el borde de $h(t-\tau)$ está a la izquierda del origen, donde $x$
todavía no arrancó. No se tocan.

$$
y(t) = 0
$$

**Región II — $t \ge 0$:** superposición en $0 \le \tau \le t$.

$$
\begin{aligned}
y(t) &= \int_{0}^{t} e^{-\tau}\cdot 2e^{-2(t-\tau)}\,d\tau
      = 2e^{-2t}\int_{0}^{t} e^{-\tau}e^{2\tau}\,d\tau \\[4pt]
     &= 2e^{-2t}\int_{0}^{t} e^{\tau}\,d\tau
      = 2e^{-2t}\left[e^{\tau}\right]_{0}^{t}
      = 2e^{-2t}\left(e^{t}-1\right)
\end{aligned}
$$

$$
\boxed{\,y(t) = 2\left(e^{-t} - e^{-2t}\right)u(t)\,}
$$

**Chequeo 1 — arranca en cero:** $y(0) = 2(1-1) = 0$ $\checkmark$. Tiene que ser así:
ninguna de las dos señales tiene impulsos, y en $t=0$ la superposición todavía tiene ancho
cero.

**Chequeo 2 — por Laplace** (sirve para verificar sin rehacer la integral):

$$
Y(s) = H(s)X(s) = \frac{2}{s+2}\cdot\frac{1}{s+1} = \frac{2}{s+1} - \frac{2}{s+2}
\;\longrightarrow\;
2e^{-t} - 2e^{-2t} \quad\checkmark
$$

### Los dibujos

**Dibujo 1 — el solapamiento, en el eje $\tau$.** Dos esquemas:

- **$t<0$:** la exponencial $x(\tau)$ arrancando en $\tau=0$ hacia la derecha, y la
  reflejada $h(t-\tau)$ terminando en $\tau=t<0$, a la izquierda del origen. **Sin
  tocarse.**
- **$t\ge 0$:** las dos se pisan en toda la franja $[0,\,t]$. Sombreá esa franja y escribí
  $0 \le \tau \le t$ al lado.

**Dibujo 2 — la salida $y(t)$.** Arranca en $0$, **sube**, alcanza un máximo y después
decae. El máximo sale de $y'(t) = 0$:

$$
y'(t) = 2\left(-e^{-t} + 2e^{-2t}\right) = 0
\;\implies\;
2e^{-2t} = e^{-t}
\;\implies\;
e^{-t} = \tfrac{1}{2}
\;\implies\;
t = \ln 2 \approx 0{,}693
$$

$$
y(\ln 2) = 2\left(\tfrac{1}{2} - \tfrac{1}{4}\right) = \tfrac{1}{2}
$$

Marcá en el gráfico el máximo $0{,}5$ en $t = \ln 2 \approx 0{,}69$, y que decae a cero
gobernado por $e^{-t}$ (el más lento de los dos manda cuando $t$ crece).

---

## 3) EDO de 2º orden por Laplace

$$
y'' + 4y' + 5y = u(t),\qquad y(0) = 0,\qquad y'(0) = 1
$$

> **Ojo con la entrada: es un escalón $u(t)$, no un impulso.** Entonces
> $\mathcal{L}\{u(t)\} = \tfrac{1}{s}$, **no** $1$. Y como no hay impulso, **no hay salto**
> en la derivada: $y'(0^{+}) = y'(0^{-}) = 1$.

Paso 1. Transformadas con condiciones iniciales:

$$
\begin{aligned}
\mathcal{L}\{y''\} &= s^{2}Y(s) - s\,y(0) - y'(0) \\
\mathcal{L}\{y'\} &= sY(s) - y(0) \\
\mathcal{L}\{u(t)\} &= \frac{1}{s}
\end{aligned}
$$

Paso 2. Reemplazamos con $y(0)=0$, $y'(0)=1$:

$$
\left[s^{2}Y - 0 - 1\right] + 4\left[sY - 0\right] + 5Y = \frac{1}{s}
$$

Paso 3. Agrupamos y despejamos:

$$
\begin{aligned}
Y(s)\left(s^{2}+4s+5\right) &= \frac{1}{s} + 1 = \frac{s+1}{s} \\[6pt]
Y(s) &= \frac{s+1}{s\left(s^{2}+4s+5\right)}
\end{aligned}
$$

Paso 4. El denominador cuadrático: $\Delta = 16 - 20 = -4 < 0$, no factoriza en reales.
Completamos cuadrado:

$$
s^{2}+4s+5 = (s+2)^{2}+1 \quad\implies\quad a=2,\ \omega=1
$$

Polos: $s = 0$ (del escalón) y $s = -2 \pm j$ (del sistema).

Paso 5. Fracciones parciales. Con un factor lineal y uno cuadrático irreducible, el
planteo es:

$$
\frac{s+1}{s\left(s^{2}+4s+5\right)} = \frac{A}{s} + \frac{Bs+C}{s^{2}+4s+5}
$$

Multiplicando por el denominador:

$$
s+1 = A\left(s^{2}+4s+5\right) + (Bs+C)\,s = (A+B)s^{2} + (4A+C)s + 5A
$$

Igualamos coeficientes, escribiendo el lado izquierdo completo como
$0s^{2} + 1s + 1$:

| Potencia | Ecuación | Resultado |
|---|---|---|
| $s^{2}$ | $A+B = 0$ | $B = -\tfrac{1}{5}$ |
| $s^{1}$ | $4A+C = 1$ | $C = \tfrac{1}{5}$ |
| $s^{0}$ | $5A = 1$ | $A = \tfrac{1}{5}$ |

Paso 6. **Partir el numerador** para que calce con las tablas. Necesitamos $(s+2)$:

$$
Bs + C = -\frac{1}{5}s + \frac{1}{5} = -\frac{1}{5}\left[(s+2) - 3\right]
= -\frac{1}{5}(s+2) + \frac{3}{5}
$$

$$
Y(s) = \frac{1/5}{s} \;-\; \frac{1}{5}\cdot\frac{s+2}{(s+2)^{2}+1} \;+\; \frac{3}{5}\cdot\frac{1}{(s+2)^{2}+1}
$$

Paso 7. Antitransformamos. Con $\omega = 1$, el numerador que pide el seno es $1$, así que
el tercer término ya está listo:

$$
\boxed{\,y(t) = \left[\frac{1}{5} - \frac{1}{5}e^{-2t}\cos(t) + \frac{3}{5}e^{-2t}\sin(t)\right]u(t)\,}
$$

**Chequeo 1 — condición inicial:** $y(0) = \tfrac{1}{5} - \tfrac{1}{5} + 0 = 0$ $\checkmark$

**Chequeo 2 — la derivada:**

$$
y'(t) = \frac{2}{5}e^{-2t}\cos t + \frac{1}{5}e^{-2t}\sin t - \frac{6}{5}e^{-2t}\sin t + \frac{3}{5}e^{-2t}\cos t
$$

$$
y'(0) = \frac{2}{5} + \frac{3}{5} = 1 \quad\checkmark
$$

Coincide **sin corrección**, porque la entrada es un escalón y no inyecta salto.

**Chequeo 3 — valor final.** El sistema es estable (polos con parte real $-2$), así que
vale el teorema:

$$
\lim_{t\to\infty} y(t) = \lim_{s\to 0} s\,Y(s) = \lim_{s\to 0}\frac{s+1}{s^{2}+4s+5} = \frac{1}{5} \quad\checkmark
$$

Coincide con el término constante. La salida arranca en 0, oscila amortiguada y se estabiliza en $\tfrac{1}{5}$.

**Transitoria y permanente**, por si lo piden: permanente $\tfrac{1}{5}$; transitoria, los
dos términos con $e^{-2t}$.

---

## 4) Conceptuales

### a) Relación entre la respuesta de estado cero y la respuesta al impulso

En reposo inicial, la respuesta de estado cero a **cualquier** entrada es la **convolución**
de la entrada con la respuesta al impulso:

$$
y_{zs}(t) = x(t) * h(t) = \int_{-\infty}^{\infty} x(\tau)\,h(t-\tau)\,d\tau
$$

$h(t)$ es la salida cuando la entrada es $\delta(t)$, partiendo del reposo. Por eso
**caracteriza completamente al sistema LTI**: conociéndola se obtiene la salida a cualquier
entrada, sin volver a resolver la ecuación diferencial.

Hacen falta **dos propiedades** para que esto valga:

1. **Invariancia en el tiempo:** si la respuesta a $\delta(t)$ es $h(t)$, la respuesta a
   $\delta(t-\tau)$ es $h(t-\tau)$.
2. **Linealidad:** cualquier entrada se escribe como superposición de impulsos desplazados
   y pesados, $x(t) = \int x(\tau)\delta(t-\tau)d\tau$, y la salida es la superposición de
   las respuestas individuales.

En el dominio de Laplace, lo mismo se escribe $Y_{zs}(s) = H(s)X(s)$, con
$H(s) = \mathcal{L}\{h(t)\}$: la convolución se convierte en producto.

### b) Qué significa que un sistema sea lineal, y cómo se usa

Un sistema es **lineal** si cumple el **principio de superposición**, que son dos
condiciones:

- **Aditividad:** $T\{x_1 + x_2\} = T\{x_1\} + T\{x_2\}$
- **Homogeneidad:** $T\{a\,x\} = a\,T\{x\}$

Juntas: $T\{a\,x_1 + b\,x_2\} = a\,T\{x_1\} + b\,T\{x_2\}$.

**Cómo se usa:** si la entrada se puede escribir como suma de señales más simples, se
resuelve la respuesta a **cada una por separado** y después se **suman**, en vez de atacar
la entrada completa de una.

Ejemplo del propio examen: en el ejercicio 1 la entrada es
$x(t) = 3e^{4t}u(t) - 2e^{-t}u(t)$. Por linealidad se transforma término por término y se
antitransforma término por término; nunca se trata la suma como un bloque.

Es también lo que justifica dos cosas más de este parcial:

- La descomposición $y = y_{zi} + y_{zs}$: la respuesta a las dos causas juntas
  (condiciones iniciales + entrada) es la suma de las respuestas a cada una.
- La convolución misma, que es superposición de respuestas a impulsos.

### c) Qué información dan los polos de $H(s)$

Los polos son las raíces del denominador de $H(s)$, que es **la ecuación característica**
del sistema. Son los exponentes de los **modos naturales**, así que determinan la forma de
la respuesta:

| Del polo $s = \sigma + j\omega$ | Qué dice |
|---|---|
| **Parte real $\sigma$** | Si decae o crece, y **qué tan rápido** |
| $\sigma < 0$ | El modo **decae** como $e^{\sigma t}$ |
| $\sigma > 0$ | El modo **crece** $\Rightarrow$ sistema **inestable** |
| $\sigma = 0$ | No decae ni crece: marginalmente estable |
| **Parte imaginaria $\omega$** | La **frecuencia de oscilación** |
| $\omega \ne 0$ (polos complejos) | La respuesta **oscila** a frecuencia $\omega$ |
| $\omega = 0$ (polos reales) | **No oscila**: exponenciales puras |
| Polos **repetidos** | Aparecen términos $t\,e^{\sigma t}$ |

**Estabilidad:** el sistema es BIBO estable si y solo si **todos** los polos tienen parte
real negativa, es decir si están en el **semiplano izquierdo** del plano $s$.

**Velocidad:** cuanto más a la izquierda está el polo, más rápido decae ese modo — la
constante de tiempo es $1/|\sigma|$. El polo **más cercano al eje imaginario** es el que
domina la respuesta, porque es el que tarda más en apagarse.

Ejemplo del ejercicio 3: polos en $-2 \pm j$. Parte real $-2$ $\Rightarrow$ estable, decae
como $e^{-2t}$. Parte imaginaria $\pm 1$ $\Rightarrow$ oscila con $\omega = 1$. Y
efectivamente la respuesta salió $e^{-2t}\left[\cos t,\ \sin t\right]$ más la constante del
escalón.

---

## Resumen de resultados

| Ej. | Resultado |
|---|---|
| 1a | $y_{zi}(t) = e^{-2t}u(t)$ |
| 1b | $y_{zs}(t) = \left[\tfrac{1}{2}e^{4t} - 2e^{-t} + \tfrac{3}{2}e^{-2t}\right]u(t)$ |
| 1c | $y(t) = \left[\tfrac{1}{2}e^{4t} - 2e^{-t} + \tfrac{5}{2}e^{-2t}\right]u(t)$ |
| 1d | Transitoria $-2e^{-t} + \tfrac{5}{2}e^{-2t}$; permanente $\tfrac{1}{2}e^{4t}$ |
| 2 | $y(t) = 2\left(e^{-t} - e^{-2t}\right)u(t)$, máximo $0{,}5$ en $t=\ln 2$ |
| 3 | $y(t) = \left[\tfrac{1}{5} - \tfrac{1}{5}e^{-2t}\cos t + \tfrac{3}{5}e^{-2t}\sin t\right]u(t)$ |

> **El 1b sale por los dos caminos** y dan lo mismo: Laplace ($Y_{zs}=H\cdot X$ + fracciones
> parciales) y convolución ($y_{zs}=x*h$ + una integral). Para 1er orden con entrada
> exponencial, **la convolución es más corta** — es la que recomendó el profesor.
