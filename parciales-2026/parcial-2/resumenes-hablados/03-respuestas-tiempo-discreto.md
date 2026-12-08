# Punto 3 hablado — Entrada cero, estado cero y estabilidad en discreto

> Apunte para escuchar. Las fórmulas están
> en KaTeX porque el lector las pronuncia.

## Antes de arrancar

Secciones 5.5 y 5.6 de Mata Hernández, páginas 187 a 205. Cierra el capítulo 5. Es
**práctica**, y la comparación entre tiempo continuo y tiempo discreto que vamos a hacer
al final es, prácticamente, media respuesta conceptual de parcial servida.

Si tuviera que resumirte el punto en una frase sería esta: **es el capítulo 3 otra vez,
con dos cambios de símbolo.** Donde decías $s$ ahora decís $z$, y donde mirabas el
semiplano izquierdo ahora mirás el círculo unitario. Todo lo demás es igual.

Y ese segundo cambio, el de estabilidad, es el que más se cobra en el parcial. Lo voy a
repetir varias veces a propósito.

**Cómo están numeradas las fórmulas acá.** Las que armamos nosotros llevan número y se
llaman **fórmula**: fórmula 3.1, fórmula 3.2, y así, donde el tres es el número de este
apunte. Las del libro se citan siempre con la palabra **ecuación** adelante: la ecuación
5.35, la ecuación 5.41. Entonces alcanza con la palabra para saber de cuál se habla, y vos
podés pedirme "explicame la fórmula 3.5" sin ambigüedad.

## 1. La ecuación general y una trampa de notación

**Fórmula 3.1, la ecuación general.** Es la ecuación 5.25 del libro, e iguala una
combinación de la salida desplazada con una combinación de la entrada desplazada:

$$\sum_{m=0}^{N} a_m\, y[n+m] = \sum_{m=0}^{M} b_m\, x[n+m] = x_f[n]$${voz: sumatoria desde eme igual a cero hasta ene mayúscula de «a sub eme por i griega de ene más eme», igual a sumatoria desde eme igual a cero hasta eme mayúscula de «be sub eme por equis de ene más eme, igual a equis sub efe de ene»}

Ese lado derecho, $x_f[n]$, es la **excitación** o función forzada. No es la entrada: es
una combinación lineal de la entrada y sus diferencias. Guardá la distinción porque vuelve
más adelante y confunde a todo el mundo.

Y una aclaración que conviene hacer ya, porque es un cruce fácil de hacer: **ese lado
derecho tampoco es la respuesta al impulso.** El lado derecho es lo que le **entra** al
sistema; la respuesta al impulso es lo que **sale** cuando esa entrada es un impulso. Son
los dos extremos del sistema, no el mismo objeto. La ecuación no tiene ningún $h$ escrito:
el $h$ aparece recién cuando vos resolvés la ecuación para una entrada que es el impulso.

El sistema es **lineal** porque la salida no está elevada a ninguna potencia ni
multiplicada por sí misma. Es de **orden $N${voz: ene mayúscula}**, el desplazamiento más alto de la salida. Y
como los coeficientes son constantes, es **invariante en el tiempo**.

### La trampa de los dos índices

Acá hay algo que no es un error del libro pero parece uno, y conviene escucharlo con
atención porque arruina ejercicios.

El libro usa **dos convenciones de coeficientes, numeradas al revés**. La ecuación 5.25
escribe la suma con **adelantos**, con $y[n+m]$. La ecuación 5.44 la escribe con
**atrasos**, con $y[n-k]$.

Para el mismo sistema, el libro da coeficientes distintos en dos ejemplos. En uno le llama
$a_0$ a lo que en el otro es $a_2$. Están dados vuelta.

¿Por qué te importa? Porque hay una ecuación más adelante, la 5.35, que usa **el $a_N${voz: a sub ene mayúscula} de
la convención de adelantos**, o sea el coeficiente del desplazamiento más alto. Si agarrás
el de la otra convención, te queda el uno sobre $a_N${voz: a sub ene mayúscula} invertido y toda la respuesta al
impulso sale mal escalada.

**Regla operativa, y con esto te olvidás del problema:** antes de aplicar la 5.35, escribí
siempre el sistema en la forma con adelantos, con $y[n+N]${voz: i griega de ene más ene mayúscula} adelante. Ahí $a_N${voz: a sub ene mayúscula} es el
coeficiente del término de mayor índice, que normalmente vale uno.

Y como el sistema es invariante, pasar de una forma a la otra es simplemente reemplazar $n$
por $n$ menos $N${voz: ene mayúscula}. Son el mismo sistema. La forma con atrasos es la que sirve para despejar
y recursar; la forma con adelantos es la que sirve para la 5.35.

## 2. La respuesta de entrada cero

### El corte conceptual, que ya conocés

**Fórmula 3.2, la descomposición:**

$$y[n] = y_{zi}[n] + y_{zs}[n]$${voz: i griega de ene, igual a i griega sub zeta i de ene, más i griega sub zeta ese de ene}

Es la ecuación 5.26 y es idéntica al caso continuo. El corte es **por origen**: de un lado
lo que producen las condiciones iniciales con la entrada apagada, del otro lo que produce
la entrada con el sistema en reposo.

La parte de estado cero ya la sabés hacer: es la convolución del punto 2. Así que lo nuevo
acá es la otra mitad.

### La ecuación característica

Se supone que la respuesta de entrada cero tiene la forma $y_{zi}[n] = z^n$ y se reemplaza
en la ecuación homogénea. Sale factor común $z^n$, que no puede ser cero porque no nos
interesa la solución trivial, y queda la **ecuación característica**, que es la fórmula
3.3:

$$\sum_{m=0}^{N} a_m z^{\,m} = 0$${voz: sumatoria desde eme igual a cero hasta ene mayúscula de «a sub eme por zeta a la eme», igual a cero}

Sus raíces son los **valores característicos**.

**La misma fórmula 3.3 escrita en largo**, que es como la vas a usar en la hoja, porque la
sumatoria sola no se ve:

$$a_N z^N + \cdots + a_2 z^2 + a_1 z + a_0 = 0$${voz: a sub ene mayúscula por zeta a la ene mayúscula, más puntos suspensivos, más a sub dos por zeta al cuadrado, más a sub uno por zeta, más a sub cero, igual a cero}

Y para el caso de segundo orden, que es el que más vas a tocar:

$$a_2 z^2 + a_1 z + a_0 = 0$${voz: a sub dos por zeta al cuadrado, más a sub uno por zeta, más a sub cero, igual a cero}

Acá hay un punto que confunde y conviene decirlo fuerte: **los coeficientes de la
característica no son unos**, son los $a_m$ del sistema, los mismos que están multiplicando
a la salida desplazada. La característica no es $z^2 + z + 1$ ni nada por el estilo: es el
polinomio que te armó tu sistema. Si tu sistema tiene coeficientes uno, tres y dos, la
característica es $z^2 + 3z + 2$, y si tiene otros, es otra.

La regla es de una línea: **el subíndice de cada $a$ es el exponente de la $z$.** El que
acompaña a $y[n+2]$ va con $z$ al cuadrado, el de $y[n+1]$ va con $z$, y el de $y[n]$ va
solo. Nada más que eso.

Y acá está el cambio de símbolo. En tiempo continuo suponías $e^{st}$ y la variable era
$s$, la misma de Laplace. Acá suponés $z^n$ y la variable es $z$, la misma de la
transformada Z. El paralelismo es exacto, pero **el símbolo cambia y el criterio de
estabilidad también**.

