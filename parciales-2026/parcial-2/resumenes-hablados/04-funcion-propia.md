# Punto 4 hablado — Función propia y valor propio

> Apunte para escuchar. Las fórmulas están en KaTeX
> porque el lector las pronuncia.

## Antes de arrancar

Secciones 7.1 y 7.2 de Mata Hernández, páginas 257 a 265. Es **práctica**.

Y te lo digo sin vueltas: **es el ejercicio más barato de todo el parcial si lo entendés
bien.** No hay nada para calcular que no hayas calculado ya en el Parcial 1. La función de
transferencia es la misma. Lo único nuevo es dónde la evaluás y cómo leés el resultado.

Son cuatro ideas y la última es una receta de un renglón.

**Cómo están numeradas las fórmulas acá.** Las que armamos nosotros llevan número y se
llaman **fórmula**: fórmula 4.1, fórmula 4.2, y así, donde el cuatro es el número de este
apunte. Las del libro se citan siempre con la palabra **ecuación** adelante: la ecuación
7.1, la ecuación 7.3. Entonces alcanza con la palabra para saber de cuál se habla, y vos
podés pedirme "explicame la fórmula 4.5" sin ambigüedad.

## 1. La idea central

Empecemos con una imagen.

Tenés un vidrio de color. Le hacés pasar luz roja pura y del otro lado sale **luz roja**,
quizás más débil, pero roja. No sale verde, no sale una mezcla. El vidrio puede atenuarla,
pero no puede cambiarle el color.

Una exponencial compleja atravesando un sistema lineal e invariante se comporta igual. Entra
$e^{j\omega_0 t}$ y sale **la misma** $e^{j\omega_0 t}$, multiplicada por un número. La
frecuencia no cambia. Nunca. Eso es ser **función propia**.

Y ese número por el que queda multiplicada es el **valor propio**. Es un número complejo, o
sea que tiene magnitud y fase, y eso es todo lo que el sistema le puede hacer a la señal:
cambiarle el tamaño y correrla en el tiempo.

**Fórmula 4.1, la relación de función propia.** Es lo que dicen las ecuaciones 7.2 y 7.3
del libro, y conviene tenerla escrita porque todo el apunte vive de ella:

$$x(t) = e^{j\omega_0 t} \ \Longrightarrow\ y(t) = H(j\omega_0)\,e^{j\omega_0 t}$${voz: equis de te, igual a e elevado a jota omega sub cero te, implica que i griega de te es igual a hache de jota omega sub cero, por e elevado a jota omega sub cero te}

Leela despacio, porque es rara la primera vez. A la izquierda y a la derecha está **la
misma exponencial**, con la misma $\omega_0$ adentro. Lo único que se agregó es un factor
adelante. Ese factor es el valor propio:

$$\text{valor propio} = H(j\omega_0)$${voz: valor propio, igual a hache de jota omega sub cero}

**Tres símbolos que se confunden entre sí**, y vale la pena separarlos ahora:

| El símbolo… | es… | y depende de… |
|---|---|---|
| $H(s)${voz: hache mayúscula de ese} | la función de transferencia, la de siempre | la variable $s$, que es libre |
| $H(j\omega_0)${voz: hache mayúscula de jota omega sub cero} | el **valor propio**: la misma $H${voz: hache mayúscula} evaluada en la frecuencia de la entrada | un número fijo, el de la entrada |
| $\lvert H \rvert${voz: la magnitud de hache mayúscula} y $\angle H${voz: el ángulo de hache mayúscula} | la magnitud y el ángulo de ese número | nada más, ya son dos números reales |

O sea que no son tres objetos distintos: son **el mismo objeto en tres grados de
concreción**. Primero una función, después un número complejo, después ese número partido
en dos reales. Todo el ejercicio es bajar por esa escalera.

### El vocabulario, que viene del álgebra lineal

Si cursaste álgebra, esto ya lo viste con otro nombre. Un autovector de una matriz es el
vector que la matriz no rota, solo estira o encoge: $A\mathbf{v} = \lambda\mathbf{v}${voz: a mayúscula por uve, igual a lambda por uve}.

Acá es exactamente lo mismo. El sistema hace de matriz, la exponencial compleja hace de
autovector, y el valor propio hace de autovalor. Por eso la ecuación tiene esa forma.

