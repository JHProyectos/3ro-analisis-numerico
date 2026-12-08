# Punto 5 hablado — La serie de Fourier y sus tres formas

> Apunte para escuchar. Las fórmulas están en KaTeX
> porque el lector las pronuncia.

## Antes de arrancar

Sección 7.3 del libro, páginas 266 a 269. Y acá hay un dato que vale más que cualquier
consejo: **el profesor marcó dos ecuaciones por nombre, la 7.11 y la 7.16.** Cuando un
profesor te dice el número de la ecuación que va a tomar, ese es el tema más seguro del
parcial.

Y efectivamente cayó: el ejercicio tres del parcial del 25 de noviembre pedía la 7.11 hasta
el quinto armónico.

Son tres formas de escribir lo mismo. Vamos.

**Cómo están numeradas las fórmulas acá.** Las que armamos nosotros llevan número y se
llaman **fórmula**: fórmula 5.1, fórmula 5.2, y así, donde el cinco es el número de este
apunte. Las del libro se citan siempre con la palabra **ecuación** adelante: la ecuación
7.11, la ecuación 7.16. Entonces alcanza con la palabra para saber de cuál se habla, y vos
podés pedirme "explicame la fórmula 5.3" sin ambigüedad. Acá la distinción importa más que
en los otros apuntes, porque el profesor marcó ecuaciones del libro por número.

## 1. La idea, con una analogía

Pensá en un acorde de guitarra.

Lo escuchás como un solo sonido, pero no lo es: son seis cuerdas vibrando a la vez, cada
una con su frecuencia y su volumen. Si tuvieras el oído entrenado podrías decir "ahí hay un
mi, un si y un sol, y el mi suena más fuerte".

La serie de Fourier hace exactamente eso con cualquier señal periódica. Te la desarma en
una suma de oscilaciones puras, cada una con su amplitud y su fase. Y lo notable es que
funciona con **cualquier** señal periódica, por fea que sea: una onda cuadrada, un diente
de sierra, lo que venga. Todas son acordes.

Las frecuencias de ese acorde no son cualesquiera: son la fundamental y sus **múltiplos
enteros**. Eso es lo que significa "armónicamente relacionadas", y es la misma idea de los
armónicos de una cuerda.

## 2. Las tres formas, de una

Te las doy juntas y después las desarmo. Son la misma serie con distinto maquillaje.

La **exponencial**, que es la que se calcula más fácil. Viene en dos mitades. La **fórmula
5.1** arma la señal:

$$x(t) = \sum_{k=-\infty}^{\infty} a_k e^{jk\omega_0 t}$${voz: equis de te, igual a sumatoria desde ka igual a menos infinito hasta más infinito de «a sub ka por e elevado a jota ka omega sub cero te»}

Y la **fórmula 5.2** saca los coeficientes:

$$a_k = \frac{1}{T}\int_0^T x(t)\,e^{-jk\omega_0 t}\,dt$${voz: a sub ka, igual a uno sobre te mayúscula, por integral desde cero hasta te mayúscula de «equis de te por e elevado a menos jota ka omega sub cero te, de te»}

La **cosenoidal**, que es la ecuación 7.11 del libro, la que marcó el profesor. Es la
**fórmula 5.3**:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} A_k\cos(k\omega_0 t + \phi_k)$${voz: equis de te, igual a a sub cero, más dos por sumatoria desde ka igual a uno hasta infinito de «a mayúscula sub ka por coseno de ka omega sub cero te más fi sub ka»}

con el puente que la conecta con la exponencial, que es de dónde salen esos $A_k${voz: a mayúscula sub ka} y $\phi_k$:

$$a_k = A_k\,e^{j\phi_k}$${voz: a sub ka, igual a a mayúscula sub ka por e elevado a jota fi sub ka}

Y la **trigonométrica**, que es la ecuación 7.16. Es la **fórmula 5.4**:

$$x(t) = \frac{b_0}{2} + \sum_{k=1}^{\infty} b_k\cos(k\omega_0 t) + \sum_{k=1}^{\infty} c_k\sin(k\omega_0 t)$${voz: equis de te, igual a be sub cero sobre dos, más sumatoria desde ka igual a uno hasta infinito de «be sub ka por coseno de ka omega sub cero te», más sumatoria desde ka igual a uno hasta infinito de «ce sub ka por seno de ka omega sub cero te»}

