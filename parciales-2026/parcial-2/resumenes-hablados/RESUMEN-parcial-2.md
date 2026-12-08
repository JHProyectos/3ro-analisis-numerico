# Resumen hablado — Recuperatorio del Parcial 2

> Versión para escuchar del archivo equivalente en la carpeta de teoría. Pensado para la víspera y la
> mañana del parcial: escuchalo entero de una, que dura más o menos lo que un viaje.

## Cómo usar esto

Esto no es para aprender nada nuevo. Es para **repasar**.

Si hay algo que escuchás acá y no te suena, no te pongas a estudiarlo ahora: anotalo y
andá al resumen hablado del punto que corresponda. Este archivo sirve si ya los escuchaste
todos.

Lo recorremos en cinco bloques: tiempo discreto, Fourier, Chapra capítulo 9, ecuaciones
diferenciales numéricas, y la lista de errores. Al final, la rutina de la mañana.

## 1. El alcance, y la advertencia

El alcance anunciado fue: el **capítulo 5 completo** de Señales y el **capítulo 7 hasta la
sección 7.4**, los dos como práctica. Y del Chapra, el **capítulo 9**, secciones uno, dos,
tres, cuatro, seis y siete, como teoría.

El profesor marcó además, por nombre, dos fórmulas del libro: las Ecuaciones 7.11 y 7.16.
Acá las vas a escuchar con **nuestra** numeración: son la **fórmula 5.3** y la **fórmula
5.4**, las del apunte de la serie de Fourier, que es el cinco.

Y eso vale para todo lo que viene: **de acá en adelante los números son siempre los
nuestros**, los de los apuntes. No vas a necesitar abrir ningún libro.

Y ahora la advertencia, que es la lección más cara del parcial de noviembre: **el alcance
escrito no agotó lo que entró.** Cayeron los **métodos numéricos para ecuaciones
diferenciales**, que son la Parte 7 de Chapra y no figuraban en ningún lado. Y cayeron los
**espectros de magnitud y fase**, que sí estaban en el alcance pero habían quedado sin
repasar.

Moraleja para el recuperatorio: **no apuestes a que el alcance escrito es un techo.**

## 2. Tiempo discreto, el capítulo 5

Largo está en los apuntes **uno, dos y tres**: ecuaciones en diferencias, convolución
discreta y respuestas en tiempo discreto.

### La traducción, de memoria

Todo el capítulo 5 es el capítulo 3 traducido. Si sabés la tabla de traducción, sabés el
capítulo.

| En continuo…  | en discreto queda… |
|---|---|
| la variable $t$ es real | la variable $n$ es **entera** |
| las señales van con paréntesis | van con **corchetes** |
| el impulso tiene área uno y no tiene valor en cero | la muestra unitaria **vale uno** en cero |
| las condiciones iniciales son en cero menos | son en menos uno y menos dos |
| el modo natural es una exponencial en $s$ | es una potencia de $z$ |
| la ecuación característica es en $s$ | es en **$z$**, nunca en lambda |
| el estado cero es una integral de convolución | es una **suma** de convolución |
| es estable si la parte real es negativa | es estable si **el módulo de $z$ es menor que uno** |

Esa última fila es la que más se cobra. En continuo mirás el semiplano izquierdo; en
discreto mirás el **círculo unitario**. Son criterios distintos y no se mezclan.

### Lo que hay que saber hacer

**Iterar.** Despejás el valor actual y avanzás muestra por muestra. Siempre sirve para
**chequear** las primeras muestras de una fórmula cerrada. Si tu fórmula y la iteración no
coinciden en las primeras dos, tu fórmula está mal.

**La propiedad de muestreo.** Toda secuencia es una suma de deltas corridas y escaladas.
De ahí sale la convolución.

**La suma de convolución.** Y sus límites, que es lo que más se pregunta:

| Si el sistema… | los límites de la suma van… |
|---|---|
| no sabés nada | de menos infinito a infinito |
| tiene respuesta al impulso **causal** | de menos infinito a $n$ |
| es causal **y** la entrada arranca en cero | de **cero a $n$** |

**La regla de las deltas**, que es el atajo más rápido: al convolucionar dos deltas
corridas, **los corrimientos se suman**. Todos contra todos, como una tabla de
multiplicar.