Una forma de recordarlo: en continuo el tiempo fluye y el crecimiento es exponencial, por
eso aparece $e$ elevado a algo. En discreto vas de muestra en muestra, y cada paso
**multiplica** por el mismo número. Por eso es una potencia: $z$ a la $n$.

### Las tres formas según las raíces

**Fórmula 3.4, raíces simples.** Si las raíces son todas distintas, la respuesta es una
combinación de potencias, una por raíz:

$$y_{zi}[n] = \sum_{m=1}^{N} C_m\,(z_m)^n$${voz: i griega sub zeta i de ene, igual a sumatoria desde eme igual a uno hasta ene mayúscula de «ce sub eme por zeta sub eme, a la ene»}

El libro lo dice con una frase linda: el problema de calcular la respuesta de entrada cero
se reduce a un problema de factorización. Factorizás el polinomio y ya está.

**Cómo se desarrolla la fórmula 3.4 en la hoja.** La sumatoria asusta, pero para orden dos
son dos términos y nada más. Ponés $N${voz: ene mayúscula} igual a dos, abrís la suma, y en cada término metés
la raíz que te dio la factorización:

$$y_{zi}[n] = C_1\,(z_1)^n + C_2\,(z_2)^n$${voz: i griega sub zeta i de ene, igual a ce sub uno por zeta sub uno a la ene, más ce sub dos por zeta sub dos a la ene}

Si las raíces fueron menos uno y menos dos, eso es directamente:

$$y_{zi}[n] = C_1(-1)^n + C_2(-2)^n$${voz: i griega sub zeta i de ene, igual a ce sub uno por menos uno a la ene, más ce sub dos por menos dos a la ene}

O sea que la fórmula 3.4 no se "usa", se **copia con las raíces adentro**. Esa es toda la
cuenta.

**Fórmula 3.5, raíz doble.** Si la factorización te da **la misma raíz dos veces**, o sea
un factor al cuadrado, aparece un factor $n$ en uno de los términos:

$$y_{zi}[n] = C_1\,n\,z^{\,n} + C_2\,z^{\,n}$${voz: i griega sub zeta i de ene, igual a ce sub uno por ene por zeta a la ene, más ce sub dos por zeta a la ene}

**Cuándo aparece esa $n$, que es la pregunta que hay que saber contestar.** Aparece cuando
el polinomio característico es un cuadrado perfecto. Por ejemplo $z^2 + 4z + 4$, que
factoriza como $(z+2)$ al cuadrado: ahí la raíz menos dos está **repetida**, no hay dos
raíces distintas, hay una sola contada dos veces.

Y el motivo de fondo es de conteo. Un sistema de orden dos necesita **dos constantes
libres**, porque le vas a imponer dos condiciones. Si quisieras usar la fórmula 3.4 con una
raíz repetida, te quedaría $C_1 z^n + C_2 z^n${voz: ce mayúscula sub uno por zeta a la ene, más ce mayúscula sub dos por zeta a la ene}, y esos dos términos son el mismo: se
juntan en una sola constante y te quedás con una sola. **Te falta una pieza.** La pieza que
falta es $n$ por $z^n$, que también satisface la ecuación homogénea y no es un múltiplo de
la otra. Por eso entra la $n$: **no es un adorno, es la segunda solución independiente que
hacía falta para poder imponer las dos condiciones.**

Es exactamente el mismo patrón que en continuo, donde una raíz doble te daba $t$ por
$e^{st}$. **Se multiplica por potencias de la variable independiente**, que acá es $n$ y
allá era $t$. Y si la raíz estuviera repetida tres veces, el tercer término llevaría $n$ al
cuadrado, por la misma razón.

**Fórmula 3.6, par complejo conjugado.** Si las raíces son complejas, escribiéndolas en
forma polar con módulo $\rho$ y ángulo $\theta$, queda:

$$y_{zi}[n] = \rho^{\,n}\big(A\cos(\theta n) + B\sin(\theta n)\big)$${voz: i griega sub zeta i de ene, igual a ro a la ene, por «a mayúscula por coseno de theta por ene, más be mayúscula por seno de theta por ene»}

Dos cosas para quedarse. El módulo $\rho$ es la **envolvente**: decide si crece o decae. Y
el ángulo $\theta$ es la **frecuencia** de la oscilación, medida en radianes por muestra.

Compará con el caso continuo, que era una exponencial por un coseno más un seno. Allá la
envolvente la daba la parte real de $s$; acá la da el módulo de $z$. **Es el mismo cambio
que en el criterio de estabilidad**, y no es casualidad: es el mismo fenómeno.

## 3. La respuesta al impulso, por dos caminos

### Camino A, recursividad

Es el del punto 1 y ya lo sabés. Despejás, ponés $\delta[n]$ como entrada, condiciones
iniciales nulas, y evaluás hasta reconocer el patrón.

El libro lo hace con un sistema que da esta secuencia: uno, menos dos, cuatro, menos ocho,
dieciséis, menos treinta y dos. ¿Reconocés el patrón? Cada valor es menos dos veces el
anterior. Entonces $h[n] = (-2)^n u[n]$.

Lo bueno de este camino es que siempre funciona, es sumar y multiplicar. Lo malo lo avisa
el libro textualmente: no siempre es posible encontrar de forma sencilla una expresión
cerrada. Si el patrón no se ve, te quedaste con una lista de números y nada más.

### Camino B, el método propio de la sección

Este da expresión cerrada siempre, y son cuatro pasos. Pero antes de los pasos quiero que
entiendas **de dónde sale el método**, porque si no es una receta que no se pega.

**La idea de fondo: la respuesta al impulso es una entrada cero disfrazada.**

Pensá qué le hace un impulso a un sistema. El impulso **existe en un solo instante**: en el
cero vale uno, y después vale cero para siempre. O sea que, a partir del instante
siguiente, **el sistema se quedó sin entrada**.

¿Y qué hace un sistema sin entrada? **Evoluciona libremente con sus modos naturales**, que
es exactamente la respuesta de entrada cero que acabamos de estudiar.

Entonces la respuesta al impulso, de ahí en adelante, **es una respuesta de entrada cero**.
Lo único que hizo el impulso fue, en el instante del golpe, dejar al sistema en cierto
estado. Después se fue y el sistema siguió solo.

Y acá está el método en una frase: **si la respuesta al impulso es una entrada cero, la
puedo calcular con la fórmula de la entrada cero, siempre que acierte el estado en el que
la quedó el golpe.** Ese estado es lo que fijan las condiciones artificiales del paso dos.
No son inventadas: son "cómo quedó el sistema justo después del golpe".

La imagen que ayuda para las constantes: vas a construir un **andamio**, usarlo, y tirarlo.

**Paso uno, escribir la forma con constantes nuevas.**

Escribís la forma de la respuesta de entrada cero, la que ya sabés armar con las raíces de
la característica, pero con constantes nuevas, que el apunte llama $D_m${voz: de mayúscula sub eme}.

Estas son el andamio. **No son las constantes de la respuesta real**, no salen de las
condiciones iniciales del problema, y se tiran al final. Las de verdad, las $C_m${voz: ce mayúscula sub eme}, aparecen
mucho después, cuando armes la respuesta total.

**Paso dos, imponerles las condiciones artificiales.**

Son las de la ecuación 5.35, que acá es la **fórmula 3.7**:

$$y_{zi}[0] = 0,\quad y_{zi}[1] = 0,\quad \dots,\quad y_{zi}[N-1] = \frac{1}{a_N}$${voz: i griega sub zeta i de cero igual a cero, i griega sub zeta i de uno igual a cero, puntos suspensivos, i griega sub zeta i de ene mayúscula menos uno, igual a uno sobre a sub ene mayúscula}

