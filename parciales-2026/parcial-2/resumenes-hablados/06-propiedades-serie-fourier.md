# Punto 6 hablado — Propiedades de la serie y espectros

> Apunte para escuchar. Las fórmulas están en
> KaTeX porque el lector las pronuncia.

## Antes de arrancar

Sección 7.4 del libro, páginas 270 a 283. Entra como **práctica**, y es el punto que estaba
en el alcance pero había quedado sin cubrir cuando se tomó el parcial. Justo de ahí salió
el pedido de los espectros de magnitud y fase del ejercicio tres. O sea que esto te lo
cobraron una vez: no dejes que pase de nuevo.

Para escuchar esto ya tenés que tener claro el punto 5, porque acá vamos a usar los
coeficientes ya calculados para sacar los de **otras** señales sin integrar nada.

**Cómo están numeradas las fórmulas acá.** Las que armamos nosotros llevan número y se
llaman **fórmula**: fórmula 6.1, fórmula 6.2, y así, donde el seis es el número de este
apunte. Las del libro se citan siempre con la palabra **ecuación** adelante, y los ejemplos
con la palabra **ejemplo**. Entonces podés pedirme "explicame la fórmula 6.5" sin
ambigüedad. Son nueve, de la 6.1 a la 6.9, y están numeradas en el mismo orden en que
aparecen en el apunte.

## 1. La idea: dejá de integrar

El libro lo dice sin vueltas al presentar la Tabla 7.1: las propiedades facilitan el
cálculo de los coeficientes en lugar de aplicar la ecuación de análisis.

Y la analogía es la de una receta base.

Imaginate que sabés hacer una salsa de tomate. Si alguien te pide salsa picante, no
arrancás de cero: le agregás ají a la que ya sabés. Si te pide el doble de cantidad,
duplicás los ingredientes. Nadie vuelve a la huerta.

Acá es igual. Vos ya tenés resuelta **la cuadrada del Ejemplo 7.6**. Esa es tu salsa base.
Todo lo demás que te pidan —una cuadrada corrida, una triangular, una señal multiplicada
por dos y bajada una unidad— sale de aplicarle una operación a esos coeficientes que ya
tenés.

La estrategia es siempre de dos pasos. Primero, **reconocer la señal nueva como una
operación sobre una conocida**: corrida, invertida, sumada con una constante, derivada,
integrada. Segundo, **aplicarle a los coeficientes la operación que dice la tabla**.

Y la señal conocida es casi siempre esta, con su valor medio y su coeficiente general. Es
la **fórmula 6.1**, la salsa base:

$$a_0 = \frac{2T_1}{T}, \qquad a_k = \frac{2}{k\omega_0 T}\sin(k\omega_0 T_1)$${voz: a sub cero, igual a dos te sub uno sobre te mayúscula, y a sub ka, igual a dos sobre ka omega sub cero te mayúscula, por seno de ka omega sub cero te sub uno}

**Qué es cada letra ahí**, porque si no se entiende la fórmula 6.1 no se entiende nada de
lo que sigue:

| La letra… | es… | y en el Ejemplo 7.6 vale… |
|---|---|---|
| $T${voz: te mayúscula} | el **período** de la señal | cuatro |
| $T_1${voz: te mayúscula sub uno} | el **semiancho** del pulso, del centro a un borde | uno |
| $\omega_0$ | la frecuencia fundamental, dos pi sobre $T${voz: te mayúscula} | pi sobre dos |
| $k$ | el número de armónica | el que te pidan |

Ojo con $T_1${voz: te mayúscula sub uno}, que es el que más se confunde: **no es el ancho del pulso, es la mitad.** El
pulso del Ejemplo 7.6 mide dos de ancho, y $T_1${voz: te mayúscula sub uno} vale uno. Si metés el ancho entero, todo
el ejercicio sale mal desde el primer renglón.

### La fórmula 6.1 copiada con los números adentro

Esto es lo que hay que hacer en la hoja, así que hagámoslo entero y no de palabra. Del
Ejemplo 7.6 tenemos período cuatro, semiancho uno y frecuencia fundamental pi sobre dos.

El valor medio sale de una sola cuenta:

$$a_0 = \frac{2T_1}{T} = \frac{2\cdot 1}{4} = \frac{1}{2}$${voz: a sub cero, igual a dos te sub uno sobre te mayúscula, igual a dos por uno sobre cuatro, igual a un medio}

El coeficiente general tiene **dos lugares** donde meter números: el denominador de afuera
y el argumento del seno. Conviene resolverlos por separado, que es la mitad del truco para
no equivocarse.

Primero el denominador de afuera:

$$k\omega_0 T = k\cdot\frac{\pi}{2}\cdot 4 = 2k\pi$${voz: ka omega sub cero te mayúscula, igual a ka por pi sobre dos por cuatro, igual a dos ka pi}

Y ahora el argumento del seno, que lleva $T_1${voz: te mayúscula sub uno} y **no** lleva $T${voz: te mayúscula}:

$$k\omega_0 T_1 = k\cdot\frac{\pi}{2}\cdot 1 = \frac{k\pi}{2}$${voz: ka omega sub cero te sub uno, igual a ka por pi sobre dos por uno, igual a ka pi sobre dos}

Ese par de cuentas es donde se pierde el ejercicio: **las dos empiezan igual, con $k$ por
omega cero, pero una termina multiplicada por el período y la otra por el semiancho.** Si
las mezclás, el seno te queda con el argumento equivocado y todo lo demás sale mal aunque
el álgebra esté bien.

Ahora sí, los dos resultados adentro de la fórmula 6.1:

$$a_k = \frac{2}{2k\pi}\,\sin\frac{k\pi}{2}$${voz: a sub ka, igual a dos sobre dos ka pi, por seno de ka pi sobre dos}

El dos de arriba y el dos de abajo se van, y queda la versión que vas a usar todo el
apunte:

$$a_k = \frac{\sin(k\pi/2)}{k\pi}$${voz: a sub ka, igual a seno de ka pi sobre dos, sobre ka pi}

De oído: **seno de ka pi sobre dos, dividido ka pi.** Reconocela, porque reaparece en cada
sección de acá en adelante.

### Qué valores da, armónica por armónica

Conviene tenerlos a mano, porque todos los ejemplos del apunte los usan.

| Para $k$ igual a… | el seno vale… | y el coeficiente queda… |
|---|---|---|
| uno | uno | uno sobre pi, alrededor de 0.318 |
| dos | cero | **cero** |
| tres | menos uno | menos uno sobre tres pi, alrededor de menos 0.106 |
| cuatro | cero | **cero** |
| cinco | uno | uno sobre cinco pi, alrededor de 0.064 |

Dos cosas para llevarse de esa tabla, y las dos se preguntan.

**Todas las armónicas pares se apagan.** No es casualidad ni es una cuenta que te salió
bien: el seno de $k$ pi sobre dos vale cero cada vez que $k$ es par, porque ahí el
argumento es un múltiplo entero de pi. Así que de esta señal sobreviven únicamente las
impares.

**Los signos se van alternando.** Uno, menos uno, uno, menos uno. Eso también sale del
seno, que va pasando por el máximo y por el mínimo. Ese signo alternado no es un detalle:
es lo que después, en los espectros, se convierte en una fase que vale pi en unas armónicas
y cero en otras.

## 2. Las propiedades que de verdad se usan

Son seis. Las otras te las cuento después, pero si te quedás solo con estas seis cubrís
cualquier ejercicio razonable.