| El término… | significa… | y lo viste en… |
|---|---|---|
| función propia | la señal que atraviesa el sistema sin cambiar de forma | álgebra, como autovector |
| valor propio | el número complejo que la multiplica | es la $H(s)${voz: hache mayúscula de ese} del Parcial 1 |
| función de transferencia | $H(s)${voz: hache mayúscula de ese}, la transformada de la respuesta al impulso | el capítulo 4 |
| respuesta en frecuencia | la misma $H${voz: hache mayúscula}, mirada como función de la frecuencia | lo mismo, sobre el eje imaginario |

### Por qué la exponencial compleja y no el seno

Esta pregunta puede caer tal cual, así que escuchá la respuesta.

Derivá una exponencial compleja: te devuelve **la misma función** multiplicada por una
constante. Ahora derivá un seno: te devuelve un **coseno**, que es otra función.

Como un sistema lineal e invariante no es más que una combinación de derivadas, la
exponencial sale escalada y limpia, mientras que el seno sale mezclado con el coseno. Por
eso el seno **no** es función propia y la exponencial sí.

¿Y entonces cómo se trabaja con senos y cosenos, que son las señales reales? Se los pasa a
exponenciales con Euler, se procesa cada una, y se vuelve al final. Es un rodeo, pero es un
rodeo que funciona siempre.

## 2. De dónde sale: la respuesta permanente

Vale la pena entender de dónde viene, porque explica dos detalles de notación que
sorprenden.

El capítulo arranca recordando que la respuesta total es entrada cero más estado cero y
que, **si el sistema es estable**, la parte de entrada cero se va a cero con el tiempo. O
sea que a la larga solo queda el estado cero.

Y de ese estado cero, planteado como convolución, el libro separa dos pedazos: uno que se
queda y otro que se desvanece porque la respuesta al impulso es absolutamente integrable.
Lo que sobrevive es la **respuesta permanente**, que es la **fórmula 4.2** y es la ecuación
7.1 del libro:

$$y_p(t) = e^{j\omega_0 t}\int_0^{\infty} h(\tau)\,e^{-j\omega_0\tau}\,d\tau$${voz: i griega sub pe de te, igual a e elevado a jota omega sub cero te, por integral desde cero hasta infinito de «hache de tau por e elevado a menos jota omega sub cero tau, de tau»}

Mirá bien la forma de esa expresión, porque ahí está todo el punto. **Esa integral no
depende de $t$.** Es un número complejo que depende solamente de la frecuencia. Así que la
salida es, literalmente, la entrada multiplicada por una constante.

**Y esa integral ya la conocés.** Comparala con la transformada de Laplace de la respuesta
al impulso, que es la integral de $h(\tau)$ por $e^{-s\tau}$. Es **la misma integral** con
$s$ reemplazado por $j\omega_0$. O sea:

$$\int_0^{\infty} h(\tau)\,e^{-j\omega_0\tau}\,d\tau = H(s)\ \text{evaluada en}\ s = j\omega_0$${voz: integral desde cero hasta infinito de «hache de tau por e elevado a menos jota omega sub cero tau, de tau», igual a hache de ese evaluada en ese igual a jota omega sub cero}

Ahí está el puente entero del capítulo, en un renglón: **el valor propio no es un objeto
nuevo, es tu transferencia del Parcial 1 con $s$ reemplazado por $j$ por la frecuencia de
la entrada.** Y de paso se ve por qué la fórmula 4.1 tiene la pinta que tiene: metés la 4.2
adentro de la 4.1 y es la misma cosa escrita de dos maneras.

### Dos consecuencias de notación que confunden

**Primera: acá no se escribe $u(t)$.** Como se trabaja con la respuesta permanente, ni la
entrada ni la salida llevan escalón. Y esto es exactamente lo opuesto a los capítulos 3 y
5, donde el escalón marcaba el dominio de validez y olvidarlo era un error. Acá ponerlo es
el error. La permanente vale para todo $t$, no tiene principio.

**Segunda: se omite el subíndice.** De acá en adelante, cuando el libro escribe $y(t)$ está
hablando de la permanente.

Y una advertencia de fondo: **la estabilidad es la hipótesis que sostiene todo el
capítulo.** Si el sistema fuera inestable, la parte de entrada cero no se iría nunca y no
existiría "la respuesta permanente". Si en un ejercicio te dan un sistema inestable y te
piden esto, algo está mal en el enunciado.

## 3. Las dos formas de conseguir el valor propio

### Camino A, desde la respuesta al impulso

