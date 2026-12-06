# Punto 2 hablado — Respuesta al impulso y convolución

> Versión para escuchar del archivo equivalente en la carpeta de teoría. Las fórmulas están en
> KaTeX porque el lector las pronuncia: podés seguirlo sin mirar la pantalla.

## Antes de arrancar

Sección 5.4 de Mata Hernández, páginas 180 a 187. Es **práctica**, y es el punto más
pesado del capítulo 5. Es el hermano discreto de la convolución gráfica que ya te cayó en
el Parcial 1, así que buena parte ya la sabés.

Te aviso de entrada dónde está el peligro, porque es uno solo y es grande: **los límites
de la sumatoria**. No se escriben de memoria, se deducen. Ahí se pierde el ejercicio, y de
hecho ahí lo perdió la hoja del recuperatorio viejo que vamos a rehacer al final.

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

El libro arranca del caso más general, la ecuación 5.15:

$$H\{\delta[n-m]\} = h[n,m]$$

Se lee así: $h[n,m]$ es la salida en el instante $n$ cuando el impulso se aplicó en el
instante $m$. Dos índices, porque en general el sistema podría responder distinto según
cuándo lo golpeás.

Volvé a la iglesia. ¿El eco de un aplauso a las tres de la tarde es distinto del de un
aplauso a las cinco? No, si la iglesia no cambió. Lo único que importa es **cuánto tiempo
pasó desde el aplauso**. Eso es la invariancia en el tiempo, y es lo que hace colapsar los
dos índices en uno solo: $h[n,m]$ se convierte en $h[n-m]$.

Y ahí aparece la suma de convolución, la ecuación 5.19, que es la fórmula del punto:

$$y_{zs}[n] = \sum_{m=-\infty}^{\infty} x[m]\,h[n-m]$$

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

$$y[1] = x[0]\,h[1] + x[1]\,h[0]$$

El primer término es el golpe de tamaño dos, escuchado un instante después, cuando su eco
ya bajó a la mitad. El segundo es el golpe de tamaño tres, escuchado en el mismo instante
en que llegó. Con los números:

$$y[1] = 2 \cdot 0.5 + 3 \cdot 1 = 4$$

Cuatro, igual que en la tabla.

Fijate en algo que te va a servir siempre: en cada término, **los dos índices suman $n$**.
Cero más uno da uno, uno más cero da uno. Eso pasa porque $m$ más $n - m$ da $n$. Es un
chequeo rapidísimo para ver si escribiste bien un término.

**Y por qué la $y$ lleva el subíndice $zs$.** Porque todo esto supone que la caja estaba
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

| La ecuación… | tiene límites… | y supone que el sistema… |
|---|---|---|
| 5.17 | de menos infinito a infinito | es lineal, nada más |
| 5.18 | de menos infinito hasta $n$ | es lineal y **causal** |
| 5.19 | de menos infinito a infinito | es lineal e **invariante** |
| 5.22 | de cero hasta $n$ | es lineal, invariante, causal, y además la entrada arranca en cero |

Fijate en una distinción fina que vale puntos. El límite superior $m$ menor o igual que $n$
sale de la **causalidad del sistema**: no puede responder antes de que lo golpees. El
límite inferior $m$ mayor o igual que cero sale de que **la entrada arranca en cero**. Son
dos cosas distintas, de dos orígenes distintos, y hay que poder decir cuál es cuál.

### La convolución conmuta

$$y_{zs}[n] = x[n] * h[n] = h[n] * x[n]$$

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

### Un ejemplo concreto

Tomemos $x[n] = u[n]$ y $h[n] = a^n u[n]$.

De $x[m] = u[m]$ sale que $m$ es mayor o igual que cero.

De $h[n-m]$, que lleva $u[n-m]$, sale que $n-m$ es mayor o igual que cero, o sea que $m$ es
menor o igual que $n$.

La intersección es $0 \le m \le n$. Y si $n$ es negativo, ese rango es **vacío**: no hay
ningún entero que sea a la vez mayor o igual que cero y menor o igual que un número
negativo. Entonces la salida vale cero para $n$ negativo.

