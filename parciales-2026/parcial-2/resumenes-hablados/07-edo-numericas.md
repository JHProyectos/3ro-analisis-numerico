# EDO numéricas habladas — Euler, Heun, punto medio y Runge-Kutta

> Apunte para escuchar. Las fórmulas están en KaTeX
> porque el lector las pronuncia.

## Antes de arrancar

Empecemos por lo más importante: **esto cayó en el parcial y no estaba en el alcance
escrito.**

El pizarrón decía "Chapra, capítulo 9". Los métodos para resolver ecuaciones diferenciales
son la **Parte 7**, capítulos 25 y 26. Y el ejercicio cuatro, punto c, los pidió igual.

Así que para el recuperatorio: esto entra, y entra **como teoría**. Preguntas cortas a
desarrollar, de media carilla, igual que el resto de Chapra. No te van a pedir que hagas
veinte pasos de Runge-Kutta a mano. Te van a pedir que **expliques**.

Vamos a construirlo de abajo para arriba, porque los cuatro métodos son el mismo método con
una sola cosa distinta.

**Cómo están numeradas las fórmulas acá.** Las que armamos nosotros llevan número y se
llaman **fórmula**: fórmula 7.1, fórmula 7.2, y así, donde el siete es el número de este
apunte. Cuando cite al libro voy a decir **Chapra** y el capítulo o el ejemplo. Entonces
podés pedirme "explicame la fórmula 7.5" sin ambigüedad.

## 1. El problema, y la única idea que hay que entender

Tenés una ecuación diferencial de primer orden con una condición inicial. Es la **fórmula
7.1**:

$$\frac{dy}{dx} = f(x, y), \qquad y(x_0) = y_0$${voz: la derivada de i griega respecto de equis, igual a efe de equis coma i griega, con i griega de equis sub cero igual a i griega sub cero}

Y fijate qué información te da eso. **No te dice cuánto vale la función. Te dice cuánto
vale su pendiente en cada punto.** Más la posición de arranque.

Es exactamente la situación de alguien manejando de noche con la radio puesta. No ves el
mapa, pero sabés dónde arrancaste y en cada instante sabés a qué velocidad y en qué
dirección vas. Con eso, ¿podés reconstruir el recorrido? Sí: avanzás un ratito en la
dirección que tenés, mirás de nuevo, avanzás otro ratito.

Eso es **todo** lo que hacen estos métodos. No buscan la fórmula de la solución: calculan
sus **valores en una grilla de puntos**, separados por un **tamaño de paso** que se llama
$h$.

Y todos, absolutamente todos los del capítulo 25, tienen la misma forma. Es la **fórmula
7.2**, y es la que hay que tener tatuada:

$$y_{i+1} = y_i + \phi h$${voz: i griega sub i más uno, igual a i griega sub i, más fi por hache}

Que en palabras es: **valor nuevo igual a valor viejo, más pendiente por tamaño de paso.**

**Qué es cada símbolo ahí**, porque todo el apunte usa estos cuatro y nada más:

| El símbolo… | es… | y te lo da… |
|---|---|---|
| $y_i$ | el valor que **ya tenés**, el del punto donde estás parado | el paso anterior, o la condición inicial |
| $y_{i+1}$ | el valor que **querés calcular**, el del punto siguiente | esta misma fórmula |
| $h$ | el **tamaño del paso**, la distancia entre un punto y el siguiente | vos, o el enunciado |
| $\phi$ | la **estimación de la pendiente** en ese intervalo | el método que elijas |

Y acá está la clave de todo el capítulo: **lo único que diferencia un método de otro es
cómo estima esa $\phi$.** Nada más. El resto de la fórmula 7.2 no se toca nunca. Si te
acordás de esto, el resto se deduce.

**Y ahora la misma idea con la $\phi$ escrita**, que es lo que vuelve concreta la frase de
arriba. Mirá cómo lo único que cambia de renglón a renglón es la última columna:

| El método… | estima la pendiente como… | o sea, con una $\phi$ que vale… |
|---|---|---|
| Euler | la pendiente **al principio** del intervalo | $k_1$ sola |
| Heun | el **promedio** entre la del principio y la del final | $(k_1 + k_2)/2$ |
| punto medio | la pendiente **en el centro** del intervalo | $k_2$ sola |
| Runge-Kutta de cuarto orden | un **promedio ponderado de cuatro** pendientes | $(k_1 + 2k_2 + 2k_3 + k_4)/6$ |

Donde cada $k$ es una pendiente evaluada en algún lugar del intervalo. **Los cuatro métodos
son la fórmula 7.2 con cuatro rellenos distintos.** No son cuatro ideas: es una idea con
cuatro recetas para el mismo hueco.

Fijate además que en todos los casos **los pesos suman uno**: en Heun, un medio más un
medio; en Runge-Kutta, uno más dos más dos más uno sobre seis. Tiene que ser así, porque
$\phi$ es un **promedio** de pendientes, y un promedio con pesos que no suman uno no sería
un promedio. Ese es un control gratis: si escribís unos pesos y no suman uno, están mal.

Y se llaman **métodos de un paso** porque para calcular el valor siguiente solo usan el
punto anterior. Guardá ese término, que vuelve al final.

Dos detalles de notación antes de seguir. Primero: Chapra usa $x$ como variable
independiente y la resolución del parcial usa $t$. Es lo mismo. Segundo: el subíndice $i$
**no es un número de armónica ni un desplazamiento**, como en los apuntes anteriores: acá
es simplemente **el número de punto de la grilla**. El punto cero es donde arrancás, el
punto uno está un paso más allá, y así.

## 2. Euler, el más simple de todos

### La fórmula

Tomás la pendiente en el punto donde estás parado y la usás para todo el intervalo. Es la
**fórmula 7.3**:

$$y_{i+1} = y_i + f(x_i, y_i)\,h$${voz: i griega sub i más uno, igual a i griega sub i, más efe de equis sub i coma i griega sub i, por hache}

Esto es la fórmula 7.2 con $\phi$ igual a $f$ evaluada en el punto donde estás. **La única
novedad respecto de la 7.2 es que se reemplazó la $\phi$ por algo concreto**, y de acá en
adelante todos los métodos hacen exactamente eso.

