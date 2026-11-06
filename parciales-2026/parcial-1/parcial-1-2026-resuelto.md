# Parcial 1 — 2026 (UTN FRVT, Análisis Numérico) — resuelto

Fuente del enunciado: `parcial-1.jpeg`. **El parcial de la semana del 7/9/2026 es el
recuperatorio de este**, así que estos 4 ejercicios son el molde a dominar.

Alcance declarado por la cátedra: unidades 1 a 4 del libro de Mata Hernández,
**esencialmente 3 y 4**. Mapeo exacto:

| Ejercicio | Sección del libro |
|---|---|
| 1 (entrada cero / estado cero / total / transitoria-permanente) | 3.3 y 3.4 |
| 2 (convolución gráfica) | 3.6 |
| 3 (EDO 2º orden por Laplace) | 4.2, 4.3, 4.7 |
| 4 (conceptual) | 3.3, 3.5, 4.1 |

---

## Ejercicio 1

> $\dfrac{dy(t)}{dt} + 2y(t) = x(t)$, con $y(0^{-}) = 2$, entrada
> $x(t) = \left(2e^{5t} - e^{3t}\right)u(t)$.
> Hallar: a) respuesta de entrada cero, b) de estado cero, c) total, d) componentes
> permanente y transitoria.

**Lo nuevo respecto de los parciales viejos: la condición inicial NO es nula.** Por eso
hay que separar las dos respuestas en vez de ir directo a $Y(s)=H(s)X(s)$.

### a) Respuesta de entrada cero

Es la salida con $x(t) = 0$, movida solo por la energía almacenada.

Paso 1. Hacemos $x(t) = 0$ en la ecuación del sistema. Queda la **ecuación homogénea**:

$$
y' + 2y = 0
$$

Paso 2. Proponemos la forma de solución que usa el libro, con $C$ y $s$ a determinar:

$$
y_{zi}(t) = C\,e^{st}
$$

> **¿Por qué justo una exponencial?** Porque la derivada de $e^{st}$ es $s\,e^{st}$: sigue
> siendo la misma exponencial multiplicada por un número. Así, al reemplazar, *todos* los
> términos de la ecuación quedan con el factor común $e^{st}$, y se puede cancelar. Con
> cualquier otra función los términos no se parecerían entre sí y no habría nada que sacar
> como factor común.

Paso 3. Derivamos la propuesta:

$$
\begin{aligned}
y_{zi}(t) &= C\,e^{st} \\
y_{zi}'(t) &= C\,s\,e^{st}
\end{aligned}
$$

Paso 4. Reemplazamos **las dos** en la homogénea del Paso 1 — donde dice $y'$ va
$C\,s\,e^{st}$, y donde dice $y$ va $C\,e^{st}$:

$$
C\,s\,e^{st} + 2\,C\,e^{st} = 0
$$

Paso 5. Sacamos factor común $C\,e^{st}$:

$$
C\,e^{st}\,(s + 2) = 0
$$

Paso 6. **Acá está el paso que importa.** Un producto es cero solo si alguno de sus
factores es cero, así que hay tres candidatos:

| Factor | ¿Puede ser cero? |
|---|---|
| $C = 0$ | Sí, pero da $y_{zi}(t) = 0$ — la solución trivial. La descartamos: no podría cumplir $y(0^{-}) = 2$. |
| $e^{st} = 0$ | **Nunca.** Una exponencial no vale cero para ningún $t$ finito. |
| $s + 2 = 0$ | La única que sirve. |

Como $C\,e^{st} \ne 0$, se puede dividir toda la ecuación por ese factor, y lo que
sobrevive es la **ecuación característica**:

$$
s + 2 = 0 \quad\implies\quad s = -2
$$

Paso 7. Con eso la *forma* de la respuesta ya quedó fija. Reemplazamos $s = -2$ en la
propuesta del Paso 2:

$$
y_{zi}(t) = C\,e^{-2t}
$$

Ojo con el reparto: **$s$ lo puso el sistema** (salió de sus coeficientes, sin mirar la
condición inicial); **$C$ sigue libre**.

Paso 8. Recién ahora usamos la condición inicial. Evaluamos en $t = 0$, donde $e^{0} = 1$:

$$
y_{zi}(0) = C\,e^{0} = C = y(0^{-}) = 2 \quad\implies\quad C = 2
$$

$$
\boxed{\,y_{zi}(t) = 2e^{-2t}\,u(t)\,}
$$