O sea: **todas nulas menos la última, que vale uno sobre $a_N${voz: a sub ene mayúscula}.** Para un sistema de
segundo orden son dos condiciones nada más: la primera cero y la segunda uno sobre $a_N${voz: a sub ene mayúscula}.

**Y ahora por qué son esas y no otras**, que es lo que nadie explica.

Lo que querés es que la $h_f$ que vas a fabricar cumpla, efectivamente, la ecuación del
sistema con un impulso del lado derecho:

$$\sum_{m=0}^{N} a_m\,h_f[n+m] = \delta[n]$${voz: sumatoria desde eme igual a cero hasta ene mayúscula de «a sub eme por hache sub efe de ene más eme», igual a delta de ene}

Esa igualdad pide tres cosas distintas, una por cada zona de $n$.

Para $n$ **mayor que cero** tiene que dar cero, y da cero solo, porque ahí $h_f$ es la
respuesta de entrada cero y esa respuesta satisface la ecuación homogénea. Gratis.

Para $n$ **negativo** también tiene que dar cero, y también sale solo: los términos que
aparecen son los primeros valores de $y_{zi}$, y **esos son justamente los que pusimos en
cero**. Ahí se gana la primera parte de la condición.

Y para $n$ **igual a cero** tiene que dar **uno**, que es el valor del impulso. Si escribís
esa suma, sobrevive un solo término, el del coeficiente más alto, multiplicado por el
último valor:

$$a_1 y_{zi}[0] + a_2 y_{zi}[1] + \cdots + a_N y_{zi}[N-1] = 1$${voz: a sub uno por i griega sub zeta i de cero, más a sub dos por i griega sub zeta i de uno, más puntos suspensivos, más a sub ene mayúscula por i griega sub zeta i de ene mayúscula menos uno, igual a uno}

Todos los de la izquierda son cero por lo de recién, así que queda $a_N${voz: a sub ene mayúscula} por $y_{zi}[N-1]${voz: i griega sub zeta i de ene mayúscula menos uno}
igual a uno. Despejás y te da **uno sobre $a_N${voz: a sub ene mayúscula}**. Ahí está el misterioso uno sobre $a_N${voz: a sub ene mayúscula}:
**es lo que hace falta para que el golpe mida exactamente uno.**

Dicho de otro modo: las condiciones no son un capricho del libro, son **la única elección
que hace que el impulso salga de tamaño uno** y no de otro tamaño.

**Paso tres, fabricar la respuesta al impulso de la excitación.**

Con eso armás $h_f[n]$ por la ecuación 5.34, que acá es la **fórmula 3.8**:

$$h_f[n] = y_{zi}[n-1]\,u[n-1]$${voz: hache sub efe de ene, igual a i griega sub zeta i de ene menos uno, por u de ene menos uno}

Es la respuesta de entrada cero **corrida una muestra y recortada**. Ojo que los dos
índices van en $n$ menos uno: el de la función y el del escalón.

**Y por qué corrida una muestra.** El escalón $u[n-1]$ es el que impone la causalidad: la
respuesta no puede existir antes del golpe. Y el corrimiento acomoda las cuentas para que
las condiciones del paso dos, que escribimos en los índices cero a $N-1${voz: ene mayúscula menos uno}, caigan donde
tienen que caer en la suma de recién. Las dos piezas van juntas: si te olvidás el escalón,
la respuesta arranca antes de tiempo; si te olvidás el corrimiento, queda desfasada una
muestra.

**Paso cuatro, pasar de la excitación a la entrada.**

Con la ecuación 5.41, que acá es la **fórmula 3.9**:

$$h[n] = \sum_{m=0}^{M} b_m\, h_f[n+m]$${voz: hache de ene, igual a sumatoria desde eme igual a cero hasta eme mayúscula de «be sub eme por hache sub efe de ene más eme»}

Este paso es el que **mucha gente se saltea**, y es el que distingue las dos respuestas al
impulso de las que hablamos enseguida. Si el lado derecho del sistema es solo $b_0 x[n]$,
este paso es multiplicar por una constante y no se nota. Si el lado derecho tiene
desplazamientos de la entrada, acá es donde entran.

### Por qué hacen falta dos respuestas al impulso

Esto confunde a todo el mundo, así que vamos despacio.

$h_f[n]$ es la respuesta cuando la **excitación** es un impulso. $h[n]$ es la respuesta
cuando **la entrada** es un impulso. Y la excitación no es la entrada: es una combinación
lineal de la entrada y sus diferencias.

Si el lado derecho del sistema fuera solamente $b_0$ por $x[n]$, las dos coincidirían salvo
el factor y no habría ningún problema. Pero cuando el lado derecho tiene diferencias de la
entrada, por ejemplo $x[n+2]$ más $x[n+1]$, entonces **no coinciden** y hace falta el cuarto
paso para pasar de una a la otra.

Y el chequeo del método: si hacés el mismo sistema por el camino A y por el camino B, tienen
que dar lo mismo. El libro lo hace a propósito en los Ejemplos 5.9 a 5.11, y los dos dan
$(-2)^n u[n]$.

### El camino B entero sobre ese sistema

Vale la pena escucharlo completo, porque ver los cuatro pasos corriendo seguidos es lo que
termina de ordenar el método. El sistema del libro es:

$$y[n+2] + 3y[n+1] + 2y[n] = x[n+2] + x[n+1]$${voz: i griega de ene más dos, más tres por i griega de ene más uno, más dos por i griega de ene, igual a equis de ene más dos, más equis de ene más uno}

Antes de nada, dos lecturas rápidas del enunciado. El lado izquierdo es la **salida**
desplazada; el lado derecho es la **excitación**, no la respuesta al impulso. Y el orden
del sistema es **dos**, porque el desplazamiento más alto de la salida es $n+2$.

**Leer los coeficientes, que es donde todo el mundo se marea.** Tal como está escrito el
sistema, de izquierda a derecha los números que ves son **uno, tres y dos**: el uno
invisible que multiplica a $y[n+2]$, el tres de $y[n+1]$ y el dos de $y[n]$. Esa es la
lectura visual, y está bien.

Pero los coeficientes **no se guardan en el orden en que se leen**, se guardan con el
nombre $a_m$, y ese nombre se lo da el desplazamiento:

| El término… | tiene coeficiente… | y ese coeficiente se llama… |
|---|---|---|
| $y[n]$ | $2$ | $a_0$ |
| $y[n+1]$ | $3$ | $a_1$ |
| $y[n+2]$ | $1$ | $a_2$ |

**El subíndice de la $a$ es el desplazamiento del término al que acompaña.** Por eso $a_0$
es el de $y[n]$, sin desplazar; $a_1$ es el de $y[n+1]$, desplazado uno; y $a_2$ es el de
$y[n+2]$, desplazado dos.

Ahora se entiende por qué los listo de menor a mayor desplazamiento, que es dos, tres,
uno: **los estoy listando en orden de subíndice**, $a_0$, $a_1$, $a_2$, que es como los va
a pedir cualquier fórmula del apunte. La lista uno, tres, dos es el orden en que están
escritos en el renglón; la lista dos, tres, uno es el orden en que se llaman. **Son los
mismos tres números leídos al revés**, y las dos lecturas son correctas: lo que hay que
tener claro es cuál te están pidiendo.