Y leé bien los dos argumentos de la $f$: son $x_i$ e $y_i$, los **dos del punto viejo**.
Ese es el rasgo que define a Euler y lo que lo distingue de todo lo que viene después: no
mira a ningún otro lado.

Gráficamente: trazás la **recta tangente** en el punto donde estás y caminás sobre ella una
distancia $h$. Nada más.

La analogía: es manejar mirando solo el volante en este instante y no tocarlo durante toda
la cuadra. Si la calle es recta, perfecto. Si dobla, te vas al cordón.

### Qué tan mal sale

Hagamos el ejemplo del libro para que veas la magnitud del problema.

La ecuación es un polinomio, la condición inicial es uno, y el paso es cero coma cinco.

**Primer paso.** La pendiente en cero vale ocho coma cinco. Entonces el valor estimado es
uno más ocho coma cinco por cero coma cinco, igual a **cinco coma veinticinco**. El valor
verdadero era **tres coma veintidós**. El error es del **sesenta y tres por ciento**.

**Segundo paso.** Ahora la pendiente vale uno coma veinticinco, y el nuevo valor da cinco
coma ochenta y siete. El verdadero era tres. El error subió al **noventa y seis por
ciento**.

¿Ves lo que pasó? El segundo paso partió de un valor que **ya estaba mal**. El error no
solo se repite: **se arrastra y se acumula**. Eso tiene nombre.

### Los dos tipos de error

Hay dos familias y conviene no mezclarlas.

El **error de truncamiento**, también llamado de discretización, sale de aproximar una
curva con una recta. Y tiene dos partes: el **local**, que es el que comete un solo paso
partiendo de un valor exacto, y el **propagado**, que es el que viene arrastrado de los
pasos anteriores. Los dos juntos dan el **error global**.

El **error de redondeo** es otra cosa: sale de trabajar con un número finito de cifras.

### El orden del método

Euler es la **serie de Taylor cortada en el primer término**. Lo que descarta son los
términos con $h$ al cuadrado y de ahí para arriba.

De eso salen los dos números que hay que saber: **el error local es del orden de $h$ al
cuadrado, y el error global es del orden de $h$.**

Y acá va una definición que te pueden preguntar directamente: **el orden de un método es el
exponente de $h$ en el error GLOBAL.** Entonces Euler es de **primer orden**, aunque su
error local tenga un cuadrado. No los confundas, es el error más típico del tema.

La consecuencia práctica, que es lo que importa: **si dividís el paso por dos, el error
global se divide por dos.** Nada más que por dos. Y el local por cuatro.

Dato lindo para el chequeo: Euler da el resultado **exacto** cuando la solución es una
**recta**. Tiene sentido, porque ahí la tangente y la curva son la misma cosa.

### Ventaja y limitación

La ventaja es que es simple de entender, simple de programar y sirve para una estimación
rápida.

La limitación, que es la que hay que saber decir, es que **supone que la pendiente del
principio vale para todo el intervalo**. Para bajar el error necesitás un paso chiquísimo
y, por lo tanto, muchísimos pasos. El libro muestra que en ese problema, ni siquiera con
cinco mil pasos baja del cero coma uno por ciento de error.

Y hay una segunda limitación, que te cuento en la sección de estabilidad: con un paso
grande, Euler puede **explotar**.

## 3. Heun, o cómo arreglar a Euler con sentido común

### La idea

El defecto de Euler es usar **una sola** pendiente, la del principio. ¿Y si usamos dos, la
del principio y la del final, y las promediamos?

La analogía: si querés saber a qué velocidad promedio hiciste un viaje, no mirás solo el
velocímetro al salir. Mirás al salir, mirás al llegar, y promediás. Mucho más razonable.

Pero hay un problema obvio: para calcular la pendiente **al final** necesitás saber el
valor al final, que es justamente lo que estás tratando de averiguar. Es circular.

La solución es elegante: **primero lo estimás con Euler, y después lo corregís.**

### Las dos fórmulas

El **predictor**, que es Euler común. Es la **fórmula 7.4**:

$$y^0_{i+1} = y_i + f(x_i, y_i)\,h$${voz: i griega sub i más uno con superíndice cero, igual a i griega sub i, más efe de equis sub i coma i griega sub i, por hache}

**Ojo con ese cero de arriba, sobre todo escuchando.** El lector lo pronuncia "elevado a
cero", pero **no es un exponente**: es un contador de iteración. Quiere decir "la versión
número cero de este valor", o sea el primer tanteo, el que todavía no corregiste. Si fuera
un exponente valdría uno siempre y la fórmula no tendría sentido. Cuando escuches "elevado
a cero" en este tramo, pensá "el valor predicho".

Y el **corrector**, que usa el promedio de las dos pendientes. Es la **fórmula 7.5**:

$$y_{i+1} = y_i + \frac{f(x_i, y_i) + f(x_{i+1}, y^0_{i+1})}{2}\,h$${voz: i griega sub i más uno, igual a i griega sub i, más «efe de equis sub i coma i griega sub i, más efe de equis sub i más uno coma i griega sub i más uno con superíndice cero», sobre dos, por hache}

**Leé los argumentos de las dos $f$, que ahí está todo.** La primera se evalúa en $x_i$ e
$y_i$: es la pendiente al principio, la misma de Euler, que ya la tenías calculada y no hay
que recalcular. La segunda se evalúa en $x_{i+1}$ y en el valor **predicho**: es la
pendiente al final, estimada con el tanteo del predictor. Y las dos se promedian, que es lo
que dice la barra del medio y el dos del denominador.

Dicho con la fórmula 7.2: esto es $\phi$ igual al promedio de dos pendientes. Nada más
cambió.

### Qué significa predictor-corrector

Esto te lo pueden preguntar con esas palabras exactas, así que tenelo armado.

El **predictor** da una primera estimación, grosera, del valor nuevo. El **corrector** la
usa para calcular la pendiente al final del intervalo y producir una estimación mejor.

Y como el valor nuevo aparece de los dos lados del corrector, **se puede iterar**: metés el
valor corregido otra vez a la derecha, y repetís hasta que el error relativo aproximado
baje de la tolerancia.