> **Dónde está esto en el libro:** sección 3.3, p. 102. El libro llega a la ecuación
> característica suponiendo $y_{zi}(t) = e^{st}$ — usa la letra $s$, no $\lambda$. Sus
> raíces se llaman $s_n$ ($s_1$, $s_2$, …) y la respuesta general es
> $y_{zi}(t) = \sum_n C_n e^{s_n t}$, Ec. (3.6). Si hay raíces repetidas $k$ veces,
> $y_{zi}(t) = \sum_n C_n t^{\,n-1} e^{s_k t}$, Ec. (3.7). Como es la misma $s$ de Laplace,
> **esas raíces son los polos de $H(s)$**.
>
> **Atajo para el examen:** en una EDO de primer orden $y' + a\,y = 0$ el resultado es
> siempre $s = -a$, o sea $y_{zi}(t) = y(0^{-})\,e^{-at}$. Todo el desarrollo de arriba se
> hace una vez para entenderlo; en la hoja alcanza con escribir la ecuación característica
> y la raíz. Pero si el enunciado dice "determine la respuesta de entrada cero", conviene
> dejar asentados los pasos 2, 6 y 8 — son los que muestran que sabés de dónde sale.

#### El Paso 8, desarmado

El renglón del Paso 8 parece trivial y no lo es: pasan cinco cosas distintas en una sola
línea. Vale desarmarlo una vez, porque es el esqueleto conceptual de toda la unidad 3.

##### 1. Esa cadena de igualdades no es una sola cosa

```
y_zi(0)  =  C·e^{0}  =  C  =  y(0⁻)  =  2
   ①         ②          ③      ④        ⑤
```

Los cuatro signos $=$ **no son del mismo tipo**:

| Paso | Qué es | De dónde sale |
|---|---|---|
| ① → ② | **Sustitución** | Tomo $y_{zi}(t) = C\,e^{-2t}$ y le pongo $t = 0$ |
| ② → ③ | **Aritmética** | $e^{-2\cdot 0} = e^{0} = 1$, y $C\cdot 1 = C$ |
| ③ → ④ | **Imposición** ⚠️ | Acá no despejo nada: *exijo* que mi solución valga lo que dice el enunciado |
| ④ → ⑤ | **Dato** | El enunciado dice 2 |

El único paso que no es álgebra es el tercero. **Ahí entra la información física del
problema**, y por eso el renglón se siente raro: parece una cuenta y es una decisión.

Hasta el Paso 7 tenés **infinitas** soluciones válidas de la homogénea: $e^{-2t}$,
$5e^{-2t}$, $-0{,}3\,e^{-2t}$ — todas cumplen $y' + 2y = 0$. La condición inicial es lo
que elige **una** de esa familia infinita.

##### 2. Por qué evaluar en $t = 0$ y no en otro punto

Porque $e^{0} = 1$ deja a $C$ desnudo. Es el único punto donde la exponencial no estorba.
En $t = 1$ tendrías $y_{zi}(1) = C\,e^{-2} \approx 0{,}135\,C$ — una ecuación
perfectamente válida, pero inútil, porque no sabés cuánto vale $y(1)$.

El dato y la comodidad algebraica están en el mismo punto. No es casualidad: está diseñado
así.

##### 3. Por qué la condición inicial se le carga ENTERA a $y_{zi}$

Tenés dos respuestas y una sola condición inicial. ¿Por qué va toda a $y_{zi}$ y nada a
$y_{zs}$? Escribí la total en $0^{-}$:

$$
y(0^{-}) = y_{zi}(0^{-}) + y_{zs}(0^{-})
$$

> **Antes de seguir: esto es una justificación, no un paso del cálculo.** Resolviendo el
> punto a) **nunca tocás $y_{zs}$**: escribís directamente $y_{zi}(0^{-}) = y(0^{-}) = 2$
> y listo. Este apartado contesta *por qué tenés derecho a hacer eso*, y para contestarlo
> hay que mirar la otra mitad — la que vas a calcular en el punto b). Si te confunde ver
> $y_{zs}$ acá, es por eso; salteá al Paso 8 y volvé después de hacer el b).

Y acá está la clave: **$y_{zs}(0^{-}) = 0$ por definición.**

Cuidado con los nombres, que son engañosos: **cada uno dice qué cosa se pone en cero, no
qué resultado da.**

| | Respuesta de **entrada cero** $y_{zi}$ | Respuesta de **estado cero** $y_{zs}$ |
|---|---|---|
| ¿Qué se pone en cero? | la **entrada**: $x(t) = 0$ | el **estado**: $y(0^{-}) = 0$ |
| ¿Qué queda actuando? | las condiciones iniciales | la entrada |
| ¿Parte del reposo? | **No** | **Sí** |
| Vale en $0^{-}$ | $y_{zi}(0^{-}) = y(0^{-}) = 2$ | $y_{zs}(0^{-}) = 0$ |