**Dos chequeos gratis.** El índice de arranque del resultado es la suma de los dos
arranques, y la longitud es la suma de las longitudes menos uno. Y además: **la suma de
todas las muestras de la salida es el producto de las dos sumas de entrada.** Ese segundo
no falla nunca.

### Entrada cero, estado cero y total

Cinco pasos y no hay más.

Uno: la **ecuación característica en $z$**. Cada retardo pasa a una potencia.

Dos: la forma de la respuesta de entrada cero, según las raíces.

| Si las raíces son… | la respuesta tiene la forma… |
|---|---|
| reales y distintas | una combinación de potencias de cada raíz |
| una raíz doble | lo mismo, pero una de las dos lleva un **$n$** multiplicando |
| complejas conjugadas | el módulo elevado a $n$, por una combinación de seno y coseno |

Tres: las constantes salen de las condiciones iniciales. Y acordate: **toda la condición
inicial le toca a la entrada cero.** El estado cero arranca en reposo por definición.
Cuidado con que $z$ a la menos uno es **uno sobre** $z$.

Cuatro: la **respuesta al impulso** tiene la misma forma que la de entrada cero, pero sus
constantes salen de **iterar el sistema en reposo** con una delta como entrada. No con las
condiciones iniciales del problema. Esa confusión es clásica.

Cinco: el total es la suma de las dos. Y la parte **transitoria** es la que tiende a cero;
la **permanente**, la que no.

Un atajo útil: la respuesta permanente ante un escalón vale la transferencia evaluada en
$z$ igual a uno.

### Estabilidad

Tres criterios, y son **equivalentes**: la suma de los módulos de la respuesta al impulso
es finita; todas las raíces están dentro del círculo unitario; o la respuesta al impulso
tiende a cero.

Y el ejemplo que aclara todo: **menos cero coma cinco es estable, y menos dos es
inestable.** El signo no importa. Importa el **módulo**.

Último detalle: causalidad y estabilidad son **independientes**. Un sistema puede ser
estable y no causal, o causal e inestable.

## 3. Fourier, el capítulo 7

Largo está en los apuntes **cuatro, cinco y seis**: función propia, serie de Fourier y
propiedades de la serie.

### Función propia

Entra una exponencial compleja, sale la misma exponencial multiplicada por un número.
Ese número es el **valor propio**, y es la transferencia evaluada en $j$ por la frecuencia.

Y la receta, que es lo que vas a usar: **la magnitud multiplica, la fase se suma, y la
frecuencia no cambia.**

Para sacar la transferencia desde la ecuación diferencial: **cada derivada pasa a una
potencia de $s$.** Nada más.

Dos detalles que se olvidan: **una constante en la entrada se multiplica por la
transferencia evaluada en cero**; y todo esto vale para la respuesta **permanente** de un
sistema **estable**.

### Las tres formas de la serie

La **exponencial** es la que se calcula, y es la **fórmula 5.1** para armar la señal y la
**5.2** para sacar los coeficientes. La **fórmula 5.3** es la de amplitud y fase, con un
**2** adelante. Y la **fórmula 5.4** es la de senos y cosenos, con el valor medio escrito
como **$b_0$ sobre dos**; sus dos integrales son la **fórmula 5.5**.

Y el error clásico al pasar de una a otra: **$b_0$ sobre dos es lo mismo que el
coeficiente cero.** Si ponés uno donde va el otro, el valor medio te queda al doble.

### Lo que hay que tener en la mano

El valor medio **siempre va aparte**, porque la fórmula general te daría cero sobre cero. Es
la **fórmula 5.6**, y sale **mirando el dibujo**: área en un período dividido el período.

La primitiva de la exponencial se divide por **menos $j$ por $k$ por omega cero**, todo
junto. Sin la $j$ y sin el menos, está mal.

Euler, las dos: restar las exponenciales da **dos $j$ seno**; sumarlas da **dos coseno**.
De la primera sale el 2 del ejemplo de la cuadrada, el que está explicado aparte.

Y la frecuencia fundamental es **dos pi sobre T**, la **fórmula 5.7**. No uno sobre T.

### Simetría, el mejor atajo