Si te dan $h(t)$, podés integrar directamente. Pero el libro recomienda otra cosa, y
hacele caso: **transformá primero con Laplace y evaluá después**. O sea, sacás $H(s)${voz: hache mayúscula de ese} y
recién ahí ponés $s = j\omega_0$.

Es más corto que arrastrar la frecuencia adentro de la integral. En el Ejemplo 7.1 el libro
hace los dos y el segundo le sale en tres renglones menos.

### Camino B, desde la ecuación diferencial

Este es el más rápido cuando te dan la ecuación, y es el del Ejemplo 7.5.

Suponés que la salida es $H(s)${voz: hache mayúscula de ese} por $e^{st}$, derivás, y notás que cada derivada agrega una
potencia de $s$. Es la **fórmula 4.3**:

$$y(t) = H(s)e^{st}, \qquad \frac{dy}{dt} = H(s)\,s\,e^{st}, \qquad \frac{d^2y}{dt^2} = H(s)\,s^2 e^{st}$${voz: i griega de te, igual a hache de ese por e elevado a ese te, la derivada de i griega respecto de te, igual a hache de ese por ese por e elevado a ese te, y la derivada segunda de i griega respecto de te, igual a hache de ese por ese al cuadrado por e elevado a ese te}

Reemplazás en la ecuación, sacás $e^{st}$ de factor común, y despejás.

**Hagamos eso en general, que es lo que te deja la cuenta hecha para cualquier ejercicio.**
La ecuación diferencial de un sistema lineal e invariante, escrita en largo, es:

$$a_N\,y^{(N)} + \cdots + a_1\,y^{(1)} + a_0\,y = b_M\,x^{(M)} + \cdots + b_1\,x^{(1)} + b_0\,x$${voz: a sub ene mayúscula por la derivada ene mayúscula de i griega, más puntos suspensivos, más a sub uno por la derivada primera de i griega, más a sub cero por i griega, igual a be sub eme mayúscula por la derivada eme mayúscula de equis, más puntos suspensivos, más be sub uno por la derivada primera de equis, más be sub cero por equis}

donde el superíndice entre paréntesis es **el orden de la derivada**: $y^{(2)}$ es la
derivada segunda, $y^{(1)}$ es la primera, y la $y$ sola es la función sin derivar. Lo
escribo así nada más para que entren todas en un renglón; en la hoja escribís las derivadas
como siempre.

Para segundo orden, que es el caso que te va a tocar, eso mismo escrito a la manera de
siempre es:

$$a_2\frac{d^2y}{dt^2} + a_1\frac{dy}{dt} + a_0\,y = b_0\,x$${voz: a sub dos por la derivada segunda de i griega respecto de te, más a sub uno por la derivada de i griega respecto de te, más a sub cero por i griega, igual a be sub cero por equis}

Y la regla que ordena todo esto es de una línea, la misma forma de regla que en tiempo
discreto: **el subíndice de cada coeficiente es el orden de la derivada a la que acompaña,
y ese mismo número es el exponente de la $s$.** El $a_2$ acompaña a la derivada segunda y
va con $s$ al cuadrado; el $a_0$ acompaña a la salida sin derivar y va solo.

Es literalmente la misma regla del apunte 3, con una palabra cambiada: allá el subíndice
era **el desplazamiento** y acá es **el orden de la derivada**. En los dos casos, ese
número es el exponente de la variable.

Aplicando la fórmula 4.3 a cada término y cancelando $e^{st}$, queda la **fórmula 4.4**, la
transferencia como cociente de dos polinomios:

$$H(s) = \frac{b_M s^M + \cdots + b_1 s + b_0}{a_N s^N + \cdots + a_1 s + a_0}$${voz: hache de ese, igual a «be sub eme mayúscula por ese a la eme mayúscula, más puntos suspensivos, más be sub uno por ese, más be sub cero», sobre «a sub ene mayúscula por ese a la ene mayúscula, más puntos suspensivos, más a sub uno por ese, más a sub cero»}

Mirala bien, porque es puro trámite de lectura: **arriba van los coeficientes del lado de
la entrada, abajo los del lado de la salida**, cada uno con la potencia de $s$ que le da su
subíndice. No hay que resolver nada, hay que copiar.

Y fijate el parentesco con el apunte 3: allá el denominador igualado a cero era la ecuación
característica, y sus raíces eran los valores característicos. Acá ese mismo denominador
igualado a cero te da **los polos**. Son la misma cosa mirada desde dos lados.

