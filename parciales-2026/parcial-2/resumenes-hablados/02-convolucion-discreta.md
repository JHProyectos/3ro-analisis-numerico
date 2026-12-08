# Punto 2 hablado — Respuesta al impulso y convolución

> Apunte para escuchar. Las fórmulas están en
> KaTeX porque el lector las pronuncia: podés seguirlo sin mirar la pantalla.

## Antes de arrancar

Sección 5.4 de Mata Hernández, páginas 180 a 187. Es **práctica**, y es el punto más
pesado del capítulo 5. Es el hermano discreto de la convolución gráfica que ya te cayó en
el Parcial 1, así que buena parte ya la sabés.

Te aviso de entrada dónde está el peligro, porque es uno solo y es grande: **los límites
de la sumatoria**. No se escriben de memoria, se deducen. Ahí se pierde el ejercicio, y de
hecho ahí lo perdió la hoja del recuperatorio viejo que vamos a rehacer al final.

**Cómo están numeradas las fórmulas acá.** Las que armamos nosotros llevan número y se
llaman **fórmula**: fórmula 2.1, fórmula 2.2, y así, donde el dos es el número de este
apunte. Las del libro se citan siempre con la palabra **ecuación** adelante: la ecuación
5.15, la ecuación 5.22. Son ocho fórmulas en total. Y cuando haga falta traer algo del
apunte anterior lo vas a escuchar como fórmula 1 punto algo, que son las del punto 1.

### Las letras que vas a escuchar

Son pocas y se repiten todo el tiempo, así que conviene tenerlas claras antes de arrancar.

| La letra… | quiere decir… |
|---|---|
| $n$ | la muestra que estás mirando, la que queda libre al final |
| $m$ | el contador de la sumatoria, que recorre todas las posiciones |
| $k$ | cuántos lugares está corrida una delta |
| $x[n]$ | la entrada, que siempre te la dan |
| $h[n]$ | la respuesta al impulso, el eco del sistema |
| $y_{zs}[n]$ | la salida de estado cero, que es lo que calculás |

Falta una sola más, que no es una letra sino un símbolo: el **asterisco**, que es el signo
de la convolución. Se escribe entre las dos señales, como si fuera una multiplicación, y no
lo es.

**Dos advertencias para el que escucha.** La primera: ese asterisco se pronuncia
"convolucionado con", así que cada vez que escuches esa frase es el signo de la convolución
y no una multiplicación. La segunda: la ene minúscula y la ene mayúscula suenan igual, las dos
"ene"; acá casi siempre vas a escuchar la minúscula, que es la muestra.

Vamos por partes.

## 1. Qué es la respuesta al impulso

Empecemos con una imagen, porque esta idea con una imagen se entiende para siempre.

Entrás a una iglesia vacía y pegás un solo aplauso, seco. Lo que escuchás después —el eco,
cómo se apaga, cuánto tarda— es la respuesta de esa iglesia a un golpe. Y acá está lo
asombroso: **si conocés ese eco, podés predecir cómo va a sonar cualquier cosa en esa
iglesia.** Una guitarra, una voz, una orquesta. Porque cualquier sonido es una sucesión de
golpecitos, y cada uno va a producir su propio eco, todos sumados.

Eso es exactamente $h[n]$: el eco del sistema ante un solo golpe.

Formalmente, $h[n]$ es la salida cuando la entrada es $\delta[n]$ **y el sistema está en
reposo**, con condiciones iniciales nulas. Por eso $h[n]$ es siempre una respuesta de
**estado cero**. Esto importa y lo vamos a repetir: la convolución te da la respuesta de
estado cero y nada más. Si hay condiciones iniciales, hay que sumarle aparte la respuesta
de entrada cero, que es el punto 3.

### El caso general y por qué se simplifica

**Fórmula 2.1, la respuesta al impulso en el caso más general.** Es la ecuación 5.15 del
libro.

$$H\{\delta[n-m]\} = h[n,m]$${voz: hache mayúscula de «delta de ene menos eme», igual a hache de ene coma eme}

Se lee así: $h[n,m]$ es la salida en el instante $n$ cuando el impulso se aplicó en el
instante $m$. Dos índices, porque en general el sistema podría responder distinto según
cuándo lo golpeás.

Un detalle de notación que conviene aclarar porque no vuelve a aparecer: esa hache grande
de afuera, la que está pegada a la llave, no es la misma hache que la de adentro. **La
hache grande es el sistema**, la caja; aplicarla a algo quiere decir "metele esto a la caja
y mirá qué sale". **La hache chica es la salida**, el resultado. Entonces la fórmula dice,
palabra por palabra: metele al sistema una delta parada en $m$, y lo que sale se llama
$h[n,m]$.

Volvé a la iglesia. ¿El eco de un aplauso a las tres de la tarde es distinto del de un
aplauso a las cinco? No, si la iglesia no cambió. Lo único que importa es **cuánto tiempo
pasó desde el aplauso**. Eso es la invariancia en el tiempo, y es lo que hace colapsar los
dos índices en uno solo: $h[n,m]$ se convierte en $h[n-m]$.

Y ahí aparece la suma de convolución.

**Fórmula 2.2, la suma de convolución.** Es la ecuación 5.19 del libro, y es la fórmula de
todo el punto.

$$y_{zs}[n] = \sum_{m=-\infty}^{\infty} x[m]\,h[n-m]$${voz: i griega sub zeta ese de ene, igual a sumatoria desde eme igual a menos infinito hasta más infinito de «equis de eme por hache de ene menos eme»}

Si venís del punto 1, esto ya lo viste: es la fórmula 1.10. Y si la comparás con la
propiedad de muestreo, que era la fórmula 1.9, vas a ver que cambió una sola letra. Donde
la propiedad de muestreo tenía una delta, acá hay una $h$. Ese cambio de letra es todo lo
que separa "escribir una señal en pedacitos" de "hacerla pasar por un sistema".

### Qué dice esta fórmula, desde cero

Paremos acá, porque esta fórmula asusta y en realidad dice algo muy simple. Vamos a
armarla desde el principio, sin dar nada por sabido.

**Primero, qué es un sistema.** Imaginá una caja. Por un lado le entran números, por el
otro le salen números. No importa qué hay adentro: puede ser un filtro de audio, una
cuenta bancaria con intereses, un termostato. Lo único que miramos es qué entra y qué
sale.

**Segundo, qué es $n$.** En tiempo discreto el tiempo no corre continuo, va de a saltos:
muestra cero, muestra uno, muestra dos, y así. Pensalo como los cuadros de un video o los
días de un calendario. $n$ es siempre un número entero y dice **en qué casillero del
tiempo estamos**. Por eso se escribe con corchetes: $x[n]$ y no $x(t)$. Los corchetes
avisan "esto solo existe en los enteros".

**Tercero, qué es $x[n]$.** Es **la entrada**: el número que le metés a la caja en el
instante $n$. Es la misma letra que en el Parcial 1, donde $x(t)$ también era la entrada;
la única diferencia es que ahora el tiempo va de a saltos. Por ejemplo, si te dicen que
$x[0] = 2$ y $x[1] = 3$, y todo lo demás es cero, quiere decir que en la muestra cero
entró un dos, en la muestra uno entró un tres, y nunca más entró nada.