"Estado" es la energía almacenada, la memoria del sistema. **Estado cero = memoria vacía =
parte del reposo**, y de ahí sale que $y_{zs}(0^{-}) = 0$.

El libro lo dice con esas palabras (sección 3.3): la de estado cero se llama así *"dado
que las energías en los elementos se consideran cero"*, y la de entrada cero *"se debe
exclusivamente a las energías almacenadas en los elementos del sistema"*.

> **Truco para no dudar nunca:** leelos como **hipótesis**, no como resultado — *"con la
> entrada en cero"* es $y_{zi}$; *"con el estado en cero"* es $y_{zs}$. En inglés se ve
> mejor: *zero-**input*** y *zero-**state*** response. El guion aclara que "zero" califica
> a lo que le sigue, no a la respuesta.

Entonces, volviendo:

$$
y(0^{-}) = y_{zi}(0^{-}) + 0 \quad\implies\quad y_{zi}(0^{-}) = y(0^{-}) = 2
$$

Toda la condición inicial le toca a $y_{zi}$ porque $y_{zs}$ renunció a ella por
definición.

> **El chequeo del punto b) no era una casualidad numérica.** Cuando verificamos que
> $\tfrac{2}{7} - \tfrac{1}{5} - \tfrac{3}{35} = 0$, estábamos comprobando exactamente
> esta propiedad. Ese cero es la garantía de que el reparto del Paso 8 fue legítimo: si
> $y_{zs}(0)$ diera distinto de cero, habría un error en las fracciones parciales.

##### 4. El reparto de roles entre $s$ y $C$

| | ¿Quién lo determina? | ¿Qué representa? | ¿Cambia si cambio la CI? |
|---|---|---|---|
| $s = -2$ | **El sistema** (sus coeficientes) | La *forma* del modo natural: qué tan rápido decae | **No** |
| $C = 2$ | **La condición inicial** | *Cuánto* de ese modo hay: la amplitud | **Sí** |