Pero ojo con una trampa: **iterar no te lleva al valor verdadero.** Converge a un valor que
todavía tiene error de truncamiento. Y peor: con pasos grandes, alguna iteración puede
incluso **empeorar** el resultado antes de estabilizarse. En el ejemplo del libro, la
primera iteración baja el error a uno coma tres por ciento, la segunda lo sube a tres por
ciento, y después de quince iteraciones converge en dos coma siete. Así que iterar no es
gratis ni es mágico.

### El ejemplo del libro, en cinco pasos

La ecuación tiene una exponencial y un término en $y$, la condición inicial es dos y el
paso es uno. El valor verdadero es seis coma diecinueve.

Pendiente al principio: **tres**.

Predictor, o sea Euler puro: dos más tres por uno, igual a **cinco**. Error del diecinueve
por ciento.

Pendiente al final, usando ese valor predicho: **seis coma cuarenta**.

Promedio de las dos: **cuatro coma setenta**.

Corrector: dos más cuatro coma setenta por uno, igual a **seis coma setenta**. Error de
ocho coma dos por ciento.

**Un solo paso y el error bajó dos veces y media.** Esa es la ganancia de Heun.

### El orden, y una conexión linda

Si la función depende solo de $x$, el corrector de Heun **es exactamente la regla del
trapecio** de integración. Promediar las alturas de los dos extremos: eso es un trapecio.

De ahí sale que el error local es del orden de $h$ al cubo y el global, de $h$ al cuadrado.
Es un método de **segundo orden**. Y es **exacto cuando la solución es una cuadrática**.

La consecuencia práctica: **dividir el paso por dos divide el error por cuatro**, no por
dos como en Euler.

El precio son **dos evaluaciones de la función por paso**, en vez de una.

## 4. Punto medio

Otra forma de arreglar a Euler, distinta. En vez de promediar los dos extremos, usá la
pendiente **en el centro** del intervalo.

Son tres movimientos:

Uno: avanzá **medio paso** con Euler, para llegar al centro.

Dos: calculá la pendiente **ahí**.

Tres, y acá está el detalle que todo el mundo se come: usá esa pendiente para dar el paso
**completo**, pero **partiendo del punto original**, no del punto medio.

Es la **fórmula 7.6**:

$$y_{i+1} = y_i + f(x_{i+1/2},\, y_{i+1/2})\,h$${voz: i griega sub i más uno, igual a i griega sub i, más efe de equis sub i más un medio coma i griega sub i más un medio, por hache}

**Lo que hay que mirar acá es la mezcla de subíndices.** A la derecha del igual conviven
dos cosas distintas: el $y_i$ suelto, que es el punto **original**, y los dos subíndices
$i$ más un medio, que son el punto **medio**. Arrancás del original y usás la pendiente del
medio. Si usaras $y_{i+1/2}$ también afuera, estarías dando medio paso en vez de uno.

El punto medio es solo un **andamio**: vas hasta ahí para medir la pendiente y después
volvés al principio para dar el salto bueno.

Con el mismo polinomio de antes, da un error del **tres coma cuatro por ciento** donde
Euler tenía sesenta y tres. Brutal.

Es de **segundo orden**, igual que Heun. Y funciona mejor que Euler por la misma razón por
la que la **diferencia centrada** aproxima mejor una derivada que la diferencia hacia
adelante: mirar desde el centro es más representativo que mirar desde un borde.

Así como Heun se corresponde con la regla del trapecio, este se corresponde con la **regla
del punto medio** de integración.

Y una diferencia con Heun que vale la pena: **este no se puede iterar**, porque el valor
nuevo no aparece del lado derecho.

## 5. Runge-Kutta: la generalización

### De qué se trata

Hasta acá: una pendiente, dos pendientes, una en el medio. La familia Runge-Kutta
sistematiza la idea.

La frase que hay que saber decir: **los Runge-Kutta logran la exactitud de la serie de
Taylor de orden alto SIN tener que calcular derivadas de orden superior.** Solo evalúan la
función en varios puntos del intervalo.

Y eso es enorme, porque derivar una función de dos variables varias veces, con regla de la
cadena, se vuelve impracticable muy rápido.

La forma general es la **fórmula 7.7**:

$$y_{i+1} = y_i + \phi h, \qquad \phi = a_1 k_1 + a_2 k_2 + \cdots + a_n k_n$${voz: i griega sub i más uno, igual a i griega sub i, más fi por hache, donde fi es igual a a sub uno por ka sub uno, más a sub dos por ka sub dos, más puntos suspensivos, más a sub ene por ka sub ene}

Esa $\phi$ se llama **función incremento**, y cada $k$ es una pendiente evaluada en un
punto que depende de la $k$ anterior. Las constantes salen de igualar con la serie de
Taylor.

**Fijate qué es esto en realidad: es la fórmula 7.2 con la $\phi$ abierta.** La primera
mitad es idéntica, letra por letra. La segunda mitad nada más dice que esa pendiente única
se arma sumando varias pendientes, cada una con su peso. Y los pesos son los $a$, que **no
son los coeficientes de ninguna ecuación**: son los números que elegís, o que te vienen
dados, para repartir la importancia entre las pendientes.

Ahí se ve por qué la tabla del principio no era una lista de métodos sueltos: era esta
misma fórmula con distinta cantidad de $k$ y distintos pesos.

Y acá va un dato que ordena todo: **con una sola pendiente, sale Euler.** O sea que **Euler
es el Runge-Kutta de primer orden**. No es un método aparte: es el caso más chico de esta
familia.

### Los de segundo orden son una familia entera

Con dos pendientes, igualar con Taylor da **tres ecuaciones y cuatro incógnitas**. Sobra un
grado de libertad, así que hay **infinitas versiones** válidas. Elegís un parámetro y sale
una.

| Eligiendo el peso… | sale el método… | que es… |
|---|---|---|
| un medio | **Heun** sin iterar | el promedio de los dos extremos |
| uno | **punto medio** | toda la pendiente tomada del centro |
| dos tercios | **Ralston** | el que minimiza el error de truncamiento |

O sea que **Heun y punto medio no son métodos independientes: son dos casos particulares
del Runge-Kutta de segundo orden.** Eso ordena el capítulo entero.

Y Ralston, el tercero, es el que da el menor error de la familia.

Acá está la comparación contra la solución verdadera:

```grafico
tipo: lineas
titulo: Euler y dos metodos de segundo orden

x, Verdadera, Euler, Heun, Punto medio
0, 1, 1, 1, 1
0.5, 3.21875, 5.25, 3.4375, 3.109375
1, 3, 5.875, 3.375, 2.8125
1.5, 2.21875, 5.125, 2.6875, 1.984375
2, 2, 4.5, 2.5, 1.75
2.5, 2.71875, 4.75, 3.1875, 2.484375
3, 4, 5.875, 4.375, 3.8125
3.5, 4.71875, 7.125, 4.9375, 4.609375
4, 3, 7, 3, 3
```

Mirá cómo la curva de Euler se despega enseguida y nunca vuelve, mientras las dos de
segundo orden acompañan a la verdadera de cerca. Ralston, que no está dibujado para no
amontonar, va todavía más pegado a la verdadera que esas dos.

### El Runge-Kutta de cuarto orden, el estándar

Este es **el más usado del mundo** para resolver ecuaciones diferenciales. Si te preguntan
uno solo, es este.

Es la **fórmula 7.8**:

$$y_{i+1} = y_i + \frac{1}{6}\left(k_1 + 2k_2 + 2k_3 + k_4\right)h$${voz: i griega sub i más uno, igual a i griega sub i, más un sexto por «ka sub uno, más dos por ka sub dos, más dos por ka sub tres, más ka sub cuatro», por hache}

con las cuatro pendientes:

$$k_1 = f(x_i,\ y_i)$${voz: ka sub uno, igual a efe de equis sub i coma i griega sub i}

$$k_2 = f\!\left(x_i + \tfrac12 h,\ y_i + \tfrac12 k_1 h\right)$${voz: ka sub dos, igual a efe de «equis sub i más un medio hache, coma i griega sub i más un medio ka sub uno hache»}

$$k_3 = f\!\left(x_i + \tfrac12 h,\ y_i + \tfrac12 k_2 h\right)$${voz: ka sub tres, igual a efe de «equis sub i más un medio hache, coma i griega sub i más un medio ka sub dos hache»}

$$k_4 = f\!\left(x_i + h,\ y_i + k_3 h\right)$${voz: ka sub cuatro, igual a efe de «equis sub i más hache, coma i griega sub i más ka sub tres hache»}

**Cómo se leen esas cuatro, que parecen un enchastre y en realidad son todas iguales.**
Cada $k$ es la función $f$ evaluada en dos argumentos, y los dos tienen la misma forma:

- El **primer argumento** dice **dónde** en el eje horizontal: en $x_i$, o sea al
  principio; en $x_i$ más medio paso, o sea en el medio; o en $x_i$ más un paso entero, o
  sea al final.
- El **segundo argumento** dice **con qué pendiente llegaste hasta ahí**: siempre es $y_i$
  más esa misma fracción de paso, multiplicada por **la $k$ anterior**.

O sea que las dos fracciones de cada renglón son la misma: si avanzás medio paso en $x$,
avanzás medio paso en $y$. Esa es toda la regla, y con ella podés reconstruir las cuatro
sin memorizarlas.

| La pendiente… | se mide en… | llegando ahí con… |
|---|---|---|
| $k_1$ | el principio | nada, es el punto donde estás |
| $k_2$ | el medio | $k_1$ |
| $k_3$ | el medio otra vez | $k_2$ |
| $k_4$ | el final | $k_3$ |

Dicho en palabras, que es como hay que contarlo en un parcial:

La primera es la pendiente **al principio**, que es la de Euler. La segunda es la pendiente
**en el medio**, llegando ahí con la primera. La tercera es la pendiente **en el medio otra
vez**, pero llegando con la segunda, que es una estimación mejor. Y la cuarta es la
pendiente **al final**, llegando con la tercera.

**Y por qué el medio se visita dos veces**, que es la pregunta obvia: porque la segunda
visita se hace con mejor información. Para calcular $k_2$ llegaste al medio usando la
pendiente del principio, que es el tanteo más pobre que hay. Para $k_3$ llegás al mismo
lugar usando $k_2$, que ya es una pendiente medida ahí mismo. Es el mismo medio punto,
estimado dos veces, la segunda mejor que la primera.

O sea: tantea, mejora el tanteo, vuelve a mejorarlo, y recién entonces mira el final.

Y los pesos uno, dos, dos, uno, que suman seis, no son arbitrarios: son los de la **regla
de Simpson de un tercio**. De hecho, si la función depende solo de $x$, Runge-Kutta de
cuarto orden **es** Simpson.

### Un paso resuelto

Con la ecuación de la exponencial, condición inicial dos, paso cero coma cinco.

La primera pendiente da **tres**.

Voy al medio con ella y la segunda da **tres coma cincuenta y uno**.

Voy al medio otra vez, ahora con la segunda, y la tercera da **tres coma cuarenta y siete**.
Fijate que es parecida pero no igual: esa pequeña corrección es la que mejora todo.

Voy al final con la tercera y la cuarta da **cuatro coma once**.

El promedio ponderado da tres coma cincuenta, y el resultado final es **tres coma setenta y
cinco**. El valor verdadero es tres coma setenta y cinco también: el error es del **cero
coma cero cero cinco por ciento**.

Comparalo con el sesenta y tres por ciento de Euler. Esa es la diferencia.

Y un detalle: con el polinomio de cuarto grado del primer ejemplo, Runge-Kutta de cuarto
orden da el valor **exacto**, porque es exacto hasta cuárticas.

### Por qué es el estándar: las cuatro razones

Esto es respuesta de parcial, así que te las doy numeradas.

**Una: es de cuarto orden.** El error global va como $h$ a la cuarta, así que **dividir el
paso por dos divide el error por dieciséis**. Euler lo dividía por dos. Dieciséis contra
dos.

**Dos: solo usa la función de la ecuación.** No hay que derivarla. El método de Taylor de
orden alto daría la misma exactitud, pero exige derivar con regla de la cadena cada vez,
y eso se vuelve impracticable.

**Tres: es de un paso, o sea autoiniciable.** Arranca con la condición inicial sola, y
podés cambiar el tamaño del paso cuando quieras.

**Cuatro: tiene la mejor relación entre exactitud y trabajo.** Pasar a quinto orden cuesta
**seis** evaluaciones en vez de cinco, y la ganancia es cada vez menor. Cuatro es el punto
de equilibrio, y por eso la industria se quedó ahí.

