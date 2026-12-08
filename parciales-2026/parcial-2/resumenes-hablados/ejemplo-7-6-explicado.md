# El Ejemplo 7.6 hablado — serie de Fourier de la señal cuadrada

> Apunte para escuchar. Las fórmulas están en KaTeX
> porque el lector las pronuncia.

## Por qué este ejemplo y no otro

Páginas 271 a 273 del libro de Mata Hernández. Y si tuvieras que elegir **un solo ejemplo**
de toda la sección 7.3 para saberte de memoria, es este. Por tres razones.

Primera: es el molde exacto de "calculá los coeficientes de Fourier de esta señal
periódica", que es el ejercicio más probable del parcial.

Segunda: resuelve aparte el caso del coeficiente cero, que es donde todo el mundo se traba.

Y tercera, la que más pesa: **es el único lugar del libro donde se aplica la Ecuación
7.11**, una de las dos que el profesor marcó por nombre.

Ah, y tiene una errata. Así que conviene **rehacerlo a mano** en vez de copiarlo. Vamos.

## El enunciado

Una señal cuadrada de período $T${voz: te mayúscula}. Vale uno en una ventana centrada en el origen, de ancho
$2T_1${voz: dos te mayúscula sub uno}, y vale cero en el resto del período.

Te piden tres cosas: los coeficientes en general, los coeficientes con período cuatro y
semiancho uno, y la expresión de la señal escrita en cosenos.

### El truco de arranque, que vale el ejercicio entero

El período lo podés tomar de cero a $T${voz: te mayúscula}, o de menos $T${voz: te mayúscula} sobre dos a más $T${voz: te mayúscula} sobre dos. Las
dos opciones son válidas.

**Tomalo centrado.** Así el pulso queda simétrico respecto del origen, y los límites de
integración salen de menos $T_1${voz: te mayúscula sub uno} a más $T_1${voz: te mayúscula sub uno}.

¿Por qué importa tanto? Porque **eso es lo que hace que los coeficientes salgan reales**.
Si tomás el período empezando en cero, el pulso te queda descentrado, y te van a aparecer
exponenciales complejas que después hay que interpretar como fase. Mismo resultado,
bastante más trabajo.

La regla general: **centrá el intervalo de integración donde la señal sea simétrica.**

## Primera parte: los coeficientes

### Paso uno, el caso cero, que va aparte

Con $k$ igual a cero, la exponencial de la ecuación de análisis vale uno y la integral se
vuelve trivial:

$$a_0 = \frac{1}{T}\int_{-T_1}^{T_1} 1\,dt = \frac{2T_1}{T}$${voz: a sub cero, igual a uno sobre te mayúscula, por integral desde menos te sub uno hasta te sub uno de «uno, de te», igual a dos te sub uno sobre te mayúscula}

Y mirá lo que es: **el área del pulso dividida por el período**. O sea, el valor promedio.
Esto sale mirando el dibujo, sin integrar nada. Si el pulso ocupa la mitad del período, el
promedio es un medio.

### Paso dos, la integral para los demás

$$a_k = \frac{1}{T}\int_{-T_1}^{T_1} e^{-jk\omega_0 t}\,dt$${voz: a sub ka, igual a uno sobre te mayúscula, por integral desde menos te sub uno hasta te sub uno de «e elevado a menos jota ka omega sub cero te, de te»}

Y acá hace falta recordar una sola cosa: la primitiva de una exponencial es ella misma
dividida por **lo que multiplica a la $t$ en el exponente**.

Lo que multiplica a la $t$ acá es **menos $j$ por $k$ por omega cero**, todo eso junto, con
la $j$ y con el signo menos incluidos. Ese es el punto donde la gente se equivoca: se
olvidan la $j$, o se olvidan el menos.

$$\int e^{-jk\omega_0 t}\,dt = \frac{e^{-jk\omega_0 t}}{-jk\omega_0}$${voz: integral de «e elevado a menos jota ka omega sub cero te, de te», igual a e elevado a menos jota ka omega sub cero te, sobre menos jota ka omega sub cero}

### La errata del libro, acá mismo

Escuchá esto porque si estudiás copiando el renglón del libro vas a arrastrar el error.

En ese paso intermedio, el libro imprime en el denominador $k\omega_0 T${voz: ka omega sub cero te mayúscula}. Y tiene **dos
errores en un solo renglón**: le **falta la $j$** y le **sobra una $T${voz: te mayúscula}**.

La $T${voz: te mayúscula} sobra porque ya está afuera, en el uno sobre $T${voz: te mayúscula}. Si estuviera también adentro
aparecería dos veces.

Lo tranquilizador es que **el renglón siguiente ya lo escribe bien**. O sea que es un error
de transcripción, no de razonamiento, y el resultado final es correcto. Lo más probable es
que alguien copió el denominador del resultado final hacia el paso intermedio sin pensar.