| La propiedad… | se aplica a la señal… | y a los coeficientes… |
|---|---|---|
| **linealidad** | una combinación $A${voz: a mayúscula} por $x$ más $B${voz: be mayúscula} por $y$ | los combina igual, $A${voz: a mayúscula} por $a_k$ más $B${voz: be mayúscula} por $b_k$ |
| **desplazamiento en el tiempo** | $x(t-t_0)$ | los multiplica por una exponencial de fase |
| **inversión en el tiempo** | $x(-t)$ | les da vuelta el índice, espeja el espectro |
| **diferenciación** | la derivada de $x$ | los multiplica por $jk\omega_0$ |
| **integración** | la integral de $x$ | los divide por $jk\omega_0$ |
| **Parseval** | la potencia media | es la suma de los módulos al cuadrado |

La tabla las dice en palabras; abajo las escribo una por una, porque en la hoja las vas a
necesitar escritas.

Y una que no es una propiedad aparte pero conviene tenerla suelta: **sumarle una constante
a la señal solo cambia el coeficiente cero.** Todos los demás quedan intactos. Tiene
sentido: subir la señal cambia su promedio y nada más.

**Cómo se leen todas estas fórmulas.** Llevan una flecha de doble punta, que el lector
pronuncia "equivale a". A la izquierda está la operación sobre **la señal**, a la derecha
la operación sobre **los coeficientes**. No es un igual: son dos mundos distintos, el del
tiempo y el de los coeficientes, y la flecha te cruza de uno al otro. Cuando escuches
"equivale a" en este tramo, pensá "a esto de acá le corresponde esto otro".

### Lo que hay que entender de cada una

**Linealidad.** Es la **fórmula 6.2**, y es la que más vas a usar sin darte cuenta:

$$A\,x(t) + B\,y(t) \ \leftrightarrow \ A\,a_k + B\,b_k$${voz: a mayúscula por equis de te, más be mayúscula por i griega de te, equivale a a mayúscula por a sub ka, más be mayúscula por be sub ka}

En palabras: si armás una señal nueva combinando dos conocidas, los coeficientes se
combinan **de la misma manera y con los mismos números**. Multiplicar la señal por dos
multiplica por dos todos los coeficientes; sumar dos señales suma los coeficientes uno a
uno. No hay sorpresa en ningún lado, y por eso es la más fácil de olvidar que existe.

**Desplazamiento.** Esta es la más importante y la que más se pregunta. Es la **fórmula
6.3**. Escuchá bien: **el módulo no cambia. Solo cambia la fase.**

$$x(t-t_0) \ \leftrightarrow \ a_k\,e^{-jk\omega_0 t_0}$${voz: equis de te menos te sub cero, equivale a a sub ka por e elevado a menos jota ka omega sub cero te sub cero}

**El signo del exponente, que es el error número uno.** Fijate que a la izquierda dice $t$
**menos** $t_0$, que es la señal corrida hacia la **derecha**, o sea más tarde. Y a la
derecha el exponente también lleva **menos**. Los dos menos van juntos: si la señal se
atrasa, el exponente es negativo. Si te la corren hacia la izquierda, los dos signos se dan
vuelta a la vez.

La forma de no equivocarse nunca es no memorizar el signo sino **leerlo del enunciado**:
mirás cómo está escrito el argumento de la señal y copiás ese mismo signo en el exponente.

Como ese factor es una exponencial compleja de módulo uno, multiplicar por él no puede
cambiar el tamaño de nada. Lo único que hace es agregar una **fase lineal en $k$**.

Y tiene todo el sentido físico del mundo. Si escuchás un acorde ahora o lo escuchás medio
segundo después, es el mismo acorde: las mismas notas con los mismos volúmenes. Lo único
que cambió es cuándo arrancó cada onda. Eso es la fase.

### De dónde sale la fórmula 6.3, paso a paso

Esta demostración vale la pena escucharla entera, por dos razones. Primero, porque es
corta. Y segundo, porque **la misma maniobra sirve para demostrar casi todas las demás
propiedades**, así que si la entendés una vez las entendés todas.

**Paso uno: arrancar de la ecuación de síntesis.** Es la que arma la señal a partir de sus
coeficientes:

$$x(t) = \sum_{k=-\infty}^{\infty} a_k\,e^{jk\omega_0 t}$${voz: equis de te, igual a sumatoria desde ka igual a menos infinito hasta más infinito de «a sub ka por e elevado a jota ka omega sub cero te»}

**Paso dos: reemplazar $t$ por $t$ menos $t_0$, en todos lados.** Del lado izquierdo queda
la señal corrida, que es la que nos interesa. Del lado derecho, el único lugar donde
aparece la $t$ es adentro de la exponencial:

$$x(t-t_0) = \sum_{k=-\infty}^{\infty} a_k\,e^{jk\omega_0 (t-t_0)}$${voz: equis de te menos te sub cero, igual a sumatoria desde ka igual a menos infinito hasta más infinito de «a sub ka por e elevado a jota ka omega sub cero por te menos te sub cero»}

**Paso tres: abrir el paréntesis del exponente.** Multiplicando $jk\omega_0$ por cada
término queda una resta de dos exponentes:

$$jk\omega_0(t-t_0) = jk\omega_0 t - jk\omega_0 t_0$${voz: jota ka omega sub cero por te menos te sub cero, igual a jota ka omega sub cero te, menos jota ka omega sub cero te sub cero}

**Paso cuatro: partir la exponencial en dos.** Acá está el único truco, y es la regla de
siempre: una exponencial de una suma es el producto de dos exponenciales. Como el exponente
es una resta, queda una exponencial multiplicada por otra con signo menos:

$$e^{jk\omega_0 t - jk\omega_0 t_0} = e^{jk\omega_0 t}\cdot e^{-jk\omega_0 t_0}$${voz: e elevado a jota ka omega sub cero te menos jota ka omega sub cero te sub cero, igual a e elevado a jota ka omega sub cero te, por e elevado a menos jota ka omega sub cero te sub cero}

**Paso cinco: mirar cuál de los dos factores depende de $t$.** El primero sí. El segundo
**no**: adentro tiene $k$, $\omega_0$ y $t_0$, y los tres son números fijos una vez que te
dieron el enunciado. O sea que, para la sumatoria, ese segundo factor es una constante que
acompaña al coeficiente. Reagrupando con paréntesis para que se vea:

$$x(t-t_0) = \sum_{k=-\infty}^{\infty} \left(a_k\,e^{-jk\omega_0 t_0}\right) e^{jk\omega_0 t}$${voz: equis de te menos te sub cero, igual a sumatoria desde ka igual a menos infinito hasta más infinito de «a sub ka por e elevado a menos jota ka omega sub cero te sub cero, todo por e elevado a jota ka omega sub cero te»}

**Paso seis: comparar con el paso uno.** Y acá se cierra. La ecuación de síntesis dice que
**lo que multiplica a $e^{jk\omega_0 t}$ es, por definición, el coeficiente**. En el paso
uno eso era $a_k$. Acá es todo lo que quedó adentro del paréntesis. Entonces el coeficiente
nuevo es $a_k$ por la exponencial, que es exactamente la fórmula 6.3.

**Y fijate dónde quedó el $t_0$**, que es lo que explica todo lo demás: se fue adentro de
una exponencial que **no tiene parte real en el exponente**, solo imaginaria. Una
exponencial así vive sobre el círculo de radio uno. Por eso no puede agrandar ni achicar
nada, y lo único que le puede hacer al coeficiente es girarlo. Girar un complejo es cambiar
su fase. Ahí tenés, demostrado y no memorizado, por qué el módulo no se mueve.

