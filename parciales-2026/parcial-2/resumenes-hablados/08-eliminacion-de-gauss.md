# Eliminación de Gauss hablada — el capítulo 9 de Chapra entero

> Apunte para escuchar. Las fórmulas
> están en KaTeX porque el lector las pronuncia.

## Antes de arrancar

Esto es la otra mitad de la materia, y conviene decirlo fuerte antes de empezar: **acá no
hay señales, no hay $h(t)$, no hay transformadas y no hay nada que se parezca a Fourier.**
Acá hay sistemas de ecuaciones con números adentro. Si en el enunciado ves matrices,
pivotes, renglones o cifras significativas, estás en Chapra. Es otro libro, otra notación y
otro vocabulario.

El alcance anunciado decía: **capítulo 9, secciones uno, dos, tres, cuatro, seis y siete.**
La cinco, que es sistemas con números complejos, queda afuera. Y entra **como teoría**, que
después del parcial del veinticinco de noviembre ya sabemos exactamente qué quiere decir:
**preguntas cortas a desarrollar, de media carilla cada una, tres por parcial.** No cayó ni
una sola cuenta numérica de Chapra. Te preguntan y vos escribís.

Eso cambia por completo cómo hay que estudiar esto. En Señales tenés que saber **hacer**; en
Chapra tenés que saber **decir**. Por eso este apunte está armado al revés que los otros:
primero el mecanismo, para que lo entiendas, y después las respuestas ya redactadas, para
que las puedas escribir.

Y un dato que no es menor: en el parcial cayó **textual** el conteo de operaciones de la
eliminación de Gauss. Lo vamos a ver en la sección cinco, y vas a ver que el número que hay
que decir no es el que uno diría de memoria.

**Cómo están numeradas las fórmulas acá.** Las que armamos nosotros llevan número y se
llaman **fórmula**: fórmula 8.1, fórmula 8.2, y así, donde el ocho es el número de este
apunte. Cuando cite al libro voy a decir **Chapra** y la sección o el ejemplo. Entonces
podés pedirme "explicame la fórmula 8.4" sin ambigüedad. Son ocho, de la 8.1 a la 8.8, y
están numeradas en el mismo orden en que aparecen.

## 1. El problema, y la única idea que hay que entender

Tenés un sistema de ecuaciones lineales. Tres ecuaciones, tres incógnitas, por decir algo.
El libro lo escribe como **A por equis igual a be**, donde la $A${voz: a mayúscula} grande es la matriz con
todos los coeficientes, la equis es el vector de incógnitas y la be es el vector de
términos independientes.

¿Por qué es difícil? Por una sola razón: **las incógnitas están acopladas.** No podés
despejar ninguna sin conocer las otras. Mirás la primera ecuación, querés sacar la primera
incógnita, y te aparecen las otras dos del otro lado. Es un nudo.

Pero hay un caso en que el nudo no existe, y es cuando el sistema es **triangular
superior**. Triangular superior quiere decir que abajo de la diagonal hay todos ceros. O
sea: la primera ecuación tiene las tres incógnitas, la segunda tiene dos, y la tercera
tiene **una sola**.

Y ahí se cae solo. La tercera ecuación tiene una sola incógnita, así que la despejás
directo, dividiendo. Con ese número en la mano, te vas a la segunda, que ahora también
tiene una sola incógnita sin conocer, y la despejás. Y con esos dos, a la primera. De abajo
hacia arriba, cada ecuación te entrega una incógnita.

**Todo el método es eso.** Agarrar un sistema enredado y convertirlo en un sistema
triangular que tenga **exactamente la misma solución**. Y después bajarlo, escalón por
escalón.

La imagen que me sirve es la de una escalera. El sistema original es un montón de gente
agarrada de la mano en una ronda: no podés sacar a ninguno sin mover a todos. El sistema
triangular es una fila india en una escalera: el de abajo se va solo, y recién cuando se
fue se puede ir el que está arriba.

### Por qué está permitido retocar las ecuaciones

Porque hay **tres movidas que no cambian la solución** de un sistema. Son las llamadas
operaciones elementales de renglón, y conviene saberlas nombrar porque son la justificación
de todo lo demás.

1. Multiplicar una ecuación entera por una constante distinta de cero.
2. Sumarle a una ecuación un múltiplo de otra.
3. Intercambiar dos ecuaciones de lugar.

Gauss usa la **segunda** para triangular y la **tercera** para pivotear. La primera aparece
en Gauss-Jordan y en el escalamiento. Ninguna de las tres toca el punto donde las
ecuaciones se cortan: lo único que cambia es cómo están escritas.

## 2. Las dos fases, que es el esqueleto de la respuesta

Si te preguntan "explique el método de eliminación de Gauss", la respuesta tiene que
empezar diciendo que son **dos fases**, y nombrarlas con el nombre que usa el libro.

### Fase uno: eliminación hacia adelante

El objetivo es poner **ceros debajo de la diagonal**, columna por columna, de izquierda a
derecha.

Para lograrlo se elige una fila, llamada **ecuación pivote**, y el elemento de la diagonal
de esa fila, llamado **coeficiente pivote**. Después, a cada fila que está más abajo se le
resta la fila pivote multiplicada por un número elegido a propósito. Ese número es la
**fórmula 8.1**:

$$f = \frac{a_{ik}}{a_{kk}} \qquad\text{y entonces}\qquad \text{nueva fila } i = \text{fila } i - f \cdot \text{fila } k$${voz: efe, igual a a sub i ka, sobre a sub ka ka, y entonces la nueva fila i es igual a la fila i, menos efe por la fila ka}

El de abajo, el de los dos subíndices iguales, es el pivote. El de arriba es el elemento
que querés hacer desaparecer.

**¿Por qué justo ese cociente?** Porque está elegido para que la cuenta dé cero exacto.
Fijate: en la posición que querés limpiar, al restar te queda $a_{ik}$ menos $f$ por
$a_{kk}$. Y si reemplazás la efe por lo que es, el $a_{kk}$ de abajo se cancela con el
$a_{kk}$ que multiplica, y queda $a_{ik}$ menos $a_{ik}$, que es cero. No es magia: el
factor es exactamente lo que hace falta para que ese término se borre.

Un detalle que la cátedra mira: se trabaja sobre la **matriz aumentada**, que es la matriz
de coeficientes con el vector de términos independientes pegado a la derecha, separado por
una barra. ¿Por qué? Porque el lado derecho tiene que recibir **las mismas operaciones** que
el izquierdo. Si le restás algo a una ecuación, se lo restás a la ecuación entera, no a la
mitad. Olvidarse de aplicarle la operación al término independiente es uno de los errores
más comunes, y trabajar con la matriz aumentada es justamente lo que te obliga a no
olvidarte.

### Fase dos: sustitución hacia atrás

Es bajar la escalera. La **fórmula 8.2**:

$$x_n = \frac{b_n}{a_{nn}} \qquad\text{y después}\qquad x_i = \frac{b_i - \sum_{j=i+1}^{n} a_{ij}\,x_j}{a_{ii}}$${voz: equis sub ene, igual a be sub ene sobre a sub ene ene, y después equis sub i, igual a «be sub i, menos sumatoria desde jota igual a i más uno hasta ene de a sub i jota por equis sub jota», sobre a sub i i}

