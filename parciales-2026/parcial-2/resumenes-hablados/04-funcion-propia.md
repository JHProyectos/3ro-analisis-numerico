# Punto 4 hablado — Función propia y valor propio

> Versión para escuchar del archivo equivalente en la carpeta de teoría. Las fórmulas están en KaTeX
> porque el lector las pronuncia.

## Antes de arrancar

Secciones 7.1 y 7.2 de Mata Hernández, páginas 257 a 265. Es **práctica**.

Y te lo digo sin vueltas: **es el ejercicio más barato de todo el parcial si lo entendés
bien.** No hay nada para calcular que no hayas calculado ya en el Parcial 1. La función de
transferencia es la misma. Lo único nuevo es dónde la evaluás y cómo leés el resultado.

Son cuatro ideas y la última es una receta de un renglón.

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

### El vocabulario, que viene del álgebra lineal

Si cursaste álgebra, esto ya lo viste con otro nombre. Un autovector de una matriz es el
vector que la matriz no rota, solo estira o encoge: $A\mathbf{v} = \lambda\mathbf{v}$.

Acá es exactamente lo mismo. El sistema hace de matriz, la exponencial compleja hace de
autovector, y el valor propio hace de autovalor. Por eso la ecuación tiene esa forma.

| El término… | significa… | y lo viste en… |
|---|---|---|
| función propia | la señal que atraviesa el sistema sin cambiar de forma | álgebra, como autovector |
| valor propio | el número complejo que la multiplica | es la $H(s)$ del Parcial 1 |
| función de transferencia | $H(s)$, la transformada de la respuesta al impulso | el capítulo 4 |
| respuesta en frecuencia | la misma $H$, mirada como función de la frecuencia | lo mismo, sobre el eje imaginario |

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
Lo que sobrevive es la **respuesta permanente**:

$$y_p(t) = e^{j\omega_0 t}\int_0^{\infty} h(\tau)\,e^{-j\omega_0\tau}\,d\tau$$

Mirá bien la forma de esa expresión, porque ahí está todo el punto. **Esa integral no
depende de $t$.** Es un número complejo que depende solamente de la frecuencia. Así que la
salida es, literalmente, la entrada multiplicada por una constante.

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
hacele caso: **transformá primero con Laplace y evaluá después**. O sea, sacás $H(s)$ y
recién ahí ponés $s = j\omega_0$.

Es más corto que arrastrar la frecuencia adentro de la integral. En el Ejemplo 7.1 el libro
hace los dos y el segundo le sale en tres renglones menos.

### Camino B, desde la ecuación diferencial

Este es el más rápido cuando te dan la ecuación, y es el del Ejemplo 7.5.

Suponés que la salida es $H(s)$ por $e^{st}$, derivás, y notás que cada derivada agrega una
potencia de $s$:

$$y(t) = H(s)e^{st}, \qquad \frac{dy}{dt} = H(s)\,s\,e^{st}, \qquad \frac{d^2y}{dt^2} = H(s)\,s^2 e^{st}$$

Reemplazás en la ecuación, sacás $e^{st}$ de factor común, y despejás.

En la práctica la regla es de una línea: **reemplazá cada derivada por una potencia de $s$,
en los dos lados, y despejá.** Si en el Parcial 1 sacabas la transferencia como la salida
sobre la entrada con condiciones iniciales nulas, esto es exactamente lo mismo, pero sin
transformar nada.

## 4. La receta, que es lo que vas a usar

Escribís el valor propio en forma polar: una magnitud y un ángulo. Y entonces, para una
entrada sinusoidal real, la salida sale de un renglón:

$$x(t) = A\cos(\omega_0 t + \varphi) \ \Longrightarrow\ y(t) = A\,\lvert H\rvert\,\cos\!\big(\omega_0 t + \varphi + \angle H\big)$$

Dicho en voz alta, que es como conviene memorizarlo: **la magnitud multiplica, la fase se
suma, y la frecuencia no se toca.**

