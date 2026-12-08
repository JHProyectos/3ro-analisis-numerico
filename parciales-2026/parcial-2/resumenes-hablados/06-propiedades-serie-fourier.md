# Punto 6 hablado — Propiedades de la serie y espectros

> Versión para escuchar del archivo equivalente en la carpeta de teoría. Las fórmulas están en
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
con la palabra **ejemplo**. Entonces podés pedirme "explicame la fórmula 6.4" sin
ambigüedad.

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

$$a_0 = \frac{2T_1}{T}, \qquad a_k = \frac{2}{k\omega_0 T}\sin(k\omega_0 T_1)$$

**Qué es cada letra ahí**, porque si no se entiende la fórmula 6.1 no se entiende nada de
lo que sigue:

| La letra… | es… | y en el Ejemplo 7.6 vale… |
|---|---|---|
| $T$ | el **período** de la señal | cuatro |
| $T_1$ | el **semiancho** del pulso, del centro a un borde | uno |
| $\omega_0$ | la frecuencia fundamental, dos pi sobre $T$ | pi sobre dos |
| $k$ | el número de armónica | el que te pidan |

Ojo con $T_1$, que es el que más se confunde: **no es el ancho del pulso, es la mitad.** El
pulso del Ejemplo 7.6 mide dos de ancho, y $T_1$ vale uno. Si metés el ancho entero, todo
el ejercicio sale mal desde el primer renglón.

Con esos números, la fórmula 6.1 se copia y queda el valor medio en un medio y el
coeficiente general en seno de $k\pi$ sobre dos, dividido $k\pi$. Esa es la versión que vas
a usar todo el apunte.

## 2. Las propiedades que de verdad se usan

Son seis. Las otras te las cuento después, pero si te quedás solo con estas seis cubrís
cualquier ejercicio razonable.

| La propiedad… | se aplica a la señal… | y a los coeficientes… |
|---|---|---|
| **linealidad** | una combinación $A$ por $x$ más $B$ por $y$ | los combina igual, $A$ por $a_k$ más $B$ por $b_k$ |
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

$$A\,x(t) + B\,y(t) \ \leftrightarrow \ A\,a_k + B\,b_k$$

En palabras: si armás una señal nueva combinando dos conocidas, los coeficientes se
combinan **de la misma manera y con los mismos números**. Multiplicar la señal por dos
multiplica por dos todos los coeficientes; sumar dos señales suma los coeficientes uno a
uno. No hay sorpresa en ningún lado, y por eso es la más fácil de olvidar que existe.

**Desplazamiento.** Esta es la más importante y la que más se pregunta. Es la **fórmula
6.3**. Escuchá bien: **el módulo no cambia. Solo cambia la fase.**

$$x(t-t_0) \ \leftrightarrow \ a_k\,e^{-jk\omega_0 t_0}$$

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

Por qué sale así: en la ecuación de síntesis, cambiar $t$ por $t$ menos $t_0$ convierte la
exponencial en ella misma por un factor constante. Y ese factor se pega al coeficiente.

**Diferenciación.** Derivar multiplica por $jk\omega_0$. Es la **fórmula 6.4**:

$$\frac{dx}{dt} \ \leftrightarrow \ jk\omega_0\,a_k$$

O sea que **las armónicas altas crecen**, porque el factor crece con $k$. Por eso derivar
una señal le saca ruido a la vista: amplifica lo que oscila rápido.

Y es exactamente lo mismo que viste en el punto 4, donde cada derivada se reemplazaba por
una potencia de $s$. Es la misma regla con otro traje: allá la variable era $s$ y acá es
$jk\omega_0$, que es esa misma $s$ parada sobre el eje imaginario, en la frecuencia de la
armónica $k$.

**Integración.** Es la inversa: divide por $jk\omega_0$. Es la **fórmula 6.5**:

$$\int x(t)\,dt \ \leftrightarrow \ \frac{a_k}{jk\omega_0}$$

Así que **las armónicas altas se achican**. Integrar suaviza.

Pero ojo con la condición: **hace falta que el valor medio sea cero.** Y el motivo es
simple: si la señal tiene una componente constante, al integrarla te da una **rampa**, que
crece sin parar y no es periódica. Entonces no tiene serie de Fourier. Por eso antes de
integrar hay que sacarle la continua.

**Parseval.** Dice que la potencia media de la señal es igual a la suma de las potencias de
sus armónicas. Es la **fórmula 6.6**, y es la única de todas que **sí es un igual** y no
una flecha, porque los dos lados son el mismo número:

$$\frac{1}{T}\int_T x^2(t)\,dt = \sum_{k=-\infty}^{\infty} A_k^2$$

donde $A_k$ es la magnitud del coeficiente $k$, y la señal se toma real.

La analogía: es un presupuesto. La potencia total es la plata que tenés, y cada armónica se
lleva su parte. Nada se pierde y nada aparece de la nada.

Sale de la ortogonalidad, la misma Ecuación 7.8 del punto anterior: al elevar al cuadrado,
todos los productos cruzados se anulan en la integral y sobreviven solo los cuadrados.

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
la operación. Es la **fórmula 6.7**, la magnitud:

$$\lvert a_k \rvert = \sqrt{(\operatorname{Re} a_k)^2 + (\operatorname{Im} a_k)^2}$$

Y la fase, que se suele llamar $\theta_k$:

$$\theta_k = \angle a_k = \arctan\frac{\operatorname{Im} a_k}{\operatorname{Re} a_k}$$