Leída en palabras: la última incógnita sale de una división sola. Y cualquier otra sale de
agarrar su término independiente, restarle todo lo que ya conocés de esa fila, y dividir por
el coeficiente de la diagonal.

Fijate en el límite de la sumatoria, que es lo que hace que esto funcione: la suma arranca
en $j$ igual a $i$ más uno, o sea **solo a la derecha de la diagonal**. Y todo lo que está a
la derecha ya lo calculaste en los pasos anteriores. Por eso nunca te quedás trabado.

### El vocabulario, que es gratis en el parcial

Estas cuatro palabras conviene decirlas con el nombre exacto del libro, porque es lo que
distingue una respuesta de media carilla bien escrita de una explicación casera:
**eliminación hacia adelante**, **sustitución hacia atrás**, **ecuación pivote** y
**coeficiente pivote**.

Y la quinta: **Gauss simple**, que en el original dice *naive*, ingenuo. Si te preguntan por
qué se llama así, la respuesta es: **porque no hace nada para protegerse.** Divide por el
pivote que le toque, sea el que sea, y trabaja con las cifras que tenga. No chequea si el
pivote es cero, no chequea si es chiquito. Es ingenuo en el sentido de confiado.

## 3. El ejemplo del libro, contado

Es el Ejemplo 9.5 de Chapra, y lo vale escuchar aunque no te pidan cuentas, porque los dos
lugares donde se tropieza todo el mundo se ven únicamente haciéndolo.

El sistema tiene en la primera fila un tres, un menos cero coma uno y un menos cero coma
dos, igualados a siete coma ochenta y cinco. En la segunda, cero coma uno, siete y menos
cero coma tres, igualados a menos diecinueve coma tres. Y en la tercera, cero coma tres,
menos cero coma dos y diez, igualados a setenta y uno coma cuatro. Se trabaja con **seis
cifras significativas**.

**Primer pivote: el tres.** Para la segunda fila, el factor es cero coma uno dividido tres,
que da 0.0333333. Para la tercera, cero coma tres dividido tres, que da 0.1 justo.

Y acá viene la **primera trampa**, la que se come casi todos los errores de este ejercicio.
Los coeficientes de arriba son **negativos** y el factor es **positivo**. Entonces, cuando
restás el múltiplo, estás restando un número negativo, y restar un negativo **suma**. Por
ejemplo, el siete de la segunda fila no queda en seis y pico: queda en 7.00333, porque le
restaste menos cero coma cero cero tres. Si te da más chico en vez de más grande, te comiste
el signo.

Después de limpiar la primera columna, el segundo pivote es ese 7.00333, y el factor para
la tercera fila es menos 0.0271302. Negativo.

Y acá está la **segunda trampa**, que es la misma de antes pero duplicada: el factor es
negativo **y** el elemento con el que se multiplica también lo es. Dos negativos dan un
positivo, y ese positivo se **resta**. El número que tiene que quedar en la esquina es
**10.0120**. Si te dio 10.0280, te comiste uno de los dos signos.

Ahí termina la eliminación. Quedó triangular: la tercera fila dice 10.0120 por la tercera
incógnita igual a 70.0843.

**Sustitución hacia atrás.** Dividís y te da 7.00003. Vas a la segunda, reemplazás, y te da
menos 2.5 exacto. Vas a la primera, reemplazás las dos, y te da 3 exacto.

La solución verdadera es tres, menos dos y medio, y siete. ¿Y por qué el siete salió con
tres ceros y un tres atrás? **Porque redondeaste a seis cifras en cada paso.** Eso no es un
error tuyo ni una falla del método: es **error de redondeo acumulado**, y es exactamente el
tema de la sección seis de este apunte. Guardá esa impresión, porque es el mejor argumento
que vas a tener para explicarlo.

### El chequeo, y dónde se hace

Sustituir la solución en las ecuaciones. Pero atención: **en las ecuaciones originales, no
en las triangularizadas.** Si verificás contra el sistema triangular, lo único que estás
comprobando es que supiste dividir, porque un error en la eliminación ya está metido adentro
de esas ecuaciones. El sistema original es el único testigo que no está contaminado.

### Una errata del libro que conviene tener marcada

En la edición en español, el Ejemplo 9.5 imprime el sistema triangular final con **10.0200**
en lugar de 10.0120, y repite ese número en la división. Es el valor que tenía ese elemento
**antes** del último paso de eliminación, y quedó sin actualizar.

Se comprueba de dos maneras. Rehaciendo la cuenta, que da 10.0120. Y dividiendo: el propio
libro dice que la incógnita vale 7.00003, y setenta coma cero ochocientos cuarenta y tres
dividido 10.0200 da 6.99444, mientras que dividido 10.0120 da justo 7.00003. Además, el
Ejemplo 9.12, que resuelve el mismo sistema por Gauss-Jordan, **imprime bien el 10.0120**.
Así que es un error de un solo renglón.

## 4. El determinante, que sale gratis

Esto es muy preguntable y casi nadie lo tiene fresco, así que vale la pena.

Una vez que terminaste la eliminación hacia adelante, tenés una matriz triangular. Y el
determinante de una matriz triangular es, simplemente, **el producto de los elementos de la
diagonal**. O sea que terminaste el ejercicio y, de yapa, ya tenés el determinante sin hacer
una sola cuenta nueva.

Pero hay una corrección, y es la **fórmula 8.3**:

$$D = (-1)^p\, a_{11}\, a'_{22}\, a''_{33} \cdots$${voz: de mayúscula, igual a menos uno elevado a pe, por a sub uno uno, por a sub dos dos prima, por a sub tres tres doble prima, por puntos suspensivos}

Esa $p$ es **la cantidad de intercambios de renglones** que hiciste durante el pivoteo. Y la
regla es: **cada intercambio de renglones le cambia el signo al determinante.** Dos
intercambios lo dejan como estaba, tres lo dan vuelta otra vez.

Los apóstrofos de los elementos indican cuántas veces se modificó cada uno durante la
eliminación. No son derivadas: es la forma que tiene el libro de decir "este número ya no es
el del enunciado".

¿Para qué sirve? Para dos cosas muy concretas. Una: si el determinante da cero, el sistema
es **singular**. Dos: si da cerca de cero, el sistema está **mal condicionado**, con la
salvedad enorme que vamos a ver en la sección siete.

Y en el ejemplo del libro, como no hubo ningún intercambio, el determinante es directo el
producto tres por 7.00333 por 10.0120, que da 210.352. Distinto de cero, así que la solución
es única.

## 5. El costo, que cayó textual en el parcial

Prestá atención a esta sección, porque el número que hay que decir **no es el que uno diría
de memoria**, y la pregunta cayó en el parcial del veinticinco de noviembre.

La respuesta correcta es la **fórmula 8.4**:

$$\frac{2n^3}{3} + O(n^2)$${voz: dos ene al cubo sobre tres, más o grande de ene al cuadrado}

**Dos tercios de ene al cubo. No un tercio.**

¿De dónde sale la confusión? De que el libro, en la Tabla 9.1, cuenta las operaciones **por
separado**: por un lado las multiplicaciones y divisiones, que dan aproximadamente un tercio
de ene al cubo, y por otro lado las sumas y restas, que dan otro tercio de ene al cubo. El
que se queda con la primera columna de la tabla responde un tercio. **Hay que sumar las
dos.**

La sustitución hacia atrás agrega ene al cuadrado, que para ene grande es despreciable al
lado del cubo.