| El sistema puede… | y eso lo decide… |
|---|---|
| escalar la amplitud | la magnitud del valor propio, que **multiplica** |
| correr la señal en el tiempo | el ángulo del valor propio, que se **suma** a la fase |
| cambiar la frecuencia | nada: **la frecuencia nunca cambia** |

Esa última fila es la definición operativa de función propia. Un sistema no lineal sí
podría cambiar la frecuencia; uno lineal e invariante, jamás.

### Cómo sacar magnitud y ángulo sin equivocarte

Si el valor propio es un cociente de complejos, la magnitud es el cociente de magnitudes y
el ángulo es la **resta** de ángulos: el del numerador menos el del denominador.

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
exponencial de Fourier:

$$x(t) = \sum_{k=-\infty}^{\infty} a_k\,e^{jk\omega_0 t}$$

Y la respuesta permanente se calcula armónica por armónica:

$$y(t) = \sum_{k=-\infty}^{\infty} a_k\,H(jk\omega_0)\,e^{jk\omega_0 t}$$

**Lo importante es esto: el valor propio se evalúa en cada armónica por separado.** Uno
para la fundamental, otro para la segunda armónica, otro para la tercera. **No es un solo
número: es uno por armónica, y en general son distintos.**

Y ahí está todo el sentido de la palabra "filtrar". Pensá en el ecualizador de un equipo de
música: cada banda tiene su propia perilla. El sistema hace eso solo, y las perillas son los
valores propios.

Un detalle que se olvida siempre: **el término constante de la señal también atraviesa el
sistema.** Una constante es la armónica de frecuencia cero, así que queda multiplicada por
$H(0)$. No pasa gratis a menos que $H(0)$ valga uno.

### Leer los coeficientes a ojo

Por ahora los coeficientes se leen a ojo, pasando senos y cosenos a exponenciales. Las dos
identidades de Euler son todo lo que hace falta:

$$\cos\theta = \frac{e^{j\theta} + e^{-j\theta}}{2}, \qquad \sin\theta = \frac{e^{j\theta} - e^{-j\theta}}{2j}$$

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

**Paso uno, la transferencia.** Reemplazo cada derivada por su potencia de $s$ y despejo:

$$H(s) = \frac{5}{s^2+2s+5}$$

**Paso dos, paso a $j\omega$.** Y acá el detalle que más se cobra: **$(j\omega)$ al cuadrado
es menos $\omega$ al cuadrado.** La $j$ al cuadrado es menos uno. Entonces:

$$H(j\omega) = \frac{5}{(5-\omega^2) + j2\omega}$$

Fijate que quedó **cinco menos omega al cuadrado**. Si te queda cinco más, perdiste el
signo y todo lo que sigue sale mal.

**Paso tres, evalúo en la frecuencia de la entrada**, que es raíz de tres. Su cuadrado es
tres, así que cinco menos tres da dos:

$$H(j\sqrt{3}) = \frac{5}{2 + j2\sqrt{3}}$$

La magnitud del denominador es la raíz de cuatro más doce, o sea raíz de dieciséis, que es
**cuatro**. Redondo. Y su ángulo es el arcotangente de dos raíz de tres sobre dos, o sea el
arcotangente de raíz de tres, que es **$\pi$ sobre tres**.

Entonces el valor propio tiene magnitud cinco cuartos y ángulo menos $\pi$ sobre tres.

**Paso cuatro, la receta.** La amplitud de entrada es uno, así que la de salida es cinco
cuartos. Y la fase de entrada era $\pi$ sobre ocho, a la que le sumo menos $\pi$ sobre tres:

$$\frac{\pi}{8} - \frac{\pi}{3} = -\frac{5\pi}{24}$$

$$y(t) = \frac{5}{4}\cos\!\left(\sqrt{3}\,t - \frac{5\pi}{24}\right)$$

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
5. Un sistema tiene $H(j\omega) = \frac{1}{1 + j\omega}$ y la entrada es
   $x(t) = 2 + \cos(t)$. ¿Cuánto vale la salida permanente? Ojo con el término constante.