El costo son cuatro evaluaciones de la función por paso.

## 6. La tabla que resume todo

| El método… | cuesta por paso… | tiene error global… | y es exacto si la solución es… |
|---|---|---|---|
| Euler, o RK1 | una evaluación | de orden $h$ | una recta |
| Heun, un RK2 | dos evaluaciones | de orden $h^2$ | una cuadrática |
| punto medio, otro RK2 | dos evaluaciones | de orden $h^2$ | una cuadrática |
| Ralston, otro RK2 | dos evaluaciones | de orden $h^2$ | una cuadrática |
| RK3 | tres evaluaciones | de orden $h^3$ | una cúbica |
| **RK4 clásico** | cuatro evaluaciones | de orden $h^4$ | una cuártica |

Mirá el patrón, que es perfecto: **el orden del método es igual al número de evaluaciones
por paso, y es igual al grado del polinomio que resuelve exacto.** Eso se memoriza solo.

Y la regla que conecta los dos errores: **el error global es una potencia menos que el
local.** El motivo es simple: cada paso mete un error local, y hay aproximadamente uno
sobre $h$ pasos. Se multiplica por uno sobre $h$ y baja un grado.

De los seis, **Heun es el único que se puede iterar**, porque es el único donde el valor
nuevo aparece del lado derecho.

## 7. Estabilidad: el puente con tiempo discreto

Esta sección es oro, porque conecta las dos mitades de la materia. Si la decís en un
parcial, se nota que entendiste.

Tomemos la ecuación de prueba más simple: la derivada de $y$ igual a menos $a$ por $y$, con
$a$ positivo. Su solución exacta es una exponencial decreciente: **tiende a cero**.

Apliquemos Euler, o sea la fórmula 7.3. Acá la $f$ es simplemente menos $a$ por $y$, así
que la reemplazo y saco factor común $y_i$. Es la **fórmula 7.9**:

$$y_{i+1} = y_i + (-a y_i)h = (1 - ah)\,y_i$${voz: i griega sub i más uno, igual a i griega sub i, más menos a por i griega sub i, por hache, igual a «uno menos a hache» por i griega sub i}

**Seguí ese factor común despacio**, porque es el paso que hace toda la magia. Del primer
renglón al segundo no hice nada raro: los dos términos tienen $y_i$, así que lo saco
afuera, y adentro del paréntesis queda uno menos $a$ por $h$. Nada más.

Y ahora mirá bien lo que quedó. **Eso es una ecuación en diferencias de primer orden.**
Exactamente las del capítulo 5 de Señales: el valor nuevo es una constante por el valor
viejo. La constante es ese paréntesis.

Su valor característico es $z$ igual a uno menos $a$ por $h$. Y el criterio de estabilidad
del capítulo 5 decía que el módulo de $z$ tiene que ser menor que uno. Aplicándolo:

$$\lvert 1 - ah\rvert < 1 \iff 0 < h < \frac{2}{a}$${voz: la magnitud de uno menos a hache, menor que uno, si y solo si cero es menor que hache y hache es menor que dos sobre a}

**De dónde sale ese despeje**, que conviene saber hacerlo y no solo citarlo. Que el módulo
de algo sea menor que uno quiere decir que ese algo está **entre menos uno y uno**.
Entonces uno menos $a h$ tiene que ser mayor que menos uno y menor que uno. De la primera
condición, pasando términos, sale que $a h$ es menor que dos, o sea $h$ menor que dos sobre
$a$. De la segunda sale que $a h$ es mayor que cero, o sea $h$ positivo, que ya lo sabías.
Las dos juntas dan el intervalo.

Y eso es **exactamente** lo que dice Chapra por su lado, sin mencionar señales en ningún
momento: **si el paso supera dos sobre $a$, Euler explota**, aunque la solución verdadera
tienda tranquilamente a cero.

Hay un caso intermedio que también vale la pena: si el paso está entre uno sobre $a$ y dos
sobre $a$, el valor característico es **negativo**, y entonces la solución numérica
**oscila cambiando de signo** en cada paso, aunque no explote. La verdadera no oscila
nada.

**La frase que resume todo esto:** un método numérico para ecuaciones diferenciales
convierte una ecuación **diferencial**, que es de tiempo continuo, en una ecuación **en
diferencias**, que es de tiempo discreto. Y la estabilidad del método es, literalmente, la
estabilidad de esa ecuación en diferencias.

Las dos mitades de la materia hablando del mismo objeto.

## 8. Rigidez y métodos implícitos

### Qué es una ecuación rígida

Una ecuación es **rígida** cuando tiene componentes que cambian **muy rápido** junto con
otros que cambian **muy lento**.

El ejemplo del libro tiene dos exponenciales: una que se apaga en menos de cinco
milésimas de unidad de tiempo, y otra que tarda varias unidades.

Y acá está el drama. Esa exponencial rapidísima **desaparece casi al instante**, así que
después de un ratito no influye en nada. Pero **por estabilidad** te obliga a usar un paso
chiquísimo **durante todo el intervalo**, incluso cuando ya no existe.

La analogía: es como manejar a treinta por hora en toda la autopista porque los primeros
diez metros tenían un lomo de burro.

Y ojo: **el paso adaptativo no te salva**, porque el límite acá no es de exactitud sino de
estabilidad. No importa que la solución esté suave: si agrandás el paso, el método explota.

### La solución: métodos implícitos

Euler **hacia atrás**, también llamado implícito, evalúa la pendiente en el punto **nuevo**
en vez del viejo. Es la **fórmula 7.10**:

$$y_{i+1} = y_i + f(x_{i+1}, y_{i+1})\,h$${voz: i griega sub i más uno, igual a i griega sub i, más efe de equis sub i más uno coma i griega sub i más uno, por hache}

**Compará esto con la fórmula 7.3 renglón contra renglón.** Son idénticas salvo por los
subíndices de adentro de la $f$: donde Euler común decía $i$, acá dice $i$ más uno. Eso es
todo el cambio, y de ahí sale tanto la ventaja como el precio. La ventaja es que mirás la
pendiente donde vas a terminar y no donde arrancaste. El precio es que **el valor que
querés calcular aparece de los dos lados del igual**, y por eso no lo podés despejar
mirando: la fórmula ya no te lo da hecho.