La que importa para esto es la de los nombres, porque la fórmula 3.7 pide $a_N${voz: a sub ene mayúscula}, o sea el
de subíndice más alto, que es $a_2$. Y **$a_2$ vale uno**, no dos.

Del lado derecho, la misma regla: hay $x[n+2]$ y $x[n+1]$, los dos con coeficiente uno, y
**no hay** término en $x[n]$. Entonces $b_0$ vale cero, $b_1$ vale uno y $b_2$ vale uno.

Fijate que el sistema ya viene escrito con adelantos, que es como tiene que estar para que
$a_N${voz: a sub ene mayúscula} sea el correcto. Esa es la trampa de la que hablamos al principio.

**Paso uno.** La ecuación característica sale de los coeficientes de la izquierda. Arranco
de la fórmula 3.3 escrita en largo para orden dos, que es el molde vacío:

$$a_2 z^2 + a_1 z + a_0 = 0$${voz: a sub dos por zeta al cuadrado, más a sub uno por zeta, más a sub cero, igual a cero}

Y ahora meto los números, cada uno en el exponente que le toca por su subíndice: el $a_2$,
que vale uno, va con $z$ al cuadrado; el $a_1$, que vale tres, va con $z$; y el $a_0$, que
vale dos, va solo.

$$z^2 + 3z + 2 = (z+1)(z+2) = 0$${voz: zeta al cuadrado, más tres por zeta, más dos, igual a «zeta más uno» por «zeta más dos», igual a cero}

Fijate que **en el polinomio los números vuelven a aparecer en el orden visual**, uno, tres
y dos, porque el polinomio se escribe de mayor a menor potencia y los subíndices van de
mayor a menor con él. Es el mismo ida y vuelta de recién: lo que cambia es el orden en que
los escribís, nunca cuál es cuál.

Las raíces son menos uno y menos dos, reales y distintas. Como son distintas, la forma que
corresponde es la **fórmula 3.4**, la de raíces simples, desarrollada para $N${voz: ene mayúscula} igual a dos
y con las constantes del andamio en lugar de las $C${voz: ce mayúscula}:

$$y_{zi}[n] = D_1(-1)^n + D_2(-2)^n$${voz: i griega sub zeta i de ene, igual a de sub uno por menos uno a la ene, más de sub dos por menos dos a la ene}

O sea que no hay ninguna $n$ multiplicando. **La $n$ de la fórmula 3.5 no aparece acá
porque la factorización dio dos paréntesis distintos**, $(z+1)$ y $(z+2)$, no un cuadrado.
Si el sistema hubiera tenido característica $z^2 + 4z + 4$, que es $(z+2)$ al cuadrado,
entonces sí.

**Paso dos.** Como el orden es dos, son dos condiciones: la primera nula y la segunda uno
sobre $a_N${voz: a sub ene mayúscula}, que acá es uno sobre uno, o sea uno. Evaluando la forma de arriba en cero y en
uno:

$$y_{zi}[0] = D_1 + D_2 = 0$${voz: i griega sub zeta i de cero, igual a de sub uno más de sub dos, igual a cero}
$$y_{zi}[1] = -D_1 - 2D_2 = 1$${voz: i griega sub zeta i de uno, igual a menos de sub uno, menos dos por de sub dos, igual a uno}

De la primera, $D_1${voz: de mayúscula sub uno} es menos $D_2${voz: de mayúscula sub dos}. Reemplazando en la segunda queda $D_2${voz: de mayúscula sub dos} menos dos
$D_2${voz: de mayúscula sub dos}, o sea menos $D_2${voz: de mayúscula sub dos}, igual a uno. Entonces $D_2${voz: de mayúscula sub dos} vale menos uno, y $D_1${voz: de mayúscula sub uno} vale uno.

**Paso tres.** Corremos una muestra y recortamos con el escalón:

$$h_f[n] = \big[(-1)^{n-1} - (-2)^{n-1}\big]u[n-1]$${voz: hache sub efe de ene, igual a «menos uno a la ene menos uno, menos, menos dos a la ene menos uno», por u de ene menos uno}

**Paso cuatro.** Acá se ve para qué servía. Como $b_1$ y $b_2$ valen uno y $b_0$ vale cero,
la suma tiene dos términos:

$$h[n] = h_f[n+2] + h_f[n+1]$${voz: hache de ene, igual a hache sub efe de ene más dos, más hache sub efe de ene más uno}

Y ahora el desarrollo, que el libro pasa por arriba y es donde más gente se pierde. Lo hago
entero.

**Primero, de dónde sale cada pedazo.** Para armar $h_f[n+2]$ agarrás la fórmula del paso
tres y **reemplazás la $n$ por lo que diga el corchete**. Donde decía $n-1$ ahora dice
$n+2-1$, o sea $n+1$. Y lo mismo con el escalón:

$$h_f[n+2] = \big[(-1)^{n+1} - (-2)^{n+1}\big]u[n+1]$${voz: hache sub efe de ene más dos, igual a «menos uno a la ene más uno, menos, menos dos a la ene más uno», por u de ene más uno}

Y para $h_f[n+1]$, donde decía $n-1$ ahora dice $n+1-1$, que es $n$ pelado:

$$h_f[n+1] = \big[(-1)^{n} - (-2)^{n}\big]u[n]$${voz: hache sub efe de ene más uno, igual a «menos uno a la ene, menos, menos dos a la ene», por u de ene}

Para $n$ mayor o igual que cero los dos escalones valen uno, así que los dos corchetes
aportan enteros y te quedan **cuatro términos sueltos**:

$$(-1)^{n+1} - (-2)^{n+1} + (-1)^{n} - (-2)^{n}$${voz: menos uno a la ene más uno, menos, menos dos a la ene más uno, más menos uno a la ene, menos, menos dos a la ene}

**Agrupar por potencias** es juntar los dos que tienen base menos uno por un lado, y los
dos que tienen base menos dos por el otro. Nada más que eso.

**Segundo, la regla que se usa**, que es una sola y es la de siempre para exponentes:

$$z^{\,n+1} = z^{\,n}\cdot z$${voz: zeta a la ene más uno, igual a zeta a la ene por zeta}

En palabras: elevar a $n+1$ es elevar a $n$ y multiplicar **una vez más** por la base. Esa
regla es la que permite escribir los dos términos de cada grupo con la misma potencia y
recién ahí sacar factor común.

**Tercero, las potencias de menos uno, que se cancelan entre sí.** Aplicando la regla con
base menos uno:

$$(-1)^{n+1} = (-1)^n\cdot(-1) = -(-1)^n$${voz: menos uno a la ene más uno, igual a menos uno a la ene por menos uno, igual a menos, menos uno a la ene}

O sea que **el término de exponente $n+1$ es el otro cambiado de signo.** Y un número más
su opuesto da cero:

$$(-1)^{n+1} + (-1)^n = -(-1)^n + (-1)^n = 0$${voz: menos uno a la ene más uno, más menos uno a la ene, igual a menos, menos uno a la ene, más menos uno a la ene, igual a cero}

La misma cuenta sacando factor común, que es como la escribirías en la hoja:

$$(-1)^{n+1} + (-1)^n = (-1)^n(-1+1) = (-1)^n\cdot 0 = 0$${voz: menos uno a la ene más uno, más menos uno a la ene, igual a menos uno a la ene por «menos uno más uno», igual a menos uno a la ene por cero, igual a cero}

**Y vistas como secuencia se termina de entender.** Menos uno elevado a la $n$ va
alternando entre uno y menos uno, y la otra es la misma secuencia corrida un lugar:

| En el instante… | menos uno elevado a la $n$ vale… | menos uno elevado a $n+1$ vale… | y la suma da… |
|---|---|---|---|
| $0$ | $1$ | $-1$ | $0$ |
| $1$ | $-1$ | $1$ | $0$ |
| $2$ | $1$ | $-1$ | $0$ |
| $3$ | $-1$ | $1$ | $0$ |

En cada instante tienen signos opuestos, así que se cancelan siempre. No es que se cancelen
para algún $n$ en particular: se cancelan para todos.

**Cuarto, las potencias de menos dos, que no se cancelan.** Misma mecánica, resultado
distinto, porque la base ya no es menos uno. Acá los dos términos venían **los dos con
menos adelante**:

$$-(-2)^{n+1} - (-2)^n = -(-2)^n\cdot(-2) - (-2)^n = 2(-2)^n - (-2)^n = (-2)^n$${voz: menos, menos dos a la ene más uno, menos, menos dos a la ene, igual a menos, menos dos a la ene, por menos dos, menos, menos dos a la ene, igual a dos por menos dos a la ene, menos, menos dos a la ene, igual a menos dos a la ene}

Sacando factor común, que es la forma corta:

$$-(-2)^{n+1} - (-2)^n = -(-2)^n(-2+1) = -(-2)^n(-1) = (-2)^n$${voz: menos, menos dos a la ene más uno, menos, menos dos a la ene, igual a menos, menos dos a la ene, por «menos dos más uno», igual a menos, menos dos a la ene, por menos uno, igual a menos dos a la ene}

No se cancelan: **se combinan en uno solo.**

### El patrón de atrás, que es lo que hay que llevarse

Fijate que las dos cuentas son **exactamente la misma**: sacás $z^n$ de factor común y te
queda multiplicado por $(z+1)$.

| Con base… | el factor común queda multiplicado por… | y entonces el modo… |
|---|---|---|
| menos uno | $(-1+1)$, que es cero | **desaparece** |
| menos dos | $(-2+1)$, que es menos uno | **sobrevive** |

**Y ese $(z+1)$ no es casualidad.** Mirá el lado derecho del sistema: $x[n+2] + x[n+1]$, o
sea $b_2$ vale uno y $b_1$ vale uno. El polinomio que arman esos coeficientes es:

$$z^2 + z = z(z+1)$${voz: zeta al cuadrado más zeta, igual a zeta por «zeta más uno»}

Y el lado izquierdo, el característico, factorizaba como $(z+1)(z+2)$.

**El factor $(z+1)$ está en los dos lados y se cancela.** Por eso el modo de menos uno no
aparece en la respuesta al impulso: el sistema lo tiene como raíz característica, pero el
lado de la entrada lo anula justo. Es lo mismo que en el Parcial 1 llamabas **cancelación
de un polo con un cero**.

Y de ahí sale una conclusión que vale para cualquier ejercicio: la respuesta al impulso
puede tener **menos modos que el orden del sistema**. Acá el sistema es de segundo orden,
tiene dos raíces, y sin embargo $h[n]$ tiene un solo término.

Por eso el paso cuatro **no es un trámite**: es el paso donde el lado de la entrada decide
cuáles de los modos del sistema sobreviven en la respuesta al impulso. Si te lo salteás,
te quedan modos de más.

### Volviendo al ejemplo

Falta mirar el borde, que es donde se esconden los errores. En $n$ igual a menos uno, el
escalón de $h_f[n+2]$ todavía vale uno, pero el de $h_f[n+1]$ ya vale cero, así que
sobrevive un solo término. Y da cero igual:

$$h[-1] = (-1)^0 - (-2)^0 = 1 - 1 = 0$${voz: hache de menos uno, igual a menos uno a la cero, menos, menos dos a la cero, igual a uno menos uno, igual a cero}

Para $n$ menor o igual que menos dos los dos escalones son cero. Así que la respuesta vale
cero para todo $n$ negativo, que es lo que esperábamos de un sistema causal, y queda:

$$h[n] = (-2)^n u[n]$${voz: hache de ene, igual a menos dos a la ene, por u de ene}

**Idéntico al camino A**, que había dado la secuencia uno, menos dos, cuatro, menos ocho.
Ese es el chequeo, y es el que te dice que no te equivocaste en ningún paso.

## 4. La respuesta completa y dónde van las condiciones iniciales

La respuesta total es la suma de las dos partes:

$$y[n] = \sum_{m=1}^{N} C_m (z_m)^n \;+\; \sum_{m} x[m]\,h[n-m]$${voz: i griega de ene, igual a sumatoria desde eme igual a uno hasta ene mayúscula de «ce sub eme por zeta sub eme a la ene», más sumatoria en eme de «equis de eme por hache de ene menos eme»}

Y acá va un detalle de método que puede valer puntos si piden resolver "como el libro".

Las condiciones iniciales se imponen sobre la **respuesta total**, no sobre la de entrada
cero por separado. Igual que en el capítulo 3.

En la práctica da lo mismo, porque para $n$ negativo la suma de convolución queda vacía y
la parte de estado cero se anula sola. Así que evaluar la total en menos uno y menos dos
equivale a evaluar solo la de entrada cero. Pero el orden del libro es: armar la total
primero y recién ahí evaluar.

Y repito la advertencia del andamio, porque es el error más silencioso del punto: **las
constantes finales son las $C_m${voz: ce mayúscula sub eme}, no las $D_m${voz: de mayúscula sub eme}.** Las $D_m${voz: de mayúscula sub eme} eran auxiliares, servían
únicamente para fabricar $h_f$, y se descartan. Si al final te quedaste con las $D${voz: de mayúscula}, está
mal.

## 5. Estabilidad

### La definición

Un sistema discreto es **estable** si y solo si toda entrada acotada produce una salida
acotada. Es el criterio BIBO, igual que en continuo.

### El criterio con la respuesta al impulso

Partiendo de la convolución y acotando la entrada por un número $M${voz: eme mayúscula}, sale que la salida
está acotada siempre que la respuesta al impulso sea **absolutamente sumable**. Es la
**fórmula 3.10**:

$$\sum_{k=-\infty}^{\infty} \lvert h[k]\rvert < \infty$${voz: sumatoria desde ka igual a menos infinito hasta infinito de «valor absoluto de hache de ka», menor que infinito}

El libro dice que esta condición es **necesaria y suficiente**, así que alcanza con ella.

Y es el análogo exacto del caso continuo, donde pedías que la integral del valor absoluto
de $h(t)$ fuera finita. Donde había integral ahora hay suma. Es el único cambio.

### El criterio con las raíces, que es el que vas a usar

**Un sistema discreto es estable si y solo si todas las raíces de la característica tienen
módulo menor que uno**, o sea si están adentro del círculo unitario.

El razonamiento es directo. El sistema es estable si vuelve al reposo cuando le sacás la
entrada, o sea si $h[n]$ tiende a cero. Y como la respuesta es una suma de términos de la
forma $z$ a la $n$, cada uno tiende a cero exactamente cuando el módulo de $z$ es menor que
uno.

Pensalo como un interés compuesto. Cada muestra multiplica por $z$. Si el módulo es menor
que uno, cada paso achica y al final queda nada. Si es mayor que uno, cada paso agranda y
explota. Y si es exactamente uno, se queda igual para siempre: ese es el caso marginal.

| Si el módulo de la raíz es… | la potencia $z^n$… | y el sistema es… |
|---|---|---|
| menor que uno | decae a cero | **estable** |
| igual a uno | ni crece ni decae | marginalmente estable |
| mayor que uno | crece sin límite | **inestable** |

### Dos advertencias que valen puntos