De ese número salen las dos conclusiones que el libro quiere que digas:

**Primera: el esfuerzo crece muchísimo con el tamaño.** Es cúbico. Multiplicar por diez la
cantidad de ecuaciones multiplica por mil el trabajo. Si un sistema de cien ecuaciones te
lleva un segundo, uno de mil te lleva un cuarto de hora.

**Segunda, y es la que más les gusta: casi todo el trabajo está en la eliminación hacia
adelante.** Para mil ecuaciones, más del noventa y nueve por ciento de las operaciones están
en la fase uno. La sustitución hacia atrás es gratis en comparación. Y de ahí sale una
moraleja práctica: **si querés mejorar el método, tenés que atacar la eliminación.** Es
exactamente la idea que después da origen a la descomposición LU, que guarda el trabajo de
la eliminación para reusarlo.

Y una tercera, de regalo, que conecta con lo que viene: **más operaciones es más redondeo
acumulado.** Por eso el error de redondeo importa mucho más en sistemas grandes.

## 6. Qué puede salir mal: la sección 9.3

La sección tres del capítulo es una lista de desgracias, y la cuatro es la lista de remedios.
Van emparejadas, y conviene tenerlas emparejadas en la cabeza.

### Desgracia uno: división entre cero

El caso es ridículamente simple. Si el primer coeficiente de la primera ecuación es cero,
el factor de eliminación te pide dividir por cero, y el método **se cae**.

Y acá está lo que hay que subrayar en la respuesta: **el sistema puede estar perfecto.**
Puede tener solución única y preciosa. El problema no es el sistema: **es el orden en que
están escritas las ecuaciones.** Intercambiás dos filas y funciona. Por eso el remedio es el
pivoteo.

El libro agrega algo importante: también hay problemas cuando el pivote **no es cero pero es
muy chico**. Ahí no se cae, pero amplifica el redondeo de una manera salvaje, y eso lo
vamos a ver con números en la sección ocho.

### Desgracia dos: errores de redondeo

La computadora, y vos en la hoja, trabajan con una cantidad limitada de cifras. Cada
operación mete un errorcito. Eso solo no sería grave.

Lo grave es otra cosa: **cada paso de la eliminación usa el resultado del paso anterior.**
No es que los errores se sumen; es que **se propagan**. Un error que aparece temprano, en la
primera columna, viaja por todas las columnas siguientes multiplicándose por factores.

Por eso el problema **crece con el tamaño del sistema**. El libro da una regla de pulgar:
empieza a importar de verdad en sistemas de **cien ecuaciones para arriba**, aunque depende
de la máquina y de las ecuaciones.

Y en el ejemplo que vimos tenés la prueba: seis cifras significativas, un sistema de tres
por tres, chiquito, y aun así la tercera incógnita salió con un error. Chico, pero salió.

### Desgracia tres: sistemas mal condicionados

Esta es la más preguntada de las cuatro, y la definición hay que saberla casi textual.

> Un sistema está **bien condicionado** si un cambio chico en uno o más coeficientes produce
> un cambio también chico en la solución. Está **mal condicionado** si cambios chicos en los
> coeficientes producen **cambios grandes** en la solución.

Y ahora la frase que conecta las dos desgracias, que es lo que convierte una definición
suelta en una respuesta de media carilla:

**El error de redondeo *es* un cambio chico en los coeficientes.**

O sea: redondear no es otra cosa que mover un poquito los números del enunciado. En un
sistema bien condicionado eso no te hace nada. En uno mal condicionado, ese movimiento
mínimo y artificial que vos mismo introdujiste te manda la solución a cualquier parte.

### El ejemplo que lo muestra, y que conviene recordar

Es el Ejemplo 9.6. Dos ecuaciones: equis uno más dos equis dos igual a diez, y uno coma uno
equis uno más dos equis dos igual a diez coma cuatro. La solución es cuatro y tres.

Ahora cambiá **un solo coeficiente**, el uno coma uno, por uno coma cero cinco. Es un cambio
de menos del cinco por ciento. ¿Qué pasa con la solución? **Pasa a ser ocho y uno.** La
primera incógnita se duplicó y la segunda se dividió por tres.

¿Por qué pasa eso? Porque el denominador, que es el determinante, es **la resta de dos
números casi iguales**: dos menos dos coma dos. Restar dos números parecidos es la operación
más frágil que existe en cálculo numérico, porque las cifras significativas se cancelan entre
sí y lo que queda es casi todo ruido. Ese denominador minúsculo está dividiendo a todo, y
cualquier temblor se amplifica.

### La trampa de la sustitución, que es lo más lindo de contar

Agarrá la solución **equivocada**, ocho y uno, y metela en el sistema **original**. La
primera ecuación da diez, exacto, perfecto. La segunda da diez coma ocho contra diez coma
cuatro. Está cerca.

O sea: **una solución que está al doble de distancia de la verdadera cumple las ecuaciones
casi bien.**

Esa es la moraleja que tenés que poder escribir: **en un sistema mal condicionado, que la
sustitución cierre no garantiza nada.** El chequeo que en cualquier otro contexto es tu
seguro de vida, acá te miente en la cara. Y no porque esté mal hecho, sino porque el sistema
es así: hay un montón de soluciones muy distintas entre sí que satisfacen las ecuaciones de
manera aproximada. Esa es, de hecho, la otra definición que da el libro.

### La imagen gráfica, que es la que se pide

En dos por dos, cada ecuación es una **recta**, y la solución es el punto donde se cortan.

Bien condicionado es dos rectas que se cruzan **de frente**, bien abiertas, en un punto que
se ve clarísimo.

Mal condicionado es dos rectas **casi paralelas**. Se cortan, sí, pero en un ángulo tan
cerrado que el cruce es una mancha larga en vez de un punto. Movés una de las dos un
milímetro y el cruce se va corriendo kilómetros a lo largo de la mancha.

Y de ahí sale el puente con el álgebra. Si las pendientes son casi iguales, y multiplicás en
cruz esa igualdad aproximada, te queda la **fórmula 8.5**:

$$a_{11}a_{22} - a_{12}a_{21} \approx 0$${voz: a sub uno uno por a sub dos dos, menos a sub uno dos por a sub dos uno, aproximadamente igual a cero}

Que es exactamente el **determinante** de dos por dos. Conclusión, y es una frase para
escribir tal cual: **un sistema mal condicionado tiene determinante cercano a cero.**

### Desgracia cuatro: sistemas singulares

Es el caso extremo del anterior. Acá el determinante no es cercano a cero: **es cero,
exactamente.**

Pasa cuando dos ecuaciones son idénticas, o cuando una es combinación de las otras. Se
perdió un grado de libertad. En el fondo tenés menos ecuaciones que incógnitas, y no hay
solución única.

Gráficamente, en dos por dos, son rectas **paralelas**, que no se cortan nunca y entonces no
hay ninguna solución; o rectas **coincidentes**, que son la misma recta y entonces hay
infinitas.

Y lo que le gusta al libro, porque es lo práctico: **cómo lo detecta un programa.** Como el
determinante es el producto de la diagonal después de eliminar, si aparece **un cero en la
diagonal** durante la eliminación, el producto va a ser cero. El programa se frena ahí mismo,
avisa y no sigue. No hace falta calcular nada aparte.

### La tabla que los separa

