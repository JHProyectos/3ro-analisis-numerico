# Simulacro 2 — Resolución

> No abrir hasta haber resuelto `simulacro-2.md`.

Puntaje sugerido: 25 puntos cada ejercicio. Aprobás con 60.

---

## 1) EDO de 1er orden con condición inicial no nula

$$
y' + 4y = x(t),\qquad y(0^{-}) = 3,\qquad x(t) = \left(3e^{t} - 2e^{-3t}\right)u(t)
$$

### a) Respuesta de entrada cero

Paso 1. Hacemos $x(t) = 0$. Queda la **ecuación homogénea**:

$$
y' + 4y = 0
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
C\,s\,e^{st} + 4\,C\,e^{st} = 0
$$

Paso 5. Factor común $C\,e^{st}$:

$$
C\,e^{st}\,(s + 4) = 0
$$

Paso 6. $C = 0$ daría la solución trivial (y no cumpliría $y(0^{-}) = 3$), y $e^{st}$ no
vale cero nunca. Entonces dividimos por $C\,e^{st}$ y queda la **ecuación característica**:

$$
s + 4 = 0 \quad\implies\quad s = -4
$$

Paso 7. Reemplazamos $s$ en la propuesta. $s$ lo puso el sistema; $C$ sigue libre:

$$
y_{zi}(t) = C\,e^{-4t}
$$

Paso 8. Recién ahora imponemos la condición inicial, evaluando en $t = 0$ ($e^{0} = 1$):

$$
y_{zi}(0) = C = y(0^{-}) = 3 \quad\implies\quad C = 3
$$

$$
\boxed{\,y_{zi}(t) = 3e^{-4t}\,u(t)\,}
$$

#### Resumen: qué está pasando en el Paso 8

> Desarrollo completo en `parcial-1-2026-resuelto.md`, ejercicio 1a → *"El Paso 8,
> desarmado"*. Lo esencial:

**La cadena de igualdades mezcla álgebra con física.**

```
y_zi(0)  =  C·e^{0}  =  C  =  y(0⁻)  =  3
            └─ álgebra ─┘   └ imposición ┘  └ dato ┘
```

$y_{zi}(0) = C$ es pura aritmética: $e^{0} = 1$. Pero $C = y(0^{-})$ **no es un despeje** —
es *exigir* que la solución valga lo que dice el enunciado. Hasta el Paso 7 tenías
infinitas soluciones de la homogénea ($e^{-4t}$, $5e^{-4t}$, …); la condición inicial elige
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

El chequeo del punto b) **es esa propiedad
manifestándose**, no una casualidad numérica.

**Reparto de roles:** $s = -4$ lo pone el **sistema** (no cambia si cambiás la CI);
$C = 3$ lo pone la **condición inicial** (no cambia si cambiás los coeficientes). $s$ es el
ADN, $C$ es la memoria.

**Ojo con $0^{-}$ / $0$ / $0^{+}$:** acá se pueden mezclar porque sin entrada no hay salto
en el origen. **En el ejercicio 3 no**, porque el $\delta(t)$ sí produce un salto.

**Verificación en 30 segundos con la Ec. (4.12):** Laplace ya separa las dos respuestas sin
resolver ninguna homogénea:

$$
\begin{aligned}
sY(s) - y(0^{-}) + 4Y(s) &= X(s) \\
Y(s)(s + 4) &= X(s) + 3
\end{aligned}
$$

$$
Y(s) = \underbrace{\frac{X(s)}{s+4}}_{Y_{zs}} + \underbrace{\frac{3}{s+4}}_{Y_{zi}}
$$

Ese $\dfrac{3}{s+4}$ antitransformado es $3e^{-4t}u(t)$: el mismo resultado.

**Atajo:** en $y' + a\,y = 0$ siempre sale $s = -a$, o sea
$y_{zi}(t) = y(0^{-})\,e^{-at}$.

### b) Respuesta de estado cero

Paso 1. **Función de transferencia.** Sale de transformar la misma ecuación diferencial
del enunciado, con la condición inicial en cero (que es la definición de estado cero):