con sus coeficientes, que son la ecuación 7.14. Son la **fórmula 5.5**:

$$b_k = \frac{2}{T}\int_0^T x(t)\cos(k\omega_0 t)\,dt, \qquad c_k = \frac{2}{T}\int_0^T x(t)\sin(k\omega_0 t)\,dt$${voz: be sub ka, igual a dos sobre te mayúscula, por integral desde cero hasta te mayúscula de «equis de te por coseno de ka omega sub cero te, de te», y ce sub ka, igual a dos sobre te mayúscula, por integral desde cero hasta te mayúscula de «equis de te por seno de ka omega sub cero te, de te»}

| Esta forma… | conviene para… | y muestra bien… |
|---|---|---|
| exponencial | **calcular**, porque es una sola integral | el espectro de magnitud |
| cosenoidal, la 7.11 | **interpretar** | la amplitud y la fase de cada armónica |
| trigonométrica, la 7.16 | señales con simetría | la parte par separada de la impar |

### Los seis símbolos, que es lo primero que hay que ordenar

En tres formas distintas hay seis letras distintas para los coeficientes, y mezclarlas es
el error número uno del tema. Van todas juntas de una vez:

| El símbolo… | es… | y vive en… |
|---|---|---|
| $a_k$ | el coeficiente complejo, con parte real e imaginaria | la forma exponencial |
| $A_k${voz: a mayúscula sub ka} | su **magnitud**, o sea la amplitud de esa armónica | la 7.11 |
| $\phi_k$ | su **ángulo**, o sea la fase de esa armónica | la 7.11 |
| $b_k$ | el coeficiente que multiplica al **coseno**, real | la 7.16 |
| $c_k$ | el coeficiente que multiplica al **seno**, real | la 7.16 |
| $a_0$ | el valor medio de la señal | todas, con distinto nombre |

Dos observaciones que valen por todo el apunte. Primero: $a_k$ es **uno solo y es
complejo**, mientras que $b_k$ y $c_k$ son **dos y son reales**. Es la misma información
contada de dos maneras: un complejo o dos reales. Segundo: $A_k${voz: a mayúscula sub ka} y $\phi_k$ **no son
coeficientes nuevos**, son el mismo $a_k$ escrito en polar en lugar de en binómica.

**Y una advertencia sobre esta grabación.** El $a_k$ minúscula y el $A_k${voz: a mayúscula sub ka} mayúscula se
pronuncian exactamente igual, "a sub ka", así que escuchando no los vas a poder distinguir.
Guiate por el contexto: si estoy hablando de la forma exponencial o de un número complejo,
es la minúscula; si estoy hablando de amplitudes de la 7.11, es la mayúscula. Y cuando
tengas dudas, mirá la fórmula en pantalla, que ahí se ven distintas.

Y el subíndice, en los seis casos, quiere decir lo mismo: **$k$ es el número de armónica**,
y es el número que multiplica a $\omega_0$ adentro del coseno. El $a_3$ es el de la tercera
armónica, que oscila a tres veces la frecuencia fundamental. Es la misma clase de regla que
en los otros apuntes: el subíndice te dice en qué lugar de la estructura está la pieza.

### Tres cosas que ahorran la mitad del trabajo

Memorizá estas tres y vas a terminar el ejercicio en la mitad de tiempo.

**Uno: el coeficiente cero es el valor promedio de la señal.** Área bajo la curva en un
período, dividido el período. Es la **fórmula 5.6**, que no es una fórmula nueva: es la
fórmula 5.2 con $k$ igual a cero, porque ahí la exponencial vale uno y desaparece:

$$a_0 = \frac{1}{T}\int_0^T x(t)\,dt$${voz: a sub cero, igual a uno sobre te mayúscula, por integral desde cero hasta te mayúscula de «equis de te, de te»}

En casi todos los ejercicios **sale mirando el dibujo, sin integrar nada**. Si la señal
sube y baja lo mismo, vale cero y listo.

**Dos: la simetría tacha la mitad de las integrales.** Si la señal es par, los coeficientes
salen reales y los de seno son todos cero. Si es impar, salen imaginarios puros y los de
coseno son todos cero.

**Tres: la frecuencia fundamental es dos pi sobre el período.** Siempre. No es uno sobre
el período, ni dos pi por el período. Es la **fórmula 5.7**:

$$\omega_0 = \frac{2\pi}{T}$${voz: omega sub cero, igual a dos pi sobre te mayúscula}

Y de ahí sale un dato que vas a usar en cada integral sin darte cuenta: **el período por la
frecuencia fundamental da dos pi**, y por lo tanto la mitad del período por la frecuencia
fundamental da pi. Esas dos simplificaciones aparecen en todos los ejercicios de este tema.

## 3. La forma exponencial, en detalle

### La síntesis y el análisis

Hay dos ecuaciones y conviene tener clara la diferencia, porque los nombres se confunden.

La **síntesis** es la que **arma** la señal a partir de los coeficientes: la suma infinita
de exponenciales. La **análisis** es la que **saca** los coeficientes a partir de la señal:
la integral. Síntesis construye, análisis descompone.

### De dónde sale la integral

Esto a veces lo preguntan, así que escuchalo.

Agarrás la fórmula 5.1, que es la de síntesis, multiplicás los dos lados por una
exponencial de signo contrario, e integrás en un período. Y acá entra la propiedad clave,
que es la ecuación 7.8 del libro. Es la **fórmula 5.8**:

$$\int_0^T e^{j\omega_0 t(k-m)}\,dt = \begin{cases} T & k = m \\ 0 & k \neq m \end{cases}$${voz: integral desde cero hasta te mayúscula de «e elevado a jota omega sub cero te por ka menos eme, de te», vale te mayúscula cuando ka es igual a eme, y vale cero cuando ka es distinto de eme}

Dicho en palabras: la integral de esas exponenciales en un período **da cero siempre, salvo
cuando los dos índices coinciden**. Eso se llama **ortogonalidad**.

La analogía: es un filtro. Toda la sumatoria infinita se borra de un plumazo y sobrevive un
solo término, justo el que buscabas. Es el mismo truco del álgebra lineal, cuando sacás la
componente de un vector sobre una base ortogonal haciendo un producto escalar.

### Por qué hacen falta frecuencias negativas

Pregunta razonable: ¿qué es una frecuencia negativa?

La respuesta es que **cada armónica real necesita dos términos exponenciales**, el de más
$k$ y el de menos $k$. Una exponencial compleja sola no es real: tiene parte imaginaria.
Pero si sumás la de más $k$ con la de menos $k$, las partes imaginarias se cancelan y queda
un coseno limpio.

O sea que las dos exponenciales son como dos vectores girando en sentidos opuestos: la
componente vertical se anula y la horizontal se suma. Lo que queda es real.

Y de ahí sale, sin misterio, **el 2 de la Ecuación 7.11**: al juntar el par en un solo
coseno, las dos mitades se suman.

## 4. La Ecuación 7.11, que es la que marcó el profesor

Si la señal es real, el coeficiente de menos $k$ es el conjugado del de más $k$. Entonces
el par se junta en un coseno y queda:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} A_k \cos(k\omega_0 t + \phi_k)$${voz: equis de te, igual a a sub cero, más dos por sumatoria desde ka igual a uno hasta infinito de «a mayúscula sub ka por coseno de ka omega sub cero te más fi sub ka»}

Donde $A_k${voz: a mayúscula sub ka} es la magnitud del coeficiente, o sea la **amplitud** de esa armónica, y
$\phi_k$ es su ángulo, o sea la **fase**.

### Cómo se escribe "hasta el quinto armónico"

Esto es exactamente lo que pidió el parcial, así que conviene tenerlo visto y no estar
descifrando la consigna en el momento.

"Hasta el quinto armónico" quiere decir: **cortá la sumatoria en $k$ igual a cinco y
escribí los términos uno por uno**. La fórmula 5.3 tiene una suma que va al infinito, pero
en la hoja no escribís una suma: escribís cinco renglones de coseno más la constante.

Abriendo la suma para $k$ igual a uno, dos, tres, cuatro y cinco:

$$x(t) \approx a_0 + 2A_1\cos(\omega_0 t + \phi_1) + 2A_2\cos(2\omega_0 t + \phi_2) + 2A_3\cos(3\omega_0 t + \phi_3) + 2A_4\cos(4\omega_0 t + \phi_4) + 2A_5\cos(5\omega_0 t + \phi_5)$${voz: equis de te, aproximadamente igual a a sub cero, más dos por a mayúscula sub uno por coseno de «omega sub cero te más fi sub uno», más dos por a mayúscula sub dos por coseno de «dos omega sub cero te más fi sub dos», más dos por a mayúscula sub tres por coseno de «tres omega sub cero te más fi sub tres», más dos por a mayúscula sub cuatro por coseno de «cuatro omega sub cero te más fi sub cuatro», más dos por a mayúscula sub cinco por coseno de «cinco omega sub cero te más fi sub cinco»}