**Inversión en el tiempo.** Es la **fórmula 6.4**:

$$x(-t) \ \leftrightarrow \ a_{-k}$${voz: equis de menos te, equivale a a sub menos ka}

Dar vuelta la señal en el tiempo da vuelta el espectro en el índice, y nada más. Sale con
la misma maniobra de recién: en la síntesis reemplazás $t$ por menos $t$, y después
renombrás el contador llamando $k$ a lo que era menos $k$. Como el contador recorre de
menos infinito a infinito, renombrarlo así no cambia la suma: recorre los mismos términos
en otro orden.

**Diferenciación.** Derivar multiplica por $jk\omega_0$. Es la **fórmula 6.5**:

$$\frac{dx}{dt} \ \leftrightarrow \ jk\omega_0\,a_k$${voz: la derivada de equis respecto de te, equivale a jota ka omega sub cero por a sub ka}

También sale de la síntesis, en dos renglones. Derivás los dos lados; del lado derecho, lo
único que depende de $t$ es la exponencial, así que la derivada entra adentro de la
sumatoria y le pega a ella sola:

$$\frac{d}{dt}\,e^{jk\omega_0 t} = jk\omega_0\,e^{jk\omega_0 t}$${voz: la derivada respecto de te de «e elevado a jota ka omega sub cero te», igual a jota ka omega sub cero, por e elevado a jota ka omega sub cero te}

O sea que la exponencial **se reproduce a sí misma multiplicada por una constante**, que es
justamente lo que la hace función propia; eso es el punto 4 entero. Y esa constante que
quedó colgando se junta con el coeficiente, igual que en el desplazamiento.

De ahí salen las dos consecuencias que hay que saber decir. Una: **las armónicas altas
crecen**, porque el factor crece con $k$. Por eso derivar una señal le saca ruido a la
vista, amplifica lo que oscila rápido. Y dos: **el valor medio desaparece**, porque con $k$
igual a cero el factor es cero. Tiene todo el sentido, la derivada de una constante es
cero.

Y es exactamente lo mismo que viste en el punto 4, donde cada derivada se reemplazaba por
una potencia de $s$. Es la misma regla con otro traje: allá la variable era $s$ y acá es
$jk\omega_0$, que es esa misma $s$ parada sobre el eje imaginario, en la frecuencia de la
armónica $k$.

**Integración.** Es la inversa: divide por $jk\omega_0$. Es la **fórmula 6.6**:

$$\int x(t)\,dt \ \leftrightarrow \ \frac{a_k}{jk\omega_0}$${voz: la integral de equis de te, de te, equivale a a sub ka sobre jota ka omega sub cero}

El motivo es el mismo dado vuelta: la primitiva de la exponencial es ella misma dividida
por lo que multiplica a la $t$ en el exponente.

$$\int e^{jk\omega_0 t}\,dt = \frac{e^{jk\omega_0 t}}{jk\omega_0}$${voz: integral de «e elevado a jota ka omega sub cero te, de te», igual a e elevado a jota ka omega sub cero te, sobre jota ka omega sub cero}

Así que **las armónicas altas se achican**. Integrar suaviza.

Pero ojo con la condición: **hace falta que el valor medio sea cero.** Hay dos maneras de
ver por qué, y conviene tener las dos.

La razón **formal** la tenés a la vista en la fórmula 6.6: poné $k$ igual a cero y mirá el
denominador. Queda un cero abajo. La fórmula no es que dé un resultado feo, es que
literalmente **no existe** para la armónica cero. Por eso esa armónica tiene que valer cero
antes de empezar.

La razón **física** es la misma contada de otro modo: si la señal tiene una componente
constante, al integrarla te da una **rampa**, que crece sin parar y no vuelve nunca. Y algo
que no vuelve no es periódico, así que no tiene serie de Fourier. Por eso antes de integrar
hay que sacarle la continua, que es exactamente el paso uno del Ejemplo 7.9 que viene más
adelante.

**Parseval.** Dice que la potencia media de la señal es igual a la suma de las potencias de
sus armónicas. Es la **fórmula 6.7**, y es la única de todas que **sí es un igual** y no
una flecha, porque los dos lados son el mismo número:

$$\frac{1}{T}\int_T x^2(t)\,dt = \sum_{k=-\infty}^{\infty} A_k^2$${voz: uno sobre te mayúscula, por integral sobre un período de «equis al cuadrado de te, de te», igual a sumatoria desde ka igual a menos infinito hasta más infinito de «a mayúscula sub ka al cuadrado»}

donde $A_k${voz: a mayúscula sub ka} es la magnitud del coeficiente $k$, y la señal se toma real.

**Una advertencia para el que escucha**, la misma del apunte 5: la $a$ minúscula con
subíndice y la $A${voz: a mayúscula} mayúscula con subíndice **se pronuncian exactamente igual**, las dos
"a sub ka". De oído no las vas a poder separar. Distinguilas por lo que se está haciendo:
la minúscula es el coeficiente completo, que puede ser **complejo**; la mayúscula es
**su magnitud**, que siempre es un número real y nunca negativo. En esta fórmula, todo lo
que está adentro de la sumatoria son magnitudes, porque están elevadas al cuadrado y tienen
que dar potencia.

Cada lado del igual, en palabras, para que quede claro qué se compara con qué. **A la
izquierda** está la potencia media de la señal: elevás la señal al cuadrado, la integrás a
lo largo de un período y dividís por el período, que es el promedio de toda la vida. **A la
derecha** está la suma de las potencias de cada armónica por separado. Lo que afirma
Parseval es que esas dos cuentas, que parecen no tener nada que ver, dan el mismo número.

La analogía: es un presupuesto. La potencia total es la plata que tenés, y cada armónica se
lleva su parte. Nada se pierde y nada aparece de la nada.

Sale de la ortogonalidad, la misma Ecuación 7.8 del punto anterior. Vale la pena escuchar
el mecanismo, porque es el mismo de todo el capítulo. Al elevar la serie al cuadrado te
aparecen dos tipos de términos: los **cuadrados**, donde una armónica se multiplica por
ella misma, y los **cruzados**, donde una armónica se multiplica por otra distinta. La
ortogonalidad dice que los cruzados, al integrarlos sobre un período, dan **cero**. Así que
se borran todos y sobreviven únicamente los cuadrados. De ahí la suma de cuadrados del lado
derecho.

### Las que casi no se usan

Te las nombro para que no te sorprendan, pero no les dediques tiempo.

| Esta propiedad… | hace que los coeficientes… |
|---|---|
| desplazamiento en frecuencia | se corran de índice |
| conjugación | se conjuguen y se espejen |
| escalamiento en el tiempo | **no cambien**, pero el período sí |
| convolución periódica | se multipliquen, por T |
| multiplicación de señales | se convolucionen entre ellos |

De la del escalamiento vale la pena entender qué pasa realmente, porque suena raro que los
coeficientes no cambien. Si comprimís la señal en el tiempo, las proporciones entre
armónicas son las mismas, pero ahora **corresponden a frecuencias más altas**, porque la
fundamental subió. El acorde es el mismo, tocado más agudo.

## 3. El espectro discreto

Un espectro es, simplemente, el dibujo de los coeficientes contra $k$. **Palitos**, no una
curva continua, y eso es importante: una señal periódica solo tiene energía en frecuencias
que son múltiplos enteros de la fundamental. En el medio no hay nada.

Hay dos maneras de dibujarlo.

La general es **magnitud y fase**: un gráfico con el módulo de cada coeficiente, y otro
abajo con su ángulo. Esto es lo que pidió el parcial.