Para la ecuación de prueba, eso da un valor característico de uno sobre uno más $a$ por
$h$. Y ese número tiene módulo menor que uno **para cualquier paso positivo**. O sea que es
**incondicionalmente estable**. Nunca explota, elijas el paso que elijas.

**El precio**, porque siempre hay uno: la incógnita quedó de los dos lados. Así que en cada
paso hay que **despejar**, resolviendo una ecuación. Y si es un sistema, un sistema de
ecuaciones. Y si además es no lineal, hay que usar Newton-Raphson en cada paso.

Además es de primer orden. El más usado en la práctica para sistemas rígidos es el **método
de Gear**, que es implícito y está basado en diferencias hacia atrás.

| En un método… | la pendiente se evalúa en… | y el paso… |
|---|---|---|
| **explícito** | el punto conocido | se calcula directo, pero la estabilidad depende de $h$ |
| **implícito** | el punto nuevo | exige resolver una ecuación, pero es estable con cualquier $h$ |

Explícitos: Euler, Heun, Runge-Kutta. Implícitos: Euler hacia atrás, Gear.

## 9. Un paso contra pasos múltiples

Esta distinción cayó como pregunta en los simulacros, así que tenela clara.

Los **métodos de un paso** calculan el valor siguiente usando **solo el punto anterior**.
Si necesitan más información, la consiguen evaluando la función en puntos **de adentro**
del intervalo. Son Euler, Heun, punto medio, Ralston, Runge-Kutta.

Los **métodos de pasos múltiples** usan **varios puntos anteriores** que ya tenían
calculados. La idea es que la curvatura que dibujan esos puntos ya te dice algo de hacia
dónde va la trayectoria, y eso se aprovecha gratis, sin evaluar la función en lugares
nuevos.

La analogía: un método de un paso es alguien que mira solo dónde está parado y tantea
alrededor. Un multipaso es alguien que además **mira por el espejo retrovisor**: si venía
curvando, probablemente siga curvando.

| En los de… | la información que usan es… | y arrancan… |
|---|---|---|
| **un paso** | solo el punto anterior | solos: son **autoiniciables** |
| **pasos múltiples** | varios puntos ya calculados | **no solos**: les hace falta arrancar con un método de un paso |

Otras diferencias que conviene nombrar: en los multipaso es **engorroso cambiar el tamaño
del paso**, porque los puntos viejos te quedan mal espaciados. A cambio, necesitan **menos
evaluaciones** de la función y te dan **una estimación del error gratis**, comparando el
predictor con el corrector.

El ejemplo más simple de multipaso es el **Heun sin autoinicio**, que mejora el predictor
usando el punto de **dos lugares atrás** y un paso doble. Los clásicos son
**Adams-Bashforth** como predictor, **Adams-Moulton** como corrector, y **Milne**.

Y ahora la frase que es objetivo explícito de la Parte 7, y que es una trampa de examen:
**todos los métodos de pasos múltiples son predictor-corrector, pero no al revés.** Heun es
predictor-corrector y sin embargo es **de un solo paso**. Si te preguntan si Heun es
multipaso, la respuesta es no.

## 10. Sistemas y ecuaciones de orden superior

Pregunta razonable: todo esto fue para ecuaciones de primer orden. ¿Y si la ecuación es de
segundo orden?

La respuesta es que **no hace falta nada nuevo**. Una ecuación de orden $n$ se convierte en
un **sistema de $n$ ecuaciones de primer orden**.

El truco es bautizar las derivadas como variables nuevas. Si llamás $y_1$ a la función e
$y_2$ a su derivada, entonces la derivada de $y_1$ es $y_2$ —eso sale gratis— y la derivada
de $y_2$ es lo que te diga la ecuación original despejada.

Y obviamente hacen falta $n$ condiciones iniciales: el valor y la derivada.

Después aplicás el método **a cada ecuación en el mismo paso**. Y acá va la trampa, que es
muy específica:

**Todas las pendientes se calculan con los valores del PRINCIPIO del paso, antes de
actualizar nada.** Si estás calculando la pendiente de la segunda ecuación y ahí aparece la
primera variable, usás el valor **viejo**, no el que acabás de calcular.

Esto es **al revés que Gauss-Seidel**, donde justamente usabas los valores recién
calculados. Acá no: todas las pendientes se evalúan en el **mismo** punto. Con Runge-Kutta
es igual: primero todas las primeras pendientes, después todas las segundas, y así.

## 11. Paso adaptativo, en treinta segundos

La idea es obvia: usar paso chico donde la solución cambia rápido, y paso grande donde es
suave. Así no desperdiciás esfuerzo.

¿Cómo sabe el programa cuándo achicar? Estima el error de cada paso. El método clásico es
**Runge-Kutta-Fehlberg**, que combina un método de cuarto orden y uno de quinto que
**comparten las mismas evaluaciones** de la función, y compara los dos resultados. La
diferencia entre ellos es la estimación del error.

Si el error quedó por debajo de la tolerancia, agranda el paso. Si quedó por encima, lo
achica y repite.

## 12. Respuestas armadas para el parcial

Son cinco: la primera es la que ya cayó en el parcial del veinticinco de noviembre, y las
otras cuatro son las que aparecieron en los simulacros. Cada una está pensada para que
entre en media carilla.

### "Explique los métodos numéricos para resolver ecuaciones diferenciales"

Resuelven una ecuación diferencial de primer orden con valor inicial, calculando la
solución en puntos separados por un paso $h$. Todos avanzan con la misma forma: valor nuevo
igual a valor viejo más pendiente por paso, donde la pendiente es una estimación en el
intervalo. **Se diferencian en cómo la estiman.**

**Euler** usa la pendiente al principio: es simple pero de primer orden.

**Heun** promedia la del principio y la del final, prediciendo el final con Euler y
corrigiendo con el promedio. Es predictor-corrector y de segundo orden.

**Punto medio** usa la pendiente en el centro del intervalo. También de segundo orden.

Los **Runge-Kutta** generalizan la idea combinando varias pendientes. El de cuarto orden
clásico promedia cuatro con pesos uno, dos, dos, uno, y es el más usado.

Todos esos son **de un paso**. Los **de pasos múltiples**, como Adams o Milne, aprovechan
además puntos anteriores. Y para ecuaciones **rígidas** se usan métodos **implícitos**, que
son estables con cualquier paso.