Si el enunciado dijera $y(0^{-}) = 5$, $s$ seguiría siendo $-2$ y solo $C$ pasaría a 5. Si
en cambio cambiara el coeficiente ($y' + 3y = x$), $s$ pasaría a $-3$ y $C$ seguiría en 2.

En criollo: **$s$ es el ADN del sistema, $C$ es la memoria.** El sistema sabe decaer como
$e^{-2t}$ siempre; la condición inicial le dice desde qué altura arranca. Y es lineal:
doble condición inicial, doble respuesta de entrada cero.

##### 5. El detalle $0^{-}$ / $0$ / $0^{+}$

En el Paso 8 escribimos $y_{zi}(0)$ cuando el dato es $y_{zi}(0^{-})$. **Acá se puede
mezclar**, y conviene saber por qué: en la respuesta de entrada cero **no hay entrada**. No
hay escalón ni impulso que pueda producir un salto en el origen, así que $2e^{-2t}$ es
continua ahí y $y_{zi}(0^{-}) = y_{zi}(0) = y_{zi}(0^{+}) = 2$.

**Pero no siempre es así, y el ejercicio 3 de este mismo parcial es la prueba:** ahí la
entrada es $\delta(t)$, el impulso sí produce un salto, y $y'(0^{-}) = 2$ mientras
$y'(0^{+}) = 3$. Si mezclás $0^{-}$ con $0^{+}$ en ese ejercicio, te equivocás en 1.

Por eso el libro es obsesivo con el $0^{-}$: la Tabla 4.1 define la derivación con
$f^{(m-1)}(0^{-})$ explícitamente, no con $f(0)$. Parece pedante hasta que aparece un
impulso.

##### 6. Cuidado con leer el $u(t)$ demasiado literal

Escribimos $y_{zi}(t) = 2e^{-2t}u(t)$. Si evaluaras *esa expresión* en $0^{-}$, el escalón
vale 0 y te daría 0 — contradiciendo la condición inicial que acabás de imponer.

No hay error: el $u(t)$ es **una convención de notación**, una etiqueta de dominio de
validez, no un factor para evaluar en $0^{-}$. El libro lo aclara al resolver el caso
discreto: se multiplica por el escalón *"para indicar que dicha respuesta sólo es válida
para n ≥ 0"*. En el parcial las dos formas son correctas:

$$
y_{zi}(t) = 2e^{-2t},\ t \ge 0
\qquad\text{o}\qquad
y_{zi}(t) = 2e^{-2t}u(t)
$$

##### 7. Verificación final: son dos cosas, chequeá las dos

Una solución de la homogénea con condición inicial tiene que cumplir **ambas**:

$$
\begin{aligned}
\text{(1) Satisface la ecuación:}\quad
y_{zi} &= 2e^{-2t} \\
y_{zi}' &= -4e^{-2t} \\
y' + 2y &= -4e^{-2t} + 2\left(2e^{-2t}\right) = -4e^{-2t} + 4e^{-2t} = 0 \quad\checkmark \\[6pt]
\text{(2) Satisface la CI:}\quad
y_{zi}(0) &= 2e^{0} = 2 \quad\checkmark
\end{aligned}
$$

El problema de valor inicial tiene **solución única**, así que cumplir las dos garantiza
que ésa *es* la respuesta. No hay otra.

##### 8. Dos caminos alternativos que el libro habilita

**(a) Determinar $C$ sobre la respuesta total.** El libro no impone la condición inicial
sobre $y_{zi}$ por separado, sino sobre la total. En el Ejemplo 3.3 dice textual: *"Donde C
es una constante que depende de las condiciones iniciales y **se determina en la respuesta
total**"*, y en el Ejemplo 3.6 escribe $v(t) = v_{zi} + v_{zs}$ y recién ahí evalúa en
$0^{-}$.

Da lo mismo, y por lo del punto 3 se ve por qué: al evaluar la total en $0^{-}$, el término
de estado cero se muere solo — lleva $u(t)$, la entrada todavía no actuó — y queda
$y_{zi}(0^{-}) = 2$ igual. **Los dos caminos son el mismo camino.** Pero si el profesor
pide "como el libro", ése es el orden.

**(b) Dejar que Laplace haga la separación, Ec. (4.12).** Laplace **ya** separa entrada
cero de estado cero por sí solo, sin resolver ninguna homogénea. El libro lo muestra en la
Ec. (4.12), donde $Y(s)$ queda partido en dos mitades rotuladas *"Respuesta de estado cero
$Y_{zs}(s)$"* y *"Respuesta de entrada cero $Y_{zi}(s)$"*. Para este ejercicio:

$$
\begin{aligned}
sY(s) - y(0^{-}) + 2Y(s) &= X(s) \\
Y(s)(s + 2) &= X(s) + 2
\end{aligned}
$$

$$
Y(s) = \underbrace{\frac{X(s)}{s+2}}_{Y_{zs}} + \underbrace{\frac{2}{s+2}}_{Y_{zi}}
$$

Ese $\dfrac{2}{s+2}$ antitransformado es $2e^{-2t}u(t)$: **exactamente el resultado del
método homogéneo.** Sirve como verificación en treinta segundos, o directamente como método
principal si preferís no salir de Laplace.

##### El resumen de una línea

$y_{zi}(0) = C$ es álgebra (porque $e^{0} = 1$). $C = y(0^{-})$ es física: la condición
inicial completa le corresponde a la respuesta de entrada cero, porque la de estado cero
parte del reposo por definición. Y $y(0^{-}) = 2$ es el dato del enunciado.

### b) Respuesta de estado cero

Es la salida con $y(0^{-}) = 0$, movida solo por la entrada. Acá sí vale
$Y(s) = H(s)X(s)$.

Paso 1. **Función de transferencia.** Sale de transformar **la misma ecuación diferencial
del enunciado**, pero con la condición inicial puesta en cero:

| Término | Transformada | Con $y(0^{-}) = 0$ |
|---|---|---|
| $y'$ | $sY(s) - y(0^{-})$ | $sY(s)$ |
| $2y$ | $2Y(s)$ | $2Y(s)$ |
| $x(t)$ | $X(s)$ | $X(s)$ |

$$
\begin{aligned}
sY(s) + 2Y(s) &= X(s) \\[4pt]
(s + 2)\,Y(s) &= X(s) \\[4pt]
H(s) = \frac{Y(s)}{X(s)} &= \frac{1}{s + 2}
\end{aligned}
$$

> **¿Por qué se puede anular la condición inicial acá?** Porque estamos en la parte de
> **estado cero**, donde las condiciones iniciales *son* cero por definición. No es una
> simplificación: es la definición de esta mitad. La condición inicial no se pierde — ya se
> usó entera en el punto a).
>
> **Definición del libro** (sección 4.4, Ec. 4.13), textual: *"La función de transferencia
> se define como la razón de la transformada de la salida a la transformada de la entrada
> cuando todos las condiciones iniciales son cero"*:
>
> $$
> H(s) = \frac{Y_{zs}(s)}{X(s)}
> $$
>
> Fijate que el libro escribe **$Y_{zs}$**, no $Y$: la transferencia está definida sobre la
> respuesta de estado cero. Y lo refuerza en la misma sección: *"tiene significado si y
> sólo si, el sistema al que representa es lineal, invariante con el tiempo y con
> condiciones iniciales nulas."*
>
> **Atajo — leerla de los coeficientes.** El libro dedica la sección 4.5 a esto
> (*"Construcción directa de la función de transferencia"*): no hace falta transformar
> nada. Para
> $a_N y^{(N)} + \cdots + a_1 y' + a_0 y = b_M x^{(M)} + \cdots + b_0 x$,
>
> $$
> H(s) = \frac{b_M s^{M} + \cdots + b_1 s + b_0}{a_N s^{N} + \cdots + a_1 s + a_0} = \frac{Q(s)}{P(s)}
> \qquad\text{Ec. (4.13)–(4.14)}
> $$
>
> **Denominador = coeficientes del lado de la $y$; numerador = del lado de la $x$.** Acá la
> entrada aparece sin derivar y con coeficiente 1, así que el numerador es $1$.
>
> **La conexión que cierra el ejercicio:** ese denominador $s+2$ **es la ecuación
> característica** del punto a). El mismo polinomio. Por eso $s = -2$ aparece en las dos
> mitades: en $y_{zi}$ como modo natural $e^{-2t}$, y en $y_{zs}$ como **polo** de $H(s)$.
> Las raíces de $P(s)$ son los polos y las de $Q(s)$ los ceros (sección 4.6).