La otra es **parte real y parte imaginaria**, que conviene cuando los coeficientes salen
todos reales o todos imaginarios, porque con un solo gráfico alcanza.

### Cómo se sacan los dos espectros, paso a paso

Esto es literalmente lo que te van a pedir, así que vamos despacio.

Partís de un $a_k$, que es **un número complejo**, y tenés que producir **dos números
reales por cada $k$**: uno para el gráfico de arriba y otro para el de abajo. Esa es toda
la operación. Es la **fórmula 6.8**, la magnitud:

$$\lvert a_k \rvert = \sqrt{(\operatorname{Re} a_k)^2 + (\operatorname{Im} a_k)^2}$${voz: la magnitud de a sub ka, igual a raíz cuadrada de «la parte real de a sub ka al cuadrado, más la parte imaginaria de a sub ka al cuadrado»}

Y la fase, que se suele llamar $\theta_k$. Es la **fórmula 6.9**:

$$\theta_k = \angle a_k = \arctan\frac{\operatorname{Im} a_k}{\operatorname{Re} a_k}$${voz: theta sub ka, igual al ángulo de a sub ka, igual al arcotangente de «la parte imaginaria de a sub ka, sobre la parte real de a sub ka»}

Son las mismas dos cuentas del apunte 4, cuando sacabas magnitud y ángulo del valor propio.
**No hay nada nuevo**: es pasar un complejo de binómica a polar, otra vez.

Vale la pena decir en voz alta qué hace cada una, porque son dos preguntas distintas sobre
el mismo número. La magnitud pregunta **cuán grande es**: es la distancia desde el origen
hasta el punto, y por eso sale un teorema de Pitágoras, con los catetos siendo la parte
real y la imaginaria. La fase pregunta **hacia dónde apunta**: es el ángulo de ese mismo
punto medido desde el eje real, y por eso sale un arco tangente, que es cateto opuesto
sobre cateto adyacente.

**Y en la práctica casi nunca hace falta calcularlas**, porque los coeficientes suelen
caer en uno de tres casos. Esta tabla es la que conviene tener en la cabeza:

| Si el coeficiente sale… | la magnitud es… | y la fase vale… |
|---|---|---|
| real **positivo** | el número tal cual | **cero** |
| real **negativo** | el número **sin el signo** | **pi**, o menos pi, da igual |
| imaginario puro, con $+j$ | el número que acompaña a la $j$ | **más pi sobre dos** |
| imaginario puro, con $-j$ | el número que acompaña a la $j$, sin signo | **menos pi sobre dos** |

Lo que hay que entender de esa tabla es que **la magnitud nunca es negativa**. Si el
coeficiente te dio menos tres, la magnitud es tres y el signo menos se fue a la fase, que
vale pi. **El signo no desaparece: se muda de gráfico.** Ese es el error que más se cobra
en los espectros.

**El orden en que conviene hacerlo en la hoja**, que te evita rehacer todo:

1. Calculá $a_k$ para los primeros valores de $k$, como números, uno por uno.
2. Separá cada uno en magnitud y fase con la tabla de arriba.
3. Dibujá **dos** ejes, uno debajo del otro, los dos con $k$ en la horizontal.
4. Arriba los palitos de la magnitud, **todos para arriba**, porque no hay magnitudes
   negativas.
5. Abajo los palitos de la fase, que **sí** pueden ir para abajo.
6. Si la señal era real, chequeá: la magnitud tiene que quedar simétrica y la fase
   antisimétrica. Si no, hay un error.

Ese último punto es gratis y te salva el ejercicio: **es un control que se hace mirando el
dibujo**, sin recalcular nada.

### Los dos espectros de la cuadrada, hechos de verdad

Hagámoslo completo con la señal que ya tenemos, porque leerlo hecho vale más que la receta.
Los coeficientes son los de la tabla del principio: un medio en la armónica cero, uno sobre
pi en la uno, cero en la dos, menos uno sobre tres pi en la tres, cero en la cuatro, uno
sobre cinco pi en la cinco.

Ahora los paso por la tabla de los tres casos, uno por uno, diciendo en voz alta por qué.

| La armónica… | tiene coeficiente… | entonces la magnitud… | y la fase… |
|---|---|---|---|
| cero | 0.5, real positivo | 0.5 | cero |
| uno | 0.318, real positivo | 0.318 | cero |
| dos | cero | 0 | no está definida, se deja en cero |
| tres | menos 0.106, real **negativo** | 0.106 | **pi** |
| cuatro | cero | 0 | no está definida, se deja en cero |
| cinco | 0.064, real positivo | 0.064 | cero |

Mirá la fila de la armónica tres, que es toda la lección. El coeficiente era **negativo** y
la magnitud salió **positiva**. El signo menos no se perdió: se fue al otro gráfico,
convertido en una fase de pi. Y eso tiene una explicación de una línea: multiplicar por
menos uno es lo mismo que girar media vuelta, y media vuelta son pi radianes.

Así queda el espectro de magnitud, de la armónica menos cinco a la cinco:

```grafico
tipo: barras
titulo: Espectro de magnitud de la cuadrada

Armonica, Magnitud
-5, 0.064
-4, 0
-3, 0.106
-2, 0
-1, 0.318
0, 0.5
1, 0.318
2, 0
3, 0.106
4, 0
5, 0.064
```

Y el de fase, con los mismos índices:

```grafico
tipo: barras
titulo: Espectro de fase de la cuadrada, en radianes

Armonica, Fase
-5, 0
-4, 0
-3, 3.1416
-2, 0
-1, 0
0, 0
1, 0
2, 0
3, 3.1416
4, 0
5, 0
```

Escuchá los dos gráficos y fijate en tres cosas.

**Primero: ningún palito del gráfico de arriba va para abajo.** Ninguno. Si al dibujar el
tuyo te sale uno negativo, está mal, y lo podés ver sin revisar una sola cuenta.

**Segundo: el gráfico de magnitud es simétrico.** El palito de la armónica tres y el de la
menos tres son idénticos. Eso es lo que tiene que pasar siempre que la señal sea real, y es
el chequeo del paso seis.

**Tercero, y acá hay una sutileza que conviene tener clara.** La regla general dice que la
fase de una señal real es **antisimétrica**, o sea que el palito de la izquierda tendría
que ser el opuesto del de la derecha. Pero acá los dos valen pi, no uno pi y el otro menos
pi. ¿Está mal? No. Pasa que **pi y menos pi son el mismo ángulo**: girar media vuelta para
un lado te deja en el mismo lugar que girar media vuelta para el otro. Así que la
antisimetría se cumple igual, solo que en este caso no se nota. Si en el parcial lo dibujás
con menos pi del lado izquierdo, también está bien.

Y el motivo de fondo de que acá solo aparezcan ceros y pis es que esta señal es **par**, y
una señal real y par tiene coeficientes reales. Un coeficiente real solo puede apuntar en
dos direcciones: hacia adelante, fase cero, o hacia atrás, fase pi. No hay más opciones.
Cuando la señal se corre y deja de ser par, los coeficientes se vuelven complejos y ahí sí
la fase toma todos los valores intermedios, que es justo lo que pasa en el ejemplo que
viene.

Dos cosas que hay que tener claras.

**$k$ no es la frecuencia: es el número de armónica.** El palito que está en $k$
corresponde a la frecuencia $k$ por la fundamental. Si el período es cuatro, el palito en
uno está en pi sobre dos, y el palito en dos está en pi.