### Paso tres, evaluar los límites

Arriba menos abajo. Al evaluar en más $T_1${voz: te mayúscula sub uno} queda la exponencial con exponente negativo. Al
evaluar en menos $T_1${voz: te mayúscula sub uno}, los dos signos menos se cancelan y queda con exponente positivo.

$$a_k = -\frac{1}{T}\left(\frac{e^{-jk\omega_0 T_1} - e^{jk\omega_0 T_1}}{jk\omega_0}\right)$${voz: a sub ka, igual a menos uno sobre te mayúscula, por «e elevado a menos jota ka omega sub cero te sub uno, menos e elevado a jota ka omega sub cero te sub uno, todo sobre jota ka omega sub cero»}

### Paso cuatro, de dónde sale el 2

**Este es el paso que el libro se saltea**, y es el que explica por qué de golpe aparece un
2 que antes no estaba en ningún lado.

Acordate de las dos formas de Euler. Una exponencial con exponente positivo es coseno más
$j$ seno. Con exponente negativo, es coseno **menos** $j$ seno.

Ahora **restalas**. Los cosenos se cancelan entre sí, y los dos términos de seno, al
restarse con signos opuestos, **se suman**:

$$e^{j\theta} - e^{-j\theta} = 2j\sin\theta$${voz: e elevado a jota theta, menos e elevado a menos jota theta, igual a dos jota por seno de theta}

Ahí está el 2. Y no cayó del cielo: es literalmente **dos senos sumados**. Restar las dos
exponenciales mata la parte real y duplica la imaginaria.

En nuestro paréntesis el orden está invertido, primero la de exponente negativo, así que
hay que dar vuelta el signo y queda **menos** dos $j$ seno.

### Paso cinco, reemplazar y mirar cómo se limpia todo

Reemplazando, pasan dos cancelaciones muy satisfactorias: **los dos signos menos se
cancelan entre sí**, y **la $j$ de arriba se cancela con la de abajo**.

$$a_k = \frac{2}{k\omega_0 T}\,\sin(k\omega_0 T_1)$${voz: a sub ka, igual a dos sobre ka omega sub cero te mayúscula, por seno de ka omega sub cero te sub uno}

### Que la j se cancele no es casualidad

Esto es importante y es gratis.

La señal es **real y par**. Y la tabla de simetrías dice que en ese caso los coeficientes
**tienen que salir reales**. O sea que la cancelación de la $j$ **estaba garantizada desde
antes de empezar**.

Dicho al revés, que es como se usa: **si en un ejercicio de este tipo te queda una $j$
suelta en el resultado, tenés un error de cuenta.** Volvé sobre los pasos. Es el control
más barato que existe.

Y fijate de dónde salió la $T${voz: te mayúscula} del denominador final: **del uno sobre $T${voz: te mayúscula} de afuera**, no
de la integración. Esa es justo la pista que delata la errata del paso dos.

### La forma elegante, con la sinc

La fórmula que sacamos **no sirve para $k$ igual a cero**: te da cero sobre cero. Por eso
hubo que calcular ese caso aparte.

Pero si multiplicás y dividís por $T_1${voz: te mayúscula sub uno}, pasa algo lindo:

$$a_k = \frac{2T_1}{T}\cdot\frac{\sin(k\omega_0 T_1)}{k\omega_0 T_1}$${voz: a sub ka, igual a dos te sub uno sobre te mayúscula, por seno de ka omega sub cero te sub uno, sobre ka omega sub cero te sub uno}

Ahora la cosa tiene la forma de una **sinc**, que es seno de algo dividido ese algo. Y como
la sinc evaluada en cero vale uno, el límite cuando $k$ tiende a cero te da exactamente el
valor medio que habíamos calculado por separado.

**Los dos casos quedaron en una sola fórmula.** El libro no lo escribe así, pero es como lo
vas a encontrar en cualquier otro texto, y es lo que explica por qué el espectro de un
pulso tiene esa forma de lóbulos que van decayendo.

## Segunda parte: los números

Con período cuatro y semiancho uno.

La frecuencia fundamental es dos pi sobre cuatro, o sea **pi sobre dos**.

El valor medio es dos por uno sobre cuatro, o sea **un medio**. Que tiene todo el sentido:
el pulso ocupa exactamente la mitad del período.

Y reemplazando en la fórmula general, todo se simplifica muchísimo:

$$a_k = \frac{1}{k\pi}\sin\!\left(\frac{k\pi}{2}\right)$${voz: a sub ka, igual a uno sobre ka pi, por seno de ka pi sobre dos}

Esta es, además, **la verificación de que la primera parte está bien**: es la misma fórmula
que el libro usa después para sacar los valores numéricos, errata y todo.

Ahora, el seno de $k\pi$ sobre dos es una secuencia muy fácil: vale uno, cero, menos uno,
cero, uno, y así alternando.