**Cuarto, qué es $y[n]$.** Es **la salida**: el número que sale de la caja en el instante
$n$. Es lo que te piden calcular.

**Quinto, qué es $\delta[n]$.** Es la entrada más simple que existe: un uno en la muestra
cero, y cero en todas las demás. Un solo golpe, de tamaño uno, y silencio. Es el aplauso
de la iglesia.

**Sexto, y el más importante, qué es $h[n]$.** Es **lo que sale de la caja cuando le
metés ese golpe**, $\delta[n]$, estando la caja en reposo. Es el eco. No es una entrada
ni una salida cualquiera: es la **huella digital del sistema**. Cada sistema tiene la
suya, y no depende de qué le vayas a meter después.

Un ejemplo con números. Supongamos una caja cuyo eco es este: $h[0] = 1$ y $h[1] = 0.5$, y
después cero. En palabras: cuando le das un golpe de tamaño uno, en ese mismo instante
sale un uno, en el instante siguiente sale la mitad, cero coma cinco, y después se apaga.
Es un eco que se repite una vez a mitad de volumen.

**Ahora la pregunta del millón.** Si a esa caja le metés la entrada de antes, un dos en la
muestra cero y un tres en la muestra uno, ¿qué sale?

La idea es mirar esa entrada como **dos golpes separados**. Un golpe de tamaño dos en el
instante cero, y un golpe de tamaño tres en el instante uno. Y cada golpe produce su
propio eco, con dos reglas.

**Regla uno: el eco es proporcional al golpe.** Un golpe del doble de fuerte da un eco del
doble de fuerte. Eso es la **linealidad**. Entonces el golpe de tamaño dos da un eco que
es dos veces $h$: un dos, y después un uno.

**Regla dos: el eco arranca cuando arranca el golpe.** Si golpeás un instante más tarde,
el eco sale un instante más tarde, igualito. Eso es la **invariancia en el tiempo**.
Entonces el golpe de tamaño tres, que llega en el instante uno, da un eco que es tres
veces $h$ corrido un lugar: un tres en el instante uno, y un uno coma cinco en el
instante dos.

Y la salida es **la suma de los dos ecos**, instante por instante. Escuchá la tabla:

| En el instante… | el eco del primer golpe vale… | el eco del segundo golpe vale… | y la salida es… |
|---|---|---|---|
| cero | 2 | 0, porque todavía no llegó | 2 |
| uno | 1 | 3 | 4 |
| dos | 0, ya se apagó | 1.5 | 1.5 |
| tres en adelante | 0 | 0 | 0 |

Eso es una convolución. Nada más que eso: **partir la entrada en golpes, poner el eco de
cada uno en su lugar y con su tamaño, y sumar.**

**Ahora sí, leamos la fórmula pieza por pieza**, y vas a ver que dice exactamente lo que
acabamos de hacer a mano.

- $n$ es **el instante en que estás escuchando la salida**. Queda fijo mientras hacés la
  suma: si te preguntan $y[1]$, $n$ vale uno y no se mueve.
- $m$ es **el instante en que ocurrió cada golpe**. Es el contador de la sumatoria: va
  recorriendo todos los golpes, uno por uno.
- $x[m]$ es **el tamaño del golpe** que hubo en el instante $m$. Es la regla uno, la que
  escala el eco.
- $n - m$ es **cuánto tiempo pasó desde ese golpe** hasta el instante en que escuchás.
- $h[n-m]$ es **cuánto vale el eco de ese golpe, a esa distancia**. Es la regla dos: el
  eco no depende de cuándo fue el golpe, sino de cuánto hace que fue.
- El producto $x[m]\,h[n-m]$ es **lo que aporta el golpe $m$ a la salida en el instante
  $n$**.
- Y la sumatoria **suma los aportes de todos los golpes**.

Probemos con el instante uno, que es el más interesante porque ahí se superponen los dos
ecos. Con $n$ igual a uno, la sumatoria tiene dos términos que no son cero, el golpe de la
muestra cero y el de la muestra uno:

$$y[1] = x[0]\,h[1] + x[1]\,h[0]$${voz: i griega de uno, igual a equis de cero por hache de uno, más equis de uno por hache de cero}

El primer término es el golpe de tamaño dos, escuchado un instante después, cuando su eco
ya bajó a la mitad. El segundo es el golpe de tamaño tres, escuchado en el mismo instante
en que llegó. Con los números:

$$y[1] = 2 \cdot 0.5 + 3 \cdot 1 = 4$${voz: i griega de uno, igual a dos por cero coma cinco, más tres por uno, igual a cuatro}

Cuatro, igual que en la tabla.

Fijate en algo que te va a servir siempre: en cada término, **los dos índices suman $n$**.
Cero más uno da uno, uno más cero da uno. Eso pasa porque $m$ más $n - m$ da $n$. Es un
chequeo rapidísimo para ver si escribiste bien un término.

**Y por qué la $y$ lleva el subíndice $zs${voz: zeta ese}.** Porque todo esto supone que la caja estaba
en reposo antes del primer golpe, sin ningún eco viejo sonando. Esa es la respuesta de
estado cero, en inglés *zero state*. Si la caja ya venía con algo adentro, las
condiciones iniciales, eso se suma aparte, y es el punto 3.

**Resumen en una frase**, para que te quede: $x$ es lo que entra, $h$ es cómo responde la
caja a un solo golpe, y la convolución arma la salida sumando un eco por cada golpe de la
entrada.

**En el parcial, de dónde sale cada una.** La $x[n]$ siempre te la dan, es el dato. La
$h[n]$ a veces te la dan y a veces te la piden: en el ejercicio 1 del Parcial 2 te pedían
justamente sacar $h[n]$ de tres sistemas. Cómo se saca de la ecuación en diferencias es el
punto 3; acá, en el punto 2, la $h$ viene dada y lo que se practica es la suma.

### Las cuatro versiones y qué supone cada una

El libro las presenta en orden de hipótesis crecientes. Escuchá cuál agrega qué, porque el
parcial puede preguntarlo directamente.

Las cuatro calculan lo mismo, $y_{zs}[n]$, así que en la tabla pongo nada más la sumatoria,
que es lo único que cambia:

| La ecuación… | se escribe… | y supone que el sistema… |
|---|---|---|
| 5.17 | $\sum_{m=-\infty}^{\infty} x[m]\,h[n,m]$ | es lineal, nada más |
| 5.18 | $\sum_{m=-\infty}^{n} x[m]\,h[n,m]$ | es lineal y **causal** |
| 5.19 | $\sum_{m=-\infty}^{\infty} x[m]\,h[n-m]$ | es lineal e **invariante** |
| 5.22 | $\sum_{m=0}^{n} x[m]\,h[n-m]$ | tiene las tres, y la entrada arranca en cero |

Teniéndolas las cuatro juntas, mirá qué poquito cambia de una a otra: **solo los dos
límites de la sumatoria, y si la hache lleva dos índices o uno.** Nada más.