Paso 2. **Transformada de la entrada.** Necesitamos $X(s)$ porque el paso siguiente es
multiplicarla por $H(s)$.

**2a.** Distribuir el $u(t)$, que multiplica a los dos términos:

$$
x(t) = 2e^{5t}u(t) - e^{3t}u(t)
$$

**2b.** Aplicar **linealidad** (Tabla 4.1: $\mathcal{L}\{af+bg\} = aF+bG$). Permite
transformar término por término y sacar las constantes afuera:

$$
X(s) = 2\cdot\mathcal{L}\{e^{5t}u(t)\} \;-\; 1\cdot\mathcal{L}\{e^{3t}u(t)\}
$$

**2c.** Aplicar $\mathcal{L}\{e^{at}u(t)\} = \dfrac{1}{s-a}$ una vez por término:

| Término | $a$ | Transformada | Con su constante |
|---|---|---|---|
| $e^{5t}u(t)$ | $+5$ | $\dfrac{1}{s-5}$ | $\dfrac{2}{s-5}$ |
| $e^{3t}u(t)$ | $+3$ | $\dfrac{1}{s-3}$ | $-\dfrac{1}{s-3}$ |

$$
\boxed{\,X(s) = \frac{2}{s - 5} - \frac{1}{s - 3}\,}
$$

> **El signo del denominador: por qué $s-5$ y no $s+5$.** Es el error más común de este
> paso. Sale de la integral: los dos exponentes se suman,
> $e^{at}e^{-st} = e^{(a-s)t} = e^{-(s-a)t}$, y al integrar queda
>
> $$
> \int_{0}^{\infty} e^{-(s-a)t}dt = \left[\frac{e^{-(s-a)t}}{-(s-a)}\right]_{0}^{\infty} = \frac{1}{s-a}
> $$
>
> El $s-a$ **sale de restar los exponentes**, y $a$ entra con su propio signo:
>
> | Entrada | $a$ | $\dfrac{1}{s-a}$ queda |
> |---|---|---|
> | $e^{5t}u(t)$ | $+5$ | $\dfrac{1}{s-5}$ |
> | $e^{-2t}u(t)$ | $-2$ | $\dfrac{1}{s+2}$ |
>
> **Regla práctica: el signo del denominador es el opuesto al del exponente.** Lo que
> confunde es que en la mayoría de los ejercicios la entrada *decae* ($e^{-2t}$) y uno se
> acostumbra a que "se dé vuelta" a $s+2$. Acá la entrada **crece**, así que queda $s-5$.
> Es la misma fórmula con $a$ de otro signo.
>
> **Qué significa ese denominador.** El polo de $X(s)$ está en $s=a$, o sea **en el
> exponente de la entrada**. Acá los polos son $+5$ y $+3$: semiplano derecho, señales que
> crecen. **Por eso la salida de este ejercicio crece sin límite aunque el sistema sea
> estable** — esos dos polos no son del sistema, los trae la entrada. El sistema aporta
> solo el $-2$.
>
> **¿Y el $u(t)$ dónde quedó?** Es lo que justifica que la integral arranque en $0$. La
> transformada unilateral solo mira $t\ge 0$, así que el $u(t)$ ya está asumido en la
> definición. Escribirlo en el tiempo es correcto porque la señal vale cero antes de $t=0$.
>
> **Chequeo:** $X(s)$ debe tener **un polo por cada exponencial**, ubicado en su exponente.
> Dos exponenciales, dos polos, en $5$ y en $3$. ✓