Y de ahí, y solo de ahí, sale el $u[n]$ del resultado final. **No se agrega al final porque
sí: se deduce.** Si lo escribís sin justificarlo, estás regalando el punto que el ejercicio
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

$$y_{zs}[n] = \sum_{m=-\infty}^{\infty} m\,u[m]\,u[n-m] = \sum_{m=0}^{n} m$$

Los límites salieron de lo de siempre: $u[m]$ da $m$ mayor o igual que cero, $u[n-m]$ da
$m$ menor o igual que $n$. Y el uno de $h$ no aporta factor, porque el escalón vale uno en
todo su soporte.

Los primeros valores son cero, uno, tres, seis, diez. Si te suena, es porque son los
**números triangulares**: uno, uno más dos, uno más dos más tres. La fórmula es conocida:

$$y_{zs}[n] = \frac{n(n+1)}{2}\,u[n]$$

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
toda la vida.** Armás una tabla con una señal en las filas y la otra en las columnas,
llenás los productos, y cada antidiagonal, o sea cada grupo de casillas cuyos índices suman
lo mismo, es una muestra de la salida.

Es literalmente la cuenta que hacías en la secundaria para multiplicar números de varias
cifras, pero sin llevarte nada.

Probemos con $x = 1, 2, 3$ arrancando en cero, y $h = 1, 1$ arrancando en cero.

| En la fila de… | la columna de $h[0]=1$ da… | y la de $h[1]=1$ da… |
|---|---|---|
| $x[0]=1$ | 1 | 1 |
| $x[1]=2$ | 2 | 2 |
| $x[2]=3$ | 3 | 3 |

Ahora las antidiagonales. La salida en cero es uno. En uno es uno más dos, tres. En dos es
dos más tres, cinco. En tres es tres.

Chequeo de rango: va de cero más cero hasta dos más uno, o sea de cero a tres. Cuatro
muestras, y tres más dos menos uno da cuatro. Cierra.

### Método C, el gráfico

Es el del Ejemplo 5.5, y son cuatro operaciones que el libro nombra textualmente:
**reflejar, desplazar, multiplicar y sumar**. Reflejás una señal, la corrés $n$ lugares,
multiplicás muestra a muestra contra la otra, sumás todos los productos, y eso es la salida
en ese $n$. Después repetís para el $n$ siguiente.

Y acá hay una diferencia con el caso continuo que te va a aliviar. En tiempo continuo la
convolución gráfica te obligaba a partir en regiones y resolver **una integral por región**.
Acá no: cada $n$ es una cuenta cerrada de sumas y productos. Es más tedioso, sí, pero no
podés errarle a un límite de integración porque no hay integrales. La estructura del dibujo
es la misma que ya practicaste.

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

Todo sale de una sola propiedad:

$$x[n] * \delta[n-k] = x[n-k]$$

En palabras: **convolucionar con una delta corrida es, simplemente, correr la señal.** La
delta no deforma nada, solo mueve.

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

$$\sum_n y[n] = \Big(\sum_n x[n]\Big)\Big(\sum_n h[n]\Big)$$

Sumás los coeficientes de $x$, sumás los de $h$, multiplicás, y eso tiene que coincidir con
la suma de los coeficientes del resultado. Si no coincide, perdiste un término o te
equivocaste en una amplitud.

## 5. El ejercicio del recuperatorio, rehecho bien

Vamos con un caso real, porque hay una hoja de un recuperatorio viejo, el archivo
`ejercicio4-rec2.jpg`, que **está resuelta mal**, y el error es exactamente el que venimos
anunciando.

El enunciado da

$$x[n] = \delta[n] + 2\delta[n-1] - \delta[n-3]$$
$$h[n] = 2\delta[n+1] + 2\delta[n-1]$$

y pide la convolución de $x[n+2]$ con $h[n]$.

La hoja plantea la suma arrancando en $m$ igual a cero, descarta los índices negativos y
llega a un resultado con dos deltas. Y el problema es justo ese: $x[n+2]$ **tiene muestras
en índices negativos**, y arrancar en cero las borra.

### Paso uno, correr la entrada

$x[n+2]$ es la señal **adelantada** dos lugares, o sea movida hacia la izquierda:

$$x[n+2] = \delta[n+2] + 2\delta[n+1] - \delta[n-1]$$

Pará un segundo en el control de signo, porque es el error más caro del capítulo. Al
reemplazar $n$ por $n+2$ dentro de $\delta[n-3]$, queda $\delta[n+2-3]$, que es
$\delta[n-1]$. Se corrió hacia la izquierda. La regla: **sumar adentro adelanta, restar
adentro atrasa.** Es contraintuitivo, así que hacé la cuenta y no el reflejo.

Entonces $x[n+2]$ vale uno en el índice menos dos, vale dos en el menos uno, y vale menos
uno en el uno.

### Paso dos, mirar bien a $h$

$h[n]$ tiene amplitud dos en el índice menos uno, y amplitud dos en el más uno.

Fijate: **$h$ no es causal**, tiene una muestra en un índice negativo. Es un motivo más,
independiente del anterior, para no escribir la suma arrancando en cero. Dos señales no
causales en el mismo ejercicio; la hoja original las ignoró a las dos.

### Paso tres, los seis productos

Tres deltas por dos deltas son seis productos. Amplitudes se multiplican, posiciones se
suman.

| Si tomo la delta de $x$ en… | y la de $h$ en… | el resultado cae en… con amplitud… |
|---|---|---|
| $-2$, amplitud 1 | $-1$, amplitud 2 | $-3$, amplitud 2 |
| $-2$, amplitud 1 | $+1$, amplitud 2 | $-1$, amplitud 2 |
| $-1$, amplitud 2 | $-1$, amplitud 2 | $-2$, amplitud 4 |
| $-1$, amplitud 2 | $+1$, amplitud 2 | $0$, amplitud 4 |
| $+1$, amplitud $-1$ | $-1$, amplitud 2 | $0$, amplitud $-2$ |
| $+1$, amplitud $-1$ | $+1$, amplitud 2 | $2$, amplitud $-2$ |

### Paso cuatro, agrupar

El único índice que se repite es el cero, con cuatro y con menos dos. Cuatro menos dos es
dos.

$$y[n] = 2\delta[n+3] + 4\delta[n+2] + 2\delta[n+1] + 2\delta[n] - 2\delta[n-2]$$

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
los soportes. De ahí sale el $u[n]$ del resultado.

Tercero: la convolución con deltas es multiplicar polinomios. Las amplitudes se multiplican
y los corrimientos se suman.

Cuarto: hay dos chequeos gratis y hay que hacer los dos. El de rango, donde los índices
extremos se suman. Y el de la suma de amplitudes, donde el total de la salida es el
producto de los totales.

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

$$y[n] = \delta[n] + 2\delta[n-1] + 2\delta[n-2] + \delta[n-3]$$

Dos chequeos. El rango va de cero a tres, que son cuatro muestras, y tres más dos menos uno
da cuatro. Y la suma: la entrada suma tres, la respuesta al impulso suma dos, y tres por dos
es seis, igual que uno más dos más dos más uno.

**Respuesta tres.** Los límites salen de los dos escalones. De $u[m]$ sale que $m$ es mayor
o igual que cero; de $u[n-m]$ sale que $m$ es menor o igual que $n$. Entonces la suma va de
cero a $n$:

$$y_{zs}[n] = \sum_{m=0}^{n} (0.5)^{n-m} = (0.5)^n \sum_{m=0}^{n} 2^{m}$$

La segunda suma es geométrica de razón dos:

$$\sum_{m=0}^{n} 2^{m} = 2^{n+1} - 1$$

Multiplicando por $(0.5)^n$, el $2^{n+1}$ se convierte en dos y el menos uno en
$(0.5)^n$:

$$y_{zs}[n] = \left(2 - (0.5)^n\right) u[n]$$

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

$$y[n] = 3\delta[n] + 6\delta[n-1] - \delta[n-3] - 2\delta[n-4]$$

El control: la entrada suma dos, la respuesta al impulso suma tres, y el producto es seis.
La salida suma tres más seis menos uno menos dos, que también da seis. Y el rango esperado
va de cero a cuatro, que es lo que dio.