Si la señal es **par**, los coeficientes salen **reales** y solo hay cosenos. Si es
**impar**, salen **imaginarios puros**, el valor medio es cero y solo hay senos.

Y usalo como **control**: si la señal era par y te quedó una $j$, hay un error.

### Propiedades

La que más importa: **correr la señal en el tiempo no cambia el módulo del espectro, solo
la fase.**

Derivar multiplica por $jk\omega_0$; integrar divide, y exige valor medio cero.

**Parseval**: la potencia media es la suma de los módulos al cuadrado.

Y la que conecta con los sistemas: ante una entrada periódica, **cada armónica pasa sola**,
multiplicada por la transferencia evaluada en **su** frecuencia.

### Resultados de memoria

La **cuadrada centrada**, la del ejemplo explicado aparte: el valor medio es dos $T_1$ sobre $T$, y los
coeficientes van con un seno dividido el índice. Con período cuatro y semiancho uno, queda
seno de $k\pi$ sobre dos, dividido $k\pi$.

La **cuadrada impar**, de más uno a menos uno: los coeficientes de seno valen cuatro sobre
$k\pi$ en los impares, y cero en los pares.

Y el **pulso corrido**: los mismos coeficientes del centrado, por una exponencial de fase.

## 4. Chapra, el capítulo 9

Esto entra como **teoría**: preguntas cortas, media carilla. No hay cuentas.

Y como no hay cuentas, **no se practica**. Es la única parte del programa donde el tiempo
de lápiz no rinde: rinde el tiempo de leer en voz alta hasta poder sostener media carilla
sin mirar. Con una excepción, y es una sola: **hacé un ejercicio de eliminación con
pivoteo, una vez.** No por la cuenta, sino porque tres de las preguntas más probables
—por qué un pivote chico amplifica el redondeo, por qué el determinante sale de la diagonal
y por qué el intercambio le cambia el signo— se contestan muchísimo mejor habiéndolo visto
pasar. El ejercicio está, resuelto y con sus chequeos, en la **sección catorce del apunte
ocho**, que es el que desarrolla largo todo este bloque.

Lo que viene acá abajo es el repaso corto. Si algo no te suena, está largo en ese apunte.

**Gauss simple.** Dos fases: eliminación hacia adelante hasta llegar a una triangular
superior, y sustitución hacia atrás. Cuesta alrededor de **dos tercios de $n$ al cubo**
operaciones, y casi todas están en la eliminación. Y ojo con ese número, porque **cayó
textual en el parcial**: son dos tercios, no un tercio. El libro cuenta por separado las
multiplicaciones y las sumas, y hay que sumar las dos.

Se llama "simple" porque no hace nada para evitar pivotes nulos.

**División entre cero.** Si un pivote es cero, el factor de eliminación no se puede
calcular y el método falla aunque el sistema tenga solución perfecta. Y si el pivote es
muy chico, amplifica el redondeo. Se evita con pivoteo.

**Redondeo.** Cada operación con cifras limitadas mete un error, y como cada paso usa el
anterior, el error se propaga. Importa más cuanto más grande es el sistema.

**Mal condicionado.** Pequeños cambios en los coeficientes producen **grandes** cambios en
la solución. En dos por dos son rectas casi paralelas, y el determinante es cercano a cero.
Y la trampa: **sustituir no te salva**, porque una solución muy equivocada cumple las
ecuaciones casi bien.

**El determinante depende de la escala.** Multiplicar una ecuación por diez no cambia el
condicionamiento pero sí el determinante. Por eso, antes de compararlo, hay que **escalar**:
dividir cada renglón por su coeficiente más grande en valor absoluto.

**Singular.** Determinante exactamente cero: una ecuación es combinación de las otras y no
hay solución única. Se detecta porque aparece un cero en la diagonal durante la
eliminación.

**Pivoteo parcial.** En cada paso, elegir como pivote el elemento de **mayor valor absoluto
de la columna**, de la diagonal hacia abajo, e intercambiar renglones. Evita la división
entre cero y además reduce el redondeo, porque los factores quedan con módulo menor o igual
a uno. El pivoteo **completo** busca también entre las columnas, pero casi no se usa porque
obliga a reordenar las incógnitas.

Y no te olvides: **cada intercambio de renglones le cambia el signo al determinante.**