En la práctica, entonces, la regla es: **reemplazá cada derivada por una potencia de $s$,
en los dos lados, y despejá.** Si en el Parcial 1 sacabas la transferencia como la salida
sobre la entrada con condiciones iniciales nulas, esto es exactamente lo mismo, pero sin
transformar nada.

## 4. La receta, que es lo que vas a usar

Escribís el valor propio en forma polar: una magnitud y un ángulo. Y entonces, para una
entrada sinusoidal real, la salida sale de un renglón. Esta es la **fórmula 4.5**, y si te
tenés que acordar de una sola de todo el apunte, es esta:

$$x(t) = A\cos(\omega_0 t + \varphi) \ \Longrightarrow\ y(t) = A\,\lvert H\rvert\,\cos\!\big(\omega_0 t + \varphi + \angle H\big)$${voz: equis de te, igual a a mayúscula por coseno de «omega sub cero te más fi», implica que i griega de te es igual a a mayúscula por la magnitud de hache, por coseno de «omega sub cero te, más fi, más el ángulo de hache»}

Dicho en voz alta, que es como conviene memorizarlo: **la magnitud multiplica, la fase se
suma, y la frecuencia no se toca.**

**De dónde sale cada pedazo de la fórmula 4.5**, que es lo que la vuelve mecánica:

| Esta pieza del resultado… | sale de… | y se arma… |
|---|---|---|
| la amplitud $A${voz: a mayúscula} por la magnitud | la entrada y el valor propio | **multiplicando** |
| la frecuencia $\omega_0$ | la entrada sola | **copiándola igual** |
| la fase $\varphi$ más el ángulo | la entrada y el valor propio | **sumando** |

O sea que la fórmula 4.5 tampoco se "usa": se **copia con los cuatro números adentro**. Los
cuatro son la amplitud y la fase de la entrada, que te las da el enunciado, y la magnitud y
el ángulo del valor propio, que son la única cuenta real del ejercicio.

| El sistema puede… | y eso lo decide… |
|---|---|
| escalar la amplitud | la magnitud del valor propio, que **multiplica** |
| correr la señal en el tiempo | el ángulo del valor propio, que se **suma** a la fase |
| cambiar la frecuencia | nada: **la frecuencia nunca cambia** |

Esa última fila es la definición operativa de función propia. Un sistema no lineal sí
podría cambiar la frecuencia; uno lineal e invariante, jamás.

### Cómo sacar magnitud y ángulo sin equivocarte

Si el valor propio es un cociente de complejos, la magnitud es el cociente de magnitudes y
el ángulo es la **resta** de ángulos: el del numerador menos el del denominador. Esa es la
**fórmula 4.6**, y la escribo en dos renglones aparte para que se escuchen bien. El de los
ángulos:

$$\angle\frac{Z_1}{Z_2} = \angle Z_1 - \angle Z_2$${voz: el ángulo de «zeta sub uno sobre zeta sub dos», igual al ángulo de zeta sub uno, menos el ángulo de zeta sub dos}

Y el de las magnitudes, que dicho en palabras es: la magnitud del cociente es el cociente
de las magnitudes.

Para bajar de un complejo escrito como parte real más parte imaginaria a sus dos números,
la magnitud:

$$\lvert a + jb \rvert = \sqrt{a^2 + b^2}$${voz: la magnitud de «a más jota be», igual a raíz cuadrada de «a al cuadrado más be al cuadrado»}

Y el ángulo:

$$\angle(a+jb) = \arctan\frac{b}{a}$${voz: el ángulo de «a más jota be», igual al arcotangente de be sobre a}

Y acá va el atajo que cubre casi todos los ejercicios: **el numerador suele ser un número
real positivo**, así que su ángulo es cero, y entonces el ángulo del valor propio es
simplemente **el ángulo del denominador cambiado de signo**.

De ahí salen las fases negativas de casi todos los ejercicios. Y tiene sentido físico: un
sistema real **atrasa** la señal, no la adelanta. Si te da un adelanto, revisá el signo.

Para el denominador, la magnitud es la raíz de la suma de los cuadrados, y el ángulo es el
arcotangente del cociente, **mirando el cuadrante**. Si la parte real es negativa, el
arcotangente de la calculadora te miente por $\pi$.

## 5. Varias armónicas a la vez