Mirá qué cambia de un término al otro, porque es lo único que hay que entender: **cambia el
subíndice y cambia el número que multiplica a $\omega_0$, y son el mismo número.** El
término de la tercera armónica lleva $A_3${voz: a mayúscula sub tres}, lleva $\phi_3$ y lleva un tres adentro del
coseno. Nada más.

Tres detalles que se pierden puntos por no cuidar:

- **El dos va en todos los términos menos en el $a_0$.** La constante no se duplica, porque
  no vino de juntar un par de exponenciales: ella ya estaba sola.
- **Los términos que valen cero se escriben igual, o se aclara que son cero.** Si la señal
  no tiene armónicas pares, el segundo y el cuarto desaparecen, y conviene decirlo en vez
  de que parezca un olvido.
- **Es un signo de aproximadamente, no de igual.** Cortaste la serie, así que lo que
  escribiste no es la señal: es la señal truncada en cinco armónicas.

O sea que la fórmula 5.3 tampoco se "usa": se **abre y se copia tantas veces como armónicas
te pidan**, poniéndole a cada copia su número. Toda la cuenta real está en conseguir los
$A_k${voz: a mayúscula sub ka} y los $\phi_k$, que salen del $a_k$ por el puente de la 5.3.

### El atajo que vale oro en el parcial

Escuchá esto con atención, porque te ahorra toda la discusión de fases.

Si los coeficientes te salen **reales** —y salen reales siempre que la señal sea par— la
fase solo puede valer dos cosas: cero si el coeficiente es positivo, y pi si es negativo.
Nada más.

Y como el coseno de algo más pi es menos el coseno, podés meter el signo adentro y escribir
directamente:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} a_k \cos(k\omega_0 t)$${voz: equis de te, igual a a sub cero, más dos por sumatoria desde ka igual a uno hasta infinito de «a sub ka por coseno de ka omega sub cero te»}

sin hablar de fases en ningún momento. Es exactamente lo que hace el libro en el inciso c
del Ejemplo 7.6.

## 5. La Ecuación 7.16, y el lío de signos del libro

Esta es la serie trigonométrica clásica, la que vas a encontrar en cualquier otro texto:
una constante, más una suma de cosenos, más una suma de senos.

Y acá tengo que advertirte algo, porque si estudiás solo de la página 269 vas a salir
confundido.

### Qué pasó

El libro llega a la Ecuación 7.16 por dos caminos distintos, y **en uno de ellos se le
pierde un signo menos.**

Separando la exponencial con Euler, la parte real y la parte imaginaria del coeficiente
son la **fórmula 5.9**:

$$\operatorname{Re}\{a_k\} = \frac{1}{T}\int_0^T x\cos(k\omega_0 t)\,dt, \qquad \operatorname{Im}\{a_k\} = -\frac{1}{T}\int_0^T x\sin(k\omega_0 t)\,dt$${voz: la parte real de a sub ka, igual a uno sobre te mayúscula, por integral desde cero hasta te mayúscula de «equis por coseno de ka omega sub cero te, de te», y la parte imaginaria de a sub ka, igual a menos uno sobre te mayúscula, por integral desde cero hasta te mayúscula de «equis por seno de ka omega sub cero te, de te»}

**De dónde sale ese menos**, porque es el centro de todo el lío. Mirá la fórmula 5.2: la
exponencial que hay adentro de la integral es $e$ elevado a **menos** $jk\omega_0 t$. Al
abrirla con Euler, la parte imaginaria se lleva ese menos puesto. No es un signo que
aparezca de la nada ni una convención elegible: **está en el exponente de la fórmula 5.2
desde el principio.**

El libro imprime la segunda **sin el menos**. Y ese menos no es opcional: sale del
exponente negativo de la ecuación de análisis.

El resultado es que en la misma página quedan dos definiciones del coeficiente de seno con
signos opuestos, y una serie que lo resta y otra que lo suma.