**Escalamiento.** Sirve cuando los coeficientes tienen magnitudes muy distintas, por
ejemplo por usar unidades distintas, porque ahí el pivoteo por valor absoluto puede elegir
mal. Pero como escalar también redondea, **se usa solo para decidir el pivoteo**, y las
cuentas se hacen con los coeficientes originales.

**Newton-Raphson para sistemas no lineales.** Se hace un Taylor de primer orden de cada
ecuación y se iguala a cero. Queda un **sistema lineal** cuya matriz es el **Jacobiano**,
que tiene en cada posición la derivada parcial de una función respecto de una incógnita.
Se resuelve con Gauss en cada iteración. Dos desventajas: el Jacobiano es difícil de
evaluar, y el método necesita valores iniciales muy buenos.

**Gauss-Jordan.** Elimina cada incógnita de **todas** las ecuaciones y normaliza, así que
queda la identidad y no hace falta sustitución hacia atrás. Pero cuesta alrededor de $n$ al
cubo contra dos tercios de $n$ al cubo, o sea **un cincuenta por ciento más**. Por eso se
prefiere Gauss. Se usa sobre todo para calcular la inversa.

## 5. Ecuaciones diferenciales numéricas

Esto no estaba en el alcance y cayó igual. Largo está en el apunte **siete**.

**El problema:** tenés la derivada y el punto de arranque, y querés los valores en una
grilla separada por un paso.

**La idea madre:** todos avanzan con **valor nuevo igual a valor viejo más pendiente por
paso**. Y **lo único que los diferencia es cómo estiman la pendiente.**

| El método… | estima la pendiente… | cuesta… | y tiene error global… |
|---|---|---|---|
| **Euler** | al principio del intervalo | una evaluación | de orden $h$ |
| **Heun** | promediando principio y final | dos evaluaciones | de orden $h^2$ |
| **punto medio** | en el centro del intervalo | dos evaluaciones | de orden $h^2$ |
| **RK4** | promediando cuatro, con pesos uno dos dos uno | cuatro evaluaciones | de orden $h^4$ |

Y las cosas que hay que poder decir:

**El error local es una potencia más que el global**, y **el orden del método se dice por
el global**. Euler es de primer orden.

**Euler es Taylor cortado en el término lineal.** Su limitación es que supone la pendiente
del principio para todo el intervalo, así que hace falta un paso muy chico.

**Predictor-corrector** quiere decir que una fórmula estima y otra mejora con esa
estimación. El corrector de Heun se puede iterar, pero **no converge al valor exacto**.

**Heun y punto medio son Runge-Kutta de segundo orden**, y **Euler es el de primer orden**.
No son familias distintas.

**Por qué RK4 es el estándar**, cuatro razones: es de cuarto orden, así que partir el paso
al medio divide el error por dieciséis; no hay que derivar la función; arranca solo; y
tiene la mejor exactitud por evaluación.

**Un paso contra pasos múltiples.** Los de un paso usan solo el punto anterior y
**arrancan solos**. Los de pasos múltiples usan puntos previos y **no arrancan solos**. Y
la trampa: **todo multipaso es predictor-corrector, pero no al revés.** Heun es
predictor-corrector y es de un paso.

**La estabilidad, que es el puente con el capítulo 5.** Euler aplicado a la ecuación de
prueba da una **ecuación en diferencias** con valor característico uno menos $a$ por $h$.
Es estable si el módulo es menor que uno, o sea si el paso es menor que dos sobre $a$. Es
literalmente el criterio del capítulo 5 aplicado acá.

**Rígida** quiere decir que tiene partes muy rápidas y muy lentas, y la rápida te obliga a
un paso chico en todo el intervalo aunque ya se haya apagado. La solución son los métodos
**implícitos**, como Euler hacia atrás, que son estables con cualquier paso pero obligan a
despejar en cada paso.

**Sistemas:** una ecuación de orden $n$ se convierte en $n$ de primer orden, y en cada paso
**todas las pendientes se calculan con los valores viejos**.

## 6. La lista de errores, corrida

Escuchá esta parte dos veces. Es la que más puntos salva.

