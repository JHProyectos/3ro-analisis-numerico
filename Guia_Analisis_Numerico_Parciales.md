# Guía completa de estudio — Análisis Numérico
## Parciales, recuperatorios, estrategias de resolución y números complejos

[TOC]

---
# 0. Mapa general: cómo reconocer qué hacer
Antes de calcular, preguntate:
1. **¿Estoy en tiempo continuo o discreto?**
2. **¿Me dan $H(s)$, $h(t)$, una ecuación diferencial o una señal?**
3. **¿Me piden salida a escalón, respuesta al impulso, estabilidad, Fourier o convolución?**
4. **¿Hay una propiedad que evita hacer cuentas largas?**
5. **¿Hay un corrimiento, derivada, integral, delta o exponencial compleja?**
## Mapa rápido
> **Los cuatro tipos del parcial 2026 están marcados con ★.** Ese parcial pidió cosas que
> los de 2025 no pedían: respuesta de entrada cero, convolución con pulso, EDO de 2º orden
> por Laplace y conceptuales para explicar con palabras. Las secciones 6, 10.7, 12.2 y 27
> son nuevas por eso.

| Si te dan... | Y te piden... | Camino |
|---|---|---|
| ★ EDO + condición inicial **no nula** | entrada cero / estado cero / total | separar las dos respuestas → **sección 6** |
| ★ EDO + condición inicial **nula** | la respuesta total | $y_{zi}=0$, la total es la de estado cero → **6.6** |
| ★ $h(t)$ + **pulso** $u(t-a)-u(t-b)$ | $y(t)$ y el dibujo | convolución por **regiones** → **12.2** y **12.3** |
| ★ EDO de 2º orden + CI + $\delta(t)$ | $y(t)$ | Laplace paso a paso → **10.7** |
| ★ preguntas para responder con palabras | explicar conceptos | qué palabras deben aparecer → **27** |
| $H(s)$ | estabilidad | hallar polos y mirar parte real |
| $H(s)$ + escalón | $y(t)$ | $Y(s)=H(s)/s$ → fracciones parciales → inversa |
| $h(t)$ + escalón | $y(t)$ | convolución; si causal, integrar $h$ de 0 a $t$ |
| ecuación diferencial | $H(s)$ o $y(t)$ | Laplace con condiciones iniciales |
| $e^{j\omega t}$ | salida LTI | evaluar $H(j\omega)$, módulo y fase |
| coeficientes Fourier | señal derivada/integrada/corrida | usar propiedades, no recalcular integrales |
| deltas discretas | convolución | copiar, desplazar y escalar |
| ecuación en diferencias | respuesta al impulso | poner $x[n]=\delta[n]$ y resolver recursivamente |
| raíces complejas, completar cuadrado, $\arg$, forma polar | — | números complejos y factorización → **10.4a–10.4d** |
| entrada con el mismo modo que el sistema | por qué sale $t\,e^{-at}$ | resonancia → **10.5 caso 2** y **27** |
---

# 5. Sistemas LTI

En estado cero:

$$
\boxed{Y(s)=H(s)X(s)}
$$

$$
\boxed{H(s)=\frac{Y(s)}{X(s)}}
$$

---

# 6. Respuesta de entrada cero, de estado cero y total

**Es el ejercicio 1 del parcial 2026.** Libro: sección 3.3, Ec. (3.4).

## 6.1 Las dos mitades

Toda respuesta de un sistema lineal se parte en dos, según **de dónde viene**:

$$
\boxed{\,y(t) = y_{zi}(t) + y_{zs}(t)\,}
$$

| | Respuesta de **entrada cero** $y_{zi}$ | Respuesta de **estado cero** $y_{zs}$ |
|---|---|---|
| **¿Qué se pone en cero?** | la **entrada**: $x(t) = 0$ | el **estado**: $y(0^{-}) = 0$ |
| ¿Qué la produce, entonces? | las **condiciones iniciales** (energía almacenada) | la **entrada** $x(t)$ |
| ¿Parte del reposo? | **No**, arranca en $y(0^{-})$ | **Sí** |
| Método | Resolver la **homogénea** | $Y(s) = H(s)X(s)$, o $x * h$ |
| Su forma la impone | El **sistema** (modos naturales $e^{s_n t}$) | La **entrada** y el sistema |
| Vale en $t=0^{-}$ | $y_{zi}(0^{-}) = y(0^{-})$ | $y_{zs}(0^{-}) = 0$ |

> **Los nombres engañan, y es la confusión más común de toda la unidad.** Cada uno dice
> **qué cosa se pone en cero, no qué resultado da**:
>
> - *entrada cero* = con la **entrada** en cero $\Rightarrow$ queda el efecto de las
>   condiciones iniciales, y por eso **no** parte del reposo.
> - *estado cero* = con el **estado** en cero $\Rightarrow$ queda el efecto de la entrada,
>   y por eso **sí** parte del reposo.
>
> "Estado" es la energía almacenada, la memoria del sistema. Estado cero = memoria vacía.
>
> **Truco:** leelos como **hipótesis**. En inglés se ve mejor — *zero-**input*** y
> *zero-**state*** response: el guion aclara que "zero" califica a lo que le sigue, no a la
> respuesta. Y el libro los nombra así por eso (sección 3.3): la de estado cero, *"dado que
> las energías en los elementos se consideran cero"*; la de entrada cero, la que *"se debe
> exclusivamente a las energías almacenadas"*.

Se pueden sumar **porque el sistema es lineal**: la respuesta a la suma de dos causas
(condiciones iniciales + entrada) es la suma de las respuestas a cada una por separado.

> **No confundir con transitoria / permanente** (sección 13). Son dos cortes distintos de
> la misma respuesta total: éste por **origen**, el otro por **comportamiento cuando
> $t \to \infty$**. El libro mismo avisa que llamar "transitoria" a $y_{zi}$ es
> **"(no siempre correcta)"**.

---

## 6.2 Receta: respuesta de entrada cero

**Paso 1.** Poner $x(t) = 0$. Queda la **ecuación homogénea**.

**Paso 2.** Proponer $y_{zi}(t) = C\,e^{st}$, con $C$ y $s$ a determinar.

**Paso 3.** Derivar la propuesta tantas veces como haga falta:

$$
y_{zi} = C\,e^{st},\qquad y_{zi}' = C\,s\,e^{st},\qquad y_{zi}'' = C\,s^{2}e^{st}
$$

**Paso 4.** Reemplazar en la homogénea y sacar factor común $C\,e^{st}$.

**Paso 5.** Como $C\,e^{st} \ne 0$ (la exponencial nunca vale cero, y $C=0$ da la solución
trivial), dividir por ese factor. Lo que queda es la **ecuación característica**:

$$
a_N s^{N} + a_{N-1}s^{N-1} + \cdots + a_1 s + a_0 = 0
$$

**Paso 6.** Hallar sus raíces $s_n$ y escribir la forma de la respuesta:

$$
y_{zi}(t) = \sum_{n} C_n e^{s_n t}
\qquad\text{(raíces distintas, Ec. 3.6)}
$$

$$
y_{zi}(t) = \sum_{n} C_n\,t^{\,n-1}e^{s_k t}
\qquad\text{(raíz repetida $k$ veces, Ec. 3.7)}
$$

**Paso 7.** Recién ahora imponer las condiciones iniciales para hallar las $C_n$.
Evaluando en $t = 0$, donde $e^{0} = 1$.

### El atajo de primer orden

Para $y' + a\,y = 0$ el resultado es **siempre**:

$$
\boxed{\,y_{zi}(t) = y(0^{-})\,e^{-at}\,}
$$

En la hoja alcanza con escribir la ecuación característica y la raíz. Pero si el enunciado
dice "determine la respuesta de entrada cero", conviene dejar asentados los pasos 2, 5 y 7:
son los que muestran de dónde sale.

### Reparto de roles: $s$ y $C$

| | ¿Quién lo determina? | ¿Cambia si cambio la condición inicial? |
|---|---|---|
| $s$ | El **sistema** (sus coeficientes) | **No** |
| $C$ | La **condición inicial** | **Sí** |

$s$ es el ADN del sistema; $C$ es la memoria. El sistema sabe decaer como $e^{-at}$
siempre; la condición inicial le dice desde qué altura arranca.

---

## 6.3 Receta: respuesta de estado cero

Dos caminos, según lo que te den.

### Camino A — por Laplace (si te dan la ecuación diferencial o $H(s)$)

**Paso 1.** Hallar $H(s)$. **Sale de transformar la misma ecuación diferencial del
enunciado**, pero con las condiciones iniciales puestas en cero. Para $y' + a\,y = x(t)$:

| Término | Transformada | Con $y(0^{-}) = 0$ |
|---|---|---|
| $y'$ | $sY(s) - y(0^{-})$ | $sY(s)$ |
| $a\,y$ | $a\,Y(s)$ | $a\,Y(s)$ |
| $x(t)$ | $X(s)$ | $X(s)$ |

$$
(s+a)\,Y(s) = X(s)
\quad\implies\quad
H(s) = \frac{Y(s)}{X(s)} = \frac{1}{s+a}
$$

> **¿Por qué se pueden anular las condiciones iniciales acá?** Porque estamos calculando la
> respuesta de **estado cero**, donde son cero por definición. No es una simplificación: es
> la definición de esta mitad. La condición inicial no se pierde — se usa entera en
> $y_{zi}$ (sección 6.5).
>
> **Definición del libro** (sección 4.4, Ec. 4.13), textual: *"La función de transferencia
> se define como la razón de la transformada de la salida a la transformada de la entrada
> cuando todos las condiciones iniciales son cero"*. Y escribe $Y_{zs}$, no $Y$:
>
> $$
> H(s) = \frac{Y_{zs}(s)}{X(s)}
> $$
>
> Lo refuerza en la misma sección: *"tiene significado si y sólo si, el sistema al que
> representa es lineal, invariante con el tiempo y con condiciones iniciales nulas."*
>
> **Atajo: leerla de los coeficientes.** El libro dedica la sección 4.5 a esto
> (*"Construcción directa de la función de transferencia"*): no hace falta transformar
> nada. Para $a_N y^{(N)} + \cdots + a_0 y = b_M x^{(M)} + \cdots + b_0 x$,
>
> $$
> H(s) = \frac{b_M s^{M} + \cdots + b_0}{a_N s^{N} + \cdots + a_0} = \frac{Q(s)}{P(s)}
> \qquad\text{Ec. (4.13)–(4.14)}
> $$
>
> **Denominador = coeficientes del lado de la $y$; numerador = del lado de la $x$.** Si la
> entrada entra sin derivar y con coeficiente 1, el numerador es $1$.
>
> **Y el denominador de $H(s)$ ES la ecuación característica** de la sección 6.2. El mismo
> polinomio. Por eso la misma raíz aparece en las dos mitades: en $y_{zi}$ como modo
> natural, y en $y_{zs}$ como **polo**. Las raíces de $P(s)$ son los polos, las de $Q(s)$
> los ceros (libro, sección 4.6).