| Por este camino… | el coeficiente de seno sale… | y la serie lo… |
|---|---|---|
| vía la fase, Ecuaciones 7.12 y 7.13 | $c_k = 2\operatorname{Im}\{a_k\}${voz: ce sub ka, igual a dos por la parte imaginaria de a sub ka} | **resta** |
| vía las integrales, Ecuación 7.14 | $c_k = \frac{2}{T}\int_0^T x\sin(k\omega_0 t)\,dt${voz: ce sub ka, igual a dos sobre te mayúscula, por integral desde cero hasta te mayúscula de «equis por seno de ka omega sub cero te, de te»} | **suma** |

Con las dos escritas se ve de dónde viene el lío: la primera arrastra el menos que la parte
imaginaria ya trae adentro, y la segunda no, porque integra el seno pelado.

Las dos son correctas por separado, porque cada una compensa el signo donde corresponde.
**Lo que no podés hacer es mezclarlas.**

### Qué usar en el parcial

Te lo digo en una línea y no le des más vueltas: **usá la Ecuación 7.16 con el más, junto
con la Ecuación 7.14.** Esa pareja es la serie trigonométrica clásica, es la que está en
todos los libros, y es la que el propio Mata Hernández imprime como resultado final. El
renglón intermedio con el menos, ignoralo.

### La verificación que lo confirma

Probémoslo con la señal más simple que existe, un seno puro de frecuencia fundamental.

El coeficiente de seno de la primera armónica es dos sobre T por la integral de seno por
seno en un período. Esa integral vale T sobre dos, así que el coeficiente **vale uno**. Y
todos los de coseno dan cero, porque la integral de seno por coseno en un período es cero.

Reemplazando en la 7.16: cero, más cero, más uno por seno. Te devuelve el seno original.
Perfecto.

Ahora, si en cambio usaras la definición a la que le falta el menos junto con la serie que
resta, te daría **menos seno**: la señal dada vuelta. Por eso importa.

## 6. Los puentes entre las tres formas

Esta es la ecuación 7.15, y es lo que te permite pasar de una forma a otra sin recalcular
nada. Es la **fórmula 5.10**. Para ir de la exponencial a la trigonométrica:

$$b_k = 2\operatorname{Re}\{a_k\}, \qquad c_k = -2\operatorname{Im}\{a_k\}$${voz: be sub ka, igual a dos por la parte real de a sub ka, y ce sub ka, igual a menos dos por la parte imaginaria de a sub ka}

Y para volver:

$$a_k = \tfrac{1}{2}(b_k - jc_k), \qquad a_{-k} = \tfrac{1}{2}(b_k + jc_k)$${voz: a sub ka, igual a un medio por «be sub ka menos jota ce sub ka», y a sub menos ka, igual a un medio por «be sub ka más jota ce sub ka»}

**Por qué aparece un dos en un sentido y un un medio en el otro.** Porque cada armónica
real se reparte en **dos** términos exponenciales, el de más $k$ y el de menos $k$. Al
juntarlos en un solo coseno, las dos mitades se suman y por eso aparece el dos; al
desarmarlo, cada exponencial se queda con la mitad. Es el mismo dos de la 7.11, y tiene el
mismo origen.

Ese menos del segundo coeficiente es el mismo que el libro pierde. Con él puesto, todo
cierra con la 7.14 y con la 7.16 sumando.

Y ahora **la trampa de notación que más se cobra**: el valor medio se escribe distinto en
cada forma.

| En la forma… | el término constante se escribe… |
|---|---|
| exponencial y cosenoidal | el coeficiente $a_0$ |
| trigonométrica | $b_0$ **sobre dos** |

Son el mismo número, porque $b_0$ vale dos veces $a_0$. Pero **si mezclás las notaciones el
valor medio te queda al doble o a la mitad**, y toda la señal reconstruida te queda corrida
verticalmente. Es el error más común al pasar de una forma a otra.

## 7. Las simetrías: la herramienta que más tiempo ahorra

Antes de integrar nada, mirá el dibujo. Treinta segundos acá te ahorran diez minutos de
cuenta.

| Si la señal es… | los coeficientes salen… | y además… |
|---|---|---|
| real | el de menos $k$ es el conjugado del de más $k$ | la magnitud es par y la fase impar |
| real y **par** | **reales** | los coeficientes de seno son todos cero |
| real e **impar** | **imaginarios puros** | los coeficientes de coseno son todos cero |