| Para la armónica… | el seno vale… | y el coeficiente es… |
|---|---|---|
| cero | no aplica | **un medio**, el valor medio |
| más menos uno | uno | uno sobre pi |
| más menos dos | **cero** | **cero** |
| más menos tres | menos uno | menos uno sobre tres pi |
| más menos cuatro | **cero** | **cero** |
| más menos cinco | uno | uno sobre cinco pi |
| más menos siete | menos uno | menos uno sobre siete pi |
| más menos nueve | uno | uno sobre nueve pi |

Tres cosas para leer de esa tabla.

**Todas las armónicas pares se anulan.** Eso es característico de este tipo de pulso.

**Las impares van alternando el signo** y decayendo como uno sobre $k$. Ese uno sobre $k$
es la firma de una señal con **saltos**.

Y **el coeficiente de más $k$ es igual al de menos $k$**, lo que confirma una vez más que
la señal es real y par.

Acá está el espectro dibujado:

```grafico
tipo: barras
titulo: Espectro de la senal cuadrada con periodo 4

Armonica, Coeficiente
-9, 0.0354
-7, -0.0455
-5, 0.0637
-3, -0.1061
-1, 0.3183
0, 0.5
1, 0.3183
3, -0.1061
5, 0.0637
7, -0.0455
9, 0.0354
```

Fijate la simetría perfecta a los dos lados del cero, y cómo el palito central, que es el
valor medio, es el más alto de todos.

## Tercera parte: la señal en cosenos, con la Ecuación 7.11

Y acá llegamos a la ecuación que el profesor marcó:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} A_k \cos(k\omega_0 t + \phi_k)$${voz: equis de te, igual a a sub cero, más dos por sumatoria desde ka igual a uno hasta infinito de «a mayúscula sub ka por coseno de ka omega sub cero te más fi sub ka»}

Pero como los coeficientes nos salieron **reales**, la fase es trivial: vale cero cuando el
coeficiente es positivo, y pi cuando es negativo. Nada más.

Y como el coseno de algo más pi es menos el coseno, podés meter el signo adentro y
olvidarte de las fases por completo:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} a_k \cos(k\omega_0 t)$${voz: equis de te, igual a a sub cero, más dos por sumatoria desde ka igual a uno hasta infinito de «a sub ka por coseno de ka omega sub cero te»}

Reemplazando los valores de la tabla:

$$x(t) = \frac{1}{2} + \frac{2}{\pi}\cos\!\left(\frac{\pi}{2}t\right) - \frac{2}{3\pi}\cos\!\left(\frac{3\pi}{2}t\right) + \frac{2}{5\pi}\cos\!\left(\frac{5\pi}{2}t\right) - \frac{2}{7\pi}\cos\!\left(\frac{7\pi}{2}t\right) + \cdots$${voz: equis de te, igual a un medio, más dos sobre pi por coseno de pi sobre dos te, menos dos sobre tres pi por coseno de tres pi sobre dos te, más dos sobre cinco pi por coseno de cinco pi sobre dos te, menos dos sobre siete pi por coseno de siete pi sobre dos te, más puntos suspensivos}

Eso es exactamente lo que pidió el ejercicio tres del parcial: la Ecuación 7.11 desarrollada
hasta el quinto armónico. Fijate que **el quinto armónico es el término con el cinco
adentro del coseno**, no el quinto término que escribís, porque los pares no están.

## El chequeo final

Igual que en Señales evaluabas en cero contra la condición inicial, acá evaluás la serie en
un punto donde sepas cuánto vale la señal.

En $t$ igual a cero estamos justo en el medio del pulso, así que la señal vale uno. Y en
cero todos los cosenos valen uno, así que:

$$x(0) = \frac{1}{2} + \frac{2}{\pi}\left(1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots\right)$${voz: equis de cero, igual a un medio, más dos sobre pi, por «uno, menos un tercio, más un quinto, menos un séptimo, más puntos suspensivos»}

Ese paréntesis es la **serie de Leibniz**, que converge a pi sobre cuatro. Entonces el
segundo término da un medio, y un medio más un medio da **uno**.

Cierra exacto. La serie reconstruye la señal.

## Lo que hay que llevarse

Cinco cosas.

**El 2 sale de Euler**, de que restar las dos exponenciales suma los dos senos. No es un
factor mágico.

**La $j$ se tiene que cancelar** si la señal es real y par. Es un control de errores que no
cuesta nada.

**El caso cero va aparte**, o usás la forma con sinc, que cubre los dos de una.

**El renglón de la primitiva del libro está mal**: le falta la $j$ y le sobra una $T${voz: te mayúscula}. Todo
el resto está bien.

Y **verificá siempre** evaluando la serie en un punto donde conozcas el valor de la señal.
Dos renglones, y te asegura el ejercicio.
