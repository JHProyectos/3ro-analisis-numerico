# Simulacro 1 — Resolución

> No abrir hasta haber resuelto `simulacro-1.md`.

Puntaje sugerido: 25 puntos cada ejercicio. Aprobás con 60.

---

## 1) EDO de 1er orden con condición inicial no nula

$$
y' + 3y = x(t),\qquad y(0^{-}) = -1,\qquad x(t) = \left(4e^{2t} + e^{-t}\right)u(t)
$$

### a) Respuesta de entrada cero

Paso 1. Hacemos $x(t) = 0$. Queda la **ecuación homogénea**:

$$
y' + 3y = 0
$$

Paso 2. Proponemos $y_{zi}(t) = C\,e^{st}$, con $C$ y $s$ a determinar. (Sirve una
exponencial porque su derivada es ella misma por un número, así que al reemplazar todos
los términos comparten el factor $e^{st}$ y se puede cancelar.)

Paso 3. Derivamos:

$$
\begin{aligned}
y_{zi}(t) &= C\,e^{st} \\
y_{zi}'(t) &= C\,s\,e^{st}
\end{aligned}
$$

Paso 4. Reemplazamos las dos en la homogénea:

$$
C\,s\,e^{st} + 3\,C\,e^{st} = 0
$$

Paso 5. Factor común $C\,e^{st}$:

$$
C\,e^{st}\,(s + 3) = 0
$$

Paso 6. $C = 0$ daría la solución trivial (y no cumpliría $y(0^{-}) = -1$), y $e^{st}$ no
vale cero nunca. Entonces dividimos por $C\,e^{st}$ y queda la **ecuación característica**:

$$
s + 3 = 0 \quad\implies\quad s = -3
$$

Paso 7. Reemplazamos $s$ en la propuesta. $s$ lo puso el sistema; $C$ sigue libre:

$$
y_{zi}(t) = C\,e^{-3t}
$$

Paso 8. Recién ahora imponemos la condición inicial, evaluando en $t = 0$ ($e^{0} = 1$):

$$
y_{zi}(0) = C = y(0^{-}) = -1 \quad\implies\quad C = -1
$$

$$
\boxed{\,y_{zi}(t) = -e^{-3t}\,u(t)\,}
$$

#### Resumen: qué está pasando en el Paso 8

> Desarrollo completo en `parcial-1-2026-resuelto.md`, ejercicio 1a → *"El Paso 8,
> desarmado"*. Lo esencial:

**La cadena de igualdades mezcla álgebra con física.**

```
y_zi(0)  =  C·e^{0}  =  C  =  y(0⁻)  =  −1
            └─ álgebra ─┘   └ imposición ┘  └ dato ┘
```

$y_{zi}(0) = C$ es pura aritmética: $e^{0} = 1$. Pero $C = y(0^{-})$ **no es un despeje** —
es *exigir* que la solución valga lo que dice el enunciado. Hasta el Paso 7 tenías
infinitas soluciones de la homogénea ($e^{-3t}$, $5e^{-3t}$, …); la condición inicial elige
una.

**Se evalúa en $t = 0$ porque es el único punto donde $e^{st} = 1$** y $C$ queda desnudo.
Y da la casualidad —por diseño— de que el dato del enunciado está en ese mismo punto.

**La condición inicial va ENTERA a $y_{zi}$** porque $y_{zs}(0^{-}) = 0$ por definición: la
de **estado** cero es la que parte del reposo (estado = memoria del sistema; estado cero =
memoria vacía). La de **entrada** cero es la otra: la que arranca en $y(0^{-})$. Cada
nombre dice **qué se pone en cero**, no qué resultado da. De
$y(0^{-}) = y_{zi}(0^{-}) + y_{zs}(0^{-})$ queda $y_{zi}(0^{-}) = y(0^{-})$.

> Esto es una **justificación**, no un paso: resolviendo el punto a) nunca tocás $y_{zs}$,
> escribís $y_{zi}(0^{-}) = y(0^{-})$ directo. Explica por qué es legítimo.

El chequeo del punto b)
($\tfrac{4}{5} + \tfrac{1}{2} - \tfrac{13}{10} = 0$) **es esa propiedad manifestándose**,
no una casualidad numérica.