**Para señales reales, la magnitud es simétrica y la fase es antisimétrica.** O sea que te
alcanza con calcular los $k$ positivos y espejar. Pero cuidado: si te piden el espectro de
la serie **exponencial**, tenés que dibujar los negativos también. No los omitas.

### Qué pasa si cambia el período

El Ejemplo 7.7 compara el mismo pulso con período cuatro y con período ocho.

Con el período más grande, la frecuencia fundamental es más chica, así que **los palitos
quedan más juntos** y entran muchos más en el mismo rango. Pero la **envolvente**, la forma
general que los contiene, es la misma.

Esa es la puerta de entrada a la transformada de Fourier, que es lo que pasa en el límite
cuando el período se va a infinito y los palitos se juntan tanto que forman una curva
continua. Eso es la sección 7.5 y **no entra** en el parcial. Pero la idea está buena
tenerla.

En el mismo ejemplo el libro reconstruye la cuadrada con seis, quince y treinta armónicas.
Cada vez se parece más, pero **justo en los saltos queda siempre un sobrepico que no
desaparece** por más armónicas que agregues. Eso tiene nombre: se llama **fenómeno de
Gibbs**. El libro no lo nombra, pero si lo decís en un parcial queda muy bien.

## 4. El Ejemplo 7.8, de desplazamiento

Te pido la cuadrada del Ejemplo 7.6, con período cuatro, corrida una unidad hacia la
derecha. Y te pido los coeficientes **sin integrar**.

**Paso uno: traigo lo que ya tengo.** Del Ejemplo 7.6, el valor medio es un medio, el
coeficiente general es el seno de $k\pi$ sobre dos, dividido $k\pi$, y la frecuencia
fundamental es pi sobre dos.

**Paso dos: aplico la fórmula 6.3**, con un desplazamiento de una unidad.

Igual que antes, conviene resolver el exponente aparte y recién después armar el resultado,
porque es donde está todo el riesgo. La fórmula pide menos $j$ por $k$ por $\omega_0$ por
$t_0$. Acá $\omega_0$ vale pi sobre dos y $t_0$ vale uno:

$$-jk\omega_0 t_0 = -j\,k\cdot\frac{\pi}{2}\cdot 1 = -\frac{jk\pi}{2}$${voz: menos jota ka omega sub cero te sub cero, igual a menos jota por ka por pi sobre dos por uno, igual a menos jota ka pi sobre dos}

**El signo, que es lo único que se pregunta.** El enunciado dice "corrida una unidad hacia
la derecha", y eso se escribe $x(t-1)$, con **menos** adentro. Entonces el exponente
también lleva menos. No lo memorices: copialo de cómo está escrito el argumento.

Ahora sí, el coeficiente del paso uno multiplicado por esa exponencial:

$$b_k = \frac{\sin(k\pi/2)}{k\pi}\;e^{-jk\pi/2}$${voz: be sub ka, igual a seno de ka pi sobre dos, sobre ka pi, por e elevado a menos jota ka pi sobre dos}

Y el valor medio no se toca: sigue siendo un medio, porque correr una señal no le cambia el
promedio. Pensalo con la fórmula en la mano: con $k$ igual a cero, el exponente completo
vale cero, y una exponencial de cero vale uno. Multiplicar por uno no hace nada. **La
armónica cero es la única que el desplazamiento no puede tocar**, y eso vale siempre, no
solo en este ejemplo.

**Si te piden los espectros de esto**, que es el molde del parcial: la magnitud es el
primer factor solo, porque la exponencial tiene módulo uno y no aporta nada. Y la fase es
el exponente **sin la $j$**, o sea menos $k\pi$ sobre dos, que crece en escalones parejos a
medida que subís de armónica. Eso es lo que quiere decir "fase lineal en $k$": el gráfico
de abajo te queda una recta de palitos, no una forma caprichosa.

**Paso tres: leo el resultado.** El módulo es idéntico al de la señal centrada. Lo único
nuevo es esa fase que crece linealmente con $k$. Eso es exactamente lo que predijo la
propiedad.

Y fijate el detalle que conecta con el punto anterior: cuando en el punto 5 integraste un
pulso que no estaba centrado, te apareció un factor exponencial que parecía salido de la
nada. **Era esta misma propiedad**, con un desplazamiento de cero coma cinco. Lo estabas
haciendo a mano sin saberlo.

## 5. El Ejemplo 7.9, de integración: la triangular

Este es el más lindo del capítulo, porque la triangular parece difícil y sale en tres
renglones.

El pedido: los coeficientes de una triangular de período cuatro que oscila entre menos un
medio y más un medio.

**La idea.** Una triangular es la **integral** de una cuadrada. Pensalo: mientras la
cuadrada vale positivo, la triangular sube con pendiente constante; cuando la cuadrada se
da vuelta, la triangular baja. Es la misma relación que hay entre velocidad y posición.

**Paso uno: sacarle la continua a la cuadrada.** La fórmula 6.6 exige valor medio cero, y
la cuadrada del 7.6 tiene valor medio un medio. Así que le resto un medio. Por la fórmula
6.2, la de linealidad, el valor medio pasa a cero y **todos los demás coeficientes quedan
exactamente iguales**: restarle una constante a la señal es sumarle una señal que solo
tiene coeficiente cero, así que no puede tocar a ningún otro.

**Paso dos: aplicar la fórmula 6.6**, o sea dividir por $jk\omega_0$. Llamo $\tilde{a}_k$ a
los coeficientes de la cuadrada sin continua, que son los mismos de siempre salvo el cero.

$$b_k = \frac{\tilde{a}_k}{jk\omega_0}$${voz: be sub ka, igual a a tilde sub ka, sobre jota ka omega sub cero}

Acá es donde se pierde la gente, así que lo hago renglón por renglón y no de una.

**Renglón uno: escribir arriba y abajo con los números adentro.** Arriba va el coeficiente
de la cuadrada y abajo $j$ por $k$ por pi sobre dos:

$$b_k = \left[\frac{\sin(k\pi/2)}{k\pi}\right] \div \left[\frac{jk\pi}{2}\right]$${voz: be sub ka, igual a «seno de ka pi sobre dos, sobre ka pi», dividido «jota ka pi sobre dos»}

**Renglón dos: dividir por una fracción es multiplicar por la fracción dada vuelta.** El
$jk\pi$ sobre dos pasa a ser dos sobre $jk\pi$:

$$b_k = \frac{\sin(k\pi/2)}{k\pi}\cdot\frac{2}{jk\pi}$${voz: be sub ka, igual a seno de ka pi sobre dos, sobre ka pi, por dos sobre jota ka pi}

**Renglón tres: multiplicar las dos fracciones.** Arriba queda dos por el seno. Abajo
quedan $j$ y dos veces $k\pi$, que juntos son $k\pi$ al cuadrado:

$$b_k = \frac{2\sin(k\pi/2)}{j\,(k\pi)^2}$${voz: be sub ka, igual a dos por seno de ka pi sobre dos, sobre jota por ka pi al cuadrado}

**Renglón cuatro: sacar la $j$ del denominador**, porque un complejo no se deja abajo. Y
acá está la identidad que hay que tener:

$$\frac{1}{j} = -j$${voz: uno sobre jota, igual a menos jota}

**Por qué.** Multiplicás arriba y abajo por $j$, que no cambia nada porque es multiplicar
por uno disfrazado. Arriba te queda $j$. Abajo te queda $j$ por $j$, que es $j$ al
cuadrado, que es **menos uno**. Entonces tenés $j$ dividido menos uno, que es menos $j$.
Esa es toda la cuenta y conviene saberla de memoria, porque aparece cada vez que se integra.