Hasta acá una sola exponencial. Ahora el salto que conecta con el punto 5.

Como la exponencial compleja es función propia, una señal periódica se puede escribir como
una **superposición de exponenciales armónicamente relacionadas**. Esa es la serie
exponencial de Fourier, la **fórmula 4.7**:

$$x(t) = \sum_{k=-\infty}^{\infty} a_k\,e^{jk\omega_0 t}$${voz: equis de te, igual a sumatoria desde ka igual a menos infinito hasta más infinito de «a sub ka por e elevado a jota ka omega sub cero te»}

Y la respuesta permanente se calcula armónica por armónica. Es la **fórmula 4.8**:

$$y(t) = \sum_{k=-\infty}^{\infty} a_k\,H(jk\omega_0)\,e^{jk\omega_0 t}$${voz: i griega de te, igual a sumatoria desde ka igual a menos infinito hasta más infinito de «a sub ka por hache de jota ka omega sub cero, por e elevado a jota ka omega sub cero te»}

**Comparalas renglón contra renglón**, porque la diferencia es una sola cosa. La 4.7 y la
4.8 son idénticas salvo que en la salida apareció un factor $H${voz: hache mayúscula} metido adentro de la suma.
No cambió el coeficiente $a_k$, no cambió la exponencial, no cambió la frecuencia: **se
agregó un multiplicador, y uno distinto por cada $k$.** Eso es aplicar la fórmula 4.1
término a término, que se puede hacer porque el sistema es lineal.

**Lo importante es esto: el valor propio se evalúa en cada armónica por separado.** Uno
para la fundamental, otro para la segunda armónica, otro para la tercera. **No es un solo
número: es uno por armónica, y en general son distintos.**

Y ahí está todo el sentido de la palabra "filtrar". Pensá en el ecualizador de un equipo de
música: cada banda tiene su propia perilla. El sistema hace eso solo, y las perillas son los
valores propios.

Un detalle que se olvida siempre: **el término constante de la señal también atraviesa el
sistema.** Una constante es la armónica de frecuencia cero, así que queda multiplicada por
$H(0)${voz: hache mayúscula de cero}. No pasa gratis a menos que $H(0)${voz: hache mayúscula de cero} valga uno.

### Leer los coeficientes a ojo

Por ahora los coeficientes se leen a ojo, pasando senos y cosenos a exponenciales. Las dos
identidades de Euler son todo lo que hace falta. Son la **fórmula 4.9**:

$$\cos\theta = \frac{e^{j\theta} + e^{-j\theta}}{2}, \qquad \sin\theta = \frac{e^{j\theta} - e^{-j\theta}}{2j}$${voz: coseno de theta, igual a «e elevado a jota theta, más e elevado a menos jota theta», sobre dos, y seno de theta, igual a «e elevado a jota theta, menos e elevado a menos jota theta», sobre dos jota}

El subíndice $k$ es **el múltiplo de la frecuencia fundamental**. Si la fundamental es
$\omega_0$, el término que lleva $e^{j2\omega_0 t}$ es el coeficiente dos.

Y tres reglas prácticas que salen de esas identidades:

| En la señal, si aparece… | los coeficientes quedan… |
|---|---|
| un coseno | **iguales** en más $k$ y en menos $k$, los dos valen un medio |
| un seno | **opuestos**, por el $2j$ del denominador |
| un coseno con fase | la fase viaja adentro del coeficiente, como factor exponencial |
| una constante | es el coeficiente cero, y es el **valor medio** de la señal |

Ojo con la segunda fila, porque el libro tiene ahí una errata en el Ejemplo 7.2: escribe los
dos coeficientes del seno como iguales cuando del desarrollo se ve que son opuestos.

## 6. El Ejemplo 7.5, que es el molde

Te lo cuento entero porque es, muy probablemente, la forma del ejercicio.

El sistema es de segundo orden: la segunda derivada de la salida, más dos veces la primera,
más cinco veces la salida, igual a cinco veces la entrada. Y la entrada es un coseno de
frecuencia raíz de tres, con una fase de $\pi$ sobre ocho.

**Paso uno, la transferencia.** Leo los coeficientes como en la fórmula 4.4. Del lado de la
salida: $a_2$ vale uno, $a_1$ vale dos y $a_0$ vale cinco. Del lado de la entrada: $b_0$
vale cinco y no hay derivadas de la entrada, así que arriba va un número solo. Copio cada
coeficiente con la potencia de $s$ que le da su subíndice y queda:

$$H(s) = \frac{5}{s^2+2s+5}$${voz: hache de ese, igual a cinco sobre «ese al cuadrado, más dos ese, más cinco»}

Fijate que **el cinco de arriba y el cinco de abajo no tienen nada que ver entre sí**: el
de arriba es el $b_0$, el que multiplica a la entrada; el de abajo es el $a_0$, el que
multiplica a la salida sin derivar. Que coincidan es casualidad del enunciado.

**Paso dos, paso a $j\omega$.** Y acá el detalle que más se cobra: **$(j\omega)$ al cuadrado
es menos $\omega$ al cuadrado.** La $j$ al cuadrado es menos uno. Entonces:

$$H(j\omega) = \frac{5}{(5-\omega^2) + j2\omega}$${voz: hache de jota omega, igual a cinco sobre «cinco menos omega al cuadrado, más jota dos omega»}

Fijate que quedó **cinco menos omega al cuadrado**. Si te queda cinco más, perdiste el
signo y todo lo que sigue sale mal.

**Paso tres, evalúo en la frecuencia de la entrada**, que es raíz de tres. Su cuadrado es
tres, así que cinco menos tres da dos:

$$H(j\sqrt{3}) = \frac{5}{2 + j2\sqrt{3}}$${voz: hache de jota raíz de tres, igual a cinco sobre «dos más jota dos raíz de tres»}

La magnitud del denominador es la raíz de cuatro más doce, o sea raíz de dieciséis, que es
**cuatro**. Redondo. Y su ángulo es el arcotangente de dos raíz de tres sobre dos, o sea el
arcotangente de raíz de tres, que es **$\pi$ sobre tres**.

Entonces el valor propio tiene magnitud cinco cuartos y ángulo menos $\pi$ sobre tres.

**Paso cuatro, la receta**, que es copiar la fórmula 4.5 con los cuatro números adentro.
La amplitud de entrada es uno, así que la de salida es uno por cinco cuartos, o sea cinco
cuartos. La frecuencia se copia igual, raíz de tres. Y la fase de entrada era $\pi$ sobre
ocho, a la que le sumo el ángulo del valor propio, que es menos $\pi$ sobre tres:

$$\frac{\pi}{8} - \frac{\pi}{3} = -\frac{5\pi}{24}$${voz: pi sobre ocho, menos pi sobre tres, igual a menos cinco pi sobre veinticuatro}

$$y(t) = \frac{5}{4}\cos\!\left(\sqrt{3}\,t - \frac{5\pi}{24}\right)$${voz: i griega de te, igual a cinco cuartos por coseno de «raíz de tres te, menos cinco pi sobre veinticuatro»}

Y listo. Cuatro pasos.

### Los chequeos

**La ganancia en continua.** Evaluando en cero, la transferencia vale uno. O sea que a
frecuencia cero el sistema no atenúa. Pero en raíz de tres amplifica a uno coma veinticinco:
**tiene un pico**. Es coherente con polos complejos poco amortiguados.

**La estabilidad.** Los polos están en menos uno más menos dos $j$, con parte real negativa,
así que el sistema es estable. **Sin eso no habría respuesta permanente** y el ejercicio no
tendría sentido.

**La frecuencia no cambió.** Entró raíz de tres, salió raíz de tres. Si te cambió, algo
hiciste mal.

**La fase se atrasó.** Es lo que hace un sistema físico.

## 7. El puente con el Parcial 1

Vale la pena decirlo explícito, porque te ahorra estudiar de nuevo.

| Lo que ya sabés del Parcial 1… | se usa acá así… |
|---|---|
| la transferencia como transformada de la respuesta al impulso | es la misma; solo se evalúa en $s = j\omega_0$ |
| la salida como transferencia por entrada, con condiciones nulas | es el estado cero; acá nos quedamos con su parte permanente |
| polos y estabilidad | la estabilidad es la hipótesis que hace existir la permanente |
| transitoria y permanente | acá se trabaja **solo** con la permanente |
| números complejos en polar | es toda la cuenta del valor propio |

Y un dato que vale oro: **la cátedra ya tomó este ejercicio.** En los parciales viejos hay
uno con entrada exponencial de frecuencia raíz de tres cuyo resultado era magnitud dos y
ángulo menos $\pi$ sobre tres. Es **el mismo denominador** del Ejemplo 7.5, con otro
numerador. Cualquier transferencia con ese denominador, evaluada en raíz de tres, da ángulo
menos $\pi$ sobre tres.

