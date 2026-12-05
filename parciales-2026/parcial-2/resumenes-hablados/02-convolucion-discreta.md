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

Cuando termines, abrí el archivo equivalente en la carpeta de teoría y hacé la autoevaluación: son
cinco ejercicios con respuesta, y el tercero y el quinto son los más parecidos a lo que
puede caer.