Esta distinción, singular contra mal condicionado, es pregunta directa de parcial. Y el error
más común es decir que un sistema mal condicionado "no tiene solución". **Sí la tiene, y es
única.** Lo que pasa es que es un vidrio.

| En esto… | bien condicionado… | mal condicionado… | singular… |
|---|---|---|---|
| las rectas… | se cortan de frente | casi paralelas | paralelas o superpuestas |
| el determinante escalado… | lejos de cero | cercano a cero | exactamente cero |
| la solución… | única y estable | única, pero sensibilísima | ninguna, o infinitas |
| ¿se puede resolver?… | sí | sí, con cuidado | no tiene solución única |

## 7. El determinante miente si no escalás

Esto es fino y es muy preguntable, porque desarma algo que acabamos de decir.

Dijimos: determinante cerca de cero quiere decir mal condicionado. **Y es verdad a medias**,
porque "cerca de cero" no quiere decir nada si no sabés con qué comparar.

El Ejemplo 9.7 lo muestra de una manera que no deja respuesta. Agarrá el sistema mal
condicionado de recién, cuyo determinante es menos cero coma dos, y **multiplicá las dos
ecuaciones por diez**. ¿Cambió algo? La solución no. El condicionamiento tampoco: las rectas
son exactamente las mismas rectas. Pero el determinante ahora vale **menos veinte**.

Y ahí tenés el escándalo: un sistema mal condicionado con determinante veinte, al lado de un
sistema bien condicionado con determinante ocho. El indicador dio vuelta el resultado.

**Conclusión: el determinante solo no sirve, porque depende de la magnitud de los
coeficientes.**

### El arreglo: escalar antes de comparar

**Escalar** es dividir cada ecuación por su coeficiente de mayor valor absoluto, de manera
que **el coeficiente más grande de cada renglón quede valiendo uno**. Es ponerlos a todos en
la misma unidad antes de medirlos.

Hecho eso, el Ejemplo 9.8 muestra que la comparación se vuelve honesta: el bien condicionado
da uno coma tres tres tres y el mal condicionado da menos cero coma cero cinco. Y el truco de
multiplicar por diez **desaparece solo**, porque al escalar vuelve a ser el mismo sistema.

La frase para la hoja: **como el determinante depende de la escala de los coeficientes, para
usarlo como indicador de condicionamiento hay que escalar primero las ecuaciones de modo que
el coeficiente máximo de cada renglón sea uno.**

### Las otras dos maneras de detectarlo

El libro menciona tres caminos en total. El primero es el que acabamos de ver. Los otros dos:

El segundo es con la **matriz inversa y las normas**, que es el número de condición de la
sección 10.3. **No entra en este parcial**, pero conviene nombrarlo en una respuesta, porque
muestra que sabés que existe.

El tercero es brutalmente simple y es el que más convence: **perturbar los coeficientes un
poquito y volver a resolver.** Si la solución se movió mucho, el sistema está mal
condicionado. Es la definición aplicada con las manos. Lo único malo es que cuesta el doble
de tiempo.

Y una tranquilidad que el libro se toma el trabajo de dar: **la mayoría de los sistemas que
salen de problemas reales de ingeniería son, por naturaleza, bien condicionados.** Esto es un
cuidado que hay que tener, no una maldición de todos los días.

## 8. El remedio principal: el pivoteo

Llegamos a la sección cuatro del capítulo, que es la lista de remedios. Son tres: más cifras,
pivoteo y escalamiento. El primero se despacha en dos renglones, los otros dos son los
importantes.

### Remedio uno: más cifras significativas

Es el más obvio: si el redondeo te molesta, redondeá menos. Precisión extendida. Funciona
contra el mal condicionamiento y contra el redondeo. **El precio es más cálculo y más
memoria**, y eso en sistemas grandes se nota.

### Remedio dos: el pivoteo

La definición, que conviene decir completa:

> **Pivoteo parcial:** antes de eliminar con el renglón $k$, mirar la columna $k$ **desde el
> renglón $k$ hacia abajo**, buscar el elemento de **mayor valor absoluto** e intercambiar
> renglones para que ese elemento quede de pivote.

Tres detalles que se cobran si los decís mal:

Primero, se busca **en la columna**, no en el renglón. Es un error clásico.

Segundo, se busca **desde la diagonal hacia abajo**, no en toda la columna. Lo que está
arriba de la diagonal ya tiene ceros ganados en pasos anteriores, y moverlos sería deshacer
el trabajo.

Tercero, es por **valor absoluto**. No importa el signo, importa el tamaño.

### Para qué sirve: tres cosas, no una

1. **Evita la división entre cero.** La más obvia.
2. **Minimiza el error de redondeo**, porque hace que dividas siempre por el número más
   grande disponible.
3. **Ayuda en parte con el mal condicionamiento.**

La segunda razón es la que hay que poder explicar, porque es la que no es evidente. Va así:
el factor de eliminación tiene el pivote **en el denominador**. Si el pivote es chiquito, el
factor es **enorme**. Y ese factor enorme multiplica a toda la fila pivote, errores de
redondeo incluidos, antes de restarla. O sea que los errores que ya tenías **se amplifican**
en vez de diluirse. Encima, después vas a dividir por ese mismo pivote chico en la
sustitución hacia atrás, y vas a volver a amplificar. Y suelen aparecer restas de números
casi iguales, que es lo peor de todo.

Eligiendo el pivote más grande de la columna, los factores quedan todos **con módulo menor o
igual a uno**. Y multiplicar un error por algo menor que uno lo **achica**. Ahí está toda la
justificación, en una frase: el pivoteo hace que los factores no puedan amplificar.

### El ejemplo que lo demuestra, con números

Es el Ejemplo 9.9, y es demoledor. Dos ecuaciones. La primera tiene un coeficiente de
0.0003 y otro de tres. La segunda tiene dos unos. La solución exacta es un tercio y dos
tercios.

**Sin pivotear**, el pivote es ese 0.0003, un número chiquito. La segunda incógnita sale
bien. Pero al despejar la primera te queda, arriba, la resta de dos números casi iguales, y
abajo, el 0.0003. Resta peligrosa dividida por número chico.

Mirá lo que pasa según cuántas cifras lleves:

| Con esta cantidad de cifras… | el error sin pivotear es… | y con pivoteo es… |
|---|---|---|
| tres… | 1099 por ciento | 0.1 por ciento |
| cuatro… | 100 por ciento | 0.01 por ciento |
| cinco… | 10 por ciento | 0.001 por ciento |

Con seis cifras el error sin pivotear baja a uno por ciento, y con siete a una décima de uno
por ciento. O sea que te hacen falta **siete cifras sin pivotear** para llegar a donde el
pivoteo llega con **tres**.

Y lo que hay que subrayar: **es el mismo sistema, son las mismas cuentas y es la misma
cantidad de cifras.** Lo único que cambió fue **el orden de las dos filas**. Eso es todo lo
que hace el pivoteo parcial, y eso es todo lo que hay que decir para justificarlo.

### El pivoteo completo, que es pregunta trampa

El **pivoteo completo** busca el mayor elemento en todas las filas **y en todas las
columnas** que quedan, e intercambia las dos cosas.

Y la pregunta trampa es si es mejor. La respuesta: **casi no se usa.** ¿Por qué? Porque
intercambiar columnas **cambia el orden de las incógnitas**. Ya no sabés cuál equis es cuál,
y tenés que llevar un registro aparte para poder reordenarlas al final. Esa complicación en
el programa no se justifica con la ganancia que da. El estándar es el parcial.