**Primera, y es la grande: el signo de la raíz no dice nada.** Una raíz igual a menos cero
coma cinco es **estable**, porque su módulo es cero coma cinco, que es menor que uno. La
respuesta va a oscilar de signo, va a ir alternando positivo y negativo, pero va a decaer.

Esto choca de frente con lo que aprendiste en continuo, donde la parte real negativa era
buena y la positiva mala. Acá **el signo es irrelevante, solo importa la magnitud**.

**Segunda: no escribas el criterio del continuo.** Si en el parcial aparece una ecuación en
diferencias y vos escribís que la parte real de $z$ tiene que ser negativa, el ítem se
pierde entero. Es el error más clásico del capítulo 5.

### Por qué círculo y no semiplano

Esto no está en esta sección —es del capítulo 6, que no entra— pero ayuda muchísimo a no
mezclarlos, así que te lo doy.

El puente entre las dos variables es $z = e^{sT}${voz: zeta igual a e elevado a ese te mayúscula}, donde $T${voz: te mayúscula} es el período de muestreo. Y
el módulo de esa exponencial es $e$ elevado a la parte real de $s$ por $T${voz: te mayúscula}, que es menor
que uno exactamente cuando la parte real de $s$ es negativa.

O sea: **el semiplano izquierdo se mapea en el interior del círculo unitario.** No son dos
criterios distintos. Es el mismo criterio escrito en dos monedas.

### El Ejemplo 5.15, que es molde de pregunta conceptual

El libro se pregunta si cierto sistema es estable, y lo contesta por cuatro caminos
distintos.

| Por el camino de… | la cuenta da… | y la conclusión es… |
|---|---|---|
| las raíces | una raíz de módulo exactamente uno | inestable, o marginal |
| ver si $h[n]$ tiende a cero | $h[n] = u[n]$, que no tiende a cero | inestable |
| la suma absoluta | uno más uno más uno, que diverge | inestable |
| probar una entrada acotada | con el escalón, la salida crece como $n$ | inestable |

Los cuatro cierran. Y esto es exactamente lo que te pueden pedir en una pregunta
conceptual: justificar estabilidad. Cualquiera de los cuatro sirve, y el de las raíces es
el más corto.

Fijate además que ese $h[n] = u[n]$ es el **acumulador** del punto 2. Integrar
indefinidamente es inestable, en discreto igual que en continuo: si vas sumando todo lo que
entra y nunca olvidás nada, cualquier entrada constante te hace explotar.

## 6. La comparación continuo contra discreto

Esta es la parte que más rinde como respuesta conceptual. El libro mismo dice que el
enfoque tiene una gran similitud con el de tiempo continuo. Acá está ese paralelismo, en
dos tandas.

Primero, cómo se plantea y se resuelve:

| En el ítem de… | en tiempo continuo era… | y en tiempo discreto es… |
|---|---|---|
| el modelo | una ecuación diferencial | una ecuación en diferencias |
| el orden | la derivada más alta | el desplazamiento más alto de la salida |
| la forma supuesta | $e^{st}$ | $z^{\,n}$ |
| la variable característica | $s$ | $z$ |
| una raíz repetida | da un factor $t$ | da un factor $n$ |
| un par complejo | exponencial por seno y coseno | módulo a la $n$ por seno y coseno |
| la entrada de prueba | $\delta(t)$ | $\delta[n]$ |
| la respuesta de estado cero | una **integral** de convolución | una **suma** de convolución |

Y ahora las de estabilidad, que son las que hay que saber sí o sí:

| En el ítem de… | en tiempo continuo era… | y en tiempo discreto es… |
|---|---|---|
| el criterio con $h$ | la integral del valor absoluto es finita | la suma del valor absoluto es finita |
| la **estabilidad** | la parte real de $s$ es negativa, semiplano izquierdo | el módulo de $z$ es menor que uno, círculo unitario |
| el caso marginal | parte real igual a cero | módulo igual a uno |
| la transformada asociada | Laplace, que entró en el Parcial 1 | la Z, que **no** entra |
| la marca de dominio | $u(t)$ | $u[n]$ |

Si de toda esta charla te llevás una sola tabla, que sea esta segunda.

## 7. Un ejemplo completo, el 5.13

Este es el ejemplo más completo del capítulo: tiene raíz doble, tiene el método de las
constantes auxiliares, tiene convolución y tiene condiciones iniciales en índices
negativos. Lo hacemos paso a paso, con todas las cuentas, porque es justo el que se presta
a perderse.

El enunciado es este. El sistema es:

$$y[n+2] + 4y[n+1] + 4y[n] = x[n+2] - x[n+1]$${voz: i griega de ene más dos, más cuatro por i griega de ene más uno, más cuatro por i griega de ene, igual a equis de ene más dos, menos equis de ene más uno}

La entrada es $x[n] = n\,u[n]$, o sea una rampa, y las condiciones iniciales son
$y[-2] = -1$ y $y[-1] = 1$. Se pide la respuesta completa.

**Paso uno, la ecuación característica.**

$$z^2 + 4z + 4 = 0 \Longrightarrow (z+2)^2 = 0 \Longrightarrow z_1 = z_2 = -2$${voz: zeta al cuadrado, más cuatro por zeta, más cuatro, igual a cero, implica «zeta más dos» al cuadrado igual a cero, implica zeta sub uno igual a zeta sub dos, igual a menos dos}

Raíz doble en menos dos. Por lo tanto la respuesta de entrada cero lleva el factor $n$ en
uno de los dos términos:

$$y_{zi}[n] = C_1\,n(-2)^n + C_2(-2)^n$${voz: i griega sub zeta i de ene, igual a ce sub uno por ene por menos dos a la ene, más ce sub dos por menos dos a la ene}

Y de paso, estabilidad gratis: la magnitud de la raíz es dos, mayor que uno, así que el
sistema es **inestable**. Vas a ver que el resultado crece, y eso confirma la lectura.

**Paso dos, las constantes auxiliares.**

Acá arranca el método que vimos antes. Reescribís la misma forma pero con constantes
nuevas, $D_1${voz: de mayúscula sub uno} y $D_2${voz: de mayúscula sub dos}, que son el andamio, y les imponés las condiciones de la fórmula 3.7.
El orden es dos y el coeficiente $a_2$ vale uno, así que las dos condiciones son: el valor
en cero es cero, y el valor en uno es uno.

Evaluando en cero, el término que lleva $n$ se anula solo y queda:

$$y_{zi}[0] = 0 = D_2 \Longrightarrow D_2 = 0$${voz: i griega sub zeta i de cero, igual a cero, igual a de sub dos, implica de sub dos igual a cero}

Evaluando en uno, y ya sabiendo que $D_2${voz: de mayúscula sub dos} es cero:

$$y_{zi}[1] = 1 = D_1(-2) \Longrightarrow D_1 = -\tfrac{1}{2}$${voz: i griega sub zeta i de uno, igual a uno, igual a de sub uno por menos dos, implica de sub uno igual a menos uno sobre dos}

**Acá es donde más gente se pierde**, así que lo digo con todas las letras: ese menos un
medio **no** es una constante de la respuesta real. Es andamio. Las constantes de verdad,
$C_1${voz: ce mayúscula sub uno} y $C_2${voz: ce mayúscula sub dos}, todavía no aparecieron y van a salir recién en el paso seis, de las
condiciones iniciales del enunciado.

**Paso tres, la respuesta al impulso de la excitación.**

Con la fórmula 3.8, que es correr una muestra y recortar con el escalón:

$$h_f[n] = -\tfrac{1}{2}(n-1)(-2)^{\,n-1}u[n-1]$${voz: hache sub efe de ene, igual a menos uno sobre dos, por «ene menos uno», por menos dos a la ene menos uno, por u de ene menos uno}

Fijate que los dos índices van en $n$ menos uno: el de adentro de la función y el del
escalón. Ese es el olvido clásico.

**Paso cuatro, pasar de la excitación a la entrada.**

El lado derecho del sistema es $x[n+2] - x[n+1]$, o sea que el coeficiente $b_2$ vale uno,
el $b_1$ vale menos uno, y el $b_0$ vale cero. Con la fórmula 3.9:

$$h[n] = h_f[n+2] - h_f[n+1]$${voz: hache de ene, igual a hache sub efe de ene más dos, menos hache sub efe de ene más uno}

Reemplazando:

$$h[n] = -\tfrac{1}{2}(n+1)(-2)^{\,n+1}u[n+1] + \tfrac{1}{2}\,n(-2)^n u[n]$${voz: hache de ene, igual a menos uno sobre dos, por «ene más uno», por menos dos a la ene más uno, por u de ene más uno, más uno sobre dos, por ene, por menos dos a la ene, por u de ene}

Ahora se saca factor común. En el primer término, $(-2)^{n+1}$ es $(-2)^n$ por menos dos, y
ese menos dos multiplicado por el menos un medio de adelante da más uno. Dejando todo
sobre dos:

$$h[n] = \frac{(-2)^n}{2}\left[\,2(n+1)u[n+1] + n\,u[n]\,\right]$${voz: hache de ene, igual a «menos dos a la ene» sobre dos, por «dos por ene más uno, por u de ene más uno, más ene por u de ene»}

Y acá viene el detalle fino. Ese escalón $u[n+1]$ hace que el primer término viva desde $n$
igual a menos uno. Pero en menos uno el factor $2(n+1)$ vale cero, así que el término se
anula igual. O sea que los dos escalones se pueden unificar en $u[n]$. Sumando $2n+2$ más
$n$, que da $3n+2$:

$$h[n] = \frac{(-2)^n}{2}\,(3n+2)\,u[n]$${voz: hache de ene, igual a «menos dos a la ene» sobre dos, por «tres por ene más dos», por u de ene}

**Paso cinco, la respuesta de estado cero por convolución.**

Convolucionás la rampa con esa respuesta al impulso. Los dos escalones recortan la
sumatoria entre cero y $n$, igual que siempre:

$$y_{zs}[n] = \frac{1}{2}\sum_{m=0}^{n}(n-m)(3m+2)(-2)^m$${voz: i griega sub zeta ese de ene, igual a uno sobre dos, por sumatoria desde eme igual a cero hasta ene de «ene menos eme, por tres por eme más dos, por menos dos a la eme»}

Y acá hay algo que conviene saber porque tranquiliza: **el libro deja esta respuesta
escrita como sumatoria, sin cerrarla.** A veces no hay forma cerrada simple y lo que se
pide son los primeros términos. Si en el parcial te pasa eso, dejar la sumatoria planteada
y evaluar los primeros valores es una respuesta válida y completa.

Evaluando a mano los primeros cuatro:

$$y_{zs}[0] = 0,\quad y_{zs}[1] = 1,\quad y_{zs}[2] = -3,\quad y_{zs}[3] = 9$${voz: i griega sub zeta ese de cero igual a cero, i griega sub zeta ese de uno igual a uno, i griega sub zeta ese de dos igual a menos tres, i griega sub zeta ese de tres igual a nueve}

El de índice uno, por ejemplo, sale de un medio por dos, que es uno. El de índice dos sale
de un medio por cuatro menos diez, que es menos tres.

**Paso seis, las condiciones iniciales sobre la respuesta total.**

La total es la suma de las dos:

$$y[n] = C_1\,n(-2)^n + C_2(-2)^n + \frac{1}{2}\sum_{m=0}^{n}(n-m)(3m+2)(-2)^m$${voz: i griega de ene, igual a ce sub uno por ene por menos dos a la ene, más ce sub dos por menos dos a la ene, más uno sobre dos por sumatoria desde eme igual a cero hasta ene de «ene menos eme, por tres por eme más dos, por menos dos a la eme»}

Y ahora el truco que hace que esto funcione: las condiciones están en índices **negativos**,
menos uno y menos dos. Para esos índices **la sumatoria está vacía**, porque arranca en
cero y terminaría en un número menor que cero. O sea que vale cero y la parte de estado
cero desaparece. Te quedan dos ecuaciones con solo $C_1${voz: ce mayúscula sub uno} y $C_2${voz: ce mayúscula sub dos}.

En menos uno, $(-2)^{-1}$ vale menos un medio:

$$y[-1] = 1 = C_1(-1)\left(-\tfrac{1}{2}\right) + C_2\left(-\tfrac{1}{2}\right) = \tfrac{C_1}{2} - \tfrac{C_2}{2}$${voz: i griega de menos uno, igual a uno, igual a ce sub uno por menos uno por menos uno sobre dos, más ce sub dos por menos uno sobre dos, igual a ce sub uno sobre dos, menos ce sub dos sobre dos}

que es lo mismo que decir $C_1 - C_2 = 2${voz: ce mayúscula sub uno, menos ce mayúscula sub dos, igual a dos}.

En menos dos, $(-2)^{-2}$ vale un cuarto:

$$y[-2] = -1 = C_1(-2)\left(\tfrac{1}{4}\right) + C_2\left(\tfrac{1}{4}\right) = -\tfrac{C_1}{2} + \tfrac{C_2}{4}$${voz: i griega de menos dos, igual a menos uno, igual a ce sub uno por menos dos por uno sobre cuatro, más ce sub dos por uno sobre cuatro, igual a menos ce sub uno sobre dos, más ce sub dos sobre cuatro}

Sustituís $C_2 = C_1 - 2${voz: ce mayúscula sub dos, igual a ce mayúscula sub uno menos dos} en la segunda, multiplicás todo por cuatro y te queda
$-C_1 - 2 = -4${voz: menos ce mayúscula sub uno, menos dos, igual a menos cuatro}, o sea:

$$C_1 = 2,\qquad C_2 = 0$${voz: ce sub uno igual a dos, ce sub dos igual a cero}

**La respuesta completa**, entonces:

$$y[n] = 2n(-2)^n + \frac{1}{2}\sum_{m=0}^{n}(n-m)(3m+2)(-2)^m$${voz: i griega de ene, igual a dos por ene por menos dos a la ene, más uno sobre dos por sumatoria desde eme igual a cero hasta ene de «ene menos eme, por tres por eme más dos, por menos dos a la eme»}

**Paso siete, el chequeo.**

Armá la tabla de los primeros valores sumando las dos columnas:

| Para este índice… | la entrada cero vale… | el estado cero vale… | y la total vale… |
|---|---|---|---|
| cero… | cero… | cero… | cero… |
| uno… | menos cuatro… | uno… | menos tres… |
| dos… | dieciséis… | menos tres… | trece… |
| tres… | menos cuarenta y ocho… | nueve… | menos treinta y nueve… |

Cero, menos tres, trece, menos treinta y nueve. Es exactamente lo que da el libro, que
sigue con ciento cinco y menos doscientos sesenta y tres.

Fijate dos cosas en esa secuencia: **los signos alternan**, porque la raíz es negativa, y
**los módulos crecen**, porque la magnitud de la raíz es mayor que uno. Las dos lecturas
que veníamos anunciando, juntas en un mismo resultado.