La **causalidad** baja el límite de arriba, de infinito a $n$. La **invariancia** colapsa
$h[n,m]$ en $h[n-m]$, que es el salto conceptual de todo el capítulo. Y que **la entrada
arranque en cero** sube el límite de abajo, de menos infinito a cero. La 5.22 es la que
vas a usar en el parcial, y es simplemente las tres cosas aplicadas a la vez.

Fijate en una distinción fina que vale puntos. El límite superior $m$ menor o igual que $n$
sale de la **causalidad del sistema**: no puede responder antes de que lo golpees. El
límite inferior $m$ mayor o igual que cero sale de que **la entrada arranca en cero**. Son
dos cosas distintas, de dos orígenes distintos, y hay que poder decir cuál es cuál.

Como la última fila de esa tabla es la que vas a usar de verdad, la escribo aparte y le
pongo número.

**Fórmula 2.3, la convolución en condiciones de parcial.** Es la ecuación 5.22 del libro:
sistema lineal, causal e invariante, y entrada que arranca en cero.

$$y_{zs}[n] = \sum_{m=0}^{n} x[m]\,h[n-m]$${voz: i griega sub zeta ese de ene, igual a sumatoria desde eme igual a cero hasta ene de «equis de eme por hache de ene menos eme»}

La diferencia con la fórmula 2.2 son los dos límites, nada más. Y ninguno de los dos se
escribe de memoria: los dos se deducen, y la sección que viene es justamente eso.

### La convolución conmuta

**Fórmula 2.4, la convolución conmuta.**

$$y_{zs}[n] = x[n] * h[n] = h[n] * x[n]$${voz: i griega sub zeta ese de ene, igual a equis de ene convolucionado con hache de ene, igual a hache de ene convolucionado con equis de ene}

El libro lo demuestra con un cambio de variable y hay un detalle que conviene escuchar. Al
dar vuelta los límites de una sumatoria, **la suma no cambia de signo**, a diferencia de
una integral. Es una suma de términos, no un área orientada. Si en el parcial te sale un
signo de más en una convolución discreta, revisá eso primero.

¿Para qué te sirve que conmute, en la práctica? Para elegir **cuál de las dos señales
reflejás**. Reflejá siempre la más simple: si $h[n]$ tiene tres muestras y $x[n]$ tiene
diez, reflejá $h$. Son menos cuentas y menos errores. El libro mismo refleja $h$ en el
Ejemplo 5.5.

## 2. De dónde salen los límites

Este es **el** tema del punto, así que vamos despacio.

La sumatoria de verdad va de menos infinito a infinito. Siempre. Que los límites terminen
siendo cero y $n$ es una **consecuencia** de que las señales sean causales, no un punto de
partida.

El procedimiento es siempre el mismo, y son tres pasos:

1. De $x[m]$ sale una condición sobre $m$.
2. De $h[n-m]$ sale otra condición sobre $m$.
3. El rango real es la **intersección** de las dos. Y si para algún $n$ esa intersección
   queda vacía, la salida vale cero en ese $n$.

Pensalo como dos peines que se deslizan uno sobre otro. Cada peine tiene púas solo en
cierta zona. Donde las dos zonas se superponen, hay producto. Donde no, no hay nada.

### Un ejemplo concreto, justificando cada paso

Tomemos $x[n] = u[n]$ y $h[n] = a^n u[n]$, las dos causales, que es el caso más frecuente.
Lo voy a hacer lentísimo, porque acá es donde se gana o se pierde el ejercicio.

Arrancamos de la suma honesta, la que no supone nada:

$$y_{zs}[n] = \sum_{m=-\infty}^{\infty} x[m]\,h[n-m]$${voz: i griega sub zeta ese de ene, igual a sumatoria desde eme igual a menos infinito hasta más infinito de «equis de eme por hache de ene menos eme»}

**Antes de tocar nada, una aclaración que ordena todo lo que viene.** En esta suma, $n$
está **fijo** y $m$ es el que se mueve. Si te preguntan la salida en el instante dos,
entonces $n$ vale dos y es un número, no una variable; el único que recorre valores es
$m$, porque es el contador de la sumatoria. Por eso **todas las condiciones que vamos a
sacar son condiciones sobre $m$**, y $n$ aparece adentro de ellas como si fuera una
constante. Tenelo presente, porque es la razón de que en el paso dos haya que despejar.

**Paso uno: qué condición impone la entrada.**

En la suma, la entrada aparece evaluada en $m$, así que escribimos $x[m] = u[m]$. Y el
escalón unitario vale cero cuando su argumento es negativo, y uno cuando es mayor o igual
que cero.

Entonces, para cualquier $m$ negativo, el término completo de la suma es:

$$x[m]\,h[n-m] = 0 \cdot h[n-m] = 0$${voz: equis de eme por hache de ene menos eme, igual a cero por hache de ene menos eme, igual a cero}

Y acá está el punto fino, el que conviene decir con todas las letras en la hoja: **no
estoy suponiendo que $m$ sea mayor o igual que cero. Estoy observando que los términos con
$m$ negativo valen cero, y que sacar términos nulos de una suma no la cambia.** La
condición no es una hipótesis: es una consecuencia de que el escalón se apaga.

Primera condición, entonces: $m \ge 0$. **Esa es la que va a fijar el límite de abajo.**

**Paso dos: qué condición impone la respuesta al impulso.**

Acá hay un paso intermedio que mucha gente se saltea. La $h$ está definida como
$h[n] = a^n u[n]$, pero lo que entra en la suma es $h[n-m]$: la misma fórmula, con el
argumento cambiado. Hay que reemplazar **en todos lados**, también adentro del escalón:

$$h[n-m] = a^{\,n-m}\,u[n-m]$${voz: hache de ene menos eme, igual a a elevado a ene menos eme, por u de ene menos eme}

Fijate que el escalón quedó evaluado en $n-m$, no en $n$ y no en $m$. Y, por lo mismo de
antes, vale cero cuando su argumento es negativo. Así que el término se salva únicamente
si se cumple:

$$n - m \ge 0$${voz: ene menos eme, mayor o igual que cero}

**El despeje, que es exactamente donde se pierde el punto.** Queremos esto escrito como
una condición sobre $m$, porque $m$ es el que recorre. Pasamos el $m$ sumando al otro lado
y queda $n \ge m$. Y leer eso al derecho es decir $m \le n$: **"$n$ mayor o igual que $m$"
y "$m$ menor o igual que $n$" son la misma frase dada vuelta.** El error clásico, el que
aparece todos los años, es escribir $m \ge n$.

Si preferís despejar restando $n$ de los dos lados, te queda $-m \ge -n$, y ahí **al
multiplicar por menos uno tenés que invertir el símbolo**, que es la otra forma de llegar
a lo mismo. Dos caminos, un solo resultado. Elegí uno y hacelo siempre igual.

Segunda condición: $m \le n$. **Esa es la que va a fijar el límite de arriba.**

**Paso tres: por qué va la intersección y no la unión.**

Un término sobrevive solo si las **dos** condiciones se cumplen al mismo tiempo. La razón
es puramente aritmética: el término es un **producto**, y basta con que uno solo de los dos
factores sea cero para que el producto entero sea cero. No alcanza con que la entrada esté
prendida si la respuesta al impulso está apagada, ni al revés.

Por eso se intersecan.

**Fórmula 2.5, el rango del contador cuando las dos señales son causales.**