La intuición es simple: una función par se arma con cosenos, porque el coseno es par. Una
función impar se arma con senos, porque el seno es impar. No podés construir algo simétrico
sumando cosas antisimétricas.

**Y usalo también como control de errores.** Si la señal era par y te quedó una $j$ en el
resultado, hay un error de cuenta en algún lado. Si era impar y te quedaron cosenos,
también. Es gratis y se chequea en dos segundos.

## 8. Las condiciones de Dirichlet

Son las condiciones que garantizan que la serie converja. Si te las preguntan, son tres, y
en un período:

Primero, la señal tiene que ser **absolutamente integrable**. Segundo, tiene que tener un
**número finito de máximos y mínimos**. Y tercero, un **número finito de discontinuidades**.

El propio libro aclara que todas las señales que trata las cumplen, así que en la práctica
no es un filtro que vayas a usar: es una pregunta de teoría. Aprendete las tres y seguí.

## 9. Ejemplo completo: la onda cuadrada impar

El Ejemplo 7.6 del libro usa una cuadrada **par**. Hagamos el caso complementario, la
**impar**, que es justo donde el signo del coeficiente de seno importa de verdad.

La señal vale más uno en la primera mitad del período y menos uno en la segunda.

**Paso uno: mirar antes de integrar.** El promedio es cero, porque hay tanta área arriba
como abajo. Y la señal es impar, así que todos los coeficientes de coseno son cero.
**Acabamos de ahorrarnos la mitad del ejercicio sin escribir una sola integral.**

**Paso dos: la integral, partida en los dos tramos.**

$$c_k = \frac{2}{T}\left[\int_0^{T/2} \sin(k\omega_0 t)\,dt - \int_{T/2}^{T} \sin(k\omega_0 t)\,dt\right]$${voz: ce sub ka, igual a dos sobre te mayúscula, por «integral desde cero hasta te mayúscula sobre dos de seno de ka omega sub cero te, de te, menos integral desde te mayúscula sobre dos hasta te mayúscula de seno de ka omega sub cero te, de te»}

La primitiva del seno es menos coseno. Y acá aparece un detalle que conviene tener
anotado: cuando evaluás en la mitad del período, el argumento se simplifica a $k\pi$,
porque la frecuencia fundamental por T sobre dos da exactamente pi.

$$\int_0^{T/2}\sin(k\omega_0 t)\,dt = \frac{1 - \cos(k\pi)}{k\omega_0}$${voz: integral desde cero hasta te mayúscula sobre dos de «seno de ka omega sub cero te, de te», igual a «uno menos coseno de ka pi», sobre ka omega sub cero}

El segundo tramo da lo mismo pero con el signo cambiado, así que al **restarlo** los dos se
refuerzan en vez de cancelarse. Eso duplica el resultado.

**Paso tres: juntar y simplificar.**

$$c_k = \frac{4\left[1-(-1)^k\right]}{T k \omega_0} = \frac{2\left[1-(-1)^k\right]}{\pi k}$${voz: ce sub ka, igual a cuatro por «uno menos, menos uno elevado a ka», sobre te mayúscula ka omega sub cero, igual a dos por «uno menos, menos uno elevado a ka», sobre pi ka}

Usé dos cosas: que el coseno de $k\pi$ es menos uno elevado a $k$, y que el período por la
frecuencia fundamental da dos pi.

**Paso cuatro: separar pares de impares.** Mirá el corchete. Si $k$ es par, menos uno
elevado a $k$ da uno, y el corchete da cero. Si $k$ es impar, da menos uno, y el corchete
vale dos.

$$c_k = \begin{cases} \dfrac{4}{\pi k} & k \text{ impar} \\[2mm] 0 & k \text{ par} \end{cases}$${voz: ce sub ka, vale cuatro sobre pi ka cuando ka es impar, y vale cero cuando ka es par}

O sea que **las armónicas pares no existen** en esta señal. Solo la fundamental, la
tercera, la quinta, la séptima.

**Paso cinco: escribir la serie.**

$$x(t) = \frac{4}{\pi}\left[\sin(\omega_0 t) + \frac{1}{3}\sin(3\omega_0 t) + \frac{1}{5}\sin(5\omega_0 t) + \frac{1}{7}\sin(7\omega_0 t) + \cdots\right]$${voz: equis de te, igual a cuatro sobre pi, por «seno de omega sub cero te, más un tercio por seno de tres omega sub cero te, más un quinto por seno de cinco omega sub cero te, más un séptimo por seno de siete omega sub cero te, más puntos suspensivos»}