**De tiempo discreto.** Usar el criterio de estabilidad del continuo: es **el módulo menor
que uno**. Poner los límites de cero a $n$ sin verificar causalidad. **Restar** los
corrimientos de las deltas, cuando se **suman**. Meter las condiciones iniciales en el
estado cero, cuando van todas a la entrada cero. Calcular la respuesta al impulso con las
condiciones del problema, cuando va **en reposo**. Olvidar el factor $n$ en la raíz doble.
Y pensar que cero coma cinco a la menos uno es cero coma cinco, cuando es **dos**.

**De Fourier.** Usar la fórmula general para el valor medio: da cero sobre cero, va aparte.
Escribir la primitiva sin la $j$ o sin el signo. Olvidar el **2** de la fórmula 5.3. Confundir
$b_0$ con $b_0$ sobre dos. Poner el coeficiente de seno con signo más cuando va **menos**.
Escribir la frecuencia fundamental como uno sobre T. Y dejar una $j$ suelta en una señal
par.

**De Chapra.** Decir que mal condicionado es que no tiene solución: **sí tiene**, única,
pero sensible. Juzgar el determinante sin escalar. Olvidar el cambio de signo por cada
intercambio. Pivotear buscando en el **renglón**, cuando se busca en la **columna**. Decir
que Gauss-Jordan es más rápido porque no tiene sustitución hacia atrás: es **más lento**.
Y traspóner el Jacobiano: cada **fila** es una ecuación.

**De ecuaciones diferenciales.** Confundir error local con global. En Runge-Kutta, ir al
medio con el paso entero, o calcular la tercera pendiente con la primera cuando va con la
segunda. Y decir que Heun es multipaso: es de **un** paso.

## 7. Cómo elegir el camino en el parcial

Es una pregunta por vez.

**¿Hay corchetes, o deltas con corchetes?** Entonces es tiempo discreto, capítulo 5. Y
según qué pidan: si piden primeras muestras, iterás. Si piden entrada cero, estado cero y
total, vas por la característica en $z$. Si es una convolución con pocas muestras, usás
deltas o tabla y chequeás con la suma. Si la entrada es una exponencial elevada a $n$, es
sumatoria con serie geométrica. Y si piden estabilidad, mirás el módulo de las raíces.

**¿Es tiempo continuo y la señal es periódica?** Entonces es serie de Fourier. Período,
frecuencia fundamental, valor medio a ojo, simetría, y después la integral. Y al final la
pasás a la fórmula 5.3 o a la 5.4 según pidan, con los puentes de la 5.10.

**¿Es tiempo continuo pero la entrada es una exponencial o un coseno?** Entonces es valor
propio. Sacás la transferencia, la evaluás en $j$ por la frecuencia, y aplicás la receta.

**¿Hay matrices o es una pregunta teórica?** Es Chapra capítulo 9. Respuesta en prosa, con
definición, causa, remedio y un ejemplo.

**¿Pregunta por métodos para resolver ecuaciones diferenciales?** Euler, Heun, punto medio
y Runge-Kutta, cada uno con su fórmula, su orden y su limitación.

## 8. La mañana del parcial

Cinco cosas y nada más.

Uno: volvé a escuchar los bloques dos y tres de este resumen, los de tiempo discreto y
Fourier.

Dos: escribí de memoria, en una hoja, las cuatro fórmulas de Fourier que hay que tener
sí o sí. La **5.3**, la cosenoidal, de amplitud y fase, **con el 2 adelante**. La **5.4**,
la trigonométrica, de senos y cosenos, con el valor medio como $b_0$ sobre dos. La **5.5**,
que son las dos integrales que dan esos coeficientes. Y la **5.10**, que son los puentes
para pasar de la exponencial a cualquiera de las otras dos sin recalcular nada.

Tres: escribí de memoria los tres métodos para ecuaciones diferenciales, con su orden al
lado. Euler, que es la **fórmula 7.3**, de orden uno. Heun, que son la **7.4** y la
**7.5**, predictor y corrector, de orden dos. Y Runge-Kutta de cuarto orden, la **fórmula
7.8**, con sus cuatro pendientes y el promedio pesado uno, dos, dos, uno.

Cuatro: releé la lista de errores de la sección seis.

Y cinco, la más importante: **nada nuevo.** Lo que no sabés a esta altura no lo vas a
aprender hoy, y lo único que vas a conseguir es llegar cansado. Cerrá la carpeta.