**Renglón cinco**, aplicando eso:

$$b_k = -j\,\frac{2\sin(k\pi/2)}{(k\pi)^2}$${voz: be sub ka, igual a menos jota, por dos seno de ka pi sobre dos, sobre ka pi al cuadrado}

Y listo. **Ese menos $j$ de adelante no salió de ningún signo del enunciado**: salió de
haber dado vuelta la $j$ que estaba dividiendo. Es un error clásico buscarle un origen en
la señal.

**Paso tres: mirar el resultado.** Salieron **imaginarios puros**. ¿Era esperable? Sí: la
integral de una señal par es impar, y la tabla de simetrías dice que una señal real e impar
tiene coeficientes imaginarios. El control cierra.

Acá está el espectro, la parte imaginaria contra $k$:

```grafico
tipo: barras
titulo: Espectro de la triangular, parte imaginaria

Armonica, Parte imaginaria
-5, 0.0081
-3, -0.0225
-1, 0.2026
0, 0
1, -0.2026
3, 0.0225
5, -0.0081
```

Mirá la antisimetría: el palito en menos uno y el palito en uno son opuestos. Eso es lo que
tiene que pasar en una señal real e impar.

**Paso cuatro, lo más importante del ejemplo.** Pasando a la forma trigonométrica queda:

$$x_1(t) = \frac{4}{\pi^2}\left[\sin\frac{\pi t}{2} - \frac{1}{3^2}\sin\frac{3\pi t}{2} + \frac{1}{5^2}\sin\frac{5\pi t}{2} - \cdots\right]$${voz: equis sub uno de te, igual a cuatro sobre pi al cuadrado, por «seno de pi te sobre dos, menos uno sobre tres al cuadrado por seno de tres pi te sobre dos, más uno sobre cinco al cuadrado por seno de cinco pi te sobre dos, menos puntos suspensivos»}

### De dónde sale ese cuatro sobre pi cuadrado

Esto el libro lo escribe sin mostrar el paso, y es razonable preguntarse de dónde salió un
cuatro si en el paso dos había un dos. Lo hacemos entero, porque es el camino que une las
dos formas de la serie y puede caer pedido así.

**Paso A: ponerle nombre a la parte real.** El coeficiente es imaginario puro, o sea que es
menos $j$ multiplicado por un número real. A ese número real llamémoslo $\beta_k$, para no
arrastrar la fracción entera en cada renglón:

$$\beta_k = \frac{2\sin(k\pi/2)}{(k\pi)^2} \qquad\text{y entonces}\qquad b_k = -j\,\beta_k$${voz: beta sub ka, igual a dos seno de ka pi sobre dos, sobre ka pi al cuadrado, y entonces be sub ka es igual a menos jota beta sub ka}

**Paso B: juntar la armónica $k$ con la armónica menos $k$.** Acá está la clave de todo el
pasaje. La serie exponencial tiene términos con índice positivo y con índice negativo, y
**los senos y cosenos aparecen recién cuando juntás los dos de a pares**. Uno solo no
alcanza, porque uno solo es complejo.

Antes de juntarlos necesito saber cuánto vale el de índice negativo. Reemplazo menos $k$ en
$\beta_k$: arriba el seno cambia de signo, porque el seno es impar; abajo no cambia nada,
porque está elevado al cuadrado. Resultado:

$$\beta_{-k} = -\beta_k \qquad\text{y por lo tanto}\qquad b_{-k} = +j\,\beta_k$${voz: beta sub menos ka, igual a menos beta sub ka, y por lo tanto be sub menos ka es igual a más jota beta sub ka}

**Paso C: sumar los dos términos del par.** Cada término de la serie es el coeficiente por
su exponencial:

$$b_k\,e^{jk\omega_0 t} + b_{-k}\,e^{-jk\omega_0 t} = -j\beta_k\,e^{jk\omega_0 t} + j\beta_k\,e^{-jk\omega_0 t}$${voz: be sub ka por e elevado a jota ka omega sub cero te, más be sub menos ka por e elevado a menos jota ka omega sub cero te, igual a menos jota beta sub ka por e elevado a jota ka omega sub cero te, más jota beta sub ka por e elevado a menos jota ka omega sub cero te}

Saco $-j\beta_k$ como factor común. Fijate que al sacarlo del segundo término, que tenía
más $j$, adentro queda un menos:

$$= -j\beta_k\left(e^{jk\omega_0 t} - e^{-jk\omega_0 t}\right)$${voz: igual a menos jota beta sub ka, por «e elevado a jota ka omega sub cero te, menos e elevado a menos jota ka omega sub cero te»}

**Paso D: usar Euler.** Esa resta de exponenciales tiene nombre y es una de las dos
identidades que hay que llevar sabidas:

$$e^{j\theta} - e^{-j\theta} = 2j\sin\theta$${voz: e elevado a jota theta, menos e elevado a menos jota theta, igual a dos jota por seno de theta}

Reemplazo:

$$= -j\beta_k\cdot 2j\sin(k\omega_0 t)$${voz: igual a menos jota beta sub ka, por dos jota, por seno de ka omega sub cero te}

**Paso E: resolver el producto de las dos jotas.** Menos $j$ por $j$ es menos $j$ al
cuadrado, y $j$ al cuadrado es menos uno, así que menos por menos da **más**:

$$= 2\beta_k\,\sin(k\omega_0 t)$${voz: igual a dos beta sub ka, por seno de ka omega sub cero te}

Y ahí está el dos que faltaba. **No salió de ninguna cuenta nueva: salió de que cada
armónica aparece dos veces en la serie exponencial, una con índice positivo y otra con
índice negativo.** Es el mismo dos que viste en la forma cosenoidal del apunte 5.

**Paso F: reemplazar $\beta_k$ y separar lo que no depende de $k$.** El coeficiente que
acompaña al seno es dos por $\beta_k$:

$$2\beta_k = \frac{4\sin(k\pi/2)}{(k\pi)^2} = \frac{4}{\pi^2}\cdot\frac{\sin(k\pi/2)}{k^2}$${voz: dos beta sub ka, igual a cuatro seno de ka pi sobre dos, sobre ka pi al cuadrado, igual a cuatro sobre pi al cuadrado, por seno de ka pi sobre dos, sobre ka al cuadrado}

El $k\pi$ al cuadrado del denominador se abre en $k$ al cuadrado por pi al cuadrado, y el
pi al cuadrado, que es el mismo para todas las armónicas, se va afuera del corchete junto
con el cuatro. **Ese es el cuatro sobre pi cuadrado del libro.**

**Paso G: evaluar armónica por armónica**, que es lo que termina de armar el corchete.
Acordate de que $\omega_0$ vale pi sobre dos, así que $k\omega_0 t$ es $k$ pi $t$ sobre dos.

| Para $k$ igual a… | el seno de $k\pi$ sobre dos vale… | y el término queda… |
|---|---|---|
| uno | uno | más seno de pi $t$ sobre dos |
| dos | cero | **no hay término** |
| tres | menos uno | menos un noveno de seno de tres pi $t$ sobre dos |
| cuatro | cero | **no hay término** |
| cinco | uno | más un veinticincoavo de seno de cinco pi $t$ sobre dos |

Compará esa última columna con el corchete del libro y vas a ver que es exactamente lo
mismo, término por término, signos incluidos. **Los signos alternados del corchete son el
seno de $k$ pi sobre dos haciendo su trabajo**, no una convención.

Y acá viene la observación que vale más que el ejercicio entero.