**Reparto de roles:** $s = -3$ lo pone el **sistema** (no cambia si cambiás la CI);
$C = -1$ lo pone la **condición inicial** (no cambia si cambiás los coeficientes). $s$ es
el ADN, $C$ es la memoria.

**Ojo con $0^{-}$ / $0$ / $0^{+}$:** acá se pueden mezclar porque sin entrada no hay salto
en el origen. **En el ejercicio 3 no**, porque el $\delta(t)$ sí produce un salto
($y'(0^{-}) = 0$ pero $y'(0^{+}) = 1$).

**Verificación en 30 segundos con la Ec. (4.12):** Laplace ya separa las dos respuestas sin
resolver ninguna homogénea:

$$
\begin{aligned}
sY(s) - y(0^{-}) + 3Y(s) &= X(s) \\
Y(s)(s + 3) &= X(s) - 1
\end{aligned}
$$

$$
Y(s) = \underbrace{\frac{X(s)}{s+3}}_{Y_{zs}} + \underbrace{\frac{-1}{s+3}}_{Y_{zi}}
$$

Ese $\dfrac{-1}{s+3}$ antitransformado es $-e^{-3t}u(t)$: el mismo resultado.

**Atajo:** en $y' + a\,y = 0$ siempre sale $s = -a$, o sea
$y_{zi}(t) = y(0^{-})\,e^{-at}$.

### b) Respuesta de estado cero

Paso 1. **Función de transferencia.** Sale de transformar la misma ecuación diferencial
del enunciado, con la condición inicial en cero (que es la definición de estado cero):