Son las mismas dos cuentas del apunte 4, cuando sacabas magnitud y ángulo del valor propio.
**No hay nada nuevo**: es pasar un complejo de binómica a polar, otra vez.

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

**Paso dos: aplico la fórmula 6.3**, con un desplazamiento de una unidad. Copio la fórmula
y le meto los números: el $a_k$ es el que traje del paso uno, el $t_0$ vale uno porque es
una unidad, y el $\omega_0$ vale pi sobre dos. El exponente queda entonces menos $jk$ por
pi sobre dos por uno, o sea menos $jk\pi$ sobre dos:

$$b_k = \frac{\sin(k\pi/2)}{k\pi}\;e^{-jk\pi/2}$$

Y el valor medio no se toca: sigue siendo un medio, porque correr una señal no le cambia el
promedio.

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

**Paso uno: sacarle la continua a la cuadrada.** La fórmula 6.5 exige valor medio cero, y
la cuadrada del 7.6 tiene valor medio un medio. Así que le resto un medio. Por la fórmula
6.2, la de linealidad, el valor medio pasa a cero y **todos los demás coeficientes quedan
exactamente iguales**: restarle una constante a la señal es sumarle una señal que solo
tiene coeficiente cero, así que no puede tocar a ningún otro.

**Paso dos: aplicar la fórmula 6.5**, o sea dividir por $jk\omega_0$:

$$b_k = \frac{\tilde{a}_k}{jk\omega_0} = -j\,\frac{2\sin(k\pi/2)}{(k\pi)^2}$$

**De dónde sale cada cosa en ese segundo renglón**, que es donde se pierde la gente. Arriba
había seno de $k\pi$ sobre dos dividido $k\pi$, y abajo apareció $j$ por $k$ por pi sobre
dos. Al dividir, los dos $k\pi$ se juntan y dan $k\pi$ al cuadrado; el dos del denominador
de la frecuencia sube al numerador; y queda una $j$ dividiendo, que se saca de ahí porque
**uno sobre $j$ es menos $j$.** De ese paso sale el menos $j$ de adelante, no de ningún
signo del enunciado.

Y listo. Esa es toda la cuenta.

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

$$x_1(t) = \frac{4}{\pi^2}\left[\sin\frac{\pi t}{2} - \frac{1}{3^2}\sin\frac{3\pi t}{2} + \frac{1}{5^2}\sin\frac{5\pi t}{2} - \cdots\right]$$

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

$$x_1(1) = \frac{4}{\pi^2}\left(1 + \frac{1}{9} + \frac{1}{25} + \cdots\right) = \frac{4}{\pi^2}\cdot\frac{\pi^2}{8} = \frac{1}{2}$$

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

**Paso tres: comparar.** Evaluando para $k$ igual a uno y a tres, da menos $j$ por dos sobre
$k\pi$ en los impares. Que es **exactamente** lo que había salido integrando en el punto 5.

Dos propiedades, tres renglones, cero integrales. Esa es la idea de todo el capítulo.

## 7. Parseval como chequeo

Hagámoslo con la cuadrada del 7.6, período cuatro, pulso de ancho dos.

**Por izquierda**, la potencia: la señal al cuadrado vale uno durante dos unidades de cada
cuatro. Promedio: **un medio**.

**Por derecha**, la suma: el valor medio al cuadrado da un cuarto, y la suma de todos los
impares da otro cuarto. Total: **un medio**. Cierra.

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
2. Usando el Ejemplo 7.6, con período cuatro y $T_1$ igual a uno, hallá los coeficientes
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

$$a_k\,e^{-jk\omega_0 \cdot 2}$$

La inversión de tiempo da los coeficientes al revés: $a_{-k}$. La combinación lineal da
$3a_k$ para todo $k$ distinto de cero, y $3a_0 + 1$ para $k$ igual a cero, porque la
constante solo toca la componente de continua. Y la derivada da $jk\omega_0\,a_k$: la
continua desaparece, porque se multiplica por cero.

**Respuesta dos.** Ese pulso es la cuadrada centrada del Ejemplo 7.6 corrida dos unidades.
Con $\omega_0 = \frac{\pi}{2}$, el corrimiento multiplica por $e^{-jk\pi}$, que es
$(-1)^k$:

$$a_k = (-1)^k\,\frac{\sin(k\pi/2)}{k\pi}, \qquad a_0 = \frac{1}{2}$$

Como solo sobreviven los $k$ impares, y para ellos $(-1)^k$ vale menos uno, todos los
coeficientes cambian de signo: $a_1$ y $a_{-1}$ valen menos uno sobre pi, y $a_3$ y
$a_{-3}$ valen uno sobre tres pi. Tiene sentido: correr el pulso medio período es lo mismo
que darlo vuelta y sumarle una constante.

**Respuesta tres.** Del lado izquierdo, la señal al cuadrado vale uno siempre, así que la
potencia media es uno. Del lado derecho, para los $k$ impares la magnitud de cada
coeficiente es:

$$\lvert a_k \rvert = \frac{2}{k\pi}$$

Al cuadrado, cuatro sobre $k$ pi al cuadrado. Sumando $k$ y menos $k$, y usando que la suma de uno sobre los impares al cuadrado es pi
cuadrado sobre ocho:

$$2 \cdot \frac{4}{\pi^2} \cdot \frac{\pi^2}{8} = 1$$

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

$$jk\frac{\pi}{2} \cdot \frac{2\sin(k\pi/2)}{j(k\pi)^2} = \frac{\sin(k\pi/2)}{k\pi}$$

Y eso es justo el coeficiente de la cuadrada. Es el camino del Ejemplo 7.9 recorrido al
revés.