Las armónicas de la triangular caen como **uno sobre $k$ al cuadrado**. Las de la cuadrada
caían como **uno sobre $k$**. O sea que las de la triangular se achican **mucho** más
rápido.

La regla general, y memorizala porque es muy preguntable: **cuanto más suave es la señal,
más rápido caen sus armónicas.** Si la señal tiene un salto, caen como uno sobre $k$. Si no
tiene salto pero tiene un pico, caen como uno sobre $k$ al cuadrado.

La intuición: para construir un salto instantáneo necesitás frecuencias altísimas, porque
nada lento puede subir de golpe. Si la señal no tiene saltos, las frecuencias altas casi no
hacen falta. Por eso la triangular se reconstruye bien con tres o cuatro armónicas y la
cuadrada necesita decenas.

**Paso cinco: el chequeo.** En $t$ igual a uno la triangular está en su máximo, un medio.
Evaluando la serie ahí, los senos valen uno, menos uno, uno, y eso se cancela con los
signos alternados, así que quedan todos los términos positivos:

$$x_1(1) = \frac{4}{\pi^2}\left(1 + \frac{1}{9} + \frac{1}{25} + \cdots\right) = \frac{4}{\pi^2}\cdot\frac{\pi^2}{8} = \frac{1}{2}$${voz: equis sub uno de uno, igual a cuatro sobre pi al cuadrado, por «uno, más un noveno, más uno sobre veinticinco, más puntos suspensivos», igual a cuatro sobre pi al cuadrado, por pi al cuadrado sobre ocho, igual a un medio}

Esa suma de los inversos de los cuadrados impares vale pi al cuadrado sobre ocho. Cierra
justo.

## 6. Dos propiedades reemplazan todas las integrales

Un ejemplo más, corto, para que veas hasta dónde llega esto.

Quiero los coeficientes de la **cuadrada impar** que vale más uno en la primera mitad y
menos uno en la segunda, con período cuatro. En el punto 5 la sacamos integrando. Ahora sin
integrar nada.

**Paso uno: reconocerla.** Es dos veces el pulso del Ejemplo 7.8, menos uno. Verificalo:
donde el pulso vale uno, dos por uno menos uno da más uno. Donde el pulso vale cero, cero
menos uno da menos uno. Es ella.

**Paso dos: linealidad.** El valor medio es dos por un medio, menos uno: **cero**. Y los
demás coeficientes son simplemente el doble de los del Ejemplo 7.8.

**Paso tres: comparar.** Acá hay que hacer una cuentita que el resumen viejo se saltaba, y
es la que convierte el resultado en algo reconocible.

Duplicar los coeficientes del Ejemplo 7.8 da esto:

$$2\,\frac{\sin(k\pi/2)}{k\pi}\;e^{-jk\pi/2}$${voz: dos por seno de ka pi sobre dos, sobre ka pi, por e elevado a menos jota ka pi sobre dos}

Esa exponencial todavía está escrita en forma polar y hay que abrirla. Con Euler:

$$e^{-jk\pi/2} = \cos\frac{k\pi}{2} - j\sin\frac{k\pi}{2}$${voz: e elevado a menos jota ka pi sobre dos, igual a coseno de ka pi sobre dos, menos jota por seno de ka pi sobre dos}

Y ahora el detalle que simplifica todo: **para $k$ impar, el coseno de $k$ pi sobre dos
vale cero.** Mirá los valores: coseno de pi sobre dos es cero, coseno de tres pi sobre dos
es cero, y así siempre. O sea que en las armónicas impares, que son las únicas que
sobreviven, la exponencial se queda sin parte real:

$$e^{-jk\pi/2} = -j\sin\frac{k\pi}{2} \qquad (k \text{ impar})$${voz: e elevado a menos jota ka pi sobre dos, igual a menos jota por seno de ka pi sobre dos, cuando ka es impar}

Lo meto en el coeficiente y junto los dos senos:

$$2\,\frac{\sin(k\pi/2)}{k\pi}\cdot\left(-j\sin\frac{k\pi}{2}\right) = -j\,\frac{2\sin^2(k\pi/2)}{k\pi}$${voz: dos por seno de ka pi sobre dos, sobre ka pi, por «menos jota por seno de ka pi sobre dos», igual a menos jota, por dos por seno al cuadrado de ka pi sobre dos, sobre ka pi}

Y el último paso es el más lindo: **para $k$ impar el seno vale uno o menos uno, y al
cuadrado vale uno en los dos casos.** El seno al cuadrado desaparece:

$$b_k = -j\,\frac{2}{k\pi} \qquad (k \text{ impar})$${voz: be sub ka, igual a menos jota por dos sobre ka pi, cuando ka es impar}

Que es **exactamente** lo que había salido integrando en el punto 5. Probalo en la primera
armónica si querés verlo con números: con $k$ igual a uno queda menos $j$ por dos sobre pi;
con $k$ igual a tres, menos $j$ por dos sobre tres pi.

Dos propiedades, tres renglones, cero integrales. Esa es la idea de todo el capítulo.

## 7. Parseval como chequeo

Hagámoslo con la cuadrada del 7.6, período cuatro, pulso de ancho dos.

**Por izquierda, la potencia.** La señal vale uno adentro del pulso y cero afuera, así que
al elevarla al cuadrado sigue valiendo uno adentro y cero afuera: elevar al cuadrado no le
hace nada a una señal que solo vale cero o uno. Entonces la integral a lo largo de un
período es, simplemente, el ancho del pulso, que es dos. Dividido por el período, que es
cuatro:

$$\frac{1}{T}\int_T x^2(t)\,dt = \frac{2}{4} = \frac{1}{2}$${voz: uno sobre te mayúscula, por integral sobre un período de «equis al cuadrado de te, de te», igual a dos cuartos, igual a un medio}

**Por derecha, la suma.** Acá hay que sumar los cuadrados de todas las magnitudes, y
conviene partirla en dos pedazos porque la armónica cero se porta distinta que las demás.

El primer pedazo es la armónica cero, que vale un medio. Al cuadrado:

$$A_0^2 = \left(\frac{1}{2}\right)^2 = \frac{1}{4}$${voz: a mayúscula sub cero al cuadrado, igual a un medio al cuadrado, igual a un cuarto}

El segundo pedazo son todas las impares. La magnitud de cada una es uno sobre $k\pi$, así
que al cuadrado es uno sobre $k$ al cuadrado pi al cuadrado. Y hay que contarlas **dos
veces**, la positiva y la negativa, porque la sumatoria de Parseval va de menos infinito a
infinito y las dos tienen la misma magnitud. Entonces:

$$\sum_{k \text{ impar}} A_k^2 = 2\sum_{k=1,3,5,\ldots} \frac{1}{k^2\pi^2} = \frac{2}{\pi^2}\left(1 + \frac{1}{9} + \frac{1}{25} + \cdots\right)$${voz: sumatoria sobre ka impar de «a mayúscula sub ka al cuadrado», igual a dos por sumatoria sobre ka igual a uno, tres, cinco y siguientes, de «uno sobre ka al cuadrado pi al cuadrado», igual a dos sobre pi al cuadrado, por «uno, más un noveno, más uno sobre veinticinco, más puntos suspensivos»}

Y esa suma entre paréntesis ya apareció un par de secciones atrás, en el chequeo de la
triangular: **la suma de los inversos de los cuadrados impares vale pi al cuadrado sobre
ocho.** Es un número que conviene tener anotado, porque la cátedra lo usa sin avisar.