$$
\begin{aligned}
\underbrace{sY(s) - \cancel{y(0^{-})}}_{\mathcal{L}\{y'\}} + \underbrace{3Y(s)}_{\mathcal{L}\{3y\}} &= X(s) \\[8pt]
(s+3)\,Y(s) &= X(s) \\[4pt]
H(s) &= \frac{1}{s+3}
\end{aligned}
$$

> **Atajo:** se lee de los coeficientes sin transformar nada (libro, sección 4.5).
> Denominador = lado de la $y$; numerador = lado de la $x$. Y ese denominador $s+3$ **es la
> ecuación característica** del punto a): por eso $s=-3$ está en las dos mitades.
> Desarrollo completo en `parcial-1-2026-resuelto.md`, ejercicio 1b.

Paso 2. **Transformada de la entrada**, $x(t) = \left(4e^{2t} + e^{-t}\right)u(t)$.

Por linealidad se transforma término por término, sacando las constantes, y se aplica
$\mathcal{L}\{e^{at}u(t)\} = \dfrac{1}{s-a}$ una vez en cada uno:

| Término | $a$ | $\dfrac{1}{s-a}$ queda | Con su constante |
|---|---|---|---|
| $4e^{2t}u(t)$ | $+2$ | $\dfrac{1}{s-2}$ | $\dfrac{4}{s-2}$ |
| $e^{-t}u(t)$ | $-1$ | $\dfrac{1}{s+1}$ | $\dfrac{1}{s+1}$ |

$$
\boxed{\,X(s) = \frac{4}{s - 2} + \frac{1}{s + 1}\,}
$$

> **Ojo con los signos: este ejercicio tiene uno de cada tipo.** El denominador lleva
> **siempre el signo opuesto al del exponente**, porque $a$ se sustituye en $s-a$ con su
> propio signo: exponente $+2$ da $s-2$; exponente $-1$ da $s-(-1) = s+1$.
>
> **Los polos de $X(s)$ están en los exponentes de la entrada:** $+2$ (crece) y $-1$
> (decae). El $+2$ es el que después va a quedar en la parte permanente, y no es del
> sistema — el sistema aporta el $-3$.
>
> **Chequeo:** un polo por exponencial, en su exponente. Dos y dos. ✓
> Deducción completa del signo en `parcial-1-2026-resuelto.md`, ejercicio 1b, Paso 2.

Paso 3.

$$
Y_{zs}(s) = \frac{4}{(s-2)(s+3)} + \frac{1}{(s+1)(s+3)}
$$

Paso 4. Fracciones parciales por valores convenientes.

Primer término: $4 = A(s+3) + B(s-2)$

- $s = 2$: $\ 4 = 5A \implies A = \tfrac{4}{5}$
- $s = -3$: $\ 4 = -5B \implies B = -\tfrac{4}{5}$

Segundo término: $1 = C(s+3) + D(s+1)$

- $s = -1$: $\ 1 = 2C \implies C = \tfrac{1}{2}$
- $s = -3$: $\ 1 = -2D \implies D = -\tfrac{1}{2}$

Paso 5. Sumamos los dos residuos en $s = -3$:

$$
-\frac{4}{5} - \frac{1}{2} = \frac{-8 - 5}{10} = -\frac{13}{10}
$$

$$
Y_{zs}(s) = \frac{4/5}{s-2} + \frac{1/2}{s+1} - \frac{13/10}{s+3}
$$

Paso 6.

$$
\boxed{\,y_{zs}(t) = \left[\frac{4}{5}e^{2t} + \frac{1}{2}e^{-t} - \frac{13}{10}e^{-3t}\right]u(t)\,}
$$

**Chequeo:** en $t = 0$ debe dar 0.

$$
\frac{4}{5} + \frac{1}{2} - \frac{13}{10} = \frac{8 + 5 - 13}{10} = 0 \quad\checkmark
$$

### c) Respuesta total

Se suman; solo se combina el término en $e^{-3t}$:
$-1 - \tfrac{13}{10} = -\tfrac{23}{10}$.

$$
\boxed{\,y(t) = \left[\frac{4}{5}e^{2t} + \frac{1}{2}e^{-t} - \frac{23}{10}e^{-3t}\right]u(t)\,}
$$

**Chequeo:** en $t = 0$ debe dar $y(0^{-}) = -1$.

$$
\frac{4}{5} + \frac{1}{2} - \frac{23}{10} = \frac{8 + 5 - 23}{10} = -1 \quad\checkmark
$$

### d) Permanente y transitoria

**Acá está la trampa del ejercicio.** Hay dos separaciones distintas y no coinciden:

Separación **natural / forzada** (por origen de cada término):

- natural (modo del sistema, polo en $s=-3$): $-\dfrac{23}{10}e^{-3t}$
- forzada (impuesta por la entrada): $\dfrac{4}{5}e^{2t} + \dfrac{1}{2}e^{-t}$

Separación **transitoria / permanente**, con la definición textual del libro
(sección 3.4, p. 106) — conviene copiarla en la hoja:

> *"La respuesta transitoria, si existe, es la parte de la respuesta que tiende a cero
> conforme t → ∞. La respuesta en estado estable o permanente, es la que no es cero cuando
> t → ∞."*

$$
\begin{aligned}
\text{Transitoria:}&\quad \frac{1}{2}e^{-t} - \frac{23}{10}e^{-3t} \\[4pt]
\text{Permanente:}&\quad \frac{4}{5}e^{2t}
\end{aligned}
$$

El término $\tfrac{1}{2}e^{-t}$ es **forzado pero transitorio**: viene de la entrada, no
del sistema, y aun así decae a cero. Por eso las dos separaciones no son la misma.

Si en el examen te piden solo "permanente y transitoria", la respuesta es la segunda caja.
Conviene aclarar en la hoja que la permanente crece sin límite porque la entrada contiene
$e^{2t}$: el sistema es estable (polo en $-3$), pero la entrada no está acotada.

---

## 2) Convolución gráfica con pulso desplazado

$$
h(t) = 2e^{-3t}u(t),\qquad x(t) = u(t-1) - u(t-3)
$$

Paso 1.

$$
y(t) = \int_{-\infty}^{\infty} x(\tau)\,h(t-\tau)\,d\tau
$$

Paso 2. Soportes:

- $x(\tau) = 1$ para $1 \le \tau \le 3$ (franja fija, **no empieza en 0**)
- $h(t-\tau) = 2e^{-3(t-\tau)}$ para $\tau \le t$ (exponencial reflejada que se desliza)

Paso 3. Las tres regiones:

**Región I — $t < 1$:** no hay superposición.

$$
y(t) = 0
$$

**Región II — $1 \le t < 3$:** superposición parcial, $1 \le \tau \le t$.

$$
\begin{aligned}
y(t) &= \int_{1}^{t} 2e^{-3(t-\tau)}\,d\tau
      = 2e^{-3t}\int_{1}^{t} e^{3\tau}\,d\tau
      = 2e^{-3t}\cdot\frac{1}{3}\left(e^{3t} - e^{3}\right) \\
y(t) &= \frac{2}{3}\left(1 - e^{-3(t-1)}\right)
\end{aligned}
$$

**Región III — $t \ge 3$:** superposición total del pulso, $1 \le \tau \le 3$.

$$
\begin{aligned}
y(t) &= \int_{1}^{3} 2e^{-3(t-\tau)}\,d\tau
      = 2e^{-3t}\cdot\frac{1}{3}\left(e^{9} - e^{3}\right) \\
y(t) &= \frac{2}{3}\left(e^{-3(t-3)} - e^{-3(t-1)}\right)
\end{aligned}
$$

Paso 4. Resultado por tramos:

$$
\boxed{\;
y(t) =
\begin{cases}
0 & t < 1 \\[4pt]
\dfrac{2}{3}\left(1 - e^{-3(t-1)}\right) & 1 \le t < 3 \\[6pt]
\dfrac{2}{3}\left(e^{-3(t-3)} - e^{-3(t-1)}\right) & t \ge 3
\end{cases}
\;}
$$

Forma compacta equivalente:

$$
y(t) = \frac{2}{3}\left(1 - e^{-3(t-1)}\right)u(t-1) - \frac{2}{3}\left(1 - e^{-3(t-3)}\right)u(t-3)
$$

**Chequeo de continuidad en $t = 3$:**

- izquierda: $\tfrac{2}{3}\left(1 - e^{-6}\right) \approx 0{,}665$
- derecha: $\tfrac{2}{3}\left(1 - e^{-6}\right) \approx 0{,}665$ $\checkmark$

Gráfico: cero hasta $t=1$; sube exponencialmente hasta el máximo
$\tfrac{2}{3}\left(1-e^{-6}\right) \approx 0{,}665$ en $t=3$; de ahí decae como $e^{-3t}$
hacia cero.

> **El error a evitar:** integrar de $0$ a $t$ por costumbre. El pulso arranca en $t=1$,
> no en $0$. Siempre escribir los dos soportes antes de poner límites.

---

## 3) EDO de 2º orden por Laplace

$$
y'' + 6y' + 13y = \delta(t),\qquad y(0) = 1,\qquad y'(0) = 0
$$

Paso 1. Transformadas con condiciones iniciales:

$$
\begin{aligned}
\mathcal{L}\{y'\} &= sY(s) - y(0) \\
\mathcal{L}\{y''\} &= s^{2}Y(s) - s\,y(0) - y'(0) \\
\mathcal{L}\{\delta(t)\} &= 1
\end{aligned}
$$

Paso 2. Reemplazamos con $y(0) = 1$, $y'(0) = 0$. **Ojo: acá el término $s\,y(0)$ no se
anula**, a diferencia del parcial 2026.

$$
\begin{aligned}
\left[s^{2}Y - s\cdot 1 - 0\right] + 6\left[sY - 1\right] + 13Y &= 1 \\
s^{2}Y - s + 6sY - 6 + 13Y &= 1
\end{aligned}
$$

Paso 3. Agrupamos y despejamos:

$$
\begin{aligned}
Y(s)\left(s^{2} + 6s + 13\right) &= 1 + s + 6 = s + 7 \\
Y(s) &= \frac{s + 7}{s^{2} + 6s + 13}
\end{aligned}
$$

Paso 4. Completar cuadrado ($\Delta = 36 - 52 = -16$, no factoriza en reales):

$$
s^{2} + 6s + 13 = (s + 3)^{2} + 4 \quad\implies\quad a = 3,\ \omega = 2
$$

> **Conexión con el ejercicio 1.** El denominador $s^{2} + 6s + 13$ **es** la ecuación
> característica de este sistema — el mismo polinomio que saldría de proponer $C\,e^{st}$
> en la homogénea y cancelar. Sus raíces $s = -3 \pm 2j$ son los polos.

Paso 5. **Partir el numerador** en la forma $\alpha(s+3) + \beta$:

$$
s + 7 = (s + 3) + 4
$$

$$
Y(s) = \frac{s+3}{(s+3)^{2}+4} + \frac{4}{(s+3)^{2}+4}
$$

Paso 6. El segundo término necesita un $\omega = 2$ arriba para ser seno; tenemos 4, así
que sacamos factor 2:

$$
Y(s) = \frac{s+3}{(s+3)^{2}+4} + 2\cdot\frac{2}{(s+3)^{2}+4}
$$

Paso 7. Antitransformamos:

$$
\boxed{\,y(t) = e^{-3t}\left[\cos(2t) + 2\sin(2t)\right]u(t)\,}
$$

**Chequeos.** $y(0) = 1$ $\checkmark$ (coincide con la CI). Derivando en el origen da
$y'(0^{+}) = 1$, no 0: es correcto, el impulso inyecta un salto de 1 en $y'$, así que
$y'(0^{+}) = y'(0^{-}) + 1 = 1$. Las condiciones del enunciado son en $0^{-}$.

---

## 4) Conceptuales

### a) BIBO estable y cómo se ve en $H(s)$

Un sistema es **BIBO estable** (*bounded input, bounded output*) si **toda** entrada
acotada produce una salida acotada. Para un sistema LTI causal continuo, esto equivale a
que **todos los polos de $H(s)$ tengan parte real negativa**, es decir que estén en el
semiplano izquierdo del plano $s$.

Lectura práctica: se factoriza el denominador y se miran las raíces. Un factor $(s - a)$
con $a > 0$ da un polo en $+a$ $\implies$ inestable. Un factor $(s + a)$ con $a > 0$ da un
polo en $-a$ $\implies$ contribuye a la estabilidad. Equivalentemente, $h(t)$ debe ser
absolutamente integrable.

### b) Por qué $y_{zs} = x * h$

Por dos propiedades, y hacen falta las dos:

1. **Invariancia en el tiempo:** si la respuesta a $\delta(t)$ es $h(t)$, entonces la
   respuesta a $\delta(t-\tau)$ es $h(t-\tau)$ — desplazar la entrada solo desplaza la
   salida.
2. **Linealidad:** cualquier entrada se escribe como superposición de impulsos desplazados
   y pesados, $x(t) = \int x(\tau)\delta(t-\tau)\,d\tau$. Por linealidad la salida es la
   misma superposición de las respuestas individuales:

$$
y(t) = \int_{-\infty}^{\infty} x(\tau)\,h(t-\tau)\,d\tau = x(t) * h(t)
$$

Se llama respuesta de **estado cero** porque este razonamiento supone el sistema en reposo:
si hubiera condiciones iniciales no nulas, habría que sumar aparte la respuesta de entrada
cero.

### c) Natural vs forzada, y si coincide con transitoria/permanente

- **Respuesta natural:** los términos cuya forma la impone el **sistema** — sus modos
  $e^{st}$, con $s$ las raíces de la ecuación característica (los polos de $H(s)$).
- **Respuesta forzada:** los términos cuya forma la impone la **entrada**.

**No coinciden siempre con transitoria/permanente.** Son criterios distintos: natural vs
forzada clasifica por *origen*; transitoria vs permanente clasifica por *comportamiento
cuando $t \to \infty$* (decae o persiste).

Coinciden en el caso habitual: sistema estable (modos naturales que decaen $\implies$
transitoria) con entrada persistente tipo escalón o senoidal (forzada $\implies$
permanente). Por eso se suelen confundir.

**Contraejemplo — el ejercicio 1 de este simulacro:** el término $\tfrac{1}{2}e^{-t}$ es
**forzado** (viene de la entrada $e^{-t}$) pero **transitorio** (decae a cero). Y la parte
permanente $\tfrac{4}{5}e^{2t}$ crece sin límite, pese a que el sistema es estable, porque
la entrada no está acotada.

---

## Autocorrección

| Ej. | Lo que más se cobra | ¿Lo hiciste? |
|---|---|---|
| 1a | Usar la homogénea e imponer la CI, no $Y=HX$ | |
| 1b | Verificar que $y_{zs}(0) = 0$ | |
| 1c | Verificar que $y(0) = y(0^{-})$ de la consigna | |
| 1d | Poner $\tfrac{1}{2}e^{-t}$ en la transitoria, no en la permanente | |
| 2 | Integrar desde $1$, no desde $0$; las tres regiones nombradas; el dibujo | |
| 2 | Verificar continuidad en $t = 3$ | |
| 3 | No olvidar el término $s\,y(0)$ | |
| 3 | Completar cuadrado y partir el numerador en $(s+3) + 4$ | |
| 4 | En (b) nombrar linealidad **e** invariancia; en (c) dar el contraejemplo | |

Errores de siempre: olvidar el $u(t)$, perder signos al expandir, confundir el factor
$s+3$ con un polo en $+3$.