**Paso 2.** Transformar la entrada: $X(s) = \mathcal{L}\{x(t)\}$. Por linealidad se hace
término por término, sacando las constantes afuera.

> **El signo del denominador es el opuesto al del exponente:** $e^{5t}u(t)$ da
> $\dfrac{1}{s-5}$, y $e^{-2t}u(t)$ da $\dfrac{1}{s+2}$, porque $a$ se sustituye en
> $\dfrac{1}{s-a}$ con su propio signo. Deducción en la sección 10.1.
>
> **Los polos de $X(s)$ quedan en los exponentes de la entrada.** Conviene compararlos con
> los polos de $H(s)$ **antes** de multiplicar: si alguno coincide, en el paso siguiente va
> a aparecer un polo repetido y un término en $t\,e^{-at}$ (resonancia, sección 10.5
> caso 2).

**Paso 3.** Multiplicar:

$$
Y_{zs}(s) = H(s)\,X(s)
$$

**Paso 4.** Clasificar el denominador y aplicar el método que corresponda
(sección 10.5: factores distintos, factor repetido, cuadrático irreducible).

**Paso 5.** Antitransformar término a término.

### Camino B — por convolución (si te dan $h(t)$)

$$
y_{zs}(t) = x(t) * h(t) = \int_{-\infty}^{\infty} x(\tau)\,h(t-\tau)\,d\tau
$$

**Cuándo conviene:** si el enunciado pide explícitamente el "método gráfico", o si $x$ y
$h$ son simples. Con entrada de soporte finito (un pulso) hay que **partir en regiones**
de superposición.

**Atajo, si ambas son causales y la entrada es un escalón:**

$$
y_{zs}(t) = \int_{0}^{t} h(\tau)\,d\tau
$$

y con $h(t) = K e^{-at}u(t)$ sale directo:

$$
\boxed{\,y_{zs}(t) = \frac{K}{a}\left(1 - e^{-at}\right)u(t)\,}
$$

---

## 6.4 Receta: respuesta total

**Paso 1.** Calcular $y_{zi}$ (sección 6.2) y $y_{zs}$ (sección 6.3).

**Paso 2.** Sumarlas, agrupando los términos que comparten exponencial:

$$
y(t) = y_{zi}(t) + y_{zs}(t)
$$

**Paso 3.** Verificar que $y(0) = y(0^{-})$ de la consigna.

### Atajo: dejar que Laplace haga la separación, Ec. (4.12)

Laplace **ya** separa las dos respuestas por sí solo, sin resolver ninguna homogénea. Al
transformar sin anular las condiciones iniciales, $Y(s)$ queda partido en dos mitades. Para
$y' + a\,y = x(t)$:

$$
\begin{aligned}
sY(s) - y(0^{-}) + a\,Y(s) &= X(s) \\
Y(s) &= \underbrace{\frac{X(s)}{s+a}}_{Y_{zs}} + \underbrace{\frac{y(0^{-})}{s+a}}_{Y_{zi}}
\end{aligned}
$$

Ese segundo término antitransformado es $y(0^{-})e^{-at}u(t)$: **el mismo resultado que el
método de la homogénea.** Sirve como verificación en treinta segundos, o como método
principal si preferís no salir de Laplace.

### Variante del libro: determinar $C$ sobre la total

El libro no impone la condición inicial sobre $y_{zi}$ por separado, sino sobre la
**total**. Ejemplo 3.3, textual: *"Donde C es una constante que depende de las condiciones
iniciales y **se determina en la respuesta total**"*.

Da el mismo resultado, porque al evaluar la total en $0^{-}$ el término de estado cero se
anula solo (lleva $u(t)$, la entrada todavía no actuó). Si el profesor pide "como el libro",
ése es el orden.

---

## 6.5 Toda la condición inicial le toca a $y_{zi}$

Tenés dos respuestas y una sola condición inicial. ¿Por qué va toda a $y_{zi}$?

$$
y(0^{-}) = y_{zi}(0^{-}) + y_{zs}(0^{-})
$$

Y la clave: **$y_{zs}(0^{-}) = 0$ por definición** — la de **estado** cero es la que parte
del reposo, porque "estado cero" significa memoria vacía (sección 6.1). Entonces:

$$
\boxed{\,y_{zi}(0^{-}) = y(0^{-})\,}
$$

$y_{zs}$ renunció a la condición inicial por definición, así que se la queda $y_{zi}$
entera.

> **Ojo con el orden en que se lee esto.** Es una **justificación, no un paso del
> cálculo**. Cuando resolvés la respuesta de entrada cero no tocás $y_{zs}$ en ningún
> momento: imponés $y_{zi}(0^{-}) = y(0^{-})$ y seguís. Este apartado contesta *por qué eso
> es legítimo*, y para contestarlo hay que nombrar la otra mitad — que en el parcial se
> calcula **después**. Si te resulta raro encontrarte con $y_{zs}$ mientras resolvés
> entrada cero, es por eso.

> **Corolario útil:** el chequeo de que $y_{zs}(0) = 0$ **no es una casualidad numérica**,
> es esta propiedad. Si te da distinto de cero, hay un error en las fracciones parciales.

---

## 6.6 Caso especial: condiciones iniciales nulas

Si $y(0^{-}) = 0$ (y sus derivadas también):

$$
y_{zi}(t) = 0
\qquad\Longrightarrow\qquad
y(t) = y_{zs}(t)
$$

**Reconocerlo de entrada ahorra diez minutos.** No hay que desarrollar la homogénea: todas
las constantes $C_n$ salen cero. Y ahí sí vale usar $Y(s) = H(s)X(s)$ directo para la
respuesta **total**, que es justamente el supuesto bajo el cual se define $H(s)$.

El error típico es arrancar el desarrollo completo por costumbre y llegar a $C = 0$ recién
al final.

---

## 6.7 Chequeos

| Qué verificar | Cómo |
|---|---|
| $y_{zi}$ satisface la homogénea | Reemplazarla: debe dar 0 |
| $y_{zi}$ cumple la CI | $y_{zi}(0) = y(0^{-})$ |
| $y_{zs}$ parte del reposo | $y_{zs}(0) = 0$ |
| La total cumple la CI | $y(0) = y(0^{-})$ |
| Coherencia con Laplace | El $Y_{zi}$ de la Ec. (4.12) debe dar lo mismo |

El problema de valor inicial tiene **solución única**: si tu respuesta satisface la
ecuación **y** la condición inicial, ésa *es* la respuesta. No hay otra.

---

## 6.8 Errores típicos

- **Ir directo a $Y = HX$ cuando la condición inicial no es nula.** Eso da solo la parte de
  estado cero; falta sumar la de entrada cero.
- Olvidar el término $s\,y(0^{-})$ al transformar la segunda derivada.
- Imponer la condición inicial **antes** de hallar $s$ (el orden es: primero la ecuación
  característica, después las constantes).
- Repartir la condición inicial entre las dos respuestas. Va **entera** a $y_{zi}$.
- Desarrollar toda la homogénea cuando $y(0^{-}) = 0$ y la respuesta era $0$.
- Confundir esta separación con transitoria / permanente.
- Usar $y(0^{+})$ donde el libro pide $y(0^{-})$. Con entrada impulsiva la diferencia
  importa: $y'(0^{+}) = y'(0^{-}) + 1$.
- Olvidar el $u(t)$ en el resultado.

---

# 7. Polos, ceros y estabilidad

Si:

$$
H(s)=\frac{N(s)}{D(s)}
$$

- ceros = raíces de $N(s)$
- polos = raíces de $D(s)$

Para un sistema causal continuo:

$$
\boxed{\text{estable si todos los polos tienen parte real negativa}}
$$

Lectura rápida:

- $s+3=0\Rightarrow s=-3$
- $s-3=0\Rightarrow s=+3$

Un polo con parte real positiva vuelve al sistema inestable.

---

# 8. Respuesta al escalón

$$
x(t)=u(t)
$$

$$
X(s)=\frac1s
$$

Entonces:

$$
\boxed{Y(s)=H(s)\frac1s}
$$

Después:

1. factorizar
2. fracciones parciales
3. inversa de Laplace

---

# 9. Fracciones parciales: estrategias

## 9.1 Sustituir valores de $s$

Ejemplo:

$$
\frac1{s(s-1)(s-2)}
=
\frac As+\frac B{s-1}+\frac C{s-2}
$$

Multiplicando:

$$
1=A(s-1)(s-2)+Bs(s-2)+Cs(s-1)
$$

Elegimos valores útiles:

$$
s=0\Rightarrow A=\frac12
$$

$$
s=1\Rightarrow B=-1
$$

$$
s=2\Rightarrow C=\frac12
$$

**Usalo cuando hay factores lineales simples y distintos.**

## 9.2 Igualar coeficientes

Ejemplo:

$$
1=A(s^2+2s+5)+Bs^2+Cs
$$

$$
1=(A+B)s^2+(2A+C)s+5A
$$

Escribí explícitamente:

$$
\boxed{0s^2+0s+1=(A+B)s^2+(2A+C)s+5A}
$$

Entonces:

$$
A+B=0
$$

$$
2A+C=0
$$

$$
5A=1
$$

Empieza por la ecuación más simple:

$$
A=\frac15
$$

$$
B=-\frac15
$$

$$
C=-\frac25
$$

## 9.3 Cover-up

Para:

$$
F(s)=\frac{N(s)}{(s-a)Q(s)}
$$

el coeficiente de $1/(s-a)$ es:

$$
\boxed{A=\left.\frac{N(s)}{Q(s)}\right|_{s=a}}
$$

## 9.4 Construir el numerador correcto

Si aparece:

$$
\frac{Bs+C}{(s+1)^2+4}
$$

querés escribir el numerador con $s+1$, porque las tablas usan esa forma.

Ejemplo:

$$
-\frac15s-\frac25
=
-\frac15(s+1)-\frac15
$$

---

# 10. Transformada de Laplace: tablas y cuándo usar cada una

## 10.0 El mapa: qué necesitás según lo que veas en el enunciado