### Cómo lo hacen los programas de verdad

Dato lindo para cerrar una respuesta. Mover renglones de lugar físicamente, en una matriz
grande, cuesta tiempo. Entonces los programas **no los mueven**: guardan un **vector de
índices** que dice cuál es el renglón pivote de cada paso, y van leyendo las filas en ese
orden durante la eliminación y durante la sustitución. El libro dice que así las operaciones
se hacen **in situ**, o sea sin copiar nada.

Y la advertencia de siempre: **cada intercambio le cambia el signo al determinante.**

## 9. El tercer remedio: el escalamiento

### Qué problema resuelve

El pivoteo compara valores absolutos. ¿Y si las ecuaciones están escritas en unidades muy
distintas? El libro da el ejemplo de un circuito donde unas tensiones están en microvoltios y
otras en kilovoltios. Ahí los coeficientes difieren en órdenes de magnitud **por una razón
que no tiene nada que ver con el sistema**, y el pivoteo, que compara a lo bruto, elige mal.

### El ejemplo, que es muy claro

Es el Ejemplo 9.10. Primera ecuación: dos por la primera incógnita más cien mil por la
segunda, igual a cien mil. Segunda ecuación: uno más uno igual a dos. La solución correcta es
uno y uno.

**Pivoteo sin escalar.** En la primera columna compara el dos con el uno. Gana el dos, así
que **no intercambia**. Y con tres cifras significativas el resultado es un desastre: la
segunda incógnita sale bien, pero la primera sale **cero**. Cien por ciento de error.

¿Qué pasó? Que el dos **parecía** grande. Pero en su propio renglón está al lado de un cien
mil. En proporción, ese dos es microscópico. El pivoteo lo miró fuera de contexto.

**Si escalás todo**, dividiendo cada renglón por su máximo, la primera ecuación pasa a
empezar con 0.00002, y ahí se ve de una que hay que intercambiar. Intercambiás, resolvés y
sale uno y uno.

### Pero no se escala para calcular: se escala para decidir

Esta es la parte fina, y es exactamente lo que suelen preguntar.

**El escalamiento también introduce redondeo.** Es una división más, y las divisiones
redondean. El libro lo muestra con un renglón que, al escalarlo con tres cifras, queda con el
primer coeficiente y el término independiente **ya redondeados**. Le metiste error al sistema
antes de empezar.

Por eso se recomienda la tercera opción: **usar los valores escalados únicamente para decidir
si hay que pivotear, y hacer todas las cuentas con los coeficientes originales.** Lo mejor de
los dos mundos: la decisión se toma con la información correcta y la aritmética se hace sin
el redondeo extra.

La contra, chiquita: el determinante que vas a calcular queda **sin escalar**. Pero como en la
mayoría de las aplicaciones no hace falta el determinante, es el enfoque más usado. De hecho
es el que está en el algoritmo final del libro, la Figura 9.6.

### El algoritmo completo, en dos líneas

Si te preguntan qué le agrega el algoritmo definitivo a Gauss simple, son dos cosas:

Una: **no escala las ecuaciones**, pero calcula para cada renglón su máximo absoluto y decide
el pivoteo comparando los cocientes. Es la opción que acabamos de ver.

Dos: **vigila la diagonal con una tolerancia**. Si un pivote escalado queda por debajo de esa
tolerancia, el sistema se declara **singular**, se devuelve un código de error y se corta el
cálculo. No lo deja seguir para que no escupa cualquier cosa.

Y tiene tres módulos: eliminación hacia adelante, sustitución hacia atrás y pivoteo.

## 10. Gauss-Jordan, la sección 9.7

Es una variación de Gauss, y tiene **dos diferencias**. Hay que decir las dos:

1. **Elimina cada incógnita de todas las demás ecuaciones**, no solamente de las que están
   abajo. O sea que también limpia hacia arriba.
2. **Normaliza** cada renglón, dividiéndolo por su propio pivote.

¿Qué queda al final? No una triangular: queda **la matriz identidad**, unos en la diagonal y
ceros en todo lo demás. Y entonces la solución está **escrita directamente** en la columna de
los términos independientes. No hace falta sustitución hacia atrás.

### La trampa, que es casi segura

Suena mejor, ¿no? Se saltea una fase entera. Y sin embargo **el método preferido sigue siendo
Gauss**. Hay que poder explicar por qué, y el argumento es la **fórmula 8.6**:

$$\text{Gauss-Jordan: } n^3 \qquad \text{contra} \qquad \text{Gauss: } \frac{2n^3}{3}$${voz: Gauss-Jordan, ene al cubo, contra Gauss, dos ene al cubo sobre tres}

Gauss-Jordan hace alrededor de **un cincuenta por ciento más de operaciones**.

El razonamiento, que es la respuesta completa: **"no necesita sustitución hacia atrás" no
significa "es más rápido".** La sustitución hacia atrás cuesta ene al cuadrado, que es
calderilla. Y lo que Gauss-Jordan agrega limpiando también hacia arriba cuesta **un tercio de
ene al cubo más**. Cambiaste una monedita por un billete. Pésimo negocio.

### Entonces, ¿para qué está?

Porque **se sigue usando**, y el caso típico es **calcular la matriz inversa a mano**: pegás
la identidad a la derecha de la matriz, llevás la matriz a la identidad, y del otro lado te
queda la inversa. Para eso Gauss-Jordan es el camino natural.

## 11. Sistemas no lineales, la sección 9.6

Primero, qué hace esta sección en este capítulo. Todo el capítulo nueve resuelve sistemas
**lineales**. Un sistema es **no lineal** si alguna ecuación tiene productos de incógnitas,
potencias, senos, exponenciales: cualquier cosa que no sea coeficiente por incógnita.

¿Y por qué está acá, entonces? Por una razón preciosa: **un sistema no lineal no se resuelve
directo, pero se puede linealizar alrededor de una aproximación.** Eso te deja un sistema
**lineal**, que resolvés con **Gauss**. Y repetís. O sea que **la eliminación de Gauss es el
motor que va adentro de cada iteración.** Esa frase, sola, ya justifica media respuesta.

### Primero, el caso de una variable

Si no viste el capítulo seis, esto es lo mínimo. **Newton-Raphson** busca la raíz de una
función. Parado en un punto, trazás la **tangente** a la curva ahí, y mirás dónde esa tangente
cruza el eje. Ese cruce es tu próxima aproximación. Es la **fórmula 8.7**:

$$x_{i+1} = x_i - \frac{f(x_i)}{f'(x_i)}$${voz: equis sub i más uno, igual a equis sub i, menos efe de equis sub i, sobre efe prima de equis sub i}

**De dónde sale**, que es lo que después se generaliza: escribís el desarrollo de Taylor de
la función truncado en el primer orden, o sea el valor más la derivada por el paso. Eso es
justamente la recta tangente. Después **igualás a cero**, porque en la raíz la función vale
cero, y despejás el paso. Listo.

Converge **muy rápido** cuando arranca cerca: la cantidad de cifras correctas más o menos se
duplica en cada iteración. Pero **no hay garantía general**: si arrancás lejos puede diverger
u oscilar, y si la derivada vale cero divide por cero, que es el caso de la tangente
horizontal, que nunca cruza el eje.

### El contraste: iteración de punto fijo

Vale la pena como contraste, porque es el primer intento natural y falla. La idea es despejar
una incógnita de cada ecuación y usar eso como fórmula de iteración.

El problema es que **el resultado depende de cómo despejaste**. El libro muestra el mismo
sistema con dos despejes distintos: uno **diverge** escandalosamente a la segunda iteración, y
el otro **converge** tranquilo. Mismo sistema, mismo punto de arranque, misma idea. Solo
cambió el álgebra de despeje.

Por eso el libro concluye que para sistemas no lineales el punto fijo tiene **utilidad
limitada**: las condiciones que garantizan convergencia son tan restrictivas que casi nunca
las podés verificar.

### Newton-Raphson para muchas ecuaciones, que es lo que pide 9.6

La receta es la misma de una variable, repetida para cada ecuación.

Para cada una de las ecuaciones del sistema escribís su **Taylor de primer orden** alrededor
de la aproximación que tenés. Eso es el valor de la función, más la suma de todas las
derivadas parciales multiplicadas por sus incrementos. Después **igualás a cero**, igual que
antes, porque la solución es donde todas las funciones valen cero.

¿Y qué te queda? Un **sistema lineal**. Porque los valores de las funciones y de sus derivadas
en el punto actual son **números conocidos**: las únicas incógnitas son los incrementos. Esa
es toda la gracia.

La matriz de coeficientes de ese sistema lineal es la matriz de todas las derivadas parciales,
y tiene nombre: es el **Jacobiano**. El elemento de la **fila $k$ y la columna $j$** es la
derivada parcial de la ecuación $k$ respecto de la incógnita $j$. O sea: **cada fila es una
ecuación y cada columna es una incógnita**, que es la misma convención de siempre.

La forma más cómoda de escribirlo es la **fórmula 8.8**:

$$Z\,\Delta X = -F$${voz: zeta mayúscula por delta mayúscula equis mayúscula, igual a menos efe mayúscula}

Y como escrita así, en símbolos, se escucha medio apretada, la misma fórmula dicha en
palabras:

$$\text{Jacobiano} \cdot \text{incremento} = -\,\text{funciones}$${voz: Jacobiano por incremento, igual a menos funciones}

El Jacobiano es la matriz de derivadas parciales, el incremento es lo que hay que sumarle a
la aproximación actual para pasar a la siguiente, y las funciones son las ecuaciones del
sistema evaluadas en el punto donde estás parado. El libro le pone corchetes al Jacobiano y
llaves a los vectores, que es su manera de marcar qué es matriz y qué es vector.

Y mirala de reojo al lado de la fórmula 8.7: **es exactamente la misma.** Incremento igual a
menos función dividido derivada. Lo único que cambió es que la derivada ahora es una matriz, y
que "dividir por una matriz" se dice **resolver un sistema**. Por eso cada iteración de
Newton-Raphson multivariable es **una corrida completa de eliminación de Gauss**.

El Jacobiano, entonces, **cumple el papel de la derivada**. Si tenés que definirlo en el
parcial, esa es la frase.

### Las dos desventajas, que el libro enumera

Son pregunta directa, y son dos. No una, no tres.

**Primera: no es fácil evaluar el Jacobiano.** Tenés que derivar cada ecuación respecto de
cada incógnita, que son ene al cuadrado derivadas parciales, y encima **volver a evaluarlas en
cada iteración**. El remedio que menciona el libro es una variante que **aproxima esas
derivadas por diferencias finitas**, en vez de calcularlas a mano.

**Segunda: necesita valores iniciales excelentes.** Y acá está la parte cruel: con una sola
variable podés graficar la función y ver más o menos dónde está la raíz. **Con varias
incógnitas no hay gráfico que valga**, así que no hay un procedimiento simple para encontrar
el punto de arranque. Quedás a merced de la prueba y error o del conocimiento que tengas del
sistema físico.

El remedio para esta segunda es más interesante: **reformular el problema como una
minimización.** Armás una función que es la **suma de los cuadrados** de todas las ecuaciones,
y buscás dónde se hace mínima. ¿Por qué funciona? Porque en la solución verdadera cada
ecuación vale cero, así que la suma de cuadrados vale cero; y una suma de cuadrados **no puede
ser menor que cero**. O sea que ese mínimo es el mínimo absoluto, y está justo en la solución.
Es más lento, pero converge mucho mejor. Pasa a ser un problema de optimización.

## 12. Las respuestas armadas, para escribir en la hoja

Esta sección es para escuchar la víspera. Son las preguntas más probables, con la respuesta
redactada como para copiarla.

**"¿Por qué se llama eliminación de Gauss simple?"** Porque no toma ninguna precaución: usa
como pivote el elemento de la diagonal tal como viene, sin verificar si es cero o muy chico, y
trabaja con las cifras que tenga. Si un pivote es cero, el método falla aunque el sistema
tenga solución.

**"Explique la eliminación de Gauss."** Consta de dos fases. En la eliminación hacia adelante
se combinan los renglones de la matriz aumentada, restando a cada fila la fila pivote
multiplicada por un factor elegido para anular el coeficiente, hasta obtener un sistema
triangular superior equivalente. En la sustitución hacia atrás se despeja la última incógnita,
que queda sola, y con ella se van despejando las anteriores de abajo hacia arriba. El costo es
del orden de dos tercios de ene al cubo operaciones, concentradas casi todas en la
eliminación.

**"¿Qué es un sistema mal condicionado?"** Es aquel en el que cambios pequeños en los
coeficientes producen cambios grandes en la solución. Gráficamente, en dos por dos, las rectas
son casi paralelas; algebraicamente, el determinante es cercano a cero. Es peligroso porque
los errores de redondeo actúan como pequeños cambios en los coeficientes y se amplifican, y
porque la sustitución en las ecuaciones originales puede cerrar bien aun con una solución muy
equivocada. Como el determinante depende de la escala, para usarlo como indicador hay que
escalar primero las ecuaciones de modo que el coeficiente máximo de cada renglón sea uno.

**"Diferencia entre singular y mal condicionado."** Un sistema singular tiene determinante
exactamente cero porque al menos una ecuación es combinación de las otras, y no tiene solución
única: o no tiene ninguna, o tiene infinitas. Uno mal condicionado sí tiene solución única,
pero su determinante es cercano a cero y la solución es muy sensible a cambios pequeños en los
coeficientes. En la eliminación, la singularidad se detecta porque aparece un cero en la
diagonal.

**"¿Qué es el pivoteo parcial y para qué sirve?"** Consiste en elegir como pivote, en cada
paso, el elemento de mayor valor absoluto de la columna, desde la diagonal hacia abajo,
intercambiando renglones. Evita la división entre cero y reduce los errores de redondeo,
porque un pivote pequeño genera factores grandes que amplifican los errores y obliga a restas
de números casi iguales. El pivoteo completo busca también entre las columnas, pero casi no se
usa porque intercambiar columnas cambia el orden de las incógnitas y complica el algoritmo sin
una ganancia que lo justifique. Cada intercambio de renglones cambia el signo del
determinante.

**"¿Qué es el escalamiento?"** Es dividir cada ecuación por su coeficiente de mayor valor
absoluto, de modo que el máximo de cada renglón quede en uno. Sirve cuando las ecuaciones
tienen coeficientes de magnitudes muy distintas, por ejemplo por usar unidades diferentes,
porque en ese caso el pivoteo por valor absoluto puede elegir un pivote grande en términos
absolutos pero chico en relación con su renglón. Como escalar también introduce redondeo, se
recomienda usar los valores escalados solo para decidir el pivoteo y hacer los cálculos con
los coeficientes originales.

**"Gauss contra Gauss-Jordan."** Gauss-Jordan es una variación con dos diferencias: elimina
cada incógnita de todas las ecuaciones, no solo de las siguientes, y normaliza cada renglón
dividiéndolo por su pivote. Así la matriz de coeficientes queda convertida en la identidad y
la solución se lee directamente, sin sustitución hacia atrás. Sin embargo requiere alrededor
de un cincuenta por ciento más de operaciones, ene al cubo contra dos tercios de ene al cubo,
por lo que Gauss sigue siendo el método preferido. Gauss-Jordan se usa sobre todo para
calcular la matriz inversa.

**"¿Cómo se resuelve un sistema no lineal?"** Con la versión multidimensional de
Newton-Raphson. Para cada ecuación se escribe un desarrollo de Taylor de primer orden
alrededor de la aproximación actual y se iguala a cero. Como los valores de las funciones y de
sus derivadas en ese punto son conocidos, resulta un sistema lineal cuya matriz de
coeficientes es el Jacobiano, la matriz de las derivadas parciales. Ese sistema se resuelve
con eliminación de Gauss, se obtiene la nueva aproximación y se repite hasta que el error sea
menor que la tolerancia. Tiene dos desventajas: el Jacobiano es difícil de evaluar, y el
método necesita valores iniciales muy buenos.

## 13. Los errores que más se cobran

- **Decir un tercio de ene al cubo.** Son **dos tercios**. El libro cuenta multiplicaciones y
  sumas por separado y hay que sumarlas.
- **Decir que un sistema mal condicionado no tiene solución.** Sí tiene, y es única.
- **Decir que determinante chico es mal condicionado, sin aclarar que hay que escalar.** Es la
  mitad de la respuesta.
- **Olvidar el cambio de signo del determinante** cuando hubo intercambios.
- **Buscar el pivote en el renglón.** Se busca en la **columna**, de la diagonal hacia abajo.
- **Decir que el pivoteo completo es mejor y más usado.** Casi no se usa.
- **Confiar en la sustitución como prueba definitiva.** En un sistema mal condicionado te
  miente.
- **Verificar la solución en el sistema triangularizado** en lugar del original.
- **Olvidar aplicarle las operaciones al término independiente.** Por eso se trabaja con la
  matriz aumentada.
- **Decir que Gauss-Jordan es más rápido porque se saltea una fase.** Es un cincuenta por
  ciento más caro.

## 14. El único ejercicio que conviene hacer a mano

Todo lo anterior entra como teoría y se escribe, no se calcula. Pero hay **un** ejercicio
que vale la pena hacer una sola vez, y no por la cuenta: porque las preguntas más probables
se contestan muchísimo mejor habiendo visto pasar las cosas. Por qué un pivote chico
amplifica, por qué el determinante sale de la diagonal y por qué el intercambio le cambia el
signo son tres cosas que, hechas una vez, ya no se olvidan.

Son quince minutos. Pausá acá, agarrá papel y hacelo antes de escuchar la resolución.

### El enunciado

Resolvelo por eliminación de Gauss **con pivoteo parcial**, mostrando la matriz aumentada
después de cada columna, y calculá además el determinante. Las tres ecuaciones son:

$$x_1 + x_2 - x_3 = 4$${voz: equis sub uno, más equis sub dos, menos equis sub tres, igual a cuatro}

$$6x_1 + 2x_2 + 2x_3 = 8$${voz: seis equis sub uno, más dos equis sub dos, más dos equis sub tres, igual a ocho}

$$-3x_1 + 4x_2 + x_3 = 4$${voz: menos tres equis sub uno, más cuatro equis sub dos, más equis sub tres, igual a cuatro}

Dos pistas y nada más. Una: en la primera columna **hay que intercambiar**, así que te vas a
tener que acordar de lo del signo. Dos: la solución da entera y los números son cómodos, así
que si te aparecen decimales largos y feos, revisá.

### La resolución, paso a paso

**Primera columna.** Los candidatos a pivote son el uno, el seis y el tres, en valor
absoluto. Gana el **seis**, que está en la segunda fila. **Intercambiás la primera con la
segunda.** Ese es el primer intercambio: anotalo, porque la cuenta de intercambios es lo que
después le va a fijar el signo al determinante.

Ahora la primera fila es seis, dos, dos, igual a ocho.

**El primer factor** es uno sobre seis. Se lo aplicás a la fila que quedó segunda, que es la
que originalmente era la primera: uno, uno, menos uno, igual a cuatro. Le restás un sexto de
la fila pivote y queda: cero, dos tercios, menos cuatro tercios, igual a ocho tercios.

**El segundo factor** es menos tres sobre seis, o sea **menos un medio**. Y acá tenés la
trampa de los signos de siempre: el factor es negativo, así que restarlo **suma**. La tercera
fila queda: cero, cinco, dos, igual a ocho.

Primera columna lista. Dos ceros abajo del seis.

**Segunda columna.** Mirá de la diagonal para abajo: tenés dos tercios y tenés cinco. Gana el
**cinco**. **Segundo intercambio.** Y fijate que este es el que casi todo el mundo se saltea,
porque ya venía eliminando y se olvida de que hay que pivotear **en cada columna**, no solo
en la primera.

**El tercer factor** es dos tercios dividido cinco, o sea dos quinceavos. Aplicado a la
última fila, deja: cero, cero, menos ocho quintos, igual a ocho quintos.

**La matriz ya es triangular.** En la diagonal tenés seis, cinco y menos ocho quintos.

**Sustitución hacia atrás.** La tercera ecuación dice menos ocho quintos por la tercera
incógnita igual a ocho quintos, así que la tercera incógnita vale **menos uno**. Con eso, la
segunda ecuación da **dos**. Y con las dos, la primera da **uno**.

$$x_1 = 1 \qquad x_2 = 2 \qquad x_3 = -1$${voz: equis sub uno igual a uno, equis sub dos igual a dos, equis sub tres igual a menos uno}

**El determinante.** Producto de la diagonal: seis por cinco por menos ocho quintos, que da
menos cuarenta y ocho. ¿Y el signo? Hubo **dos** intercambios, así que menos uno elevado a la
dos es **más uno**, y el determinante queda en **menos cuarenta y ocho**.

$$D = -48$${voz: de mayúscula, igual a menos cuarenta y ocho}

### Los tres chequeos

**Uno: sustituí en las ecuaciones originales.** Uno más dos más uno da cuatro. Seis más
cuatro menos dos da ocho. Menos tres más ocho menos uno da cuatro. Las tres cierran.

**Dos: el determinante por cofactores**, sobre la matriz del enunciado, también da menos
cuarenta y ocho. Y como no es cero, confirma que el sistema no es singular.

**Tres, y este es el lindo: hacelo de nuevo pivoteando solo en la primera columna**, o sea
salteándote el segundo intercambio a propósito. Te van a quedar otros números en la diagonal,
seis, dos tercios y doce, cuyo producto es **más** cuarenta y ocho. Pero ahora hubo **un**
solo intercambio, así que menos uno elevado a la uno es **menos uno**, y el determinante
vuelve a dar menos cuarenta y ocho.

Eso es lo que hay que llevarse de este ejercicio: **el camino cambia los números de la
diagonal, y el factor de signo lo compensa exactamente.** El determinante es del sistema, no
del camino que elegiste. Si te dio más cuarenta y ocho, lo que te falta no es una cuenta: te
olvidaste de contar los intercambios.

## 15. Lo que hay que llevarse

Si te quedás con cinco frases de todo esto, que sean estas.

**Una.** Gauss es convertir un sistema enredado en uno triangular con la misma solución, y
después bajar la escalera. Dos fases: eliminación hacia adelante y sustitución hacia atrás.

**Dos.** Cuesta **dos tercios de ene al cubo**, y casi todo está en la eliminación.

**Tres.** El pivoteo parcial elige el mayor de la columna de la diagonal para abajo, y lo hace
por tres razones: evitar el cero, achicar el redondeo y ayudar con el condicionamiento. Y cada
intercambio da vuelta el signo del determinante.

**Cuatro.** Mal condicionado es rectas casi paralelas y determinante cerca de cero **después
de escalar**; y ahí la sustitución deja de ser una prueba confiable. Singular es determinante
cero exacto y sin solución única.

**Cinco.** Los no lineales se linealizan con Taylor, queda un sistema lineal cuya matriz es el
**Jacobiano**, y se resuelve con Gauss en cada iteración. El Jacobiano hace de derivada.

Y ahora la autoevaluación, que son ocho preguntas de teoría, igual que el parcial.

## Autoevaluación

Primero van las ocho preguntas y después, en otra sección, las respuestas. Pausá después de
cada una y contestala en voz alta o en papel antes de seguir. Son todas de desarrollo, así que
lo que importa no es acertar una palabra sino **poder sostener media carilla**.

### Las preguntas

1. ¿Por qué la eliminación de Gauss convierte el sistema en triangular y no en otra cosa?
   ¿Qué tiene de especial esa forma?
2. ¿Cuánto cuesta la eliminación de Gauss y en cuál de las dos fases está casi todo el
   trabajo? ¿Qué consecuencia práctica tiene eso?
3. Un compañero dice: "mi sistema tiene determinante 0.004, está mal condicionado". ¿Qué le
   contestás?
4. Explicá, sin usar la palabra "porque sí", por qué un pivote chico amplifica el error de
   redondeo.
5. ¿Qué diferencia hay entre un sistema singular y uno mal condicionado? Nombrá cómo se ve
   cada uno gráficamente.
6. Sustituiste tu solución en las ecuaciones originales y cierra bien. ¿Podés estar tranquilo?
7. Gauss-Jordan no necesita sustitución hacia atrás. ¿Por qué, entonces, no es el método
   preferido?
8. ¿Qué pinta la eliminación de Gauss en un método para resolver sistemas **no lineales**?

### Las respuestas

**Respuesta uno.** Porque en un sistema triangular superior la última ecuación tiene una sola
incógnita, así que se despeja directo; y con ese valor, la anterior también queda con una sola
incógnita, y así hacia arriba. El problema original es difícil porque las incógnitas están
acopladas y no se puede despejar ninguna sin las otras; la forma triangular es exactamente la
forma en la que ese acoplamiento se desarma de a una. Y se puede llegar a ella sin cambiar la
solución porque sumarle a una ecuación un múltiplo de otra es una operación que no mueve el
punto de corte.

**Respuesta dos.** Cuesta del orden de **dos tercios de ene al cubo** operaciones, más
términos de orden ene al cuadrado. La sustitución hacia atrás aporta solo ene al cuadrado, así
que **casi todo el trabajo está en la eliminación hacia adelante**: para mil ecuaciones, más
del noventa y nueve por ciento. Las consecuencias son dos: para mejorar el método hay que
atacar esa fase, que es lo que hace la descomposición LU al guardar los factores para
reusarlos; y como hay muchísimas operaciones, el error de redondeo se acumula más cuanto más
grande es el sistema.

**Respuesta tres.** Que con ese dato solo no se puede saber. El determinante **depende de la
escala de los coeficientes**: si multiplicás una ecuación por diez, la solución y el
condicionamiento no cambian, pero el determinante sí. El libro muestra un sistema mal
condicionado con determinante menos veinte al lado de uno bien condicionado con determinante
ocho. Lo que hay que hacer primero es **escalar**: dividir cada ecuación por su coeficiente de
mayor valor absoluto, de modo que el máximo de cada renglón sea uno. Recién con los
determinantes escalados la comparación significa algo.

**Respuesta cuatro.** Porque el pivote está en el **denominador** del factor de eliminación.
Un pivote chico da un factor grande, y ese factor multiplica a toda la fila pivote, con los
errores de redondeo que esa fila ya trae, antes de restarla. Los errores no se diluyen: se
amplifican. Y además, en la sustitución hacia atrás se vuelve a dividir por ese pivote, con lo
que se amplifican otra vez; y suelen aparecer restas de números casi iguales, que pierden
cifras significativas. Eligiendo el mayor de la columna, todos los factores quedan con módulo
menor o igual a uno, y multiplicar un error por algo menor que uno lo achica.

**Respuesta cinco.** El singular tiene determinante **exactamente cero**: una ecuación es
combinación de las otras y no hay solución única, o no hay ninguna o hay infinitas.
Gráficamente, rectas paralelas o superpuestas. El mal condicionado **sí tiene solución única**,
pero su determinante escalado es cercano a cero y la solución es muy sensible a cambios chicos
en los coeficientes. Gráficamente, rectas casi paralelas: se cortan, pero en un ángulo tan
cerrado que el punto de corte se corre muchísimo si una de las dos se mueve apenas.

**Respuesta seis.** No necesariamente. En un sistema mal condicionado, **un amplio rango de
soluciones satisface las ecuaciones de manera aproximada**. El libro lo muestra con un ejemplo
donde la solución verdadera es cuatro y tres, y una solución equivocada, ocho y uno,
reemplazada en el sistema original da diez exacto en una ecuación y diez coma ocho contra diez
coma cuatro en la otra. Casi cierra, y está al doble de distancia. Así que la sustitución es
una prueba necesaria pero no suficiente, y en un sistema mal condicionado no alcanza.

**Respuesta siete.** Porque saltearse la sustitución hacia atrás ahorra muy poco y limpiar
también hacia arriba cuesta mucho. La sustitución hacia atrás cuesta ene al cuadrado;
Gauss-Jordan, al eliminar cada incógnita de **todas** las ecuaciones, agrega un tercio de ene
al cubo. En total, ene al cubo contra dos tercios de ene al cubo: un cincuenta por ciento más
caro. Se usa igual, sobre todo para calcular la matriz inversa, pero no para resolver un
sistema.

**Respuesta ocho.** Pinta todo: es **el motor de cada iteración**. Un sistema no lineal no se
resuelve directo, pero se puede linealizar con un desarrollo de Taylor de primer orden de cada
ecuación alrededor de la aproximación actual. Al igualar a cero queda un sistema **lineal**
cuya matriz de coeficientes es el Jacobiano y cuyo término independiente es menos el vector de
funciones. Ese sistema se resuelve con eliminación de Gauss, se actualiza la aproximación y se
repite. Por eso la sección de sistemas no lineales está en el capítulo de Gauss y no en otro
lado.