$$
\begin{aligned}
\underbrace{sY(s) - \cancel{y(0^{-})}}_{\mathcal{L}\{y'\}} + \underbrace{4Y(s)}_{\mathcal{L}\{4y\}} &= X(s) \\[8pt]
(s+4)\,Y(s) &= X(s) \\[4pt]
H(s) &= \frac{1}{s+4}
\end{aligned}
$$

> **Atajo:** se lee de los coeficientes sin transformar nada (libro, sección 4.5).
> Denominador = lado de la $y$; numerador = lado de la $x$. Y ese denominador $s+4$ **es la
> ecuación característica** del punto a): por eso $s=-4$ está en las dos mitades.
> Desarrollo completo en `parcial-1-2026-resuelto.md`, ejercicio 1b.

Paso 2. **Transformada de la entrada**, $x(t) = \left(3e^{t} - 2e^{-3t}\right)u(t)$.

Por linealidad se transforma término por término, sacando las constantes, y se aplica
$\mathcal{L}\{e^{at}u(t)\} = \dfrac{1}{s-a}$ una vez en cada uno:

| Término | $a$ | $\dfrac{1}{s-a}$ queda | Con su constante |
|---|---|---|---|
| $3e^{t}u(t)$ | $+1$ | $\dfrac{1}{s-1}$ | $\dfrac{3}{s-1}$ |
| $-2e^{-3t}u(t)$ | $-3$ | $\dfrac{1}{s+3}$ | $-\dfrac{2}{s+3}$ |

$$
\boxed{\,X(s) = \frac{3}{s - 1} - \frac{2}{s + 3}\,}
$$

> **Ojo con los signos: este ejercicio tiene uno de cada tipo.** El denominador lleva
> **siempre el signo opuesto al del exponente**, porque $a$ se sustituye en $s-a$ con su
> propio signo: exponente $+1$ da $s-1$; exponente $-3$ da $s-(-3) = s+3$.
>
> Cuidado además con el $-2$: el signo de la **constante** es aparte del signo del
> exponente. El término queda $-\dfrac{2}{s+3}$: menos por la constante, más en el
> denominador por el exponente negativo.
>
> **Los polos de $X(s)$ están en los exponentes de la entrada:** $+1$ (crece) y $-3$
> (decae). El $+1$ es el que va a quedar en la parte permanente; el sistema aporta el $-4$.
>
> **Chequeo:** un polo por exponencial, en su exponente. Dos y dos. ✓
> Deducción completa del signo en `parcial-1-2026-resuelto.md`, ejercicio 1b, Paso 2.

Paso 3.

$$
Y_{zs}(s) = \frac{3}{(s-1)(s+4)} - \frac{2}{(s+3)(s+4)}
$$

Paso 4. Fracciones parciales por valores convenientes.

Primer término: $3 = A(s+4) + B(s-1)$

- $s = 1$: $\ 3 = 5A \implies A = \tfrac{3}{5}$
- $s = -4$: $\ 3 = -5B \implies B = -\tfrac{3}{5}$

Segundo término: $-2 = C(s+4) + D(s+3)$

- $s = -3$: $\ -2 = C \implies C = -2$
- $s = -4$: $\ -2 = -D \implies D = 2$

Paso 5. Sumamos los dos residuos en $s = -4$:

$$
-\frac{3}{5} + 2 = \frac{-3 + 10}{5} = \frac{7}{5}
$$

$$
Y_{zs}(s) = \frac{3/5}{s-1} - \frac{2}{s+3} + \frac{7/5}{s+4}
$$

Paso 6.

$$
\boxed{\,y_{zs}(t) = \left[\frac{3}{5}e^{t} - 2e^{-3t} + \frac{7}{5}e^{-4t}\right]u(t)\,}
$$

**Chequeo:** en $t = 0$ debe dar 0.

$$
\frac{3}{5} - 2 + \frac{7}{5} = \frac{3 - 10 + 7}{5} = 0 \quad\checkmark
$$

### c) Respuesta total

Se suman; solo se combina el término en $e^{-4t}$: $3 + \tfrac{7}{5} = \tfrac{22}{5}$.

$$
\boxed{\,y(t) = \left[\frac{3}{5}e^{t} - 2e^{-3t} + \frac{22}{5}e^{-4t}\right]u(t)\,}
$$

**Chequeo:** en $t = 0$ debe dar $y(0^{-}) = 3$.

$$
\frac{3}{5} - 2 + \frac{22}{5} = \frac{3 - 10 + 22}{5} = 3 \quad\checkmark
$$

### d) Permanente y transitoria

Otra vez la misma trampa que en el simulacro 1: natural/forzada no es lo mismo que
transitoria/permanente.

Separación **natural / forzada** (por origen de cada término):

- natural (modo del sistema, polo en $s=-4$): $\dfrac{22}{5}e^{-4t}$
- forzada (impuesta por la entrada): $\dfrac{3}{5}e^{t} - 2e^{-3t}$

Separación **transitoria / permanente**, con la definición textual del libro
(sección 3.4, p. 106) — conviene copiarla en la hoja:

> *"La respuesta transitoria, si existe, es la parte de la respuesta que tiende a cero
> conforme t → ∞. La respuesta en estado estable o permanente, es la que no es cero cuando
> t → ∞."*

$$
\begin{aligned}
\text{Transitoria:}&\quad -2e^{-3t} + \frac{22}{5}e^{-4t} \\[4pt]
\text{Permanente:}&\quad \frac{3}{5}e^{t}
\end{aligned}
$$

El término $-2e^{-3t}$ es **forzado pero transitorio**: viene de la entrada, no del
sistema, y aun así decae a cero. La permanente $\tfrac{3}{5}e^{t}$ crece sin límite porque
la entrada contiene $e^{t}$: el sistema es estable (polo en $-4$), pero la entrada no está
acotada.

---

## 2) Convolución gráfica con pulso desplazado

$$
h(t) = 3e^{-2t}u(t),\qquad x(t) = u(t-2) - u(t-5)
$$

Paso 1.

$$
y(t) = \int_{-\infty}^{\infty} x(\tau)\,h(t-\tau)\,d\tau
$$

Paso 2. Soportes:

- $x(\tau) = 1$ para $2 \le \tau \le 5$ (franja fija, ancho 3, **no empieza en 0**)
- $h(t-\tau) = 3e^{-2(t-\tau)}$ para $\tau \le t$ (exponencial reflejada que se desliza)

Paso 3. Las tres regiones:

**Región I — $t < 2$:** no hay superposición.

$$
y(t) = 0
$$

**Región II — $2 \le t < 5$:** superposición parcial, $2 \le \tau \le t$.

$$
\begin{aligned}
y(t) &= \int_{2}^{t} 3e^{-2(t-\tau)}\,d\tau
      = 3e^{-2t}\int_{2}^{t} e^{2\tau}\,d\tau
      = 3e^{-2t}\cdot\frac{1}{2}\left(e^{2t} - e^{4}\right) \\
y(t) &= \frac{3}{2}\left(1 - e^{-2(t-2)}\right)
\end{aligned}
$$

**Región III — $t \ge 5$:** superposición total del pulso, $2 \le \tau \le 5$.

$$
\begin{aligned}
y(t) &= \int_{2}^{5} 3e^{-2(t-\tau)}\,d\tau
      = 3e^{-2t}\cdot\frac{1}{2}\left(e^{10} - e^{4}\right) \\
y(t) &= \frac{3}{2}\left(e^{-2(t-5)} - e^{-2(t-2)}\right)
\end{aligned}
$$

Paso 4. Resultado por tramos:

$$
\boxed{\;
y(t) =
\begin{cases}
0 & t < 2 \\[4pt]
\dfrac{3}{2}\left(1 - e^{-2(t-2)}\right) & 2 \le t < 5 \\[6pt]
\dfrac{3}{2}\left(e^{-2(t-5)} - e^{-2(t-2)}\right) & t \ge 5
\end{cases}
\;}
$$

Forma compacta equivalente:

$$
y(t) = \frac{3}{2}\left(1 - e^{-2(t-2)}\right)u(t-2) - \frac{3}{2}\left(1 - e^{-2(t-5)}\right)u(t-5)
$$

**Chequeo de continuidad en $t = 5$:**

- izquierda: $\tfrac{3}{2}\left(1 - e^{-6}\right) \approx 1{,}496$
- derecha: $\tfrac{3}{2}\left(1 - e^{-6}\right) \approx 1{,}496$ $\checkmark$

Gráfico: cero hasta $t=2$; sube exponencialmente hasta el máximo
$\tfrac{3}{2}\left(1-e^{-6}\right) \approx 1{,}496$ en $t=5$; de ahí decae como $e^{-2t}$
hacia cero.

> **El error a evitar:** integrar de $0$ a $t$ por costumbre. El pulso arranca en $t=2$,
> no en $0$. Siempre escribir los dos soportes antes de poner límites.

---

## 3) EDO de 2º orden por Laplace

$$
y'' + 2y' + 5y = \delta(t),\qquad y(0) = 2,\qquad y'(0) = 1
$$

Paso 1. Transformadas con condiciones iniciales:

$$
\begin{aligned}
\mathcal{L}\{y'\} &= sY(s) - y(0) \\
\mathcal{L}\{y''\} &= s^{2}Y(s) - s\,y(0) - y'(0) \\
\mathcal{L}\{\delta(t)\} &= 1
\end{aligned}
$$

Paso 2. Reemplazamos con $y(0) = 2$, $y'(0) = 1$.

$$
\begin{aligned}
\left[s^{2}Y - 2s - 1\right] + 2\left[sY - 2\right] + 5Y &= 1 \\
s^{2}Y - 2s - 1 + 2sY - 4 + 5Y &= 1
\end{aligned}
$$

Paso 3. Agrupamos y despejamos:

$$
\begin{aligned}
Y(s)\left(s^{2} + 2s + 5\right) &= 1 + 2s + 1 + 4 = 2s + 6 \\
Y(s) &= \frac{2s + 6}{s^{2} + 2s + 5}
\end{aligned}
$$

Paso 4. Completar cuadrado ($\Delta = 4 - 20 = -16$, no factoriza en reales):

$$
s^{2} + 2s + 5 = (s + 1)^{2} + 4 \quad\implies\quad a = 1,\ \omega = 2
$$

> **Conexión con el ejercicio 1.** El denominador $s^{2} + 2s + 5$ **es** la ecuación
> característica de este sistema — el mismo polinomio que saldría de proponer $C\,e^{st}$
> en la homogénea y cancelar. Sus raíces $s = -1 \pm 2j$ son los polos.

Paso 5. **Partir el numerador** en la forma $\alpha(s+1) + \beta$:

$$
2s + 6 = 2(s + 1) + 4
$$

$$
Y(s) = \frac{2(s+1)}{(s+1)^{2}+4} + \frac{4}{(s+1)^{2}+4}
$$

Paso 6. El segundo término necesita un $\omega = 2$ arriba para ser seno; tenemos 4, así
que sacamos factor 2:

$$
Y(s) = \frac{2(s+1)}{(s+1)^{2}+4} + 2\cdot\frac{2}{(s+1)^{2}+4}
$$

Paso 7. Antitransformamos:

$$
\boxed{\,y(t) = 2e^{-t}\left[\cos(2t) + \sin(2t)\right]u(t)\,}
$$

**Chequeos.** $y(0) = 2\cdot 1\cdot[1+0] = 2$ $\checkmark$ (coincide con la CI). Derivando
en el origen:

$$
\begin{aligned}
y'(t) &= 2e^{-t}\left[-\left(\cos 2t + \sin 2t\right) + \left(-2\sin 2t + 2\cos 2t\right)\right] \\
y'(0) &= 2\left[-1 + 2\right] = 2
\end{aligned}
$$

$y'(0^{+}) = 2$, no 1: es correcto, el impulso inyecta un salto de 1 en $y'$, así que
$y'(0^{+}) = y'(0^{-}) + 1 = 1 + 1 = 2$. Las condiciones del enunciado son en $0^{-}$.

---

## 4) Conceptuales

### a) Función de transferencia $H(s)$

$H(s)$ es la relación entre la transformada de Laplace de la salida y de la entrada,
**suponiendo condiciones iniciales nulas** (sistema en reposo):
$H(s) = \dfrac{Y_{zs}(s)}{X(s)}$. Equivalentemente, es la transformada de la respuesta al
impulso: $H(s) = \mathcal{L}\{h(t)\}$.

Se obtiene a partir de la ecuación diferencial transformando ambos miembros con CI nulas y
despejando el cociente $Y(s)/X(s)$. Por ejemplo, de $y' + ay = x(t)$ con CI nulas:
$(s+a)Y(s) = X(s) \implies H(s) = \dfrac{1}{s+a}$. El denominador de $H(s)$ sale directo de
los coeficientes de la ecuación diferencial (el polinomio característico); el numerador
depende de cómo entra $x(t)$ a la ecuación.

### b) Polos de $H(s)$ y estabilidad BIBO

Un sistema LTI causal es **BIBO estable** si y solo si **todos los polos de $H(s)$ tienen
parte real negativa** (semiplano izquierdo del plano $s$). Cada polo $s = -a$ (con
$a > 0$) corresponde a un modo $e^{-at}$ en $h(t)$, que decae; si algún polo tiene parte
real positiva o nula, el modo correspondiente no decae (o crece), $h(t)$ deja de ser
absolutamente integrable, y existe alguna entrada acotada que produce una salida no
acotada.

Lectura práctica: factorizar el denominador de $H(s)$ y mirar el signo de cada raíz. Un
factor $(s - a)$ con $a > 0$ da un polo en $+a$ $\implies$ inestable; un factor $(s + a)$
con $a > 0$ da un polo en $-a$ $\implies$ contribuye a la estabilidad.

### c) Por qué la entrada cero usa la homogénea

$Y(s) = H(s)X(s)$ es la fórmula de la respuesta de **estado cero**: viene de transformar la
ecuación diferencial asumiendo condiciones iniciales nulas, así que por construcción no
puede representar el efecto de una condición inicial no nula.

La respuesta de **entrada cero** es, por definición, la salida cuando $x(t) = 0$ y toda la
actividad viene de la energía almacenada en el sistema (las condiciones iniciales). Con
$x(t) = 0$ la ecuación diferencial se reduce a la homogénea; resolverla da los modos
naturales $e^{st}$ (con $s$ raíz de la ecuación característica), y las constantes se fijan
imponiendo las condiciones iniciales dadas. Por linealidad, la respuesta total es después
la suma $y = y_{zi} + y_{zs}$, cada una resuelta con su método propio.

---

## Autocorrección

| Ej. | Lo que más se cobra | ¿Lo hiciste? |
|---|---|---|
| 1a | Usar la homogénea e imponer la CI, no $Y=HX$ | |
| 1b | Verificar que $y_{zs}(0) = 0$ | |
| 1c | Verificar que $y(0) = y(0^{-})$ de la consigna | |
| 1d | Poner $-2e^{-3t}$ en la transitoria, no en la permanente | |
| 2 | Integrar desde $2$, no desde $0$; las tres regiones nombradas; el dibujo | |
| 2 | Verificar continuidad en $t = 5$ | |
| 3 | No olvidar los términos $s\,y(0)$ e $y'(0)$ | |
| 3 | Completar cuadrado y partir el numerador en $2(s+1) + 4$ | |
| 4 | En (a) aclarar que $H(s)$ supone CI nulas; en (c) justificar con linealidad | |

Errores de siempre: olvidar el $u(t)$, perder signos al expandir, confundir el factor
$s+4$ con un polo en $+4$.