Paso 3.

$$
Y_{zs}(s) = \frac{2}{(s-5)(s+2)} - \frac{1}{(s-3)(s+2)}
$$

Paso 4. Fracciones parciales por valores convenientes.

Primer término: $2 = A(s+2) + B(s-5)$

- $s = 5$: $\ 2 = 7A \implies A = \tfrac{2}{7}$
- $s = -2$: $\ 2 = -7B \implies B = -\tfrac{2}{7}$

Segundo término: $-1 = C(s+2) + D(s-3)$

- $s = 3$: $\ -1 = 5C \implies C = -\tfrac{1}{5}$
- $s = -2$: $\ -1 = -5D \implies D = \tfrac{1}{5}$

Paso 5. Juntamos los dos residuos en $s = -2$:

$$
-\frac{2}{7} + \frac{1}{5} = \frac{-10 + 7}{35} = -\frac{3}{35}
$$

$$
Y_{zs}(s) = \frac{2/7}{s-5} - \frac{1/5}{s-3} - \frac{3/35}{s+2}
$$

Paso 6. Antitransformamos:

$$
\boxed{\,y_{zs}(t) = \left[\frac{2}{7}e^{5t} - \frac{1}{5}e^{3t} - \frac{3}{35}e^{-2t}\right]u(t)\,}
$$

**Chequeo:** en $t = 0$ debe dar 0 (es estado cero):

$$
\frac{2}{7} - \frac{1}{5} - \frac{3}{35} = \frac{10 - 7 - 3}{35} = 0 \quad\checkmark
$$

### c) Respuesta total

Por linealidad, $y = y_{zi} + y_{zs}$. El único término que se suma es el de $e^{-2t}$:

$$
2 - \frac{3}{35} = \frac{70 - 3}{35} = \frac{67}{35}
$$

$$
\boxed{\,y(t) = \left[\frac{2}{7}e^{5t} - \frac{1}{5}e^{3t} + \frac{67}{35}e^{-2t}\right]u(t)\,}
$$

**Chequeo:** en $t = 0$ debe dar $y(0^{-}) = 2$:

$$
\frac{2}{7} - \frac{1}{5} + \frac{67}{35} = \frac{10 - 7 + 67}{35} = \frac{70}{35} = 2 \quad\checkmark
$$

### d) Permanente y transitoria

**Copiá esta definición del libro en la hoja** (sección 3.4, p. 106), textual:

> *"La respuesta transitoria, si existe, es la parte de la respuesta que tiende a cero
> conforme t → ∞. La respuesta en estado estable o permanente, es la que no es cero cuando
> t → ∞."*

Con esa definición el ítem se resuelve sin ambigüedad:

- **Transitoria:** $\dfrac{67}{35}e^{-2t}u(t)$ — tiende a 0. Es el modo natural del
  sistema (polo en $s = -2$).
- **Permanente:** $\dfrac{2}{7}e^{5t} - \dfrac{1}{5}e^{3t}$ — no es cero cuando
  $t \to \infty$.

> **Ojo con este ítem.** La parte permanente **crece sin límite**, porque la entrada misma
> crece ($e^{5t}$, $e^{3t}$). No es el caso típico del escalón, donde la permanente es una
> constante. Pero el criterio del libro no dice "tiende a una constante", dice **"la que no
> es cero cuando t → ∞"** — y un término que crece cumple eso. Por eso conviene citar la
> definición literal: blinda el ítem. Agregá que el sistema es estable (polo en $-2$) pero
> la salida no queda acotada porque la entrada tampoco.
>
> **El libro avisa que esta separación no es la misma que entrada cero / estado cero.** Al
> presentar los nombres alternativos de cada respuesta (sección 3.3), llama a $y_{zi}$
> "respuesta transitoria" y a $y_{zs}$ "respuesta permanente" pero agrega, entre
> paréntesis, **"(no siempre correcta)"** en los dos casos. Son dos cortes distintos de la
> misma respuesta total: uno por origen (CI vs entrada), el otro por comportamiento en el
> infinito.

---

## Ejercicio 2

> $h(t) = e^{-t}u(t)$, entrada $x(t) = u(t) - u(t-2)$ (un **pulso** de ancho 2).
> Respuesta de estado cero por el **método gráfico** de la convolución. Dibujar e indicar
> las regiones de superposición.