Y el chequeo rápido de siempre: verificá que la respuesta de estado cero valga cero en el
origen. Es la propiedad que define el estado cero, igual que en continuo.

## 8. Los errores que más se cobran

- Escribir que la parte real de $z$ tiene que ser negativa. Es **el** error del capítulo. Es el módulo menor que uno.
- Descartar una raíz negativa como inestable. Una raíz de menos cero coma nueve es estable. Solo importa la magnitud.
- Usar el $a_N${voz: a sub ene mayúscula} de la convención equivocada. Pasá el sistema a la forma con adelantos primero.
- Confundir las constantes auxiliares con las finales. Las auxiliares son andamio y se tiran.
- Confundir la respuesta al impulso de la excitación con la de la entrada. Falta el último paso.
- Olvidar el corrimiento de la ecuación 5.34: van los dos índices en $n$ menos uno.
- Olvidar el factor $n$ cuando hay raíces repetidas.
- Dar por cerrada una respuesta que no cierra. Dejar la sumatoria planteada es válido; el libro mismo lo hace.

## 9. Lo que hay que llevarse

Cinco cosas.

Primero: la variable es $z$ y la forma supuesta es $z$ a la $n$. No es $s$ y no es lambda.

Segundo: la respuesta total se parte en entrada cero más estado cero, igual que en continuo,
y las condiciones iniciales van sobre la total.

Tercero, y es el que más rinde: **estable quiere decir módulo menor que uno**, círculo
unitario. El signo de la raíz no importa.

Cuarto: raíz doble mete un factor $n$, y un par complejo da módulo a la $n$ por seno y
coseno, donde el módulo es la envolvente y el ángulo es la frecuencia.

Y quinto: hay cuatro formas de justificar estabilidad y todas valen. La de las raíces es la
más corta.

Y ahora, la autoevaluación, que está acá abajo: son seis ejercicios, y el cuarto y el sexto
son preguntas conceptuales que pueden caer tal cual.

## Autoevaluación

Primero van las seis preguntas y después, en otra sección, las respuestas. Pausá después de
cada pregunta y resolvela en papel antes de seguir.

### Las preguntas

1. ¿Cuál es la variable de la ecuación característica en tiempo discreto, y qué forma se
   supone para la respuesta de entrada cero?
2. Para $y[n+2] - 0.7y[n+1] + 0.12y[n] = x[n]$, hallá las raíces, escribí la respuesta de
   entrada cero y decí si el sistema es estable.
3. Un sistema tiene $h[n] = 3(0.8)^n u[n]$. ¿Es estable? Justificalo por los dos caminos:
   por las raíces y por la ecuación 5.57.
4. ¿Por qué el criterio de estabilidad en discreto es que la magnitud de $z$ sea menor que
   uno, y no que su parte real sea negativa? Nombrá los dos lugares geométricos.
5. Para $y[n+2] + y[n] = x[n+1]$, ¿qué tipo de raíces tiene, qué forma toma la respuesta de
   entrada cero, y es estable?
6. En la ecuación 5.35, ¿por qué todas las condiciones valen cero menos la última, y por
   qué la última vale uno sobre $a_N${voz: a sub ene mayúscula}?

### Las respuestas

**Respuesta uno.** La variable es $z$, y se supone que la respuesta de entrada cero es
$z^n$. En continuo eran $s$ y la exponencial $e^{st}$. Las raíces de la ecuación
característica son los valores característicos.

**Respuesta dos.** La característica es:

$$z^2 - 0.7z + 0.12 = 0$${voz: zeta al cuadrado, menos cero coma siete por zeta, más cero coma doce, igual a cero}

El discriminante es 0.49 menos 0.48, o sea 0.01, y su raíz es 0.1:

$$z = \frac{0.7 \pm 0.1}{2} \Longrightarrow z_1 = 0.4,\quad z_2 = 0.3$${voz: zeta igual a «cero coma siete más menos cero coma uno» sobre dos, implica zeta sub uno igual a cero coma cuatro, zeta sub dos igual a cero coma tres}

$$y_{zi}[n] = C_1(0.4)^n + C_2(0.3)^n$${voz: i griega sub zeta i de ene, igual a ce sub uno por cero coma cuatro a la ene, más ce sub dos por cero coma tres a la ene}

Es estable, porque las dos raíces tienen magnitud menor que uno. Y para chequear la
factorización, $(z - 0.4)(z - 0.3)$ da de vuelta $z^2 - 0.7z + 0.12$.

**Respuesta tres.** Por las raíces: esa respuesta al impulso corresponde a $z = 0.8$, cuya
magnitud es menor que uno, así que es estable.

Por la ecuación 5.57, la suma de los valores absolutos tiene que ser finita:

$$\sum_{k=0}^{\infty} \lvert 3(0.8)^k \rvert = 3\sum_{k=0}^{\infty}(0.8)^k = \frac{3}{1-0.8} = 15$${voz: sumatoria desde ka igual a cero hasta infinito de «valor absoluto de tres por cero coma ocho a la ka», igual a tres por sumatoria desde ka igual a cero hasta infinito de «cero coma ocho a la ka», igual a tres sobre «uno menos cero coma ocho», igual a quince}

Da quince, que es finito: absolutamente sumable, estable. Los dos caminos coinciden.

**Respuesta cuatro.** Porque la forma que se supone es $z^n$, no $e^{st}$. Lo que hace que
$z^n$ se apague es que la magnitud de $z$ sea menor que uno. Lo que hace que $e^{st}$ se
apague es que la parte real de $s$ sea negativa. Los dos lugares: el semiplano izquierdo
del plano $s$, y el interior del círculo unitario del plano $z$. El puente entre los dos es
$z = e^{sT}${voz: zeta igual a e elevado a ese te mayúscula}, que manda uno al otro.

**Respuesta cinco.** La característica es $z^2 + 1 = 0$, así que $z = \pm j$. Es un par
imaginario puro y conjugado, con magnitud uno y ángulo de noventa grados, o sea
$\frac{\pi}{2}$:

$$y_{zi}[n] = A\cos\left(\frac{\pi n}{2}\right) + B\sin\left(\frac{\pi n}{2}\right)$${voz: i griega sub zeta i de ene, igual a a mayúscula por coseno de «pi por ene sobre dos», más be mayúscula por seno de «pi por ene sobre dos»}

No es estable: las raíces tienen magnitud exactamente uno, justo sobre el círculo unitario.
Es el caso marginalmente estable que menciona el libro: oscila para siempre con amplitud
constante, con período de cuatro muestras. El equivalente en continuo sería un par de polos
sobre el eje imaginario.

**Respuesta seis.** Esas condiciones no son las condiciones iniciales del problema. Son las
que hacen que $h_f[n] = y_{zi}[n-1]\,u[n-1]$ cumpla la ecuación con un impulso del lado
derecho. El libro lo muestra evaluando en $n$ igual a cero: los términos que llevan
$u[-1]$ se anulan, los primeros se anulan porque sus condiciones valen cero, y solo
sobrevive $a_N \cdot y_{zi}[N-1]${voz: a sub ene mayúscula, por i griega sub zeta i de ene mayúscula menos uno}. Para que eso dé uno, que es lo que vale el impulso en el
origen, hace falta que $y_{zi}[N-1]${voz: i griega sub zeta i de ene mayúscula menos uno} valga uno sobre $a_N${voz: a sub ene mayúscula}. Ese uno sobre $a_N${voz: a sub ene mayúscula} está
justamente para cancelar el $a_N${voz: a sub ene mayúscula} que quedó suelto.