Fijate el patrón: solo impares, y la amplitud cae como uno sobre $k$. Acá está el espectro
dibujado:

```grafico
tipo: barras
titulo: Amplitud de las armonicas de la onda cuadrada impar

Armonica, Amplitud
1, 1.2732
2, 0
3, 0.4244
4, 0
5, 0.2546
6, 0
7, 0.1819
9, 0.1415
```

**Paso seis, si piden la forma exponencial.** Con los puentes, y sabiendo que los de coseno
son cero, el coeficiente queda imaginario puro: menos $j$ por dos sobre $\pi k$, para $k$
impar. **Imaginario puro**, que es justo lo que anticipaba la tabla de simetrías para una
señal real e impar. Cierra.

**Paso siete: el chequeo, que cuesta dos renglones.** Evaluemos en un cuarto del período.
Ahí la señal vale más uno, eso lo sabemos del dibujo. Y los senos de la serie valen uno,
menos uno, uno, menos uno, alternando. Entonces:

$$x(T/4) = \frac{4}{\pi}\left[1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots\right] = \frac{4}{\pi}\cdot\frac{\pi}{4} = 1$${voz: equis de te mayúscula sobre cuatro, igual a cuatro sobre pi, por «uno, menos un tercio, más un quinto, menos un séptimo, más puntos suspensivos», igual a cuatro sobre pi por pi sobre cuatro, igual a uno}

Ese corchete es la **serie de Leibniz**, que suma pi sobre cuatro. Se cancela con el cuatro
sobre pi y da uno. Exacto.

### La comparación que conviene llevar en la cabeza

La cuadrada **par** del Ejemplo 7.6 da solo **cosenos**, con coeficientes reales. La
cuadrada **impar** de acá da solo **senos**, con coeficientes imaginarios.

Y son la misma forma de onda, apenas corrida en el tiempo. O sea que **correr una señal en
el tiempo no cambia el espectro de magnitud: cambia la fase.** Esa frase es media respuesta
a cualquier pregunta sobre espectros.

## 10. Los errores que más se cobran

- Mezclar el coeficiente cero con $b_0$ sobre dos. Son el mismo número escrito distinto, pero si los cruzás el valor medio te queda al doble.
- Olvidar el 2 de la Ecuación 7.11. Viene de juntar las dos exponenciales; sin él, todas las amplitudes te salen a la mitad.
- Ponerte a integrar para sacar el valor medio cuando se ve en el dibujo.
- No mirar la simetría y hacer el doble de integrales.
- Confundir la frecuencia fundamental con el período. Es dos pi **sobre** T.
- Mezclar las dos convenciones de signo del coeficiente de seno. La 7.16 con más va con la 7.14.
- Evaluar el coseno de $k\pi$ como uno siempre. Es menos uno elevado a $k$, que alterna.
- Dejar la serie sin verificar, cuando evaluar en un punto conocido cuesta dos renglones.

## 11. La receta, en siete pasos

Uno: calculá la frecuencia fundamental, dos pi sobre el período.

Dos: sacá el valor medio **a ojo**, del dibujo.

Tres: mirá la simetría y tachá la mitad de las integrales.

Cuatro: integrá lo que haya quedado.

Cinco: si apareció menos uno elevado a $k$, separá pares de impares.

Seis: escribí la serie en la forma que te pidan: la 7.11 si quieren amplitud y fase, la
7.16 si quieren senos y cosenos.

Siete: verificá evaluando en un punto donde conozcas el valor.

## 12. Lo que hay que llevarse

Las tres formas son **la misma serie**, y se pasa de una a otra con la Ecuación 7.15.

La 7.11 lleva un **2** adelante y trabaja con amplitud y fase.

La 7.16 lleva **$b_0$ sobre dos** como valor medio, y va con los coeficientes de la 7.14,
**sumando**.

Las simetrías son lo que más tiempo ahorra y el mejor control de errores que tenés.

Y verificá siempre evaluando en un punto. Cuesta dos renglones y te salva el ejercicio.

Después de esto, escuchá el archivo del Ejemplo 7 punto 6 explicado, que resuelve entero el
ejemplo de la señal cuadrada par con la errata del libro incluida.