## 8. Los errores que más se cobran

- Evaluar en $\omega_0$ en vez de en $j\omega_0$. Falta la $j$, y el resultado no tiene nada que ver.
- Olvidar que $j$ al cuadrado es menos uno. De ahí sale el "cinco menos omega al cuadrado".
- Sumar la magnitud y multiplicar la fase. Es al revés: **magnitud multiplica, fase suma**.
- Poner $u(t)$ en el resultado. Acá no va, y es justo al revés que en los capítulos 3 y 5.
- Usar un solo valor propio para varias armónicas. Cada una tiene el suyo.
- Olvidar que el término constante también se multiplica, por el valor en cero.
- Errar el cuadrante del arcotangente cuando el denominador tiene parte real negativa.
- Dar coeficientes iguales cuando la señal viene de un seno. Ahí son opuestos.
- Aplicar todo esto a un sistema inestable. No hay permanente si la entrada cero no se va.

## 9. Lo que hay que llevarse

Cuatro cosas.

Primero: la exponencial compleja entra y sale igual, solo cambiada en magnitud y fase. La
frecuencia nunca cambia.

Segundo: el valor propio es la transferencia del Parcial 1 evaluada en $j$ por la frecuencia
de la entrada. No hay nada nuevo que calcular.

Tercero, y es la receta: **magnitud multiplica, fase suma.**

Y cuarto: con varias armónicas, un valor propio por armónica, y la constante también cuenta.

Y ahora, la autoevaluación, que está acá abajo: son seis ejercicios, y el quinto es justo el
de la constante que todo el mundo olvida.

## Autoevaluación

Primero van las seis preguntas y después, en otra sección, las respuestas. Pausá después de
cada pregunta y resolvela en papel antes de seguir.

### Las preguntas

1. ¿Qué quiere decir que $e^{j\omega_0 t}$ sea función propia de un sistema lineal e
   invariante, y qué es el valor propio?
2. La respuesta al impulso es $h(t) = 3e^{-4t}u(t)$ y la entrada es $x(t) = \cos(3t)$.
   Hallá la salida.
3. El sistema es $\frac{dy}{dt} + 5y = 10x$, con entrada
   $x(t) = 4\cos\left(5t - \frac{\pi}{6}\right)$. Hallá la respuesta permanente.
4. ¿Por qué el seno no es función propia y la exponencial compleja sí?
5. Un sistema tiene $H(j\omega) = \frac{1}{1 + j\omega}${voz: hache mayúscula de jota omega, igual a uno sobre uno más jota omega} y la entrada es
   $x(t) = 2 + \cos(t)$. ¿Cuánto vale la salida permanente? Ojo con el término constante.
6. ¿Qué hipótesis sobre el sistema hace falta para que exista la respuesta permanente, y en
   qué parte de la deducción de la ecuación 7.1 se usa?

### Las respuestas

**Respuesta uno.** Que al aplicarla, la respuesta permanente es la misma exponencial
multiplicada por una constante compleja: no cambia de forma ni de frecuencia, solo de
amplitud y de fase. El valor propio es esa constante: la función de transferencia evaluada
en $s = j\omega_0$, la frecuencia de la entrada. Son las ecuaciones 7.2 y 7.3.

**Respuesta dos.** La transferencia es $H(s) = \frac{3}{s+4}${voz: hache mayúscula de ese, igual a tres sobre ese más cuatro}, así que en la frecuencia
tres queda $H(j3) = \frac{3}{4 + j3}${voz: hache mayúscula de jota tres, igual a tres sobre cuatro más jota tres}.

La magnitud es tres sobre la raíz de dieciséis más nueve, o sea tres quintos:

$$\lvert H(j3) \rvert = \frac{3}{\sqrt{16+9}} = \frac{3}{5} = 0.6$${voz: la magnitud de hache de jota tres, igual a tres sobre raíz cuadrada de «dieciséis más nueve», igual a tres quintos, igual a cero coma seis}

$$\angle H(j3) = -\arctan\left(\frac{3}{4}\right) \approx -0.6435\ \text{rad}$${voz: el ángulo de hache de jota tres, igual a menos el arcotangente de tres cuartos, aproximadamente menos cero coma seis cuatro tres cinco radianes}