$$\frac{2}{\pi^2}\cdot\frac{\pi^2}{8} = \frac{2}{8} = \frac{1}{4}$${voz: dos sobre pi al cuadrado, por pi al cuadrado sobre ocho, igual a dos octavos, igual a un cuarto}

Los pi al cuadrado se cancelan y queda un cuarto limpio. Sumando los dos pedazos:

$$\frac{1}{4} + \frac{1}{4} = \frac{1}{2}$${voz: un cuarto más un cuarto, igual a un medio}

Que es lo mismo que dio por izquierda. **Cierra.** Y fijate lo que acabás de verificar sin
quererlo: la mitad de la potencia de esta señal está en la componente continua y la otra
mitad repartida entre todas las armónicas impares juntas.

Y para qué sirve además de verificar: para responder preguntas del tipo "qué porcentaje de
la potencia está en la componente continua". Acá, la mitad. O "cuánto hay en la primera
armónica": alrededor del cuarenta y uno por ciento.

## 8. Los errores que más se cobran

- En el desplazamiento, poner el exponente positivo. Para una señal corrida a la **derecha**, el signo es **menos**.
- Creer que correr la señal cambia el módulo del espectro. No lo cambia. Solo cambia la fase.
- Usar la propiedad de integración sin sacarle antes la continua. Exige valor medio cero.
- Olvidar que al sumar una constante **solo cambia el coeficiente cero**.
- Dibujar el espectro solo para $k$ positivos cuando piden el de la serie exponencial. Ese lleva los negativos también.
- Confundir $k$ con la frecuencia en radianes por segundo. El palito $k$ está en $k$ por la fundamental.

## 9. Lo que hay que llevarse

Primero: **no integres si podés transformar.** Reconocé la señal como una operación sobre
una conocida y aplicá la tabla.

Segundo, la propiedad estrella: **correr en el tiempo no cambia la magnitud, solo la fase.**

Tercero: **integrar suaviza y divide por $k$; derivar afila y multiplica por $k$.** Y de
ahí sale la regla de oro: cuanto más suave la señal, más rápido caen sus armónicas. Uno
sobre $k$ si hay salto, uno sobre $k$ al cuadrado si no.

Y cuarto: **Parseval es tu chequeo de potencia.** Si la suma de los cuadrados no te da la
potencia media, algún coeficiente está mal.

Y ahora, la autoevaluación, que está acá abajo: son cinco ejercicios, y el cuarto es justo
el de dibujar espectros de magnitud y fase, que es lo que cayó en el parcial.

## Autoevaluación

Primero van las cinco preguntas y después, en otra sección, las respuestas. Pausá después
de cada pregunta y resolvela en papel antes de seguir.

### Las preguntas

1. Si $x(t)$ tiene coeficientes $a_k$, ¿qué coeficientes tienen: primero, $x(t-2)$;
   segundo, $x(-t)$; tercero, $3x(t) + 1$; y cuarto, la derivada de $x$?
2. Usando el Ejemplo 7.6, con período cuatro y $T_1${voz: te mayúscula sub uno} igual a uno, hallá los coeficientes
   del pulso que vale uno entre $t$ igual a uno y $t$ igual a tres.
3. Verificá Parseval para la onda cuadrada impar que vale más uno y menos uno.
4. Dibujá el espectro de magnitud y de fase, de $k$ igual a menos tres hasta tres, del pulso
   con $a_0 = \frac{1}{4}$ y
   $a_k = \frac{\sin(k\pi/4)}{k\pi}\,e^{-jk\pi/4}$.
5. ¿Qué señal sale si derivás la triangular del Ejemplo 7.9? Comprobalo con la propiedad de
   diferenciación.

### Las respuestas

**Respuesta uno.** El retardo de dos multiplica cada coeficiente por una exponencial de
fase. Los coeficientes de $x(t-2)$ son:

$$a_k\,e^{-jk\omega_0 \cdot 2}$${voz: a sub ka por e elevado a menos jota ka omega sub cero por dos}

La inversión de tiempo da los coeficientes al revés: $a_{-k}$. La combinación lineal da
$3a_k$ para todo $k$ distinto de cero, y $3a_0 + 1$ para $k$ igual a cero, porque la
constante solo toca la componente de continua. Y la derivada da $jk\omega_0\,a_k$: la
continua desaparece, porque se multiplica por cero.

**Respuesta dos.** Ese pulso es la cuadrada centrada del Ejemplo 7.6 corrida dos unidades.
Con $\omega_0 = \frac{\pi}{2}$, el corrimiento multiplica por $e^{-jk\pi}$, que es
$(-1)^k$:

$$a_k = (-1)^k\,\frac{\sin(k\pi/2)}{k\pi}, \qquad a_0 = \frac{1}{2}$${voz: a sub ka, igual a menos uno elevado a ka, por seno de ka pi sobre dos, sobre ka pi, y a sub cero igual a un medio}

Como solo sobreviven los $k$ impares, y para ellos $(-1)^k$ vale menos uno, todos los
coeficientes cambian de signo: $a_1$ y $a_{-1}$ valen menos uno sobre pi, y $a_3$ y
$a_{-3}$ valen uno sobre tres pi. Tiene sentido: correr el pulso medio período es lo mismo
que darlo vuelta y sumarle una constante.

**Respuesta tres.** Del lado izquierdo, la señal al cuadrado vale uno siempre, así que la
potencia media es uno. Del lado derecho, para los $k$ impares la magnitud de cada
coeficiente es:

$$\lvert a_k \rvert = \frac{2}{k\pi}$${voz: la magnitud de a sub ka, igual a dos sobre ka pi}

Al cuadrado, cuatro sobre $k$ pi al cuadrado. Sumando $k$ y menos $k$, y usando que la suma de uno sobre los impares al cuadrado es pi
cuadrado sobre ocho:

$$2 \cdot \frac{4}{\pi^2} \cdot \frac{\pi^2}{8} = 1$${voz: dos por cuatro sobre pi al cuadrado, por pi al cuadrado sobre ocho, igual a uno}

Da uno de los dos lados. Parseval se cumple.

**Respuesta cuatro.** La magnitud es simétrica y la fase es antisimétrica, como corresponde
a una señal real. Para los $k$ positivos, los negativos tienen la misma magnitud y la fase
con el signo cambiado:

| Armónica… | magnitud… | fase… |
|---|---|---|
| cero | 0.25 | cero |
| uno | raíz de dos sobre dos pi, alrededor de 0.225 | menos pi cuartos |
| dos | uno sobre dos pi, alrededor de 0.159 | menos pi medios |
| tres | raíz de dos sobre seis pi, alrededor de 0.075 | menos tres pi cuartos |

Para dibujarlo, un palito por armónica: en magnitud, todos hacia arriba y bajando hacia los
costados; en fase, una escalera que baja hacia la derecha y sube hacia la izquierda.

**Respuesta cinco.** La derivada de la triangular es la cuadrada sin su continua: la
cuadrada del Ejemplo 7.6 menos un medio. Con la propiedad, se multiplica cada coeficiente
de la triangular por $jk\omega_0$, con $\omega_0 = \frac{\pi}{2}$:

$$jk\frac{\pi}{2} \cdot \frac{2\sin(k\pi/2)}{j(k\pi)^2} = \frac{\sin(k\pi/2)}{k\pi}$${voz: jota ka pi sobre dos, por dos seno de ka pi sobre dos, sobre jota por ka pi al cuadrado, igual a seno de ka pi sobre dos, sobre ka pi}

Y eso es justo el coeficiente de la cuadrada. Es el camino del Ejemplo 7.9 recorrido al
revés.