| Si en el enunciado ves… | Necesitás… | Sección |
|---|---|---|
| No entendés de dónde salen estas fórmulas | La definición y las deducciones | **10.1** |
| Una exponencial en la entrada, y dudás del signo | La regla $\dfrac{1}{s-a}$ con $a$ con su signo | **10.1** |
| Una ecuación diferencial con $y(0^{-})$, $y'(0^{-})$ | La propiedad de la **derivada con condiciones iniciales** | 10.2 |
| $\delta(t)$ como entrada | $\mathcal{L}\{\delta(t)\} = 1$ | 10.3 |
| Un escalón $u(t)$ como entrada | $\mathcal{L}\{u(t)\} = 1/s$ | 10.3 |
| Un pulso $u(t-a) - u(t-b)$ | **Corrimiento en el tiempo**, o mejor convolución gráfica | 10.2 |
| $H(s)$ con denominador que factoriza | Fracciones parciales, valores convenientes | 10.5 caso 1 |
| Un factor repetido $(s+a)^{2}$ | $\dfrac{1}{(s+a)^{2}} \leftrightarrow t\,e^{-at}$ | 10.5 caso 2 |
| Un cuadrático con $\Delta < 0$ | Completar cuadrado → seno y coseno amortiguados | 10.5 caso 3 |
| "Verifique el valor final" | Teorema del valor final | 10.6 |

---

## 10.1 De dónde salen las transformadas

Todo lo que viene después sale de **una sola integral**. Ninguna fórmula de las tablas es
una regla arbitraria: todas se deducen de acá. Vale leerlo una vez.

### La definición

Libro, sección 4.2, Ec. (4.3) — transformada de Laplace **unilateral**:

$$
\boxed{\,F(s) = \mathcal{L}\{f(t)\} = \int_{0^-}^{\infty} f(t)\,e^{-st}\,dt\,}
$$

Es todo: multiplicás la función por $e^{-st}$ e integrás. Lo que queda es una función de
$s$.

### Las de la tabla salen de resolver esa integral

**Escalón:**

$$
\mathcal{L}\{u(t)\} = \int_{0}^{\infty} 1\cdot e^{-st}dt
= \left[\frac{e^{-st}}{-s}\right]_{0}^{\infty}
= 0 - \left(-\frac{1}{s}\right) = \frac{1}{s}
$$

**Exponencial:**

$$
\mathcal{L}\{e^{at}u(t)\} = \int_{0}^{\infty} e^{at}e^{-st}dt
= \int_{0}^{\infty} e^{-(s-a)t}dt
= \left[\frac{e^{-(s-a)t}}{-(s-a)}\right]_{0}^{\infty} = \frac{1}{s-a}
$$

Con $a=0$ recuperás $1/s$: es la misma integral.

**Impulso**, por la propiedad de muestreo de la delta:

$$
\mathcal{L}\{\delta(t)\} = \int_{0^-}^{\infty}\delta(t)e^{-st}dt = e^{-s\cdot 0} = 1
$$

> **Acá está la razón concreta de por qué el límite inferior es $0^-$ y no $0^+$.** Si
> empezara en $0^+$, el impulso —que vive exactamente en $t=0$— quedaría **afuera** de la
> integral y daría $0$. El $0^-$ está puesto para capturarlo. Es la misma razón por la que
> todas las condiciones iniciales se evalúan en $0^-$.

### El signo de $\dfrac{1}{s-a}$: el error más común

El $s-a$ **sale de restar los exponentes**: $e^{at}\cdot e^{-st} = e^{(a-s)t} = e^{-(s-a)t}$.
Y $a$ entra con **su propio signo**:

| Entrada | $a$ | Sustituyendo en $\dfrac{1}{s-a}$ | Denominador |
|---|---|---|---|
| $e^{5t}u(t)$ | $+5$ | $\dfrac{1}{s-5}$ | $s-5$ |
| $e^{t}u(t)$ | $+1$ | $\dfrac{1}{s-1}$ | $s-1$ |
| $e^{-2t}u(t)$ | $-2$ | $\dfrac{1}{s-(-2)}$ | $s+2$ |
| $e^{-3t}u(t)$ | $-3$ | $\dfrac{1}{s-(-3)}$ | $s+3$ |

**Regla práctica: el signo del denominador es siempre el opuesto al del exponente.**

Lo que confunde es que en la mayoría de los ejercicios la entrada **decae** ($e^{-2t}$) y
uno se acostumbra a que "se dé vuelta" a $s+2$. Cuando la entrada **crece** ($e^{+5t}$) el
denominador queda $s-5$. Es la misma fórmula con $a$ de otro signo.

> **Y el denominador te dice algo:** el polo de $X(s)$ está en $s=a$, o sea **en el
> exponente de la entrada**. Polo en el semiplano derecho $\Rightarrow$ la entrada crece.
> Por eso una salida puede crecer sin límite aunque el sistema sea estable: esos polos no
> son del sistema, los trae la entrada.

**Cuidado aparte con la constante.** En $-2e^{-3t}u(t)$ hay **dos signos independientes**:
el $-2$ es la constante (va afuera por linealidad) y el $-3$ es el exponente (define el
denominador). Queda $-\dfrac{2}{s+3}$: menos por la constante, más en el denominador por el
exponente negativo.

### La propiedad de la derivada, deducida

Ésta es la que hace todo el trabajo en el parcial, y no es una regla que alguien inventó:
sale de aplicar la definición a $f'(t)$ y resolver **por partes**.