6. ¿Qué hipótesis sobre el sistema hace falta para que exista la respuesta permanente, y en
   qué parte de la deducción de la ecuación 7.1 se usa?

### Las respuestas

**Respuesta uno.** Que al aplicarla, la respuesta permanente es la misma exponencial
multiplicada por una constante compleja: no cambia de forma ni de frecuencia, solo de
amplitud y de fase. El valor propio es esa constante: la función de transferencia evaluada
en $s = j\omega_0$, la frecuencia de la entrada. Son las ecuaciones 7.2 y 7.3.

**Respuesta dos.** La transferencia es $H(s) = \frac{3}{s+4}$, así que en la frecuencia
tres queda $H(j3) = \frac{3}{4 + j3}$.

La magnitud es tres sobre la raíz de dieciséis más nueve, o sea tres quintos:

$$\lvert H(j3) \rvert = \frac{3}{\sqrt{16+9}} = \frac{3}{5} = 0.6$$

$$\angle H(j3) = -\arctan\left(\frac{3}{4}\right) \approx -0.6435\ \text{rad}$$

$$y(t) = 0.6\cos\left(3t - 0.6435\right)$$

Chequeo: en continua, $H(0)$ vale tres cuartos, y en la frecuencia tres bajó a 0.6. Un
pasabajos atenúa más cuanto más alta es la frecuencia, así que tiene sentido. Y el tres,
cuatro, cinco es el triángulo pitagórico: por eso da redondo.

**Respuesta tres.** Reemplazando cada derivada por $s$, queda $H(s)(s + 5) = 10$, o sea
$H(s) = \frac{10}{s+5}$. En la frecuencia cinco:

$$H(j5) = \frac{10}{5 + j5}$$

$$\lvert H(j5) \rvert = \frac{10}{\sqrt{50}} = \sqrt{2} \approx 1.414$$

$$\angle H(j5) = -\arctan(1) = -\frac{\pi}{4}$$

Magnitud multiplica, fase suma:

$$y(t) = 4\sqrt{2}\cos\left(5t - \frac{\pi}{6} - \frac{\pi}{4}\right) = 4\sqrt{2}\cos\left(5t - \frac{5\pi}{12}\right)$$

La suma de fases: menos pi sextos es menos dos pi doceavos, menos pi cuartos es menos tres
pi doceavos, y juntos dan menos cinco pi doceavos. Y fijate que la amplitud cuatro de la
entrada se multiplica por raíz de dos: queda alrededor de 5.66.

**Respuesta cuatro.** Porque la derivada de la exponencial compleja devuelve la misma
función por una constante:

$$\frac{d}{dt}e^{j\omega_0 t} = j\omega_0\,e^{j\omega_0 t}$$

En cambio la derivada del seno es un coseno, que es otra función. Como un sistema lineal e
invariante es una combinación de derivadas, la exponencial sale escalada y el seno sale
mezclado con el coseno.

**Respuesta cinco.** Son dos armónicas, y cada una lleva su propio valor propio.

El término constante es la frecuencia cero: $H(j0) = 1$, así que el dos pasa tal cual. Este
es el que se suele olvidar: la constante también atraviesa el sistema, multiplicada por
$H(0)$.

El coseno tiene frecuencia uno: $H(j1) = \frac{1}{1 + j}$, con magnitud uno sobre raíz de
dos y ángulo menos pi cuartos. Entonces:

$$y(t) = 2 + \frac{1}{\sqrt{2}}\cos\left(t - \frac{\pi}{4}\right)$$

**Respuesta seis.** Hace falta que el sistema sea estable, o sea que la respuesta al
impulso sea absolutamente integrable. Se usa en dos lugares. Primero, para que la respuesta
de entrada cero se apague y solo quede el estado cero. Segundo, para que el término que
sobra en la descomposición de la respuesta de estado cero,

$$\int_t^{\infty} h(\tau)\,e^{j\omega_0(t-\tau)}\,d\tau,$$

tienda a cero cuando $t$ tiende a infinito. Ese es exactamente el paso que deja la ecuación
7.1.