**Lo nuevo: la entrada es un pulso, no un escalón infinito.** Eso obliga a partir en
regiones — no sirve la fórmula memorizada $\tfrac{K}{a}\left(1-e^{-at}\right)$.

Paso 1. Planteo:

$$
y(t) = \int_{-\infty}^{\infty} x(\tau)\,h(t-\tau)\,d\tau
$$

Paso 2. Soporte de cada factor:

- $x(\tau) = 1$ para $0 \le \tau \le 2$, cero fuera. (Franja fija.)
- $h(t-\tau) = e^{-(t-\tau)}$ para $\tau \le t$, cero fuera. (Exponencial reflejada que se
  desliza.)

Paso 3. **Las tres regiones** — esto es lo que hay que dibujar y nombrar:

**Región I — $t < 0$:** no hay superposición. La exponencial reflejada todavía no alcanzó
al pulso.

$$
y(t) = 0
$$

**Región II — $0 \le t < 2$:** superposición parcial, $0 \le \tau \le t$.

$$
\begin{aligned}
y(t) &= \int_{0}^{t} e^{-(t-\tau)}\,d\tau
      = e^{-t}\int_{0}^{t} e^{\tau}\,d\tau
      = e^{-t}\left(e^{t} - 1\right) \\
y(t) &= 1 - e^{-t}
\end{aligned}
$$

**Región III — $t \ge 2$:** superposición total del pulso, $0 \le \tau \le 2$.

$$
\begin{aligned}
y(t) &= \int_{0}^{2} e^{-(t-\tau)}\,d\tau
      = e^{-t}\int_{0}^{2} e^{\tau}\,d\tau
      = e^{-t}\left(e^{2} - 1\right) \\
y(t) &= \left(e^{2} - 1\right)e^{-t}
\end{aligned}
$$

Paso 4. Resultado por tramos:

$$
\boxed{\;
y(t) =
\begin{cases}
0 & t < 0 \\[4pt]
1 - e^{-t} & 0 \le t < 2 \\[4pt]
\left(e^{2} - 1\right)e^{-t} & t \ge 2
\end{cases}
\;}
$$

Forma compacta equivalente, útil para verificar:

$$
y(t) = \left(1 - e^{-t}\right)u(t) - \left(1 - e^{-(t-2)}\right)u(t-2)
$$

**Chequeo de continuidad en $t = 2$** — hacerlo siempre, es donde se cometen los errores:

- por izquierda: $1 - e^{-2} \approx 0{,}865$
- por derecha: $\left(e^{2} - 1\right)e^{-2} = 1 - e^{-2} \approx 0{,}865$ $\checkmark$

Forma del gráfico: sube desde 0 como $1 - e^{-t}$ hasta el máximo
$1 - e^{-2} \approx 0{,}865$ en $t = 2$, y de ahí decae exponencialmente a 0.

---

## Ejercicio 3

> $y'' + 4y' + 5y = \delta(t)$, con $y(0) = 0$, $y'(0) = 2$. Resolver por Laplace.

**Lo nuevo: EDO de segundo orden, con condiciones iniciales, y entrada impulso.**
Hay que saber la transformada de la derivada **con** condiciones iniciales.

Paso 1. Transformadas de las derivadas (Laplace unilateral):