Eso, dicho así, es media carilla y cubre la pregunta entera.

### "Explique el método de Euler. Fórmula y principal limitación"

Aproxima la solución avanzando sobre la recta tangente, que es la fórmula 7.3:

$$y_{i+1} = y_i + f(x_i, y_i)\,h$${voz: i griega sub i más uno, igual a i griega sub i, más efe de equis sub i coma i griega sub i, por hache}

Es la serie de Taylor cortada en el término lineal, y por eso su error local es de orden
$h$ al cuadrado y el global de orden $h$: es **de primer orden**.

**La limitación** es que supone que la pendiente del principio del intervalo vale para todo
el intervalo. El error se acumula paso a paso, y para achicarlo hay que usar un paso muy
chico, o sea muchísimos pasos: dividir el paso por dos divide el error apenas por dos.
Además, con paso grande se puede volver **inestable**: para la ecuación de prueba
$y' = -a\,y$ el método explota si el paso supera dos sobre $a$.

### "Explique Heun. ¿Qué es predictor-corrector y qué ventaja tiene sobre Euler?"

Heun estima la pendiente como el **promedio** de la del principio y la del final del
intervalo. El problema es que la del final necesita el valor nuevo, que todavía no
conocés. Por eso va en dos tiempos: primero lo **predice** con Euler, que es la fórmula
7.4, y después lo **corrige** con el promedio, que es la fórmula 7.5.

Eso es un método **predictor-corrector**: una fórmula da una estimación inicial y otra la
mejora. Y el corrector incluso se puede iterar, volviendo a entrar con el valor corregido
hasta que deje de cambiar.

**La ventaja sobre Euler** es que es de **segundo orden**: el error global pasa de orden
$h$ a orden $h$ al cuadrado. Equivale a la regla del trapecio y es exacto cuando la
solución es una parábola. En el ejemplo del libro, un solo paso baja el error del 19.3 por
ciento al 8.2 por ciento. El precio son **dos evaluaciones** de la función por paso en vez
de una.

### "Explique Runge-Kutta de cuarto orden y por qué es el más usado"

Calcula **cuatro pendientes** por paso: la primera al principio, la segunda y la tercera en
el medio del intervalo, cada una llegando ahí con la anterior, y la cuarta al final. Y
después las promedia con pesos uno, dos, dos, uno, que es la fórmula 7.8.

Es el más usado por cuatro razones juntas.

Primero, es de **cuarto orden**: el error global es de orden $h$ a la cuarta, así que
dividir el paso por dos divide el error por dieciséis.

Segundo, consigue la exactitud de la serie de Taylor de cuarto orden **sin tener que
derivar** la función, que es justamente lo que hace impracticable a Taylor.

Tercero, es **de un paso**: arranca solo con la condición inicial y te deja cambiar el paso
cuando quieras.

Y cuarto, tiene la mejor relación entre exactitud y trabajo. Los de orden más alto cuestan
más evaluaciones de las que ganan: de quinto orden en adelante, la cuenta deja de cerrar.

### "Diferencia entre métodos de un paso y de pasos múltiples. Un ejemplo de cada uno"

Los **de un paso** calculan el valor nuevo usando solo el punto anterior. Si necesitan más
información, la buscan evaluando la función en puntos intermedios **del mismo intervalo**,
no en el pasado. Son **autoiniciables**, porque les alcanza con la condición inicial, y
dejan cambiar el paso con facilidad. Ejemplo: Runge-Kutta de cuarto orden, o Euler, o Heun.

Los **de pasos múltiples** usan varios puntos ya calculados, o sea el valor anterior y
también los de antes, para aprovechar la curvatura que la solución ya mostró. A cambio
necesitan menos evaluaciones de la función por paso, y dan de regalo una **estimación del
error**, comparando lo que dice el predictor con lo que dice el corrector. La contra es que
**no son autoiniciables**: los primeros valores hay que sacarlos con un método de un paso.
Ejemplo: Heun sin autoinicio, cuyo predictor mira dos puntos para atrás, o
Adams-Bashforth-Moulton.

Y un detalle que suma: **todos los de pasos múltiples son predictor-corrector, pero no al
revés.** Heun es predictor-corrector y es de un paso.

## 13. Los errores que más se cobran

- Confundir error local con global. **El orden se dice por el global.** Euler es de primer orden aunque su error local tenga un cuadrado.
- En punto medio, dar el paso completo desde el punto del medio. Se da **desde el punto original**, con la pendiente del medio.
- En Runge-Kutta de cuarto orden, ir al medio con el paso entero. La segunda y la tercera usan **medio** paso; solo la cuarta usa el paso completo.
- Calcular la tercera pendiente con la primera. La tercera llega al medio **con la segunda**, y la cuarta llega al final **con la tercera**.
- Olvidar el sexto de adelante, o los pesos dos de las pendientes del medio.
- Creer que iterar el corrector de Heun te da el valor exacto. Converge a un valor que todavía tiene error, y alguna iteración puede empeorarlo.
- Decir que Heun es multipaso porque es predictor-corrector. **Es de un paso.**
- En sistemas, usar el valor recién calculado de una variable para la pendiente de la otra. Todas se evalúan en el punto viejo.
- Pensar que achicar el paso solo mejora la exactitud. **También decide la estabilidad**: Euler con un paso grande diverge aunque la solución verdadera tienda a cero.

## 14. Lo que hay que llevarse

Primero, y es la idea madre: **todos los métodos son valor viejo más pendiente por paso. Lo
único que cambia es cómo estiman la pendiente.**

Segundo: **Euler usa una pendiente, Heun promedia dos, punto medio toma la del centro, y
Runge-Kutta de cuarto orden promedia cuatro con pesos uno, dos, dos, uno.**

Tercero: **el orden se mide por el error global**, y coincide con el número de evaluaciones
por paso en toda la familia.

Cuarto: **el paso no solo decide la exactitud, también decide la estabilidad.** Y la
estabilidad de un método es la estabilidad de una ecuación en diferencias, que es el
capítulo 5 de Señales disfrazado.

Y quinto: **un paso es autoiniciable, multipaso no lo es.** Y Heun es predictor-corrector
pero de un paso.