$$y(t) = 0.6\cos\left(3t - 0.6435\right)$${voz: i griega de te, igual a cero coma seis por coseno de «tres te menos cero coma seis cuatro tres cinco»}

Chequeo: en continua, $H(0)${voz: hache mayúscula de cero} vale tres cuartos, y en la frecuencia tres bajó a 0.6. Un
pasabajos atenúa más cuanto más alta es la frecuencia, así que tiene sentido. Y el tres,
cuatro, cinco es el triángulo pitagórico: por eso da redondo.

**Respuesta tres.** Reemplazando cada derivada por $s$, queda $H(s)(s + 5) = 10${voz: hache mayúscula de ese, por ese más cinco, igual a diez}, o sea
$H(s) = \frac{10}{s+5}${voz: hache mayúscula de ese, igual a diez sobre ese más cinco}. En la frecuencia cinco:

$$H(j5) = \frac{10}{5 + j5}$${voz: hache de jota cinco, igual a diez sobre «cinco más jota cinco»}

$$\lvert H(j5) \rvert = \frac{10}{\sqrt{50}} = \sqrt{2} \approx 1.414$${voz: la magnitud de hache de jota cinco, igual a diez sobre raíz de cincuenta, igual a raíz de dos, aproximadamente uno coma cuatrocientos catorce}

$$\angle H(j5) = -\arctan(1) = -\frac{\pi}{4}$${voz: el ángulo de hache de jota cinco, igual a menos el arcotangente de uno, igual a menos pi sobre cuatro}

Magnitud multiplica, fase suma:

$$y(t) = 4\sqrt{2}\cos\left(5t - \frac{\pi}{6} - \frac{\pi}{4}\right) = 4\sqrt{2}\cos\left(5t - \frac{5\pi}{12}\right)$${voz: i griega de te, igual a cuatro raíz de dos por coseno de «cinco te, menos pi sobre seis, menos pi sobre cuatro», igual a cuatro raíz de dos por coseno de «cinco te menos cinco pi sobre doce»}

La suma de fases: menos pi sextos es menos dos pi doceavos, menos pi cuartos es menos tres
pi doceavos, y juntos dan menos cinco pi doceavos. Y fijate que la amplitud cuatro de la
entrada se multiplica por raíz de dos: queda alrededor de 5.66.

**Respuesta cuatro.** Porque la derivada de la exponencial compleja devuelve la misma
función por una constante:

$$\frac{d}{dt}e^{j\omega_0 t} = j\omega_0\,e^{j\omega_0 t}$${voz: la derivada respecto de te de «e elevado a jota omega sub cero te», igual a jota omega sub cero, por e elevado a jota omega sub cero te}

En cambio la derivada del seno es un coseno, que es otra función. Como un sistema lineal e
invariante es una combinación de derivadas, la exponencial sale escalada y el seno sale
mezclado con el coseno.

**Respuesta cinco.** Son dos armónicas, y cada una lleva su propio valor propio.

El término constante es la frecuencia cero: $H(j0) = 1${voz: hache mayúscula de jota cero, igual a uno}, así que el dos pasa tal cual. Este
es el que se suele olvidar: la constante también atraviesa el sistema, multiplicada por
$H(0)${voz: hache mayúscula de cero}.

El coseno tiene frecuencia uno: $H(j1) = \frac{1}{1 + j}${voz: hache mayúscula de jota uno, igual a uno sobre uno más jota}, con magnitud uno sobre raíz de
dos y ángulo menos pi cuartos. Entonces:

$$y(t) = 2 + \frac{1}{\sqrt{2}}\cos\left(t - \frac{\pi}{4}\right)$${voz: i griega de te, igual a dos, más uno sobre raíz de dos, por coseno de «te menos pi sobre cuatro»}

**Respuesta seis.** Hace falta que el sistema sea estable, o sea que la respuesta al
impulso sea absolutamente integrable. Se usa en dos lugares. Primero, para que la respuesta
de entrada cero se apague y solo quede el estado cero. Segundo, para que el término que
sobra en la descomposición de la respuesta de estado cero,

$$\int_t^{\infty} h(\tau)\,e^{j\omega_0(t-\tau)}\,d\tau,$${voz: integral desde te hasta infinito de «hache de tau por e elevado a jota omega sub cero por te menos tau, de tau»}

tienda a cero cuando $t$ tiende a infinito. Ese es exactamente el paso que deja la ecuación
7.1.