$$0 \le m \le n$${voz: cero menor o igual que eme, y eme menor o igual que ene}

Y ahora lo importante, que es de dónde salió cada extremo: **el cero de abajo lo puso la
entrada** (paso uno) y **el $n$ de arriba lo puso la respuesta al impulso** (paso dos). Son
dos hechos distintos, con dos orígenes distintos, y el parcial puede pedirte justamente que
digas cuál es cuál.

Fijate además que la fórmula 2.5 es exactamente lo que está escrito abajo y arriba de la
sumatoria de la fórmula 2.3. **La fórmula 2.3 no se usa: se deduce cada vez, y lo que se
deduce son estos dos números.** Si escribís los límites sin este razonamiento al lado,
estás escribiendo de memoria algo que el ejercicio pide justificar.

Con eso la suma ya tiene límites, y como la entrada vale uno en todo ese rango, lo único
que queda adentro es la $h$:

$$y_{zs}[n] = \sum_{m=0}^{n} a^{\,n-m}$${voz: i griega sub zeta ese de ene, igual a sumatoria desde eme igual a cero hasta ene de «a elevado a ene menos eme»}

**Paso cuatro: qué pasa cuando $n$ es negativo.**

Probemos con $n = -3$. El rango pide, a la vez, que $m$ sea mayor o igual que cero y que
$m$ sea menor o igual que menos tres. **No existe ningún entero que cumpla las dos.** El
rango quedó **vacío**.

Y una suma sin ningún término vale cero. No es que dé un número chico: es que no hay nada
que sumar. Entonces la salida es cero para todo $n$ negativo.

Contralo con el caso que sí funciona: con $n = 2$, el rango va de cero a dos, o sea tres
términos. Con $n = 0$, un solo término. Con $n = -1$, ninguno.

**Y de ahí, y solo de ahí, sale el $u[n]$ del resultado final.** Ese escalón no es un
adorno que se pega al terminar: es la forma corta de escribir "esto vale cero para $n$
negativo", que es lo que acabamos de demostrar. **No se agrega al final porque sí: se
deduce.** Si lo escribís sin justificarlo, estás regalando el punto que el ejercicio
evalúa.

### Las tres situaciones que pueden caer

| Si las señales son… | el rango de $m$ queda… | porque… |
|---|---|---|
| las dos causales | de cero hasta $n$ | $x$ arranca en cero y $h$ obliga a que $m$ no pase de $n$ |
| con $x$ arrancando en otro lado, por ejemplo $u[n+2]$ | desde ese arranque hasta $n$ | manda el soporte de $x$, que **no** es cero |
| con $x$ de soporte finito | hay que partir en regiones | igual que en tiempo continuo, aparecen tramos |

### La regla de los extremos, que es el mejor chequeo que hay

Si $x[n]$ vive entre dos índices y $h[n]$ vive entre otros dos, entonces la salida vive
entre la suma de los mínimos y la suma de los máximos. **Los índices se suman.** Y la
cantidad de muestras del resultado es la de $x$ más la de $h$, menos uno.

Es el mismo fenómeno que multiplicar polinomios: el grado del producto es la suma de los
grados. De hecho la convolución discreta **es** multiplicar polinomios, lo vamos a ver en
un minuto.

Este chequeo te lleva cinco segundos y caza casi cualquier error de índices. Si tu
resultado tiene muestras fuera de ese rango, está mal y no hace falta que revises nada más.

## 3. Los tres métodos

### Método A, sustitución directa

Se plantea la suma, se reducen los límites y se evalúa hasta reconocer el patrón. Es el del
Ejemplo 5.4, y sirve cuando alguna señal tiene fórmula.

El enunciado: $h[n] = u[n]$ y $x[n] = n\,u[n]$.

$$y_{zs}[n] = \sum_{m=-\infty}^{\infty} m\,u[m]\,u[n-m] = \sum_{m=0}^{n} m$${voz: i griega sub zeta ese de ene, igual a sumatoria desde eme igual a menos infinito hasta más infinito de «eme por u de eme por u de ene menos eme», igual a sumatoria desde eme igual a cero hasta ene de «eme»}

Los límites salieron de lo de siempre: $u[m]$ da $m$ mayor o igual que cero, $u[n-m]$ da
$m$ menor o igual que $n$. Y el uno de $h$ no aporta factor, porque el escalón vale uno en
todo su soporte.

Los primeros valores son cero, uno, tres, seis, diez. Si te suena, es porque son los
**números triangulares**: uno, uno más dos, uno más dos más tres. La fórmula es conocida:

$$y_{zs}[n] = \frac{n(n+1)}{2}\,u[n]$${voz: i griega sub zeta ese de ene, igual a ene por «ene más uno», sobre dos, por u de ene}

Y acá va una interpretación que vale la pena guardar. $h[n] = u[n]$ es un **acumulador**:
convolucionar con el escalón es sumar todo lo que entró hasta ahora. Es el análogo discreto
de integrar. Si alguna vez te preguntan qué sistema tiene al escalón como respuesta al
impulso, la respuesta es: el que suma.

```grafico
tipo: barras
titulo: Salida del Ejemplo 5.4, los números triangulares

n, Salida
0, 0
1, 1
2, 3
3, 6
4, 10
5, 15
```

### Método B, la tabla de productos

Este es el más rápido cuando las dos señales son cortas, de tres a seis muestras, y no hay
fórmula cerrada.

Y acá está la revelación: **la convolución discreta es la multiplicación de polinomios de
toda la vida.** Es literalmente la cuenta que hacías en la secundaria para multiplicar
números de varias cifras, pero sin llevarte nada.

**Por qué funciona, en una sola idea.** Acordate de lo que vimos antes: en cada término de
la convolución, **los dos índices suman $n$**. O sea que si agarrás la muestra de $x$ que
está en el lugar $i$ y la multiplicás por la muestra de $h$ que está en el lugar $j$, ese
producto le pertenece a la salida en el instante $i + j$. A ninguna otra.

Entonces el problema se vuelve de contabilidad pura: **hacer todos los productos posibles,
y después juntar los que tengan la misma suma de índices.** La tabla es nada más que una
forma ordenada de no saltearse ningún par.

**Paso uno, armar la tabla y llenarla.**

Probemos con $x = 1, 2, 3$ arrancando en cero, y $h = 1, 1$ arrancando en cero.

Las filas son las muestras de $x$ y las columnas las de $h$. En cada casilla va el producto
de la fila por la columna, y nada más que eso: ninguna suma todavía.

| En la fila de… | la columna de $h[0]=1$ da… | y la de $h[1]=1$ da… |
|---|---|---|
| $x[0]=1$ | 1 | 1 |
| $x[1]=2$ | 2 | 2 |
| $x[2]=3$ | 3 | 3 |

Seis casillas, porque son tres muestras por dos. Hasta acá no hay ninguna dificultad: es
la tabla de multiplicar.

**Paso dos, anotarle a cada casilla a qué instante pertenece.**

Y acá viene lo único que hay que entender. **Cada casilla pertenece al instante que sale de
sumar su índice de fila con su índice de columna.**