Y ahora, la autoevaluación, que está acá abajo: son ocho ejercicios, y el cuarto te hace
calcular un paso de Runge-Kutta de cuarto orden a mano, que conviene haber hecho al menos
una vez en la vida.

## Autoevaluación

Primero van las ocho preguntas y después, en otra sección, las respuestas. Pausá después de
cada pregunta y resolvela en papel antes de seguir. Las cuatro primeras usan el mismo
problema: $y' = -2y$, con $y(0) = 1$ y paso $h = 0.1$.

### Las preguntas

1. Calculá $y(0.1)$ con Euler.
2. Calculá $y(0.1)$ con Heun, sin iterar el corrector.
3. Calculá $y(0.1)$ con el método del punto medio.
4. Calculá $y(0.1)$ con Runge-Kutta de cuarto orden, y comparalo con el valor exacto,
   $e^{-0.2} = 0.818731$.
5. ¿Para qué valores de $h$ es estable el método de Euler aplicado a $y' = -2y$? ¿Y para
   cuáles es estable sin oscilar?
6. Si con Runge-Kutta de cuarto orden y paso 0.2 el error global es de una diezmilésima,
   ¿cuánto esperás con paso 0.1? ¿Y con Euler, si con paso 0.2 el error fuera de una
   centésima?
7. Escribí $y'' + 3y' + 2y = 0$, con $y(0) = 1$ y $y'(0) = 0$, como un sistema, y da un
   paso de Euler con $h = 0.1$.
8. ¿Por qué un método de pasos múltiples no puede arrancar solo?

### Las respuestas

**Respuesta uno.** La pendiente al principio es menos dos por uno, menos dos:

$$y_1 = 1 + (-2)(0.1) = 0.8$${voz: i griega sub uno, igual a uno más menos dos por cero coma uno, igual a cero coma ocho}

El error es de 2.3 por ciento.

**Respuesta dos.** El predictor es el mismo Euler: 0.8. La pendiente al final, con ese
valor, es menos dos por 0.8, o sea menos 1.6. El promedio de las dos pendientes es menos
1.8:

$$y_1 = 1 - 1.8 \cdot 0.1 = 0.82$${voz: i griega sub uno, igual a uno menos uno coma ocho por cero coma uno, igual a cero coma ochenta y dos}

El error baja a 0.16 por ciento.

**Respuesta tres.** Medio paso con Euler: $y(0.05) = 1 - 2 \cdot 0.05 = 0.9$. La pendiente
ahí es menos 1.8, y con ella se da el paso completo desde el principio:

$$y_1 = 1 - 1.8 \cdot 0.1 = 0.82$${voz: i griega sub uno, igual a uno menos uno coma ocho por cero coma uno, igual a cero coma ochenta y dos}

Para esta ecuación lineal coincide con Heun.

**Respuesta cuatro.** Las cuatro pendientes:

$$k_1 = -2$${voz: ka sub uno, igual a menos dos}

$$k_2 = -2\,(1 - 0.1) = -1.8$${voz: ka sub dos, igual a menos dos por «uno menos cero coma uno», igual a menos uno coma ocho}

$$k_3 = -2\,(1 - 0.09) = -1.82$${voz: ka sub tres, igual a menos dos por «uno menos cero coma cero nueve», igual a menos uno coma ochenta y dos}

$$k_4 = -2\,(1 - 0.182) = -1.636$${voz: ka sub cuatro, igual a menos dos por «uno menos cero coma ciento ochenta y dos», igual a menos uno coma seiscientos treinta y seis}

El promedio ponderado, uno, dos, dos, uno, sobre seis:

$$\phi = \frac{-2 - 3.6 - 3.64 - 1.636}{6} = -1.812667$${voz: fi, igual a «menos dos, menos tres coma seis, menos tres coma sesenta y cuatro, menos uno coma seiscientos treinta y seis», sobre seis, igual a menos uno coma ocho uno dos seis seis siete}

$$y_1 = 1 - 0.181267 = 0.818733$${voz: i griega sub uno, igual a uno menos cero coma uno ocho uno dos seis siete, igual a cero coma ocho uno ocho siete tres tres}

Contra el exacto 0.818731, la diferencia es de dos millonésimas. Mirá la escalera: Euler se
equivocó en el segundo decimal, Heun en el tercero, y Runge-Kutta recién en el sexto.

**Respuesta cinco.** Euler sobre esta ecuación da $y_{i+1} = (1 - 2h)\,y_i$, así que el
valor característico es $z = 1 - 2h$. Es estable si su magnitud es menor que uno:

$$\lvert 1 - 2h \rvert < 1 \Longleftrightarrow 0 < h < 1$${voz: la magnitud de uno menos dos hache, menor que uno, si y solo si cero es menor que hache y hache es menor que uno}

Para que además no oscile, $z$ no puede ser negativo, así que hace falta $h$ menor o igual
que 0.5.

**Respuesta seis.** Runge-Kutta de cuarto orden divide el error por dos a la cuarta, o sea
por dieciséis, cuando el paso se divide por dos: una diezmilésima sobre dieciséis da
alrededor de seis millonésimas. Euler es de primer orden y solo lo divide por dos: una
centésima pasa a cinco milésimas.

**Respuesta siete.** Llamando $y_1$ a la $y$ y $y_2$ a su derivada:

$$y_1' = y_2, \qquad y_2' = -2y_1 - 3y_2$${voz: i griega sub uno prima, igual a i griega sub dos, y i griega sub dos prima, igual a menos dos por i griega sub uno, menos tres por i griega sub dos}

con $y_1(0) = 1$ y $y_2(0) = 0$. Un paso de Euler, con las dos pendientes calculadas en el
punto inicial:

$$y_1(0.1) = 1 + 0 \cdot 0.1 = 1$${voz: i griega sub uno de cero coma uno, igual a uno más cero por cero coma uno, igual a uno}

$$y_2(0.1) = 0 + (-2 - 0) \cdot 0.1 = -0.2$${voz: i griega sub dos de cero coma uno, igual a cero, más menos dos menos cero, por cero coma uno, igual a menos cero coma dos}

**Respuesta ocho.** Porque su fórmula necesita valores anteriores al actual, y al principio
solo se conoce el valor inicial. Los primeros puntos se calculan con un método de un paso,
por ejemplo Runge-Kutta de cuarto orden, y recién ahí arranca el de pasos múltiples.