$$
\mathcal{L}\{f'(t)\} = \int_{0^-}^{\infty} f'(t)\,e^{-st}\,dt
$$

Con $\int u\,dv = [uv] - \int v\,du$, tomando $u = e^{-st}$ y $dv = f'(t)dt$
(o sea $v = f(t)$ y $du = -s\,e^{-st}dt$):

$$
\mathcal{L}\{f'(t)\} = \underbrace{\left[f(t)e^{-st}\right]_{0^-}^{\infty}}_{\text{término de borde}} + s\underbrace{\int_{0^-}^{\infty} f(t)e^{-st}dt}_{=\;F(s)}
$$

El término de borde tiene dos extremos:

| Extremo | Vale |
|---|---|
| $t \to \infty$ | $f(t)e^{-st} \to 0$ |
| $t = 0^-$ | $f(0^-)\cdot e^{0} = f(0^-)$ |

Superior menos inferior: $0 - f(0^-) = -f(0^-)$. Entonces:

$$
\boxed{\,\mathcal{L}\{f'(t)\} = sF(s) - f(0^-)\,}
$$

> **Ese $-f(0^-)$ es literalmente el límite inferior del término de borde de la
> integración por partes.** No es un agregado: es lo que la integración por partes deja
> atrás. Y está evaluado en $0^-$ porque ahí arranca la integral.

### La segunda derivada, y el término que todos se olvidan

No hay propiedad nueva: se aplica la misma, pero a $f'$ en lugar de $f$.

$$
\begin{aligned}
\mathcal{L}\{f''\} &= s\,\mathcal{L}\{f'\} - f'(0^-) \\[4pt]
&= s\left[sF(s) - f(0^-)\right] - f'(0^-) \\[4pt]
&= s^{2}F(s) - s\,f(0^-) - f'(0^-)
\end{aligned}
$$

**El $s\,f(0^-)$ que se olvida siempre es la $s$ distribuyendo sobre el corchete
anterior.** Sabiendo de dónde sale, es difícil perderlo.

### Por qué funciona: $e^{st}$ es la autofunción de la derivada

¿Por qué derivar se convierte en multiplicar por $s$? Por esto:

$$
\frac{d}{dt}e^{st} = s\,e^{st}
$$

$e^{st}$ es la **autofunción** de la derivada: derivarla devuelve la misma función
multiplicada por un número. Laplace proyecta $f(t)$ sobre esa familia de funciones, y una
vez escrito en esa base, derivar es simplemente multiplicar por el número $s$.

> **Y es exactamente el mismo hecho que usás en la respuesta de entrada cero.** Cuando
> proponés $y_{zi} = C\,e^{st}$ en la homogénea (sección 6.2), elegís $e^{st}$ por esta
> misma razón: su derivada es proporcional a ella misma, así que todos los términos
> comparten el factor y se cancela.
>
> **El método de la ecuación característica y Laplace son la misma idea usada de dos
> maneras:** uno usa $e^{st}$ como **conjetura**, el otro como **base**. Por eso el
> polinomio característico aparece como denominador de $H(s)$ — no es coincidencia, es el
> mismo objeto visto desde los dos lados.

### Una condición que conviene saber que existe

Las integrales de arriba convergen solo si $\operatorname{Re}(s)$ es suficientemente
grande: $1/s$ vale para $\operatorname{Re}(s) > 0$, y $1/(s-a)$ para
$\operatorname{Re}(s) > a$. Es la **región de convergencia**, y es la razón por la que el
término en $t \to \infty$ se puede tirar a cero.

En el parcial no te la van a pedir, pero explica por qué las cuentas cierran.

---

## 10.2 Propiedades: lo que convierte la ecuación diferencial en álgebra

### Linealidad

$$
\mathcal{L}\{a\,f(t) + b\,g(t)\} = a\,F(s) + b\,G(s)
$$

Es lo que permite transformar término por término. Sin esto no se hace nada.

### Derivada con condiciones iniciales — la más importante del parcial

$$
\begin{aligned}
\mathcal{L}\{f'(t)\} &= sF(s) - f(0^{-}) \\[4pt]
\mathcal{L}\{f''(t)\} &= s^{2}F(s) - s\,f(0^{-}) - f'(0^{-})
\end{aligned}
$$

**Cuándo:** siempre que el enunciado te dé una ecuación diferencial con condiciones
iniciales. Es el corazón de los ejercicios 1 y 3 del parcial 2026.

**Tips:**

- Con condiciones iniciales **nulas** los términos extra se anulan y queda simplemente
  $\mathcal{L}\{f'\} = sF(s)$, $\mathcal{L}\{f''\} = s^{2}F(s)$. Ahí sí vale
  $Y(s) = H(s)X(s)$ directo.
- Con condiciones **no nulas**, esos términos son los que generan la respuesta de entrada
  cero. **El que más se olvida es el $s\,f(0^{-})$** de la segunda derivada.
- Ojo con los signos cuando la condición inicial es negativa:
  $-f'(0^{-}) = -(-1) = +1$.
- Es $0^{-}$, no $0^{+}$. Con entrada impulsiva la diferencia importa:
  $y'(0^{+}) = y'(0^{-}) + 1$.

Caso general de orden $n$:

$$
\mathcal{L}\{f^{(n)}(t)\} = s^{n}F(s) - \sum_{m=1}^{n} s^{\,n-m} f^{(m-1)}(0^{-})
$$

### Integral

$$
\mathcal{L}\left\{\int_{0}^{t} f(\tau)\,d\tau\right\} = \frac{F(s)}{s}
$$

**Cuándo:** modelos con integrales (circuitos RC planteados con la carga del capacitor).
Dividir por $s$ es integrar; multiplicar por $s$ es derivar.

### Corrimiento en el tiempo (retardo)

$$
\mathcal{L}\{f(t-t_0)\,u(t-t_0)\} = e^{-s t_0}F(s),\qquad t_0 > 0
$$

**Cuándo:** entradas que arrancan tarde — pulsos $u(t-a) - u(t-b)$, escalones
desplazados. **Tip:** el $u(t-t_0)$ tiene que estar; si la función no está "apagada" antes
de $t_0$, la propiedad no aplica tal cual.

En el parcial, para un pulso conviene más la **convolución gráfica por regiones** que esta
propiedad — sale más rápido y es lo que piden explícitamente.

### Corrimiento en $s$ (multiplicar por una exponencial)

$$
\mathcal{L}\{e^{-at}f(t)\} = F(s+a)
$$

**Cuándo:** es la razón por la que aparecen los $(s+a)$ en las formas amortiguadas.
**Tip práctico:** si tenés una tabla sin amortiguación, amortiguarla es reemplazar $s$ por
$s+a$. De $\dfrac{\omega}{s^{2}+\omega^{2}} \leftrightarrow \sin(\omega t)$ sale
$\dfrac{\omega}{(s+a)^{2}+\omega^{2}} \leftrightarrow e^{-at}\sin(\omega t)$ sin memorizar
nada nuevo.

### Multiplicación por $t$

$$
\mathcal{L}\{t\,f(t)\} = -\frac{dF(s)}{ds}
$$

**Cuándo:** rara vez se usa directo, pero explica de dónde vienen los polos repetidos:
multiplicar por $t$ en el tiempo eleva el orden del polo en $s$.

### Convolución

$$
\mathcal{L}\{f(t) * g(t)\} = F(s)\,G(s)
$$

**Cuándo:** es la justificación de $Y_{zs}(s) = H(s)X(s)$. Convolucionar en el tiempo es
multiplicar en $s$: por eso Laplace evita la integral de convolución.

---

## 10.3 Transformadas directas ($t \to s$)

| $f(t)$ | $F(s)$ | Dónde aparece |
|---|---|---|
| $\delta(t)$ | $1$ | Entrada impulso. Aporta un $1$ del lado derecho |
| $\delta(t-t_0)$ | $e^{-s t_0}$ | Impulso retardado |
| $u(t)$ | $\dfrac{1}{s}$ | Entrada escalón |
| $t\,u(t)$ | $\dfrac{1}{s^{2}}$ | Rampa |
| $t^{n}u(t)$ | $\dfrac{n!}{s^{\,n+1}}$ | Polinomios |
| $e^{-at}u(t)$ | $\dfrac{1}{s+a}$ | Entrada exponencial; modo natural de 1er orden |
| $t\,e^{-at}u(t)$ | $\dfrac{1}{(s+a)^{2}}$ | **Resonancia:** entrada con el mismo exponente que el sistema |
| $t^{n}e^{-at}u(t)$ | $\dfrac{n!}{(s+a)^{\,n+1}}$ | Polos repetidos de orden mayor |
| $\cos(\omega t)u(t)$ | $\dfrac{s}{s^{2}+\omega^{2}}$ | Oscilación sin amortiguar |
| $\sin(\omega t)u(t)$ | $\dfrac{\omega}{s^{2}+\omega^{2}}$ | Oscilación sin amortiguar |
| $e^{-at}\cos(\omega t)u(t)$ | $\dfrac{s+a}{(s+a)^{2}+\omega^{2}}$ | Polos complejos: sistema de 2º orden estable |
| $e^{-at}\sin(\omega t)u(t)$ | $\dfrac{\omega}{(s+a)^{2}+\omega^{2}}$ | Polos complejos: sistema de 2º orden estable |

**Tip para no confundir seno con coseno:** mirá el numerador.

- Numerador con $s$ (o con $s+a$) $\to$ **coseno**
- Numerador constante $\to$ **seno**

Mnemotecnia: el coseno "arranca en 1" y por eso necesita un $s$ arriba que sobreviva
cuando $s \to \infty$; el seno arranca en 0.

---

## 10.4 Antitransformadas ($s \to t$): reconocer sin pensar

| $F(s)$ | $f(t)$ | Cómo se reconoce |
|---|---|---|
| $1$ | $\delta(t)$ | Constante sola, sin $s$ |
| $\dfrac{1}{s}$ | $u(t)$ | Polo en el origen |
| $\dfrac{1}{s^{2}}$ | $t\,u(t)$ | Polo doble en el origen |
| $\dfrac{1}{s-a}$ | $e^{at}u(t)$ | Polo simple en $+a$ $\Rightarrow$ **crece** |
| $\dfrac{1}{s+a}$ | $e^{-at}u(t)$ | Polo simple en $-a$ $\Rightarrow$ **decae** |
| $\dfrac{1}{(s+a)^{2}}$ | $t\,e^{-at}u(t)$ | Factor **repetido** en el denominador |
| $\dfrac{s+a}{(s+a)^{2}+\omega^{2}}$ | $e^{-at}\cos(\omega t)u(t)$ | Cuadrado completado, numerador con $s+a$ |
| $\dfrac{\omega}{(s+a)^{2}+\omega^{2}}$ | $e^{-at}\sin(\omega t)u(t)$ | Cuadrado completado, numerador constante |
| $\dfrac{1}{(s+a)^{2}+\omega^{2}}$ | $\dfrac{1}{\omega}e^{-at}\sin(\omega t)u(t)$ | Igual que el anterior, pero falta el $\omega$ arriba |
| $\dfrac{K}{s(s+a)}$ | $\dfrac{K}{a}\left(1-e^{-at}\right)u(t)$ | Escalón a sistema de 1er orden |

**El error de signo más común:** el factor $(s+a)$ da un polo en $s = -a$, no en $+a$.
Un factor $(s-3)$ da polo en $+3$ y por lo tanto $e^{3t}$, que **crece**: sistema
inestable.

---

## 10.4a Números complejos: base necesaria
### Forma binómica
$$
z=a+bi
$$
- $a$: parte real
- $b$: parte imaginaria
- $i^2=-1$
En ingeniería también se usa $j$.
### Raíces negativas
$$
\sqrt{-a}=\sqrt{a}\,i
$$
Ejemplos:
$$
\sqrt{-16}=4i,\qquad \sqrt{-25}=5i
$$
En ecuaciones cuadráticas aparece el $\pm$.
### Suma
$$
z_1=2+3i,\qquad z_2=1-4i
$$
$$
z_1+z_2=(2+1)+(3-4)i
$$
$$
\boxed{z_1+z_2=3-i}
$$
### Producto
$$
(2+3i)(1-4i)
$$
$$
=2-8i+3i-12i^2
$$
Como $i^2=-1$:
$$
-12i^2=12
$$
$$
\boxed{(2+3i)(1-4i)=14-5i}
$$

Regla general:

$$
(a+bi)(c+di)=(ac-bd)+(ad+bc)i
$$

---

## 10.4b Módulo y argumento

Para:

$$
z=a+bi
$$

### Módulo

$$
\boxed{|z|=\sqrt{a^2+b^2}}
$$

### Argumento

$$
\boxed{\theta=\arg(z)}
$$

Geométricamente:

$$
\tan(\theta)=\frac{b}{a}
$$

por eso:

$$
\theta=\arctan\left(\frac{b}{a}\right)
$$

pero hay que **mirar el cuadrante**.

### Ejemplo $3+4i$

$$
|z|=\sqrt{3^2+4^2}=5
$$

$$
\theta=\arctan(4/3)\approx0.9273\text{ rad}\approx53.13^\circ
$$

### Cuadrantes

| Real | Imaginaria | Cuadrante | Argumento práctico |
|---|---|---|---|
| + | + | I | $\arctan\left\lvert b/a \right\rvert$ |
| - | + | II | $\pi-\arctan\left\lvert b/a \right\rvert$ |
| - | - | III | $-\pi+\arctan\left\lvert b/a \right\rvert$ o equivalente |
| + | - | IV | $-\arctan\left\lvert b/a \right\rvert$ |

Ejemplo:

$$
z=-1+2i
$$

$$
|z|=\sqrt5
$$

$$
\theta=\pi-\arctan(2)
$$

---

## 10.4c Forma polar y exponencial

$$
\boxed{z=r(\cos\theta+i\sin\theta)}
$$

Por Euler:

$$
e^{i\theta}=\cos\theta+i\sin\theta
$$

entonces:

$$
\boxed{z=re^{i\theta}}
$$

Para $3+4i$:

$$
\boxed{z=5e^{i0.9273}}
$$

**Importante:** en $e^{i\theta}$, $\theta$ se interpreta en radianes.

---

## 10.4d Factorización de polinomios

### Cuadrática simple

$$
s^2+4s+3
$$

Buscamos:

$$
(s+a)(s+b)
$$

porque:

$$
(s+a)(s+b)=s^2+(a+b)s+ab
$$

Entonces necesitamos:

$$
a+b=4,\qquad ab=3
$$

Los números son 1 y 3:

$$
\boxed{s^2+4s+3=(s+1)(s+3)}
$$

### Regla

Para:

$$
s^2+ps+q
$$

buscá dos números que:

- sumen $p$
- multipliquen $q$

### Si no factoriza fácil

$$
s^2+2s+5
$$

Fórmula cuadrática:

$$
s=\frac{-b\pm\sqrt{b^2-4ac}}{2a}
$$

$$
s=\frac{-2\pm\sqrt{4-20}}2
$$

$$
=\frac{-2\pm4i}{2}
$$

$$
\boxed{s=-1\pm2i}
$$

### Discriminante

$$
\Delta=b^2-4ac
$$

- $\Delta>0$: dos raíces reales
- $\Delta=0$: raíz doble
- $\Delta<0$: raíces complejas conjugadas

### Factor asociado a una raíz

Si una raíz es:

$$
s=r
$$

el factor es:

$$
\boxed{s-r}
$$

Ejemplo:

$$
r=-1+2i
$$

$$
s-r=s-(-1+2i)=s+1-2i
$$

La raíz conjugada genera:

$$
s+1+2i
$$

### Completar cuadrado

$$
s^2+2s+5
$$

$$
=s^2+2s+1+4
$$

$$
\boxed{=(s+1)^2+4}
$$

Muy útil para reconocer senos y cosenos en Laplace.

---

## 10.5 Los cinco casos de denominador: cómo decidir el método

Antes de operar, clasificá el denominador. El caso te dice el método.

### Caso 1 — Factores lineales distintos

$$
Y(s) = \frac{N(s)}{(s+a)(s+b)},\qquad a \ne b
$$

**Método:** fracciones parciales con **valores convenientes**. Planteás
$\dfrac{A}{s+a} + \dfrac{B}{s+b}$, multiplicás por el denominador y evaluás en $s = -a$ y
$s = -b$: cada valor mata un término y te da la constante de una.

Es el más rápido. Usalo siempre que puedas.

### Caso 2 — Factor lineal repetido

$$
Y(s) = \frac{N(s)}{(s+a)^{2}}
$$

**Método:** hacen falta **las dos potencias**,
$\dfrac{A}{s+a} + \dfrac{B}{(s+a)^{2}}$, y aparece un término en $t\,e^{-at}$.

**Cuándo pasa:** cuando la entrada trae la misma exponencial que el modo natural del
sistema — resonancia. Si $H(s) = \dfrac{1}{s+2}$ y la entrada es $e^{-2t}u(t)$, entonces
$Y(s) = \dfrac{1}{(s+2)^{2}}$.

**Tip:** si te queda un factor al cuadrado, **no** intentes valores convenientes solos:
$s = -a$ anula todo y no te dice nada. Evaluá ahí para sacar el coeficiente de la potencia
más alta, y para el otro derivá o igualá coeficientes.

### Caso 3 — Cuadrático irreducible ($\Delta < 0$)

$$
Y(s) = \frac{N(s)}{s^{2} + bs + c},\qquad \Delta = b^{2} - 4c < 0
$$

**Método:** **completar cuadrado**, $s^{2}+bs+c = \left(s+\tfrac{b}{2}\right)^{2} + \omega^{2}$
con $\omega = \sqrt{c - b^{2}/4}$, y después partir el numerador en la forma
$\alpha\left(s+\tfrac{b}{2}\right) + \beta$ para poder usar las dos filas de coseno y seno.

**Tip:** calculá $\Delta$ **antes** de decidir. Si $\Delta > 0$ estás en el caso 1 y
completar cuadrado es trabajo perdido; si $\Delta = 0$ estás en el caso 2.

### Caso 4 — Hay un $s$ solo en el denominador

$$
Y(s) = \frac{N(s)}{s\,D(s)}
$$

Ese $\dfrac{1}{s}$ es el escalón, y su residuo es el **valor permanente** de la salida.

**Tip:** el coeficiente de $\dfrac{1}{s}$ se saca de un tiro:
$A = \left.\dfrac{N(s)}{D(s)}\right|_{s=0}$. Y si el sistema es estable, ese $A$ es
directamente $\lim_{t\to\infty} y(t)$.

### Caso 5 — Grado del numerador $\ge$ grado del denominador

**Método:** dividir primero. Queda una constante (que antitransforma como $\delta(t)$) más
una fracción propia. Si te aparece un $\delta(t)$ en la salida, no es un error: es un
sistema que pasa la entrada instantáneamente.

---

## 10.6 Teoremas de valor inicial y final (chequeos de 10 segundos)

$$
f(0^{+}) = \lim_{s \to \infty} s\,F(s)
$$

$$
\lim_{t \to \infty} f(t) = \lim_{s \to 0} s\,F(s)
$$

**Cuándo usarlos:** para verificar el resultado sin antitransformar de nuevo. Si tu $y(t)$
tiende a un valor distinto del que da el teorema, hay un error en las fracciones parciales.

**La condición que casi nadie escribe:** el teorema del valor final **solo vale si el
límite existe**, es decir si todos los polos de $s\,F(s)$ tienen parte real negativa.

- Sistema **estable** con entrada escalón $\Rightarrow$ vale, y da la constante permanente.
- Salida que **crece** (como el ejercicio 1 del parcial 2026, con $e^{5t}$)
  $\Rightarrow$ **no vale**. Aplicarlo ahí daría un número finito, que es falso.
- Salida **oscilante sin amortiguar** $\Rightarrow$ tampoco vale, el límite no existe.

---

## 10.7 Resolver una ecuación diferencial por Laplace, paso a paso

**Es el ejercicio 3 del parcial 2026.** Te dan la EDO, las condiciones iniciales y la
entrada; hay que devolver $y(t)$. No te dan $H(s)$.

**Paso 1.** Transformar **cada término**, usando la propiedad de la derivada **con**
condiciones iniciales (sección 10.2). Para orden 2:

$$
\begin{aligned}
\mathcal{L}\{y''\} &= s^{2}Y(s) - s\,y(0^{-}) - y'(0^{-}) \\
\mathcal{L}\{y'\} &= sY(s) - y(0^{-}) \\
\mathcal{L}\{y\} &= Y(s)
\end{aligned}
$$

y el lado derecho según la entrada: $\mathcal{L}\{\delta(t)\}=1$,
$\mathcal{L}\{u(t)\}=\tfrac{1}{s}$, etc.

**Paso 2.** Reemplazar los valores numéricos de las condiciones iniciales. Cuidado con los
signos: si $y'(0^{-})=-1$, el término es $-y'(0^{-})=+1$.

**Paso 3.** Agrupar todo lo que multiplica a $Y(s)$ de un lado y lo que quedó suelto del
otro:

$$
Y(s)\cdot\underbrace{\left(s^{2}+bs+c\right)}_{\text{ecuación característica}} = \underbrace{X(s)}_{\text{entrada}} + \underbrace{s\,y(0^{-})+y'(0^{-})+b\,y(0^{-})}_{\text{condiciones iniciales}}
$$

> **Ojo con lo que aparece acá.** El polinomio que multiplica a $Y(s)$ **es** la ecuación
> característica del sistema (sección 6.2): el mismo que saldría de proponer $C\,e^{st}$ en
> la homogénea. Laplace te la deja servida en el denominador. Y el lado derecho ya viene
> separado en la parte de la entrada y la parte de las condiciones iniciales — eso es la
> Ec. (4.12).

**Paso 4.** Despejar $Y(s)$ y **clasificar el denominador** calculando el discriminante:

| $\Delta = b^{2}-4c$ | Qué hacer | Forma de $y(t)$ |
|---|---|---|
| $\Delta > 0$ | **Factorizar** y fracciones parciales | Suma de exponenciales, sin oscilar |
| $\Delta = 0$ | Factor repetido, las dos potencias | Aparece un $t\,e^{-at}$ |
| $\Delta < 0$ | **Completar cuadrado** | $e^{-at}\cos$ y $e^{-at}\sin$ |

**Calculá $\Delta$ antes de elegir el método.** Completar cuadrado cuando sí factorizaba es
trabajo al doble.

**Paso 5.** Si $\Delta<0$, **partir el numerador** en la forma
$\alpha\left(s+\tfrac{b}{2}\right)+\beta$ para poder usar las filas de coseno y seno. Y si
al término del seno le falta el $\omega$ arriba, sacar factor.

**Paso 6.** Antitransformar término a término y agregar el $u(t)$.

**Paso 7.** Chequear:

- $y(0)$ debe coincidir con $y(0^{-})$ de la consigna.
- Si la entrada es $\delta(t)$, la derivada en el origen **no** coincide:
  $y'(0^{+}) = y'(0^{-}) + 1$. El impulso inyecta un salto de 1 en la derivada más alta.
- Los polos con parte real negativa $\Rightarrow$ la salida decae.

---

## 10.8 Errores típicos con Laplace

- Olvidar el término $s\,y(0^{-})$ en la segunda derivada.
- Confundir el factor $(s+2)$ con un polo en $+2$; el polo está en $-2$.
- No completar cuadrado y tratar de factorizar en reales un cuadrático con $\Delta < 0$.
- Completar cuadrado cuando $\Delta > 0$ y sí factorizaba: trabajo al doble.
- Tratar un factor repetido como si fuera simple.
- Poner el $\omega$ del numerador del seno de memoria sin chequear que sea el mismo $\omega$
  del denominador (si no coincide, hay que sacar factor).
- Aplicar el teorema del valor final a una salida que no converge.
- Olvidar el $u(t)$ en el resultado.
- Usar $y(0^{+})$ donde el libro pide $y(0^{-})$, con entrada impulsiva.

---

# 11. Respuesta al impulso

La respuesta al impulso es la salida cuando:

Continuo:

$$
x(t)=\delta(t)
$$

Discreto:

$$
x[n]=\delta[n]
$$

En LTI:

$$
\boxed{\delta*h=h}
$$

## Continuo desde una ecuación diferencial

Ejemplo:

$$
y'+2y=x
$$

Estado inicial nulo:

$$
sY+2Y=X
$$

$$
H(s)=\frac{Y}{X}=\frac1{s+2}
$$

$$
\boxed{h(t)=e^{-2t}u(t)}
$$

## Si te dan $H(s)$

$$
h(t)=\mathcal L^{-1}\{H(s)\}
$$

## Si te dan respuesta al escalón

Continuo:

$$
\boxed{h(t)=\frac{d}{dt}y_{\text{esc}}(t)}
$$

Discreto:

$$
\boxed{h[n]=y_{\text{esc}}[n]-y_{\text{esc}}[n-1]}
$$

---

# 12. Convolución continua

$$
\boxed{y(t)=x*h=\int_{-\infty}^{\infty}x(\tau)\,h(t-\tau)\,d\tau}
$$

## 12.1 Caso fácil: entrada escalón infinito

Si:

$$
x(t)=u(t),\qquad h(t)=Ke^{-at}u(t)
$$

entonces:

- $u(\tau)$ exige $\tau\ge0$
- $u(t-\tau)$ exige $\tau\le t$

Superposición: $0\le\tau\le t$, y sale directo:

$$
\boxed{y(t)=\frac{K}{a}\left(1-e^{-at}\right)u(t)}
$$

**Atajo** para un sistema causal con entrada escalón:

$$
\boxed{u*h=\int_0^t h(\tau)\,d\tau}
$$

---

## 12.2 Caso del parcial 2026: entrada de soporte finito (pulso)

**Acá la fórmula memorizada NO sirve.** Con una entrada que se apaga —un pulso
$x(t)=u(t-a)-u(t-b)$— hay que **partir en regiones de superposición**.

### Los 5 pasos del método gráfico

**Paso 1.** Escribir la integral con $\tau$ como variable:
$y(t)=\int x(\tau)\,h(t-\tau)\,d\tau$.

**Paso 2.** Escribir **el soporte de cada factor por separado**. Éste es el paso que se
saltea todo el mundo y es el que evita el error:

- $x(\tau)$: franja **fija**. Para el pulso, $x(\tau)=1$ en $a\le\tau\le b$.
- $h(t-\tau)$: la exponencial **reflejada** que se desliza. Para $h$ causal, existe cuando
  $\tau\le t$.

**Paso 3.** Intersectar los dos soportes. Con un pulso y una $h$ causal salen **siempre
tres regiones**:

| Región | Condición | Intersección | Resultado |
|---|---|---|---|
| I | $t < a$ | vacía | $y(t)=0$ |
| II | $a\le t<b$ | $a\le\tau\le t$ | superposición **parcial** |
| III | $t\ge b$ | $a\le\tau\le b$ | superposición **total** |

**Paso 4.** Integrar en cada región, usando la intersección como límites.

**Paso 5.** Verificar **continuidad en las fronteras** ($t=a$ y $t=b$). Es donde se
cometen los errores: los dos tramos deben dar el mismo valor.

### Resultado tipo, con $h(t)=Ke^{-\alpha t}u(t)$ y pulso en $[a,b]$

$$
y(t)=
\begin{cases}
0 & t < a \\[4pt]
\dfrac{K}{\alpha}\left(1-e^{-\alpha(t-a)}\right) & a\le t<b \\[6pt]
\dfrac{K}{\alpha}\left(e^{-\alpha(t-b)}-e^{-\alpha(t-a)}\right) & t\ge b
\end{cases}
$$

Forma compacta equivalente, útil para chequear:

$$
y(t)=\frac{K}{\alpha}\left(1-e^{-\alpha(t-a)}\right)u(t-a)-\frac{K}{\alpha}\left(1-e^{-\alpha(t-b)}\right)u(t-b)
$$

> **El error número uno:** integrar de $0$ a $t$ por costumbre. Si el pulso arranca en
> $t=a$, los límites son de $a$ a $t$. Escribí los dos soportes **antes** de poner límites.

---

## 12.3 Cómo hacer el dibujo (te lo piden explícitamente)

El enunciado del parcial 2026 dice *"dibuje esquemáticamente e indique las regiones de
superposición"*. Son dos dibujos distintos y conviene hacer los dos.

### Dibujo 1 — el solapamiento, en el eje $\tau$

Para cada región, un esquema con:

- la franja fija de $x(\tau)$ entre $a$ y $b$ (un rectángulo)
- la exponencial reflejada $h(t-\tau)$, que **decae hacia la izquierda** desde $\tau=t$
- **sombreada la intersección**, y escrito el intervalo al lado

Tres esquemas, uno por región: sin tocarse, tocándose parcialmente, cubriendo todo el
pulso.

### Dibujo 2 — la salida $y(t)$, en el eje $t$

Forma general con pulso y $h$ causal decreciente:

- **cero** hasta $t=a$
- **sube** exponencialmente entre $a$ y $b$ (carga)
- **máximo** exactamente en $t=b$, de valor
  $\dfrac{K}{\alpha}\left(1-e^{-\alpha(b-a)}\right)$
- **decae** como $e^{-\alpha t}$ desde ahí

Marcá en el gráfico los valores de $t=a$, $t=b$ y el máximo. Con eso el ítem queda
completo aunque el dibujo sea a mano alzada.

---

# 13. Transitorio y permanente

Ejemplo:

$$
y(t)=\frac32(1-e^{-2t})u(t)
$$

Permanente:

$$
\boxed{\frac32u(t)}
$$

Transitorio:

$$
\boxed{-\frac32e^{-2t}u(t)}
$$

Regla:

- término que decae a 0 → transitorio
- término que queda → permanente

---

# 14. Exponencial compleja y respuesta en frecuencia

Forma general:

$$
x(t)=e^{j\omega t}
$$

El coeficiente que multiplica a $t$ es $\omega$.

Ejemplos:

$$
e^{j3t}\Rightarrow\omega=3
$$

$$
e^{j\sqrt3t}\Rightarrow\omega=\sqrt3
$$

Porque:

$$
e^{j\omega t}=\cos\omega t+j\sin\omega t
$$

Para un sistema LTI estable:

$$
\boxed{y(t)=H(j\omega)e^{j\omega t}}
$$

La frecuencia no cambia.

---

# 15. Amplificación y desfasaje

$$
H(j\omega)=|H(j\omega)|e^{j\phi}
$$

Entonces:

$$
H(j\omega)e^{j\omega t}
=
|H|e^{j(\omega t+\phi)}
$$

- módulo $|H|$: escala amplitud
- fase $\phi$: cambia el ángulo

**Frase correcta:**

> El módulo es el factor real que multiplica a la exponencial, y la fase es el ángulo que se suma dentro del exponente multiplicando a $j$.

Si la entrada se conecta en $t=0$, por ejemplo $e^{j\omega t}u(t)$, puede aparecer además un transitorio.

---

# 16. Serie de Fourier exponencial

$$
x(t)=\sum_{k=-\infty}^{\infty}b_ke^{jk\omega_0t}
$$

$$
\boxed{\omega_0=\frac{2\pi}{T}}
$$

---

# 17. Propiedades de Fourier

## Derivada

Si:

$$
y=\frac{dx}{dt}
$$

$$
\boxed{a_k=jk\omega_0b_k}
$$

Porque:

$$
\frac{d}{dt}e^{jk\omega_0t}
=
jk\omega_0e^{jk\omega_0t}
$$

## Integral

$$
\boxed{a_k=\frac{b_k}{jk\omega_0}},\qquad k\neq0
$$

El término $k=0$ se trata aparte.

## Corrimiento

$$
y(t)=x(t-t_0)
$$

$$
\boxed{a_k=b_ke^{-jk\omega_0t_0}}
$$

El corrimiento no cambia módulos, solo agrega fase.

Caso frecuente:

$$
e^{-jk\pi}=(-1)^k
$$

## Simetrías

Para señales reales:

- par → coeficientes exponenciales reales y simétricos
- impar → puramente imaginarios y antisimétricos
- media onda → se anulan armónicos pares

---

# 18. Cómo reconocer derivada e integral en gráficos

Ejemplo clásico:

- triangular → derivada → cuadrada
- cuadrada → integral → triangular

Una recta por tramos tiene pendiente constante. Al derivarla, cada tramo se convierte en un nivel constante.

---

# 19. Deltas discretas

$$
\boxed{\delta[n-n_0]*h[n]=h[n-n_0]}
$$

Si:

$$
x[n]=\sum_i c_i\delta[n-n_i]
$$

entonces:

$$
\boxed{y[n]=\sum_i c_i h[n-n_i]}
$$

## Cómo graficar

$$
c\delta[n-k]
$$

→ palito en $n=k$, altura $c$.

Cuidado:

$$
\delta[n+3]=\delta[n-(-3)]
$$

→ posición $n=-3$.

---

# 20. Corrimiento discreto

Si:

$$
x[n]=\delta[n]+2\delta[n-1]-\delta[n-3]
$$

entonces:

$$
x[n+2]
=
\delta[n+2]+2\delta[n+1]-\delta[n-1]
$$

La regla práctica es reemplazar $n\to n+2$ en todos los términos.

---

# 21. Variante e invariante en el tiempo

Un sistema es **invariante** si correr la entrada solo corre la salida.

Ejemplo cotidiano: fotocopiadora que siempre reduce al 80 %.

Un sistema es **variante** si la respuesta cambia según el momento.

Ejemplo cotidiano: cafetera cuyo calentamiento cambia con el tiempo de uso.

Prueba:

$$
T\{x(t)\}=y(t)
$$

Es invariante si:

$$
\boxed{T\{x(t-t_0)\}=y(t-t_0)}
$$

Ejemplos:

$$
y=2x(t)\Rightarrow\text{invariante}
$$

$$
y=tx(t)\Rightarrow\text{variante}
$$

Regla rápida: si aparece $t$ explícitamente fuera de la entrada, sospechá que es variante.

---

# 22. PARCIAL 1

## Ejercicio 1

$$
x(t)=u(t)
$$

$$
h(t)=\frac53e^{-6t}u(t)
$$

$$
y=x*h
$$

Como ambas son causales:

$$
y(t)=\int_0^t\frac53e^{-6(t-\tau)}d\tau
$$

$$
=\frac53e^{-6t}\int_0^te^{6\tau}d\tau
$$

$$
=\frac{5}{18}(1-e^{-6t})
$$

$$
\boxed{y(t)=\frac5{18}(1-e^{-6t})u(t)}
$$

---

## Ejercicio 2

$$
H(s)=\frac{4s-1}{s(s-3)}
$$

Cero:

$$
4s-1=0\Rightarrow\boxed{s=1/4}
$$

Polos:

$$
s=0,\quad s=3
$$

Hay polo positivo:

$$
\boxed{\text{inestable}}
$$

Escalón:

$$
Y(s)=\frac{4s-1}{s^2(s-3)}
$$

Planteo:

$$
\frac{4s-1}{s^2(s-3)}
=
\frac As+\frac B{s^2}+\frac C{s-3}
$$

$$
4s-1=As(s-3)+B(s-3)+Cs^2
$$

$$
0s^2+4s-1
=
(A+C)s^2+(-3A+B)s-3B
$$

Sistema:

$$
A+C=0
$$

$$
-3A+B=4
$$

$$
-3B=-1
$$

$$
B=\frac13
$$

$$
A=-\frac{11}{9}
$$

$$
C=\frac{11}{9}
$$

Resultado:

$$
\boxed{
y(t)=
\left(
-\frac{11}{9}
+\frac13t
+\frac{11}{9}e^{3t}
\right)u(t)
}
$$

---

## Ejercicio 3 — Amplificación y fase

$$
h(t)=4e^{-t}u(t)
$$

$$
H(s)=\frac4{s+1}
$$

Entrada:

$$
x(t)=e^{j\sqrt3t}
$$

$$
\omega=\sqrt3
$$

$$
H(j\sqrt3)=\frac4{1+j\sqrt3}
$$

Módulo del denominador:

$$
\sqrt{1^2+(\sqrt3)^2}=2
$$

$$
\boxed{|H|=2}
$$

Fase del denominador:

$$
\arctan(\sqrt3/1)=\frac{\pi}{3}
$$

Como está abajo:

$$
\boxed{\angle H=-\frac{\pi}{3}}
$$

Salida permanente:

$$
\boxed{y_{ss}(t)=2e^{j(\sqrt3t-\pi/3)}}
$$

Interpretación:

- misma frecuencia
- amplitud por 2
- atraso de $\pi/3$

---

## Ejercicio 4 — Verdadero/Falso

### a)

$$
[-4e^{-t}\cos2t+9e^{-t}\sin2t+10]u(t)
$$

No es solo transitoria porque $10u(t)$ queda.

$$
\boxed{\text{Falso}}
$$

### b)

$$
x(t-t_0)\leftrightarrow b_ke^{-jk\omega_0t_0}
$$

$$
\boxed{\text{Verdadero}}
$$

### c)

$$
x_1*x_2=x_2*x_1
$$

$$
\boxed{\text{Verdadero}}
$$

### d)

Cantidad finita de discontinuidades por período forma parte de las condiciones usuales de Dirichlet.

$$
\boxed{\text{Verdadero}}
$$

---

# 23. RECUPERATORIO 1

## Ejercicio 1

$$
y'+2y=x(t)
$$

$$
x(t)=(\alpha e^{3t}+\beta e^{2t})u(t)
$$

Estado cero:

$$
(s+2)Y=X
$$

$$
X(s)=\frac{\alpha}{s-3}+\frac{\beta}{s-2}
$$

$$
Y(s)=
\frac{\alpha}{(s-3)(s+2)}
+
\frac{\beta}{(s-2)(s+2)}
$$

Descomposición:

$$
\frac1{(s-3)(s+2)}
=
\frac{1/5}{s-3}-\frac{1/5}{s+2}
$$

$$
\frac1{(s-2)(s+2)}
=
\frac{1/4}{s-2}-\frac{1/4}{s+2}
$$

Resultado:

$$
\boxed{
y(t)=
\left[
\frac{\alpha}{5}(e^{3t}-e^{-2t})
+
\frac{\beta}{4}(e^{2t}-e^{-2t})
\right]u(t)
}
$$

---

## Ejercicio 2 — Discreto

$$
x[n]=\delta[n]+2\delta[n-1]-\delta[n-3]
$$

$$
h[n]=2\delta[n+1]+2\delta[n-1]
$$

### a)

$$
y_1=x*h
$$

$$
y_1=h[n]+2h[n-1]-h[n-3]
$$

Resultado:

$$
\boxed{
y_1[n]=
2\delta[n+1]
+4\delta[n]
+2\delta[n-1]
+2\delta[n-2]
-2\delta[n-4]
}
$$

### b)

$$
y_2=x*h[n+2]
$$

$$
g[n]=h[n+2]=2\delta[n+3]+2\delta[n+1]
$$

$$
y_2=g[n]+2g[n-1]-g[n-3]
$$

Resultado:

$$
\boxed{
y_2[n]=
2\delta[n+3]
+4\delta[n+2]
+2\delta[n+1]
+2\delta[n]
-2\delta[n-2]
}
$$

---

## Ejercicio 3 — Fourier por derivada

Datos:

$$
b_0=\frac12
$$

$$
b_k=\frac{2}{(k\pi)^2},
\qquad k\neq0,\ k\text{ impar}
$$

Del gráfico:

$$
T=2
$$

$$
\omega_0=\pi
$$

La cuadrada es derivada de la triangular:

$$
a_k=jk\omega_0b_k
$$

$$
=jk\pi\frac2{(k\pi)^2}
$$

$$
\boxed{a_k=\frac{2j}{k\pi}}
$$

para impares.

Primeros positivos:

$$
\boxed{
a_1=\frac{2j}{\pi},\;
a_3=\frac{2j}{3\pi},\;
a_5=\frac{2j}{5\pi},\;
a_7=\frac{2j}{7\pi}
}
$$

**Importante:** en ese ejercicio $b_k$ viene dado por el enunciado. No hace falta volver a calcularlo.

---

## Ejercicio 4

$$
H(s)=\frac1{s^2-3s+2}
$$

$$
s^2-3s+2=(s-1)(s-2)
$$

Polos:

$$
1,\ 2
$$

$$
\boxed{\text{inestable}}
$$

Escalón:

$$
Y(s)=\frac1{s(s-1)(s-2)}
$$

Sustitución directa:

$$
A=\frac12,\quad B=-1,\quad C=\frac12
$$

$$
\boxed{
y(t)=
\left(
\frac12-e^t+\frac12e^{2t}
\right)u(t)
}
$$

---

# 24. RECUPERATORIO 2

## Ejercicio 1

$$
H(s)=\frac1{s^2+2s+5}
$$

Raíces:

$$
s=-1\pm2j
$$

$$
\boxed{\text{estable}}
$$

Escalón:

$$
Y(s)=\frac1{s(s^2+2s+5)}
$$

$$
s^2+2s+5=(s+1)^2+4
$$

Planteo:

$$
\frac1{s((s+1)^2+4)}
=
\frac As+\frac{Bs+C}{(s+1)^2+4}
$$

$$
1=A(s^2+2s+5)+Bs^2+Cs
$$

$$
0s^2+0s+1=(A+B)s^2+(2A+C)s+5A
$$

$$
A+B=0
$$

$$
2A+C=0
$$

$$
5A=1
$$

$$
A=\frac15,\quad B=-\frac15,\quad C=-\frac25
$$

Reescribimos:

$$
-\frac15s-\frac25
=
-\frac15(s+1)-\frac15
$$

Resultado:

$$
\boxed{
y(t)
=
\left[
\frac15
-\frac15e^{-t}\cos2t
-\frac1{10}e^{-t}\sin2t
\right]u(t)
}
$$

---

## Ejercicio 2 — Convolución gráfica

$$
h(t)=3e^{-2t}u(t)
$$

$$
x(t)=u(t)
$$

$$
y(t)
=
\int_{-\infty}^{\infty}
u(\tau)3e^{-2(t-\tau)}u(t-\tau)d\tau
$$

Condiciones:

$$
\tau\ge0
$$

$$
\tau\le t
$$

Entonces:

$$
0\le\tau\le t
$$

$$
y(t)
=
3e^{-2t}\int_0^te^{2\tau}d\tau
$$

$$
\boxed{
y(t)=\frac32(1-e^{-2t})u(t)
}
$$

Permanente:

$$
\boxed{\frac32u(t)}
$$

Transitorio:

$$
\boxed{-\frac32e^{-2t}u(t)}
$$

### Estrategia para la convolución gráfica

1. escribir $x(\tau)$
2. escribir $h(t-\tau)$
3. buscar dónde cada una es distinta de cero
4. intersectar intervalos
5. usar esa intersección como límites de integración

---

## Ejercicio 3 — Fourier por corrimiento

$$
y(t)=x(t-1)
$$

$$
T=2
$$

$$
\omega_0=\pi
$$

Coeficientes:

$$
b_0=\frac12
$$

$$
b_k=\frac2{(k\pi)^2}
$$

para impares.

Propiedad:

$$
a_k=b_ke^{-jk\omega_0t_0}
$$

$$
a_k=b_ke^{-jk\pi}
$$

$$
e^{-jk\pi}=(-1)^k
$$

Para impares:

$$
(-1)^k=-1
$$

Entonces:

$$
\boxed{a_k=-b_k}
$$

y:

$$
\boxed{a_0=\frac12}
$$

Primeros:

$$
\boxed{
a_1=-\frac2{\pi^2},\;
a_3=-\frac2{9\pi^2},\;
a_5=-\frac2{25\pi^2},\;
a_7=-\frac2{49\pi^2}
}
$$

---

## Ejercicio 4 — Discreto

$$
y[n]=x[n+2]*h[n]
$$

$$
x[n]=\delta[n]+2\delta[n-1]-\delta[n-3]
$$

$$
h[n]=2\delta[n+1]+2\delta[n-1]
$$

Primero:

$$
x[n+2]
=
\delta[n+2]
+2\delta[n+1]
-\delta[n-1]
$$

Entonces:

$$
y[n]
=
h[n+2]+2h[n+1]-h[n-1]
$$

$$
h[n+2]=2\delta[n+3]+2\delta[n+1]
$$

$$
h[n+1]=2\delta[n+2]+2\delta[n]
$$

$$
h[n-1]=2\delta[n]+2\delta[n-2]
$$

Resultado:

$$
\boxed{
y[n]
=
2\delta[n+3]
+4\delta[n+2]
+2\delta[n+1]
+2\delta[n]
-2\delta[n-2]
}
$$

Para graficar:

| Término | n | altura |
|---|---:|---:|
| $2\delta[n+3]$ | -3 | 2 |
| $4\delta[n+2]$ | -2 | 4 |
| $2\delta[n+1]$ | -1 | 2 |
| $2\delta[n]$ | 0 | 2 |
| $-2\delta[n-2]$ | 2 | -2 |

---

# 25. Ejercicio extra de variante/invariante

Sistemas:

$$
y=\sin(2\pi x(t))
$$

→ invariante.

$$
y=t\sin(2\pi x(t))
$$

→ variante.

$$
y=2^{x(t)}
$$

→ invariante.

---

# 26. Estrategias para sistemas de ecuaciones

Si aparece:

$$
\begin{cases}
A+C=0\\
-3A+B=4\\
-3B=-1
\end{cases}
$$

## 1. Empezar por la ecuación con una sola incógnita

$$
B=\frac13
$$

## 2. Sustituir

$$
-3A+\frac13=4
$$

## 3. Volver a la primera

$$
C=-A
$$

## 4. Antes de resolver un sistema, preguntate

> ¿Puedo poner un valor de $s$ que anule varios términos?

Si sí, hacelo. Es más rápido.

---

# 27. Estrategia de examen por tipo

## Si ves $H(s)$

1. factorizar
2. polos
3. estabilidad
4. si hay escalón → multiplicar por $1/s$
5. fracciones parciales
6. inversa

## Si ves ecuación diferencial

1. Laplace
2. condiciones iniciales
3. agrupar $Y$
4. despejar
5. reemplazar $X(s)$
6. parciales
7. inversa

## Si ves convolución continua

1. escribir integral
2. usar $\tau$
3. determinar soporte de cada señal
4. hallar superposición
5. integrar

## Si ves deltas

1. no hacer sumatoria completa
2. desplazar
3. expandir
4. agrupar
5. graficar por posición-altura

## Si ves Fourier

1. sacar $T$
2. calcular $\omega_0$
3. detectar derivada/integral/corrimiento/simetría
4. aplicar propiedad
5. sustituir $k$

## Si ves $e^{j\omega t}$

1. reconocer $\omega$
2. obtener $H(s)$
3. poner $s=j\omega$
4. módulo
5. fase
6. escribir salida

## Si ves preguntas conceptuales para responder con palabras

**Novedad del parcial 2026.** Los parciales de 2025 pedían verdadero/falso; el de 2026 pide
explicar. Son 25 puntos y se contestan en tres o cuatro renglones cada una — es el ejercicio
más rentable del examen, pero solo si sabés qué palabras tienen que aparecer.

**Regla general:** cada respuesta necesita (1) la **definición**, (2) el **cómo se calcula
o se ve**, y (3) **para qué sirve**. Con esas tres cosas está completa.

### Las preguntas que ya salieron, y qué tiene que aparecer

| Pregunta | Palabras clave que no pueden faltar |
|---|---|
| Diferencia entre entrada cero y estado cero | Una la producen las **condiciones iniciales** con $x(t)=0$; la otra la **entrada** con el sistema en **reposo**; la total es la **suma** porque el sistema es **lineal** |
| ¿Qué representa $h(t)$? | Salida ante $\delta(t)$ **partiendo del reposo**; **caracteriza completamente** al sistema LTI; con ella sale cualquier salida por **convolución**; su transformada es $H(s)$ |
| Ventaja de Laplace para resolver EDOs | Convierte la EDO en **ecuación algebraica**; incorpora las **condiciones iniciales automáticamente**; convierte **convolución en producto** |
| ¿Qué es la ecuación característica? | Sale de proponer $C\,e^{st}$ en la **homogénea** y cancelar; sus raíces **son los polos de $H(s)$**; determinan la forma de los **modos naturales** |
| ¿Qué significa BIBO estable y cómo se ve? | Toda entrada **acotada** da salida **acotada**; equivale a que **todos los polos** tengan **parte real negativa** (semiplano izquierdo); o que $h(t)$ sea **absolutamente integrable** |
| ¿Por qué $y_{zs}=x*h$? | Hacen falta **las dos**: **invariancia** (la respuesta a $\delta(t-\tau)$ es $h(t-\tau)$) y **linealidad** (superposición de impulsos) |
| ¿Qué es $H(s)$? | Cociente salida/entrada en $s$ **suponiendo condiciones iniciales nulas**; es $\mathcal{L}\{h(t)\}$ |
| Natural vs forzada, ¿es lo mismo que transitoria/permanente? | **No siempre.** Natural/forzada clasifica por **origen**; transitoria/permanente por **comportamiento cuando $t\to\infty$**. Dar un contraejemplo: un término forzado que decae |
| Con condiciones iniciales nulas, ¿qué pasa? | $y_{zi}=0$, y la **total coincide con la de estado cero**; es el supuesto bajo el cual se define $H(s)$ |
| ¿Por qué aparece $t\,e^{-at}$ cuando la entrada tiene el mismo modo que el sistema? | Es **resonancia**: el polo de $X(s)$ (en el exponente de la entrada) **coincide** con el polo de $H(s)$ (modo natural del sistema); al multiplicar $H(s)X(s)$ ese factor $(s+a)$ queda **al cuadrado**, y un **polo repetido** de orden 2 antitransforma como $t\,e^{-at}$ en vez de $e^{-at}$ (sección 10.5, caso 2) |

### Dos trucos que suben la nota

- **Citá el libro cuando la definición es discutible.** En transitoria/permanente, escribir
  la frase textual de la sección 3.4 —*"la que no es cero cuando $t\to\infty$"*— blinda la
  respuesta cuando la parte permanente crece en vez de tender a una constante.
- **Enganchá la conceptual con el ejercicio de cálculo.** Si en el ejercicio 1 te salió un
  término forzado que decae, usalo como contraejemplo en la conceptual. Muestra que
  entendiste, no que memorizaste.

---

# 28. Errores típicos

## Laplace

- olvidar $1/s$ del escalón
- confundir $s+2$ con polo $+2$; el polo es $-2$
- no completar cuadrado
- perder signos
- no escribir coeficientes cero

## Complejos

- olvidar $i^2=-1$
- usar arctan sin mirar cuadrante
- usar grados dentro de $e^{i\theta}$

## Fourier

- olvidar $\omega_0=2\pi/T$
- poner $-jk\omega_0$ en derivada; es $+jk\omega_0$
- aplicar integral en $k=0$
- recalcular integrales cuando hay propiedad
- olvidar que corrimiento no cambia módulo

## Discreto

- pensar que $\delta[n+3]$ está en $+3$; está en $-3$
- confundir $x[n+2]$ con $x[n-2]$

---

# 29. Chequeos rápidos

## Estabilidad

¿Algún polo tiene parte real positiva?

Sí → inestable.

## Escalón de sistema estable

La salida debería tender a un valor finito.

## Convolución causal

Normalmente:

$$
t<0\Rightarrow y(t)=0
$$

## Fourier corrimiento

$$
|a_k|=|b_k|
$$

## Derivada Fourier

$$
a_0=0
$$

porque:

$$
j0\omega_0=0
$$

## Discreto

Armá siempre una tabla posición-altura.

---

# 30. Guía ultra resumida

## Sistemas LTI

$$
Y=HX
$$

Escalón:

$$
X=1/s
$$

Estabilidad:

$$
\Re\{p_i\}<0
$$

## Convolución

$$
y=x*h
$$

Escalón + causal:

$$
y(t)=\int_0^th(\tau)d\tau
$$

## Fourier

$$
\omega_0=\frac{2\pi}{T}
$$

$$
\text{derivada: }a_k=jk\omega_0b_k
$$

$$
\text{integral: }a_k=\frac{b_k}{jk\omega_0}
$$

$$
\text{corrimiento: }a_k=b_ke^{-jk\omega_0t_0}
$$

## Deltas

$$
\delta[n-n_0]*h[n]=h[n-n_0]
$$

## Complejos

$$
|a+bi|=\sqrt{a^2+b^2}
$$

$$
z=|z|e^{i\arg z}
$$

---

# 31. Ejercicios de práctica

## 1

$$
H(s)=\frac1{s^2+4s+3}
$$

$$
(s+1)(s+3)
$$

Polos: $-1,-3$. Estable.

## 2

$$
H(s)=\frac1{s(s+2)}
$$

Escalón:

$$
Y(s)=\frac1{s^2(s+2)}
$$

$$
\boxed{
y(t)=
\left(
\frac12t-\frac14+\frac14e^{-2t}
\right)u(t)
}
$$

## 3

$$
H(s)=\frac1{s-2}
$$

Polo $+2$ → inestable.

## 4

$$
h(t)=2e^{-3t}u(t)
$$

Escalón:

$$
\boxed{\frac23(1-e^{-3t})u(t)}
$$

## 5

$$
h(t)=5e^{-t}u(t)
$$

$$
y(t)=5(1-e^{-t})u(t)
$$

Permanente: 5.

Transitorio: $-5e^{-t}$.

## 6

$$
H(s)=\frac2{s+1}
$$

Entrada:

$$
e^{j3t}
$$

$$
H(j3)=\frac2{1+j3}
$$

Módulo:

$$
\frac2{\sqrt{10}}
$$

Fase:

$$
-\arctan3
$$

$$
\boxed{
y(t)=\frac2{\sqrt{10}}e^{j(3t-\arctan3)}
}
$$

## 7

$$
H(s)=\frac1{s+2}
$$

Entrada:

$$
\cos4t
$$

$$
|H(j4)|=\frac1{\sqrt{20}}
$$

$$
\angle H=-\arctan2
$$

$$
\boxed{
y(t)=\frac1{\sqrt{20}}\cos(4t-\arctan2)
}
$$

## 8

$$
T=2\Rightarrow\boxed{\omega_0=\pi}
$$

## 9

$$
y(t)=x(t-1)
$$

$$
\boxed{a_k=b_ke^{-jk\omega_0}}
$$

## 10

$$
y=x'
$$

$$
\boxed{a_k=jk\omega_0b_k}
$$

## 11

Señal real par → coeficientes exponenciales reales.

## 12

Simetría de media onda → armónicos pares anulados.

## 13

$$
x[n]=\delta[n]+\delta[n-1]
$$

$$
h[n]=\delta[n]+\delta[n-2]
$$

$$
\boxed{
y[n]
=
\delta[n]+\delta[n-1]+\delta[n-2]+\delta[n-3]
}
$$

## 14

$$
x[n]=\delta[n-1],\qquad h[n]=2\delta[n]
$$

$$
\boxed{y[n]=2\delta[n-1]}
$$

## 15

$$
x[n]=\delta[n],\qquad h[n]=3\delta[n+2]
$$

$$
\boxed{y[n]=3\delta[n+2]}
$$

---

# 32. Hoja de ataque

1. **Encerrá qué te dan.**
2. **Subrayá qué te piden.**
3. **Elegí el método antes de operar.**
4. **Usá atajos.**
5. **Chequeá signos, polos, cuadrantes, causalidad y corrimientos.**

Atajos:

- factores lineales → valores convenientes de $s$
- cuadrático → completar cuadrado
- deltas → desplazar
- Fourier → propiedades
- escalón causal → integral de $h$

---

# 33. Ideas que conviene entender, no solo memorizar

1. Un polo es una raíz del denominador.
2. Estabilidad causal continua exige polos en semiplano izquierdo.
3. El escalón en Laplace es $1/s$.
4. La respuesta al impulso caracteriza un sistema LTI.
5. Convolución conecta entrada, sistema y salida.
6. Una delta desplaza.
7. Fourier convierte operaciones temporales en modificaciones de coeficientes.
8. Derivar multiplica por $jk\omega_0$.
9. Correr en el tiempo agrega fase.
10. $H(j\omega)$ indica amplificación y desfasaje a una frecuencia.
11. Módulo = magnitud; fase = ángulo.
12. $i^2=-1$.
13. El factor asociado a una raíz $r$ es $s-r$.
14. Antes de resolver un sistema, probá valores de $s$ convenientes.
15. Si falta un grado en un lado de una identidad polinómica, su coeficiente es cero:
$$
    1=0s^2+0s+1
$$

---

# 34. Regla final de estudio

No memorices cada ejercicio.

Memorizá estas familias:

1. **Factorización → polos → estabilidad**
2. **Escalón → $1/s$ → fracciones parciales → inversa**
3. **Convolución causal → superposición**
4. **Exponencial compleja → $H(j\omega)$ → módulo/fase**
5. **Fourier → período → propiedad**
6. **Deltas → desplazar y sumar**
7. **Complejos → parte real/imaginaria → módulo/argumento**

Si reconocés la familia, el ejercicio deja de ser completamente nuevo.
