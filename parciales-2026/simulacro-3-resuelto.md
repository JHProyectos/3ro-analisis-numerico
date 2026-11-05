# Simulacro 3 — Resolución

> No abrir hasta haber resuelto `simulacro-3.md`.

Puntaje sugerido: 25 puntos cada ejercicio. Aprobás con 60.

**Este simulacro cambia dos cosas a propósito** respecto de los anteriores:

1. El ejercicio 1 tiene **condición inicial nula**, y la entrada **comparte una exponencial
   con el modo natural del sistema** — de ahí sale un término en $t\,e^{-2t}$.
2. El ejercicio 3 tiene **polos reales distintos**, no complejos. Ahí no se completa
   cuadrado: se factoriza y se hacen fracciones parciales.

---

## 1) EDO de 1er orden con condición inicial NULA

$$
y' + 2y = x(t),\qquad y(0^{-}) = 0,\qquad x(t) = \left(2e^{-2t} + 3e^{t}\right)u(t)
$$

### a) Respuesta de entrada cero

**No hay que resolver nada.** Con condición inicial nula, la respuesta de entrada cero es
idénticamente cero:

$$
\boxed{\,y_{zi}(t) = 0\,}
$$

**Justificación para escribir en la hoja.** La respuesta de entrada cero es la salida
producida *solo* por la energía almacenada, con $x(t) = 0$. Si además la energía
almacenada es nula, no queda nada que la produzca. Formalmente: la homogénea da
$y_{zi}(t) = C\,e^{-2t}$, e imponer $y_{zi}(0^{-}) = 0$ obliga a $C = 0$.

> **Esto es lo que evalúa el ítem.** Reconocerlo en diez segundos te ahorra diez minutos.
> El error típico es arrancar el desarrollo completo de la ecuación característica por
> costumbre, llegar a $C = 0$ recién al final, y llevarse el reloj puesto.
>
> Y el corolario, que se usa en el ítem c): **si $y_{zi} = 0$, la respuesta total es
> exactamente la de estado cero.** Ahí sí vale ir directo con $Y(s) = H(s)X(s)$.

### b) Respuesta de estado cero

Paso 1. **Función de transferencia.** Sale de transformar la misma ecuación diferencial
del enunciado. Acá la condición inicial **ya era nula**, así que no hay nada que anular:

$$
\begin{aligned}
\underbrace{sY(s)}_{\mathcal{L}\{y'\}} + \underbrace{2Y(s)}_{\mathcal{L}\{2y\}} &= X(s) \\[8pt]
(s + 2)\,Y(s) &= X(s) \\[4pt]
H(s) &= \frac{1}{s + 2}
\end{aligned}
$$

> **En este ejercicio $H(s)$ da la respuesta TOTAL, no solo la de estado cero.** La
> transferencia está definida con condiciones iniciales nulas (libro, sección 4.4,
> Ec. 4.13), y acá el enunciado ya las da nulas — así que el supuesto se cumple de entrada
> y $Y(s) = H(s)X(s)$ vale para la total. Es lo que hace que este ejercicio sea más corto.
>
> **Atajo:** se lee de los coeficientes sin transformar nada (sección 4.5). Denominador =
> lado de la $y$; numerador = lado de la $x$. Y ese denominador $s+2$ **es la ecuación
> característica**: su raíz $s=-2$ es el polo del sistema, el mismo que va a chocar con el
> polo de la entrada en el Paso 3. Desarrollo completo en `parcial-1-2026-resuelto.md`,
> ejercicio 1b.

Paso 2. **Transformada de la entrada**, $x(t) = \left(2e^{-2t} + 3e^{t}\right)u(t)$.

Por linealidad se transforma término por término, sacando las constantes, y se aplica
$\mathcal{L}\{e^{at}u(t)\} = \dfrac{1}{s-a}$ una vez en cada uno:

| Término | $a$ | $\dfrac{1}{s-a}$ queda | Con su constante |
|---|---|---|---|
| $2e^{-2t}u(t)$ | $-2$ | $\dfrac{1}{s+2}$ | $\dfrac{2}{s+2}$ |
| $3e^{t}u(t)$ | $+1$ | $\dfrac{1}{s-1}$ | $\dfrac{3}{s-1}$ |

$$
\boxed{\,X(s) = \frac{2}{s + 2} + \frac{3}{s - 1}\,}
$$

> **El signo del denominador es el opuesto al del exponente**, porque $a$ se sustituye en
> $s-a$ con su propio signo: exponente $-2$ da $s-(-2) = s+2$; exponente $+1$ da $s-1$.
>
> **Y acá mirá bien el primer polo.** Los polos de $X(s)$ están en los exponentes de la
> entrada: $-2$ y $+1$. Pero el polo del **sistema** también está en $-2$
> ($H(s) = \tfrac{1}{s+2}$). **Coinciden.** Eso es lo que en el Paso 3 va a producir el
> polo doble $(s+2)^{2}$ y el término en $t\,e^{-2t}$: la resonancia. Si comparás los
> polos de $X(s)$ con los de $H(s)$ antes de multiplicar, ya sabés que te va a pasar.
>
> **Chequeo:** un polo por exponencial, en su exponente. Dos y dos. ✓
> Deducción completa del signo en `parcial-1-2026-resuelto.md`, ejercicio 1b, Paso 2.

Paso 3.

$$
Y_{zs}(s) = H(s)X(s) = \frac{2}{(s+2)^{2}} + \frac{3}{(s-1)(s+2)}
$$

> **Paso clave: mirá el primer término.** El polo de la entrada en $s = -2$ **coincide con
> el polo del sistema**, así que al multiplicar aparece un **polo doble** $(s+2)^{2}$. No
> es un error de álgebra: es el caso de resonancia, y su antitransformada lleva un factor
> $t$. Si intentás hacer fracciones parciales de $\dfrac{2}{(s+2)^{2}}$ como si fuera un
> polo simple, te vas a trabar.

Paso 4. El primer término ya está en forma de tabla. La antitransformada que hace falta es:

$$
\frac{1}{(s+a)^{2}} \longleftrightarrow t\,e^{-at}u(t)
$$

$$
\frac{2}{(s+2)^{2}} \longleftrightarrow 2t\,e^{-2t}u(t)
$$

Paso 5. Fracciones parciales para el segundo término, por valores convenientes:

$$
\frac{3}{(s-1)(s+2)} = \frac{A}{s-1} + \frac{B}{s+2}
\quad\Longrightarrow\quad
3 = A(s+2) + B(s-1)
$$

- $s = 1$: $\ 3 = 3A \implies A = 1$
- $s = -2$: $\ 3 = -3B \implies B = -1$

$$
\frac{3}{(s-1)(s+2)} = \frac{1}{s-1} - \frac{1}{s+2}
$$

Paso 6. Juntamos todo:

$$
Y_{zs}(s) = \frac{2}{(s+2)^{2}} + \frac{1}{s-1} - \frac{1}{s+2}
$$

Paso 7. Antitransformamos término a término:

$$
\boxed{\,y_{zs}(t) = \left[2t\,e^{-2t} + e^{t} - e^{-2t}\right]u(t)\,}
$$

**Chequeo:** en $t = 0$ debe dar 0 (es estado cero). Con $t = 0$ el primer término se anula
por el factor $t$:

$$
2\cdot 0 \cdot 1 + 1 - 1 = 0 \quad\checkmark
$$

### c) Respuesta total

Por linealidad, $y = y_{zi} + y_{zs}$. Y como $y_{zi}(t) = 0$:

$$
\boxed{\,y(t) = y_{zs}(t) = \left[2t\,e^{-2t} + e^{t} - e^{-2t}\right]u(t)\,}
$$

**Chequeo:** en $t = 0$ debe dar $y(0^{-}) = 0$, y da 0 $\checkmark$ (es el mismo chequeo
que el del punto b, precisamente porque las dos respuestas coinciden).

> Escribí explícitamente "como $y_{zi} = 0$, la total coincide con la de estado cero". Es
> una línea y muestra que entendiste por qué, en vez de parecer que te olvidaste de sumar
> algo.

### d) Permanente y transitoria

Definición textual del libro (sección 3.4, p. 106) — conviene copiarla en la hoja:

> *"La respuesta transitoria, si existe, es la parte de la respuesta que tiende a cero
> conforme t → ∞. La respuesta en estado estable o permanente, es la que no es cero cuando
> t → ∞."*

Aplicamos el criterio término por término:

| Término | $t \to \infty$ | Clasificación |
|---|---|---|
| $2t\,e^{-2t}$ | $\to 0$ | transitoria |
| $-e^{-2t}$ | $\to 0$ | transitoria |
| $e^{t}$ | $\to \infty$ | permanente |

$$
\begin{aligned}
\text{Transitoria:}&\quad 2t\,e^{-2t} - e^{-2t} \\[4pt]
\text{Permanente:}&\quad e^{t}
\end{aligned}
$$

> **La trampa de este ítem es el término $2t\,e^{-2t}$.** Tiene un factor $t$ que crece,
> así que a primera vista parece que no puede ser transitorio. Pero **la exponencial le
> gana al polinomio**:
>
> $$
> \lim_{t \to \infty} t\,e^{-2t} = 0
> $$
>
> Se ve con L'Hôpital escribiéndolo como $\dfrac{t}{e^{2t}}$: derivando arriba y abajo
> queda $\dfrac{1}{2e^{2t}} \to 0$. Cualquier potencia de $t$ multiplicada por una
> exponencial decreciente tiende a cero.
>
> En el gráfico ese término **sube primero y después baja**: arranca en 0, tiene un máximo
> en $t = \tfrac{1}{2}$ (donde su derivada $2e^{-2t}(1-2t)$ se anula) y de ahí decae.

> **Si además te piden natural / forzada, aclarálo así.** Acá la separación es ambigua a
> propósito: el polo del sistema y un polo de la entrada coinciden en $s = -2$, así que los
> términos $2t\,e^{-2t}$ y $-e^{-2t}$ no son atribuibles limpiamente a uno solo de los dos.
> Lo correcto es decir que $e^{t}$ es forzada (la impone la entrada), que la familia
> asociada a $s = -2$ es el **modo natural excitado en resonancia** por la entrada, y que
> el factor $t$ es la firma de esa coincidencia. El ítem d) del parcial pide sólo
> permanente y transitoria, que sí es inequívoco.

---

## 2) Convolución gráfica con pulso desplazado

$$
h(t) = 4e^{-t}u(t),\qquad x(t) = u(t-1) - u(t-4)
$$

Paso 1.

$$
y(t) = \int_{-\infty}^{\infty} x(\tau)\,h(t-\tau)\,d\tau
$$

Paso 2. Soportes:

- $x(\tau) = 1$ para $1 \le \tau \le 4$ (franja fija, ancho 3, **no empieza en 0**)
- $h(t-\tau) = 4e^{-(t-\tau)}$ para $\tau \le t$ (exponencial reflejada que se desliza)

Paso 3. Las tres regiones:

**Región I — $t < 1$:** no hay superposición.

$$
y(t) = 0
$$

**Región II — $1 \le t < 4$:** superposición parcial, $1 \le \tau \le t$.

$$
\begin{aligned}
y(t) &= \int_{1}^{t} 4e^{-(t-\tau)}\,d\tau
      = 4e^{-t}\int_{1}^{t} e^{\tau}\,d\tau
      = 4e^{-t}\left(e^{t} - e^{1}\right) \\
y(t) &= 4\left(1 - e^{-(t-1)}\right)
\end{aligned}
$$

**Región III — $t \ge 4$:** superposición total del pulso, $1 \le \tau \le 4$.

$$
\begin{aligned}
y(t) &= \int_{1}^{4} 4e^{-(t-\tau)}\,d\tau
      = 4e^{-t}\left(e^{4} - e^{1}\right) \\
y(t) &= 4\left(e^{-(t-4)} - e^{-(t-1)}\right)
\end{aligned}
$$

Paso 4. Resultado por tramos:

$$
\boxed{\;
y(t) =
\begin{cases}
0 & t < 1 \\[4pt]
4\left(1 - e^{-(t-1)}\right) & 1 \le t < 4 \\[6pt]
4\left(e^{-(t-4)} - e^{-(t-1)}\right) & t \ge 4
\end{cases}
\;}
$$

Forma compacta equivalente:

$$
y(t) = 4\left(1 - e^{-(t-1)}\right)u(t-1) - 4\left(1 - e^{-(t-4)}\right)u(t-4)
$$

**Chequeo de continuidad en $t = 4$:**

- izquierda: $4\left(1 - e^{-3}\right) \approx 3{,}801$
- derecha: $4\left(e^{0} - e^{-3}\right) = 4\left(1 - e^{-3}\right) \approx 3{,}801$
  $\checkmark$

Gráfico: cero hasta $t = 1$; sube exponencialmente hasta el máximo
$4\left(1 - e^{-3}\right) \approx 3{,}801$ en $t = 4$; de ahí decae como $e^{-t}$ hacia
cero.

> **El error a evitar:** integrar de $0$ a $t$ por costumbre. El pulso arranca en $t = 1$,
> no en $0$. Siempre escribir los dos soportes antes de poner límites.

---

## 3) EDO de 2º orden por Laplace — polos REALES

$$
y'' + 5y' + 6y = \delta(t),\qquad y(0) = 1,\qquad y'(0) = -1
$$

Paso 1. Transformadas con condiciones iniciales:

$$
\begin{aligned}
\mathcal{L}\{y'\} &= sY(s) - y(0) \\
\mathcal{L}\{y''\} &= s^{2}Y(s) - s\,y(0) - y'(0) \\
\mathcal{L}\{\delta(t)\} &= 1
\end{aligned}
$$

Paso 2. Reemplazamos con $y(0) = 1$, $y'(0) = -1$. **Cuidado con el doble signo**: el
término es $-y'(0) = -(-1) = +1$.

$$
\begin{aligned}
\left[s^{2}Y - s\cdot 1 - (-1)\right] + 5\left[sY - 1\right] + 6Y &= 1 \\
s^{2}Y - s + 1 + 5sY - 5 + 6Y &= 1
\end{aligned}
$$

Paso 3. Agrupamos y despejamos:

$$
\begin{aligned}
Y(s)\left(s^{2} + 5s + 6\right) &= 1 + s - 1 + 5 = s + 5 \\
Y(s) &= \frac{s + 5}{s^{2} + 5s + 6}
\end{aligned}
$$

Paso 4. **Acá cambia el camino respecto de los simulacros anteriores.** Calculamos el
discriminante antes de decidir el método:

$$
\Delta = 5^{2} - 4\cdot 6 = 25 - 24 = 1 > 0
$$

$\Delta > 0$ $\implies$ **dos raíces reales distintas** $\implies$ **factoriza**, y no hace
falta completar cuadrado. Buscamos dos números que sumen 5 y multipliquen 6:

$$
s^{2} + 5s + 6 = (s + 2)(s + 3)
\qquad\text{polos: } s = -2,\ s = -3
$$

> **Conexión con el ejercicio 1.** Ese denominador $s^{2} + 5s + 6$ **es** la ecuación
> característica del sistema — el mismo polinomio que saldría de proponer $C\,e^{st}$ en la
> homogénea $y'' + 5y' + 6y = 0$ y cancelar. Sus raíces son los polos, y acá son reales:
> la respuesta va a ser suma de dos exponenciales puras, **sin oscilación**.

Paso 5. Fracciones parciales por valores convenientes:

$$
\frac{s+5}{(s+2)(s+3)} = \frac{A}{s+2} + \frac{B}{s+3}
\quad\Longrightarrow\quad
s + 5 = A(s+3) + B(s+2)
$$

- $s = -2$: $\ 3 = A(1) \implies A = 3$
- $s = -3$: $\ 2 = B(-1) \implies B = -2$

$$
Y(s) = \frac{3}{s+2} - \frac{2}{s+3}
$$

Paso 6. Antitransformamos con $\dfrac{1}{s+a} \leftrightarrow e^{-at}u(t)$:

$$
\boxed{\,y(t) = \left[3e^{-2t} - 2e^{-3t}\right]u(t)\,}
$$

**Chequeos.**

$$
y(0) = 3 - 2 = 1 \quad\checkmark \quad\text{(coincide con la CI)}
$$

$$
\begin{aligned}
y'(t) &= -6e^{-2t} + 6e^{-3t} \\
y'(0) &= -6 + 6 = 0
\end{aligned}
$$

$y'(0^{+}) = 0$, no $-1$: es correcto, el impulso inyecta un salto de 1 en $y'$, así que
$y'(0^{+}) = y'(0^{-}) + 1 = -1 + 1 = 0$. Las condiciones del enunciado son en $0^{-}$.

Estabilidad: los dos polos tienen parte real negativa ($-2$ y $-3$) $\implies$ el sistema
es **estable** y la salida decae a cero, como se ve en la expresión.

---

## 4) Conceptuales

### a) Qué es la ecuación característica y su relación con los polos de $H(s)$

Es el polinomio que se obtiene al proponer $y(t) = C\,e^{st}$ en la **ecuación homogénea**
del sistema (es decir, con $x(t) = 0$) y cancelar el factor común $C\,e^{st}$, que nunca es
cero. Para un sistema de orden $N$ con coeficientes $a_n$:

$$
a_N s^{N} + a_{N-1} s^{N-1} + \cdots + a_1 s + a_0 = 0
$$

Sus raíces $s_n$ determinan la **forma** de los modos naturales del sistema:
$y_{zi}(t) = \sum_n C_n e^{s_n t}$ (y con raíces repetidas $k$ veces aparecen términos
$t^{\,n-1}e^{s_k t}$).

**La relación con $H(s)$ es que son el mismo polinomio.** Al transformar la ecuación
diferencial con condiciones iniciales nulas, ese polinomio queda como **denominador** de
$H(s)$. Por lo tanto:

$$
\text{raíces de la ecuación característica} = \text{polos de } H(s)
$$

Por eso Laplace no es un método distinto del de la homogénea: te deja la ecuación
característica servida en el denominador. Y por eso la estabilidad se lee en los polos: son
los exponentes de los modos naturales.

### b) Qué ocurre con condiciones iniciales nulas

- **La respuesta de entrada cero se anula:** $y_{zi}(t) = 0$. Es la salida producida solo
  por la energía almacenada; si no hay energía almacenada, no hay nada que la produzca.
  Formalmente, los modos naturales están todos multiplicados por constantes que se fijan
  con las condiciones iniciales, y con CI nulas todas esas constantes salen cero.
- **La respuesta total coincide con la de estado cero:**
  $y(t) = y_{zi}(t) + y_{zs}(t) = 0 + y_{zs}(t) = y_{zs}(t)$.

Ése es exactamente el caso en que vale usar directamente $Y(s) = H(s)X(s)$ para la
respuesta total, sin separar nada — y es el supuesto bajo el cual se define $H(s)$. Si las
CI **no** son nulas, $Y(s) = H(s)X(s)$ da solo la parte de estado cero y hay que sumar la
de entrada cero aparte.

### c) Por qué aparece un término $t\,e^{-at}$

Porque el polo de la entrada **coincide** con el polo del sistema, y al multiplicar las dos
transformadas ese polo queda **repetido**.

Concretamente, con $H(s) = \dfrac{1}{s+a}$ y una entrada $e^{-at}u(t)$ cuya transformada es
$X(s) = \dfrac{1}{s+a}$:

$$
Y(s) = H(s)X(s) = \frac{1}{s+a}\cdot\frac{1}{s+a} = \frac{1}{(s+a)^{2}}
$$

y la antitransformada de un polo doble lleva el factor $t$:

$$
\frac{1}{(s+a)^{2}} \longleftrightarrow t\,e^{-at}u(t)
$$

**Interpretación física:** es **resonancia**. Se está excitando al sistema exactamente con
la señal que él "sabe" producir por su cuenta, así que la respuesta se acumula en vez de
simplemente seguir a la entrada. El factor $t$ es esa acumulación.

Con un sistema estable ($a > 0$) la exponencial termina ganando y el término decae igual
($t\,e^{-at} \to 0$), pero más lento que un $e^{-at}$ solo, y pasando por un máximo
intermedio en $t = 1/a$.

---

## Autocorrección

| Ej. | Lo que más se cobra | ¿Lo hiciste? |
|---|---|---|
| 1a | Responder $y_{zi} = 0$ **y justificarlo**, sin desarrollar la homogénea al pinta | |
| 1b | Detectar el polo doble $(s+2)^{2}$ y usar $\tfrac{1}{(s+a)^{2}} \to t\,e^{-at}$ | |
| 1b | Verificar que $y_{zs}(0) = 0$ | |
| 1c | Decir explícitamente que la total coincide con la de estado cero porque $y_{zi}=0$ | |
| 1d | Poner $2t\,e^{-2t}$ en la **transitoria** (el factor $t$ no impide que tienda a 0) | |
| 2 | Integrar desde $1$, no desde $0$; las tres regiones nombradas; el dibujo | |
| 2 | Verificar continuidad en $t = 4$ | |
| 3 | El doble signo: $-y'(0) = -(-1) = +1$ | |
| 3 | Calcular $\Delta$ y **factorizar** en vez de completar cuadrado | |
| 4 | En (a) decir que los polos de $H(s)$ **son** las raíces de la característica | |

Errores de siempre: olvidar el $u(t)$, perder signos al expandir, confundir el factor
$s+2$ con un polo en $+2$.