La casilla de arriba a la izquierda es $x[0]$ por $h[0]$: cero más cero, pertenece al
instante cero. La de al lado es $x[0]$ por $h[1]$: cero más uno, instante uno. La de abajo
a la izquierda es $x[1]$ por $h[0]$: uno más cero, **también instante uno**.

¿Ves lo que pasa? Si bajás una fila, el índice de fila sube en uno; si te corrés una
columna a la izquierda, el de columna baja en uno. **La suma no cambia.** Por eso las
casillas de un mismo instante quedan alineadas en una **diagonal que baja hacia la
izquierda**: esa es la famosa antidiagonal, y no es más que eso.

**Paso tres, sumar cada grupo.**

Ahora junto las casillas instante por instante, y cada grupo me da una muestra de la
salida:

| La salida en el instante… | junta las casillas… | y suma… |
|---|---|---|
| cero | la de $x[0]$ con $h[0]$ | uno, o sea **1** |
| uno | la de $x[0]$ con $h[1]$, y la de $x[1]$ con $h[0]$ | uno más dos, **3** |
| dos | la de $x[1]$ con $h[1]$, y la de $x[2]$ con $h[0]$ | dos más tres, **5** |
| tres | la de $x[2]$ con $h[1]$ | tres, o sea **3** |

La salida es, entonces, uno, tres, cinco, tres, arrancando en cero.

Fijate que los grupos de los extremos tienen **una sola** casilla y los del medio tienen
dos. Eso siempre pasa: al principio y al final las dos señales se superponen poco, y en el
medio se superponen del todo. Es el mismo dibujo de los dos peines deslizándose.

**Paso cuatro, los dos chequeos.**

**El de rango.** La primera muestra cae en cero más cero, y la última en dos más uno, o
sea de cero a tres. Cuatro muestras. Y la regla dice tres más dos menos uno, que también
da cuatro. Cierra.

**El de los polinomios.** Si escribís cada señal como un polinomio, usando las muestras
como coeficientes, y los multiplicás, te tienen que dar los mismos números:

$$(1 + 2z + 3z^2)(1 + z) = 1 + 3z + 5z^2 + 3z^3$${voz: «uno más dos por zeta, más tres por zeta al cuadrado», por «uno más zeta», igual a uno, más tres por zeta, más cinco por zeta al cuadrado, más tres por zeta al cubo}

Uno, tres, cinco, tres. Los mismos. Y no es una coincidencia ni una analogía: cuando
multiplicás polinomios, los coeficientes que terminan juntos son exactamente los que tienen
exponentes que suman lo mismo, que es la regla de las antidiagonales con otro disfraz. Si
en el parcial dudás de una convolución corta, multiplicá los polinomios en el borrador: son
veinte segundos.

### Método C, el gráfico

Es el del Ejemplo 5.5, y son cuatro operaciones que el libro nombra textualmente:
**reflejar, desplazar, multiplicar y sumar**.

Antes de ir una por una, entendé **qué estamos dibujando**, porque es el punto donde más
gente se marea. El eje horizontal de todos estos dibujos **no es $n$: es $m$**, el contador
de la sumatoria. El instante $n$ no se dibuja, porque está fijo: es el que elegiste. **Un
dibujo por cada $n$.** Si querés la salida en cuatro instantes, hacés cuatro dibujos.

Vamos con el mismo ejemplo de antes: $x$ vale uno, dos, tres arrancando en cero, y $h$ vale
uno, uno arrancando en cero.

**Primero: reflejar.** En la suma, la $h$ aparece como $h[n-m]$. Fijate que el $m$ entra
**con signo menos**, y eso es exactamente lo que significa espejarla: lo que estaba a la
derecha del cero pasa a la izquierda. La $h$ original tiene muestras en cero y en uno; la
reflejada las tiene en cero y en **menos uno**.

**Segundo: desplazar.** Al $-m$ hay que sumarle el $n$. Eso corre la señal ya reflejada
$n$ lugares **a la derecha** si $n$ es positivo. Con $n = 2$, las muestras que estaban en
cero y menos uno pasan a estar en dos y en uno.

Las dos operaciones, dibujadas:

![Reflejar y desplazar la respuesta al impulso](https://raw.githubusercontent.com/JHProyectos/3ro-analisis-numerico/main/parciales-2026/parcial-2/resumenes-hablados/figuras/fig-reflejar-desplazar.svg)

*Figura 1. De arriba hacia abajo: la entrada, la respuesta al impulso tal cual, la misma
espejada en el cero, y la espejada corrida dos lugares. El eje es $m$ en los cuatro.*

**Tercero: multiplicar.** Con los dos dibujos superpuestos sobre el mismo eje $m$, vas
muestra por muestra: donde las dos tienen algo, multiplicás los dos valores; donde una de
las dos es cero, el producto es cero y no aporta nada. Por eso **solo importa la zona
donde se superponen**.

**Cuarto: sumar.** Sumás todos esos productos, y ese número **es la salida en ese $n$**. Un
solo número por dibujo.

Y después repetís con el $n$ siguiente, que es lo mismo pero con la naranja corrida un
lugar más:

![Los cuatro instantes, con los productos y la suma](https://raw.githubusercontent.com/JHProyectos/3ro-analisis-numerico/main/parciales-2026/parcial-2/resumenes-hablados/figuras/fig-cuatro-instantes.svg)

*Figura 2. Un panel por instante. En azul la entrada, que nunca se mueve; en naranja la
respuesta al impulso reflejada y corrida, que avanza un lugar por panel. En verde, las
posiciones donde las dos coinciden, con su producto abajo, y a la derecha la suma, que es
la salida en ese instante.*

Leé la figura dos de arriba hacia abajo y vas a ver el mecanismo entero: **el azul está
quieto y el naranja desfila por encima.** Al principio apenas se tocan en una muestra, en
el medio se tocan en dos, y al final vuelven a tocarse en una sola antes de separarse del
todo. Esos cuatro números, uno, tres, cinco, tres, son los mismos que dio la tabla de
productos. Tienen que serlo: es la misma cuenta, ordenada de otra manera.

**Cuándo deja de haber salida.** Cuando las dos señales dejan de superponerse, todos los
productos son cero y la salida es cero. Eso es exactamente lo mismo que el rango vacío que
vimos al hablar de los límites, pero visto en el dibujo en lugar de en la desigualdad.

Y acá hay una diferencia con el caso continuo que te va a aliviar. En tiempo continuo la
convolución gráfica te obligaba a partir en regiones y resolver **una integral por región**.
Acá no: cada $n$ es una cuenta cerrada de sumas y productos. Es más tedioso, sí, pero no
podés errarle a un límite de integración porque no hay integrales. La estructura del dibujo
es la misma que ya practicaste.

**Un último recordatorio que ahorra trabajo:** como la convolución conmuta, podés reflejar
la que te convenga. Reflejá siempre la más corta. En este ejemplo reflejé la $h$, que tiene
dos muestras, y no la $x$, que tiene tres.

### Cuál usar

| Si el caso es… | usá… |
|---|---|
| alguna señal tiene fórmula y querés expresión cerrada | el método A, sustitución directa |
| las dos son cortas y de soporte finito | el método B, la tabla |
| te piden explícitamente el método gráfico o un dibujo | el método C |
| todo está escrito como suma de deltas | el atajo que viene ahora |

## 4. El atajo de las deltas

Esta es la herramienta que resuelve los ejercicios tipo parcial en tres renglones. Si tengo
que apostar a qué forma va a tener el ejercicio de convolución, apuesto a esta.

Todo sale de una sola propiedad.

**Fórmula 2.6, el atajo de las deltas.**

$$x[n] * \delta[n-k] = x[n-k]$${voz: equis de ene convolucionado con delta de ene menos ka, igual a equis de ene menos ka}

En palabras: **convolucionar con una delta corrida es, simplemente, correr la señal.** La
delta no deforma nada, solo mueve.

Prestá atención a lo que hizo la $k$, porque es toda la fórmula. A la izquierda, la $k$
está adentro de la delta. A la derecha, la misma $k$ está adentro de la señal. O sea que
el corrimiento **se mudó de la delta a la señal**, con el mismo signo y el mismo número.
Nada más que eso.

Y si $k$ vale cero, queda que convolucionar con $\delta[n]$ te devuelve la misma señal. O
sea que **la delta es el elemento neutro de la convolución**, lo que el uno es a la
multiplicación.

Como además la convolución es lineal, si las dos señales son sumas de deltas podés hacer
todos los cruces. La receta son cuatro pasos y conviene decírselos en voz alta mientras se
resuelve:

1. Cada par de deltas da **una** delta.
2. Las amplitudes se **multiplican**.
3. Los corrimientos se **suman**.
4. Al final se **agrupan** las que cayeron en el mismo índice.

Si $x$ tiene tres deltas y $h$ tiene dos, salen seis productos. Conviene tabla, porque si
los hacés de memoria te olvidás uno.

### El chequeo de un renglón

Este es regalado y conviene hacerlo siempre: **la suma de las amplitudes de la salida tiene
que dar el producto de las sumas de amplitudes de las dos entradas.**

**Fórmula 2.7, el chequeo de las sumas.**

$$\sum_n y[n] = \Big(\sum_n x[n]\Big)\Big(\sum_n h[n]\Big)$${voz: sumatoria sobre ene de «i griega de ene», igual a sumatoria sobre ene de «equis de ene», por sumatoria sobre ene de «hache de ene»}

Sumás los coeficientes de $x$, sumás los de $h$, multiplicás, y eso tiene que coincidir con
la suma de los coeficientes del resultado. Si no coincide, perdiste un término o te
equivocaste en una amplitud.

## 5. El ejercicio del recuperatorio, rehecho bien

Vamos con un caso real, porque hay una hoja de un recuperatorio viejo, el archivo
`ejercicio4-rec2.jpg`, que **está resuelta mal**, y el error es exactamente el que venimos
anunciando.

El enunciado da

$$x[n] = \delta[n] + 2\delta[n-1] - \delta[n-3]$${voz: equis de ene, igual a delta de ene, más dos por delta de ene menos uno, menos delta de ene menos tres}
$$h[n] = 2\delta[n+1] + 2\delta[n-1]$${voz: hache de ene, igual a dos por delta de ene más uno, más dos por delta de ene menos uno}

y pide la convolución de $x[n+2]$ con $h[n]$.

La hoja plantea la suma arrancando en $m$ igual a cero, descarta los índices negativos y
llega a un resultado con dos deltas. Y el problema es justo ese: $x[n+2]$ **tiene muestras
en índices negativos**, y arrancar en cero las borra.

### Paso uno, correr la entrada

$x[n+2]$ es la señal **adelantada** dos lugares, o sea movida hacia la izquierda:

$$x[n+2] = \delta[n+2] + 2\delta[n+1] - \delta[n-1]$${voz: equis de ene más dos, igual a delta de ene más dos, más dos por delta de ene más uno, menos delta de ene menos uno}

Pará un segundo en el control de signo, porque es el error más caro del capítulo. Al
reemplazar $n$ por $n+2$ dentro de $\delta[n-3]$, queda $\delta[n+2-3]$, que es
$\delta[n-1]$. Se corrió hacia la izquierda. La regla: **sumar adentro adelanta, restar
adentro atrasa.** Es contraintuitivo, así que hacé la cuenta y no el reflejo.

**Ahora, cómo se lee dónde vive cada delta.** Esto es lo que hay que tener automatizado,
porque es la traducción entre la fórmula y el dibujo.

Una delta **vale cero en todos lados menos en un punto**: aquel donde lo que tiene adentro
del corchete da cero. Nada más que eso. Así que, para saber dónde está parada, **igualás el
corchete a cero y despejás $n$.**

Hagámoslo con los tres términos, uno por uno.

El primero es $\delta[n+2]$. Se apaga salvo que $n+2$ valga cero, o sea cuando $n = -2$.
Y como no tiene ningún número adelante multiplicando, su amplitud es uno. Primera muestra:
**amplitud uno en el índice menos dos.**

El segundo es $2\delta[n+1]$. Se apaga salvo que $n+1$ valga cero, o sea cuando $n = -1$.
El dos de adelante es la amplitud. Segunda muestra: **amplitud dos en el índice menos
uno.**

El tercero es $-\delta[n-1]$. Se apaga salvo que $n-1$ valga cero, o sea cuando $n = 1$.
Y el signo menos **no mueve nada de lugar**: es parte de la amplitud, no de la posición.
Tercera muestra: **amplitud menos uno en el índice uno.**

Todo junto:

| El término… | se apaga salvo que… | o sea que vive en… | con amplitud… |
|---|---|---|---|
| $\delta[n+2]$ | $n+2 = 0$ | $n = -2$ | $1$ |
| $2\delta[n+1]$ | $n+1 = 0$ | $n = -1$ | $2$ |
| $-\delta[n-1]$ | $n-1 = 0$ | $n = 1$ | $-1$ |

**La regla corta, para no despejar cada vez:** el índice donde vive la delta es **el número
de adentro con el signo cambiado**. Si adentro dice más dos, vive en menos dos. Si adentro
dice menos uno, vive en más uno. Suena raro la primera vez, pero es la misma cuenta de
recién hecha de memoria.

**Y el chequeo que confirma que no te equivocaste.** La $x$ original vivía en cero, uno y
tres. Adelantarla dos lugares tiene que correr **cada una de las tres** dos lugares hacia
la izquierda: cero menos dos da menos dos, uno menos dos da menos uno, y tres menos dos da
uno. Menos dos, menos uno y uno: **exactamente los tres índices que nos dieron.** Y las
amplitudes no cambian, porque desplazar no toca la altura, solo el lugar. Si el corrimiento
te diera distinto para alguna de las tres, ahí tenés el error.

### Paso dos, mirar bien a $h$

$h[n]$ tiene amplitud dos en el índice menos uno, y amplitud dos en el más uno.

Fijate: **$h$ no es causal**, tiene una muestra en un índice negativo. Es un motivo más,
independiente del anterior, para no escribir la suma arrancando en cero. Dos señales no
causales en el mismo ejercicio; la hoja original las ignoró a las dos.

### Paso tres, los seis productos

**Primero, por qué son seis y por qué hay que hacerlos todos.**

La entrada es una suma de tres deltas y la respuesta al impulso es una suma de dos. Y la
convolución **se distribuye sobre la suma**, igual que la multiplicación común: así como
multiplicar un paréntesis de tres términos por uno de dos te obliga a hacer las seis
combinaciones, acá también. Tres por dos, seis productos. No se puede saltear ninguno,
porque cada uno aporta a la salida.

Es, otra vez, la misma estructura de la tabla de productos del método B. La diferencia es
que ahora las muestras están escritas como deltas en vez de dibujadas.

**Segundo, la regla de cada producto.** Todo se apoya en una sola identidad, que es la
fórmula 2.6 con una amplitud de cada lado.

**Fórmula 2.8, el producto de dos deltas con amplitud.**

$$A\,\delta[n-k] \;*\; B\,\delta[n-l] \;=\; AB\,\delta[n-(k+l)]$${voz: a mayúscula por delta de ene menos ka, convolucionado con be mayúscula por delta de ene menos ele, igual a a mayúscula por be mayúscula, por delta de ene menos «ka más ele»}

Acá entran dos letras nuevas: $A${voz: a mayúscula} y $B${voz: be mayúscula} son las amplitudes, los números que multiplican a
cada delta, y $l$ es el corrimiento de la segunda, igual que $k$ era el de la primera.

Que en castellano es: **las amplitudes se multiplican y las posiciones se suman.** Y las
dos partes tienen su razón. Las amplitudes se multiplican porque son constantes y salen
afuera de la suma, que es linealidad pura. Y las posiciones se suman porque convolucionar
con una delta corrida $k$ lugares **es** correr la señal $k$ lugares: si la otra ya estaba
parada en $l$, termina en $k + l$.

**Tercero, el cuidado con los signos.** Sumar las posiciones quiere decir sumarlas **con
su signo**, no sumarlas en valor absoluto. Hagamos dos filas despacio para que se vea.

La delta de $x$ que está en menos dos con amplitud uno, contra la de $h$ que está en menos
uno con amplitud dos. Posición: $(-2) + (-1) = -3$. Amplitud: uno por dos, dos. Resultado:
amplitud dos en el índice menos tres.

Y una donde el signo muerde: la delta de $x$ que está en más uno con amplitud **menos uno**,
contra la de $h$ que está en menos uno con amplitud dos. Posición: $(+1) + (-1) = 0$, o sea
**cae justo en el origen**. Amplitud: $(-1)\cdot 2 = -2$. Resultado: amplitud menos dos en
el cero.

Las seis, ordenadas para no perder ninguna:

| Si tomo la delta de $x$ en… | y la de $h$ en… | el resultado cae en… con amplitud… |
|---|---|---|
| $-2$, amplitud 1 | $-1$, amplitud 2 | $-3$, amplitud 2 |
| $-2$, amplitud 1 | $+1$, amplitud 2 | $-1$, amplitud 2 |
| $-1$, amplitud 2 | $-1$, amplitud 2 | $-2$, amplitud 4 |
| $-1$, amplitud 2 | $+1$, amplitud 2 | $0$, amplitud 4 |
| $+1$, amplitud $-1$ | $-1$, amplitud 2 | $0$, amplitud $-2$ |
| $+1$, amplitud $-1$ | $+1$, amplitud 2 | $2$, amplitud $-2$ |

El orden es el que ves: fijás la primera delta de $x$ y la pasás por las dos de $h$, después
la segunda, después la tercera. Hecho así, llegás a seis filas sin pensar. **Si te quedan
cinco, perdiste una.**

### Paso cuatro, agrupar

**Por qué hay que agrupar.** Los seis productos son seis deltas sueltas, y varias pueden
haber caído en el mismo índice. Dos deltas en el mismo índice **son la misma muestra**, así
que sus amplitudes se suman. Dos deltas en índices distintos no se pueden juntar de ninguna
manera: son muestras independientes, en instantes distintos.

Así que lo único que hay que hacer es barrer los índices de la columna derecha y sumar lo
que coincida:

| En el índice… | caen ahí… | y el total es… |
|---|---|---|
| $-3$ | un producto solo, de amplitud 2 | $2$ |
| $-2$ | un producto solo, de amplitud 4 | $4$ |
| $-1$ | un producto solo, de amplitud 2 | $2$ |
| $0$ | **dos** productos, de 4 y de $-2$ | $4 + (-2) = 2$ |
| $1$ | cero productos | $0$ |
| $2$ | un producto solo, de amplitud $-2$ | $-2$ |

Dos cosas para mirar de esa tabla. El **único** índice que se repite es el cero, y ahí la
suma es cuatro menos dos, igual a dos. Y en el índice uno **no cayó nada**: la salida tiene
un agujero en el medio. Eso es perfectamente normal y no es un error; simplemente ningún
par de deltas sumaba uno.

**Y ahora, volver a escribirlo como deltas.** Acá reaparece el mismo cambio de signo del
paso uno, así que no lo hagas de memoria. Una muestra de amplitud $A${voz: a mayúscula} parada en el índice
$k$ se escribe $A\,\delta[n-k]${voz: a mayúscula por delta de ene menos ka}: el índice entra **restando**. Entonces el de menos tres se
escribe con un más tres adentro.

| La muestra en el índice… | se escribe… |
|---|---|
| $-3$, amplitud 2 | $2\delta[n+3]$ |
| $0$, amplitud 2 | $2\delta[n]$ |
| $2$, amplitud $-2$ | $-2\delta[n-2]$ |

Juntando las cinco que sobrevivieron, de izquierda a derecha:

$$y[n] = 2\delta[n+3] + 4\delta[n+2] + 2\delta[n+1] + 2\delta[n] - 2\delta[n-2]$${voz: i griega de ene, igual a dos por delta de ene más tres, más cuatro por delta de ene más dos, más dos por delta de ene más uno, más dos por delta de ene, menos dos por delta de ene menos dos}

Fijate que **no hay término con $\delta[n-1]$**, que sería el del índice uno: ese es el
agujero del que hablábamos.

```grafico
tipo: barras
titulo: Salida correcta del ejercicio del recuperatorio

n, Salida
-3, 2
-2, 4
-1, 2
0, 2
1, 0
2, -2
```

### Los chequeos, que acá son lo más instructivo

**Rango.** $x[n+2]$ vive entre menos dos y uno. $h$ vive entre menos uno y uno. Entonces la
salida tiene que vivir entre menos tres y dos. Y así es.

**Suma de amplitudes.** La de $x[n+2]$ es uno más dos menos uno, igual a dos. La de $h$ es
dos más dos, igual a cuatro. El producto es ocho. Y la suma de las amplitudes del
resultado: dos más cuatro más dos más dos menos dos, igual a ocho. Cierra.

**Y ahora lo bueno: qué le pasó a la hoja mal.** Su resultado son exactamente los dos
productos que salen de la **única** muestra de $x[n+2]$ con índice mayor o igual que cero.
Los otros cuatro se perdieron con el límite inferior. Y su suma de amplitudes da menos
cuatro, que no es ocho. **El chequeo de un renglón lo habría cazado en el acto.** Por eso
insisto tanto con hacerlo.

## 6. Los errores que más se cobran

- Arrancar la suma en cero sin mirar el soporte. Es **el** error. Los límites se deducen intersecando soportes.
- Confundir el sentido del corrimiento. Sumar adentro adelanta, restar adentro atrasa.
- Reflejar la señal equivocada, o peor, reflejar las dos. Reflejá una sola, la más corta.
- Olvidar agrupar las deltas que cayeron en el mismo índice.
- Olvidar el $u[n]$, o el rango de validez, en el resultado cerrado.
- Suponer que $h$ es causal. No siempre lo es, y el ejercicio que acabamos de hacer es el ejemplo.
- Usar la convolución cuando hay condiciones iniciales no nulas. La convolución da la respuesta de estado cero y nada más.
- Cambiarle el signo a la suma al dar vuelta los límites. Eso se hace con integrales, no con sumas.

## 7. Lo que hay que llevarse

Cinco cosas.

Primero: $h[n]$ es el eco del sistema ante un solo golpe, con el sistema en reposo. Por eso
siempre es respuesta de estado cero.

Segundo, y es el corazón del punto: los límites de la sumatoria se **deducen** intersecando
los soportes, y eso es la fórmula 2.5. De ahí sale el $u[n]$ del resultado.

Tercero: la convolución con deltas es multiplicar polinomios, y eso es la fórmula 2.8. Las
amplitudes se multiplican y los corrimientos se suman.

Cuarto: hay dos chequeos gratis y hay que hacer los dos. El de rango, donde los índices
extremos se suman. Y el de la suma de amplitudes, que es la fórmula 2.7, donde el total de
la salida es el producto de los totales.

Y quinto: si hay condiciones iniciales, la convolución sola no alcanza. Falta la respuesta
de entrada cero, que es el punto 3.

Y ahora, la autoevaluación, que está acá abajo: son cinco ejercicios, y el tercero y el
quinto son los más parecidos a lo que puede caer.

## Autoevaluación

Primero van las cinco preguntas y después, en otra sección, las respuestas. Pausá después
de cada pregunta y resolvela en papel antes de seguir.

### Las preguntas

1. ¿Por qué, en un sistema invariante en el tiempo, la respuesta $h[n, m]$ se reduce a
   $h[n-m]$?
2. La entrada es $x[n] = u[n] - u[n-3]$ y la respuesta al impulso es
   $h[n] = \delta[n] + \delta[n-1]$. Hallá la salida por tabla de productos y verificá el
   rango.
3. La respuesta al impulso es $h[n] = (0.5)^n u[n]$ y la entrada es $x[n] = u[n]$.
   Planteá la suma, justificá los límites y hallá la expresión cerrada.
4. ¿Qué hipótesis hace falta para que la suma de convolución vaya desde menos infinito
   hasta $n$? ¿Y cuál para que vaya desde cero hasta $n$? ¿Son la misma?
5. La entrada es $x[n] = 3\delta[n+1] - \delta[n-2]$ y la respuesta al impulso es
   $h[n] = \delta[n-1] + 2\delta[n-2]$. Hallá la convolución y controlala con la suma de
   amplitudes.

### Las respuestas

**Respuesta uno.** Porque la respuesta no depende de cuándo se aplicó el impulso, sino de
cuánto tiempo pasó desde entonces. Si el impulso entró en la muestra $m$ y mirás la salida
en la muestra $n$, lo único que importa es la diferencia $n - m$. Los dos índices se juntan
en uno.

**Respuesta dos.** Primero, ojo con la entrada: $u[n] - u[n-3]$ vale uno en las muestras
cero, uno y dos, y nada más. No llega a la tres. La respuesta al impulso vale uno en las
muestras cero y uno.

La tabla tiene tres filas, una por muestra de la entrada, y dos columnas, una por muestra
de la respuesta al impulso. Como todo vale uno, los seis productos valen uno. Sumando por
antidiagonales queda:

$$y[n] = \delta[n] + 2\delta[n-1] + 2\delta[n-2] + \delta[n-3]$${voz: i griega de ene, igual a delta de ene, más dos por delta de ene menos uno, más dos por delta de ene menos dos, más delta de ene menos tres}

Dos chequeos. El rango va de cero a tres, que son cuatro muestras, y tres más dos menos uno
da cuatro. Y la suma: la entrada suma tres, la respuesta al impulso suma dos, y tres por dos
es seis, igual que uno más dos más dos más uno.

**Respuesta tres.** Los límites salen de los dos escalones. De $u[m]$ sale que $m$ es mayor
o igual que cero; de $u[n-m]$ sale que $m$ es menor o igual que $n$. Entonces la suma va de
cero a $n$:

$$y_{zs}[n] = \sum_{m=0}^{n} (0.5)^{n-m} = (0.5)^n \sum_{m=0}^{n} 2^{m}$${voz: i griega sub zeta ese de ene, igual a sumatoria desde eme igual a cero hasta ene de «cero coma cinco elevado a ene menos eme», igual a cero coma cinco a la ene, por sumatoria desde eme igual a cero hasta ene de «dos a la eme»}

La segunda suma es geométrica de razón dos:

$$\sum_{m=0}^{n} 2^{m} = 2^{n+1} - 1$${voz: sumatoria desde eme igual a cero hasta ene de «dos a la eme», igual a dos elevado a ene más uno, menos uno}

Multiplicando por $(0.5)^n$, el $2^{n+1}$ se convierte en dos y el menos uno en
$(0.5)^n$:

$$y_{zs}[n] = \left(2 - (0.5)^n\right) u[n]$${voz: i griega sub zeta ese de ene, igual a «dos menos cero coma cinco a la ene» por u de ene}

Chequeos: en la muestra cero da dos menos uno, uno, que es el único término de la suma. En
la muestra uno da dos menos 0.5, o sea 1.5. Y cuando $n$ crece tiende a dos, que es uno
sobre uno menos 0.5: la ganancia de continua.

**Respuesta cuatro.** Que la suma termine en $n$ sale de la causalidad del sistema: no
responde antes de que llegue la entrada. Que además arranque en cero agrega otra cosa: que
la entrada empiece en la muestra cero. No son la misma hipótesis. La primera es del sistema
y la segunda es de la señal, y pueden pasar por separado.

**Respuesta cinco.** La entrada tiene un tres en la posición menos uno y un menos uno en la
posición dos. La respuesta al impulso tiene un uno en la posición uno y un dos en la
posición dos. Con el atajo de las deltas, todos contra todos, las posiciones se suman y las
amplitudes se multiplican:

| Posición… | amplitud… |
|---|---|
| menos uno más uno, o sea cero | tres por uno, tres |
| menos uno más dos, o sea uno | tres por dos, seis |
| dos más uno, o sea tres | menos uno por uno, menos uno |
| dos más dos, o sea cuatro | menos uno por dos, menos dos |

$$y[n] = 3\delta[n] + 6\delta[n-1] - \delta[n-3] - 2\delta[n-4]$${voz: i griega de ene, igual a tres por delta de ene, más seis por delta de ene menos uno, menos delta de ene menos tres, menos dos por delta de ene menos cuatro}

El control: la entrada suma dos, la respuesta al impulso suma tres, y el producto es seis.
La salida suma tres más seis menos uno menos dos, que también da seis. Y el rango esperado
va de cero a cuatro, que es lo que dio.