$$
\begin{aligned}
\mathcal{L}\{y'\} &= sY(s) - y(0) \\
\mathcal{L}\{y''\} &= s^{2}Y(s) - s\,y(0) - y'(0) \\
\mathcal{L}\{\delta(t)\} &= 1
\end{aligned}
$$

Paso 2. Reemplazamos, con $y(0) = 0$ y $y'(0) = 2$:

$$
\begin{aligned}
\left[s^{2}Y - s\cdot 0 - 2\right] + 4\left[sY - 0\right] + 5Y &= 1 \\
s^{2}Y - 2 + 4sY + 5Y &= 1
\end{aligned}
$$

Paso 3. Agrupamos y despejamos:

$$
\begin{aligned}
Y(s)\left(s^{2} + 4s + 5\right) &= 3 \\
Y(s) &= \frac{3}{s^{2} + 4s + 5}
\end{aligned}
$$

Paso 4. **Completar cuadrado** — el denominador no factoriza en reales
($\Delta = 16 - 20 = -4$):

$$
s^{2} + 4s + 5 = (s + 2)^{2} + 1 \quad\implies\quad a = 2,\ \omega = 1
$$

> **Conexión con el ejercicio 1.** Ese denominador $s^{2} + 4s + 5$ **es** la ecuación
> característica de este sistema: es el mismo polinomio que saldría de proponer
> $y(t) = C\,e^{st}$ en la homogénea $y'' + 4y' + 5y = 0$ y cancelar $C\,e^{st}$. Por eso
> Laplace no es un método distinto: te deja la ecuación característica servida en el
> denominador, y sus raíces $s = -2 \pm j$ son los polos.

Paso 5. Reconocemos la forma de seno,
$\dfrac{\omega}{(s+a)^{2} + \omega^{2}} \leftrightarrow e^{-at}\sin(\omega t)\,u(t)$.
Con $\omega = 1$ el numerador que hace falta es 1, y tenemos 3:

$$
Y(s) = 3\cdot\frac{1}{(s+2)^{2} + 1}
$$

$$
\boxed{\,y(t) = 3e^{-2t}\sin(t)\,u(t)\,}
$$

**Chequeos.** $y(0) = 0$ $\checkmark$. Derivando da $y'(0^{+}) = 3$, no 2: es correcto, el
impulso $\delta(t)$ inyecta un salto adicional de 1 en $y'$ en el origen, así que
$y'(0^{+}) = y'(0^{-}) + 1 = 3$. Las condiciones del enunciado son en $0^{-}$.

---

## Ejercicio 4 — Conceptuales

### a) Diferencia entre respuesta de entrada cero y de estado cero

- **Entrada cero ($y_{zi}$):** salida producida **solo por las condiciones iniciales** —
  la energía almacenada en el sistema — haciendo $x(t) = 0$. Está formada por los modos
  naturales del sistema.
- **Estado cero ($y_{zs}$):** salida producida **solo por la entrada**, con el sistema en
  reposo inicial. Es la que se obtiene con $Y(s)=H(s)X(s)$ o con la convolución $x*h$.
- En un sistema lineal la **respuesta total es la suma** de ambas. Esa descomposición es
  posible precisamente porque el sistema es lineal.

### b) Qué representa $h(t)$ de un sistema LTI

Es la **salida del sistema cuando la entrada es un impulso unitario $\delta(t)$, partiendo
del reposo**. Caracteriza completamente al sistema LTI: conocida $h(t)$, la salida de
estado cero a **cualquier** entrada sale por convolución, $y(t) = x(t) * h(t)$. Además su
transformada es la función de transferencia, $H(s) = \mathcal{L}\{h(t)\}$, y de sus polos
se lee la estabilidad.

### c) Principal ventaja de Laplace para resolver ecuaciones diferenciales

**Convierte la ecuación diferencial en una ecuación algebraica.** Derivar pasa a
multiplicar por $s$, así que en vez de integrar se despeja $Y(s)$ y se antitransforma.
Además:

- incorpora las **condiciones iniciales automáticamente** dentro de la transformada de las
  derivadas — no hay que hallar constantes aparte imponiendo condiciones al final;
- convierte la **convolución en producto** ($y = x*h \implies Y = X\cdot H$);
- entrega en un solo paso la respuesta total, sin separar homogénea y particular.

---

## Lo que estos 4 ejercicios exigen y NO estaba en la guía vieja

**Laplace de las derivadas con condiciones iniciales.** Sin esto no salen ni el 1 ni el 3:

$$
\begin{aligned}
\mathcal{L}\{y'(t)\} &= sY(s) - y(0^{-}) \\
\mathcal{L}\{y''(t)\} &= s^{2}Y(s) - s\,y(0^{-}) - y'(0^{-})
\end{aligned}
$$

**Transformada del impulso:** $\mathcal{L}\{\delta(t)\} = 1$, y
$\mathcal{L}\{\delta(t-t_0)\} = e^{-st_0}$.

**Las dos descomposiciones de la respuesta total** — son cortes distintos, no confundirlas:

$$
\begin{aligned}
y_{\text{total}} &= y_{zi} + y_{zs} &&\text{(por origen: CI vs entrada)} \\
y_{\text{total}} &= y_{\text{natural}} + y_{\text{forzada}} \approx \text{transitoria} + \text{permanente} &&\text{(por comportamiento)}
\end{aligned}
$$

**Respuesta de entrada cero, receta:** resolver la homogénea, escribir la solución con los
modos $e^{st}$ de la ecuación característica, e imponer las condiciones iniciales.

**Convolución gráfica con soporte finito:** hay que **partir en regiones** según cómo se
solapan los soportes. Con un pulso de ancho $T$ y una $h$ causal salen siempre tres: sin
solapamiento, solapamiento parcial ($0 \le \tau \le t$), solapamiento total
($0 \le \tau \le T$). Verificar continuidad en cada frontera.
