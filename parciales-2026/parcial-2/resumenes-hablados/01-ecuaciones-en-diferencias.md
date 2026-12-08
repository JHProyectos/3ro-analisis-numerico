# Punto 1 hablado — Ecuaciones en diferencias

> Apunte para escuchar. Mismo contenido, contado
> como una clase. Las fórmulas están escritas en KaTeX porque el lector las pronuncia:
> no hace falta leer la pantalla para seguirlo.

## Antes de arrancar

Esto cubre las secciones 5.1, 5.2 y 5.3 del libro de Mata Hernández, páginas 171 a 179.
Es la base de notación de todo el capítulo 5. Si esto te queda firme, la convolución
discreta y las respuestas de entrada cero y estado cero te van a costar la mitad. Si no,
te van a costar el doble.

Son cinco ideas y te las adelanto, así sabés hacia dónde vamos. Primero: el capítulo 5 es
el capítulo 3 traducido. Segundo: qué es una ecuación en diferencias y qué es el orden.
Tercero: el método recursivo, que resuelve con aritmética de primaria. Cuarto: las tres
señales que tenés que saber de memoria. Y quinto: la propiedad de muestreo, que es la
puerta de entrada a todo lo que viene después.

**Cómo están numeradas las fórmulas acá.** Las que armamos nosotros llevan número y se
llaman **fórmula**: fórmula 1.1, fórmula 1.2, y así, donde el uno es el número de este
apunte. Las del libro se citan siempre con la palabra **ecuación** adelante: la ecuación
5.1, la ecuación 5.12. Son once fórmulas en total y están todas en este apunte, así que
cuando quieras volver sobre una te alcanza con el número.

### Las letras que vas a escuchar

Antes de arrancar conviene tener claro quién es quién, porque son pocas y se repiten todo
el tiempo.

| La letra… | quiere decir… |
|---|---|
| $n$ | el número de muestra, siempre entero |
| $m$ | un índice auxiliar, que corre adentro de una sumatoria |
| $N${voz: ene mayúscula} | el orden de la ecuación, o el largo de un pulso |
| $x[n]$ | la entrada |
| $y[n]$ | la salida |
| $\delta[n]$ | el impulso unitario |
| $u[n]$ | el escalón unitario |
| $r[n]$ | la rampa |

**Una advertencia para el que escucha.** La ene minúscula y la ene mayúscula se pronuncian
igual, las dos suenan "ene", así que de oído no las vas a poder separar. Distinguilas por
el contexto: la minúscula es siempre la muestra que estás mirando, la que va entre
corchetes. La mayúscula es siempre una cantidad fija, un orden o un largo, y nunca va
entre corchetes sola.

Arranquemos.

## 1. El capítulo 5 es el capítulo 3 traducido

Esta es la idea más tranquilizadora de todas, así que empecemos por acá. Si ya rendiste el
Parcial 1, no estás aprendiendo conceptos nuevos. Estás aprendiendo a escribir los mismos
conceptos de otra forma.

Pensalo así. El tiempo continuo es una película: el tiempo fluye, podés preguntar qué pasa
en el segundo tres coma setenta y cuatro y hay una respuesta. El tiempo discreto es un
álbum de fotos: tenés la foto cero, la foto uno, la foto dos. No existe la foto uno y
medio. Esa es la diferencia de fondo, y de ahí sale todo lo demás.

Escuchá el diccionario completo, que es corto.

| En el capítulo 3, en tiempo continuo… | En el capítulo 5, en tiempo discreto… |
|---|---|
| la variable $t$ es real | la variable $n$ es entera y cuenta muestras |
| se escribe $x(t)$ con paréntesis | se escribe $x[n]$ con corchetes |
| hay una ecuación diferencial | hay una ecuación en diferencias |
| el impulso es $\delta(t)$ | el impulso es $\delta[n]$ |
| la convolución es una integral | la convolución es una sumatoria |
| los modos naturales son $e^{st}$ | los modos naturales son $z^n$ |
| es estable si la parte real de $s$ es negativa | es estable si el módulo de $z$ es menor que uno |

De esa lista, las dos últimas filas son las que más se cobran.

La variable de la ecuación característica en discreto es $z$, no $s$. Y el criterio de
estabilidad cambia con ella: en continuo mirabas si los polos estaban en el semiplano
izquierdo, en discreto mirás si las raíces están adentro del círculo unitario. De
semiplano a círculo. Confundir esos dos criterios es el error clásico del capítulo 5.

### Los corchetes no son decoración

Un detalle chico que conviene fijar ahora. La señal $x[n]$ solo existe para $n$ entero.
Preguntar cuánto vale $x[1.5]$ no tiene sentido: es pedirle al álbum la foto número uno y
medio.

Escribir $x(n)$ con paréntesis en vez de corchetes es el error más barato que podés
cometer en el parcial, y el más fácil de evitar.

## 2. Qué es una ecuación en diferencias

Es una ecuación que relaciona la salida de hoy con la entrada de hoy y con sus propios
valores anteriores.

El ejemplo del libro, el 5.3, es una caja de ahorro, y es perfecto porque lo entiende
cualquiera. El capital al final de este mes es el capital del mes pasado multiplicado por
uno más la tasa de interés, más lo que depositaste este mes.

$$y[n] = (1+i)\,y[n-1] + x[n]$${voz: i griega de ene, igual a «uno más i» por i griega de ene menos uno, más equis de ene}

Fijate en lo esencial: la salida depende de ella misma. El saldo de hoy depende del saldo
de ayer. Eso es lo que hace que el sistema sea dinámico, que es la palabra elegante para
decir que tiene memoria. Un sistema sin memoria te daría lo mismo sin importar qué pasó
antes. Este no.

### Recursiva o no recursiva

Acá hay una distinción que parece técnica y en realidad es muy intuitiva.

El libro abre el capítulo con el modelo de la utilidad promedio de los últimos cien días.
La forma obvia de calcularlo es sumar los cien valores y dividir por cien.

$$y[n] = \frac{1}{100}\sum_{m=0}^{99} x[n-m]$${voz: i griega de ene, igual a uno sobre cien, por sumatoria desde eme igual a cero hasta noventa y nueve de «equis de ene menos eme»}

Esa es la ecuación 5.1, y es **no recursiva**: la salida depende solamente de la entrada.
Funciona perfecto. El problema es que es ineficiente, porque cada día volvés a sumar cien
números desde cero.

Ahora pensá cómo lo haría un panadero que quiere el promedio de ventas de los últimos cien
días. ¿Vuelve a sumar los cien días cada mañana? No. Agarra el promedio de ayer, le saca el
día que se cayó de la ventana y le suma el día nuevo. Dos operaciones en vez de cien.

$$y[n] = y[n-1] + \frac{1}{100}\left\{x[n] - x[n-100]\right\}$${voz: i griega de ene, igual a i griega de ene menos uno, más uno sobre cien, por «equis de ene menos equis de ene menos cien»}

Esa es la ecuación 5.2, la forma **recursiva**. Y acá está lo importante: las dos
ecuaciones describen exactamente el mismo sistema. No son dos sistemas parecidos. Es el
mismo, calculado de dos maneras.

| Si la ecuación es… | entonces… |
|---|---|
| recursiva | la salida depende de la entrada y de salidas anteriores |
| recursiva | necesita condiciones iniciales |
| recursiva | se llama también de respuesta infinita, o I I R |
| no recursiva | la salida depende solo de la entrada |
| no recursiva | no necesita condiciones iniciales |
| no recursiva | se llama también de respuesta finita, o F I R |

Guardá esos dos nombres, I I R y F I R, porque el parcial los usa.

### La forma general, y por qué conviene conocerla

Todos los ejemplos que viste hasta acá son casos particulares de una sola forma. Vale la
pena escribirla una vez, porque después todo lo demás se lee contra ella.

**Fórmula 1.1, la forma general de una ecuación en diferencias.** Todos los términos de la
salida de un lado y todos los de la entrada del otro.

$$\sum_{k=0}^{N} a_k\,y[n-k] = \sum_{r=0}^{M} b_r\,x[n-r]$${voz: sumatoria desde ka igual a cero hasta ene mayúscula de «a sub ka por i griega de ene menos ka», igual a sumatoria desde erre igual a cero hasta eme mayúscula de «be sub erre por equis de ene menos erre»}

Desarrollada, que es como la vas a ver en un enunciado:

$$a_0\,y[n] + a_1\,y[n-1] + \cdots + a_N\,y[n-N] = b_0\,x[n] + b_1\,x[n-1] + \cdots + b_M\,x[n-M]$${voz: a sub cero por i griega de ene, más a sub uno por i griega de ene menos uno, más puntos suspensivos, más a sub ene mayúscula por i griega de ene menos ene mayúscula, igual a be sub cero por equis de ene, más be sub uno por equis de ene menos uno, más puntos suspensivos, más be sub eme mayúscula por equis de ene menos eme mayúscula}

La regla para leer los subíndices es la misma de siempre: **el subíndice de cada
coeficiente es cuántas muestras hacia atrás está el término que acompaña.** El $a_0$ va con
la salida de hoy, el $a_1$ con la de ayer, el $a_3$ con la de hace tres muestras. Lo mismo
del lado de la entrada con las $b$.

Y ahora lo importante, que es ver que la forma general no es nada nuevo. Agarrá la caja de
ahorro, pasá todo lo de la salida a la izquierda y mirá qué queda:

$$y[n] - (1+i)\,y[n-1] = x[n]$${voz: i griega de ene, menos «uno más i» por i griega de ene menos uno, igual a equis de ene}

Comparala término por término con la forma general y leé los coeficientes.

| El término… | tiene coeficiente… | y ese coeficiente se llama… |
|---|---|---|
| $y[n]$ | $1$ | $a_0$ |
| $y[n-1]$ | $-(1+i)$ | $a_1$ |
| $x[n]$ | $1$ | $b_0$ |

O sea que la caja de ahorro es la fórmula 1.1 con $N${voz: ene mayúscula} igual a uno, $M${voz: eme mayúscula} igual a cero, y esos
tres números adentro. **La forma general no se usa: se copia con los números adentro.** Eso
va a pasar todo el tiempo de acá en adelante, así que acostumbrate ahora.

Un detalle que conviene no dejar pasar: el coeficiente $a_1$ quedó **negativo**. No es un
error. Es lo que pasa siempre que pasás un término al otro lado del igual, y es la razón
por la que al despejar vuelve a aparecer con el signo cambiado.

**Fórmula 1.2, el despeje recursivo.** Esto es la fórmula 1.1 con la salida de hoy
despejada, y es la que vas a usar de verdad para iterar.

$$y[n] = \frac{1}{a_0}\left(\sum_{r=0}^{M} b_r\,x[n-r] - \sum_{k=1}^{N} a_k\,y[n-k]\right)$${voz: i griega de ene, igual a uno sobre a sub cero, por «sumatoria desde erre igual a cero hasta eme mayúscula de be sub erre por equis de ene menos erre, menos sumatoria desde ka igual a uno hasta ene mayúscula de a sub ka por i griega de ene menos ka»}

Mirá un detalle de esa sumatoria: la de la entrada arranca en cero y la de la salida
arranca en **uno**. No es un capricho. El término con $k$ igual a cero es justamente
$y[n]$, que es lo que estás despejando, así que ya no puede quedar del lado derecho. Por
eso el despeje empieza en uno.

Y el $a_0$ dividiendo es el que casi siempre vale uno, porque los enunciados vienen
normalizados. Cuando vale uno, la fórmula 1.2 se simplifica a "la salida de hoy es la
entrada menos lo que arrastrás de antes", que es exactamente lo que vas a hacer en el
punto siguiente.

### El orden

El orden es la diferencia entre el índice más alto y el índice más bajo de la salida.

**Fórmula 1.3, el orden.**

$$\text{orden} = (\text{índice más alto de } y) - (\text{índice más bajo de } y)$${voz: orden, igual al índice más alto de i griega, menos el índice más bajo de i griega}

En la caja de ahorro el más alto es $n$ y el más bajo es $n-1$. La resta da uno: es de
primer orden. En cambio acá:

$$v[n+2] - 3v[n+1] + v[n] = 0$${voz: uve de ene más dos, menos tres por uve de ene más uno, más uve de ene, igual a cero}

el más alto es $n+2$ y el más bajo es $n$. La resta da dos: segundo orden.

Y acá va lo que el parcial pregunta de verdad: **el orden te dice cuántas condiciones
iniciales hacen falta**. Una de primer orden necesita un dato de arranque, una de segundo
orden necesita dos. Igual que en las diferenciales.

Ojo con una trampa fácil. El orden no es la cantidad de términos de la salida. Si tenés
$y[n] - y[n-2] = x[n]$ hay dos términos de $y$ nada más, pero el orden es dos, porque la
distancia entre $n$ y $n-2$ es dos. Contá la distancia, no los términos.

### Un detalle del Ejemplo 5.1

Guardá esto por si cae un ejercicio raro. El Ejemplo 5.1 del libro es un circuito en
escalera, y cuando aplicás Kirchhoff al nodo sale justo la ecuación de segundo orden que
acabamos de ver.

Lo llamativo es que ahí $n$ no es tiempo: es una posición, el número de nodo. Y los datos
no son condiciones iniciales sino condiciones de frontera, una en cada extremo de la
escalera. Si el parcial trae un ejercicio así, no te pongas a buscar el instante cero,
porque no hay instante cero: hay un nodo cero y un nodo final.

## 3. El método recursivo

Esto es lo más importante de la sección 5.2 para el parcial, y es casi sorprendente de lo
simple que es. Una ecuación en diferencias se puede resolver con aritmética de primaria.
Despejás la salida de hoy y vas evaluando uno por uno. Nada de ecuación característica,
nada de transformadas. Sumar y multiplicar.

Hagamos uno completo. El enunciado pide resolver

$$y[n] - 0.5\,y[n-1] = x[n]$${voz: i griega de ene, menos cero coma cinco por i griega de ene menos uno, igual a equis de ene}

con la condición inicial $y[-1] = 4$ y con el escalón unitario como entrada.

**Paso uno, despejar la salida de hoy.** Pasás el término atrasado al otro lado:

$$y[n] = 0.5\,y[n-1] + x[n]$${voz: i griega de ene, igual a cero coma cinco por i griega de ene menos uno, más equis de ene}

Eso es la fórmula 1.2 con los números adentro: acá $a_0$ vale uno, $a_1$ vale menos cero
coma cinco y $b_0$ vale uno. El menos de la ecuación original se convirtió en un más al
pasar de lado, que es el signo que invierte el despeje.

**Paso dos, anotar los datos.** La condición inicial es $y[-1] = 4$. La entrada es el
escalón, así que $x[n]$ vale uno para todo $n$ mayor o igual que cero.

**Paso tres, iterar.** Cada valor nuevo usa el anterior. Escuchá el ritmo, porque es
siempre el mismo.

$$y[0] = 0.5\,y[-1] + x[0] = 0.5(4) + 1 = 3$${voz: i griega de cero, igual a cero coma cinco por i griega de menos uno, más equis de cero, igual a cero coma cinco por cuatro, más uno, igual a tres}
$$y[1] = 0.5\,y[0] + x[1] = 0.5(3) + 1 = 2.5$${voz: i griega de uno, igual a cero coma cinco por i griega de cero, más equis de uno, igual a cero coma cinco por tres, más uno, igual a dos coma cinco}
$$y[2] = 0.5\,y[1] + x[2] = 0.5(2.5) + 1 = 2.25$${voz: i griega de dos, igual a cero coma cinco por i griega de uno, más equis de dos, igual a cero coma cinco por dos coma cinco, más uno, igual a dos coma veinticinco}
$$y[3] = 0.5(2.25) + 1 = 2.125$${voz: i griega de tres, igual a cero coma cinco por dos coma veinticinco, más uno, igual a dos coma ciento veinticinco}
$$y[4] = 0.5(2.125) + 1 = 2.0625$${voz: i griega de cuatro, igual a cero coma cinco por dos coma ciento veinticinco, más uno, igual a dos coma cero seis dos cinco}

¿Escuchaste lo que está pasando? Arrancó en cuatro y va bajando: tres, dos y medio, dos y
cuarto, dos coma uno, dos coma cero seis. Se acerca a dos y cada vez se mueve menos. Está
convergiendo. El gráfico lo muestra entero.

```grafico
tipo: lineas
titulo: Respuesta recursiva, converge a 2

n, Salida, Valor de régimen
-1, 4, 2
0, 3, 2
1, 2.5, 2
2, 2.25, 2
3, 2.125, 2
4, 2.0625, 2
5, 2.03125, 2
6, 2.015625, 2
```

**Paso cuatro, y este es el que te salva: el chequeo.** Si la salida se estabiliza,
entonces en régimen permanente el valor de hoy y el de ayer son el mismo. Llamemos a ese
valor $y_\infty$. La ecuación queda así:

$$y_\infty = 0.5\,y_\infty + 1 \quad\Longrightarrow\quad 0.5\,y_\infty = 1 \quad\Longrightarrow\quad y_\infty = 2$${voz: i griega sub infinito, igual a cero coma cinco por i griega sub infinito, más uno, implica que cero coma cinco por i griega sub infinito es igual a uno, implica que i griega sub infinito es igual a dos}

Y los valores que calculaste van cayendo hacia dos. Cierra.

Este chequeo es gratis, te lleva diez segundos y detecta un error de cuenta al instante.
Si iteraste y los números se van para cualquier lado mientras la cuenta de régimen te da
dos, te equivocaste en alguna iteración. Hacelo siempre.

### Lo que el método recursivo te da y lo que no

Esto es para no perder puntos leyendo mal el enunciado.

El método recursivo te da los primeros valores numéricos, rápido y sin margen de error. No
te da la fórmula cerrada de $y[n]$ para todo $n$. Eso es otro tema, el de la ecuación
característica, que es el punto 3.

Entonces, leé qué te piden. Si dice "determine los primeros cuatro valores" o "bosqueje la
salida", querés recursión. Si dice "determine $y[n]$", a secas, te está pidiendo la fórmula
y la recursión no alcanza.

## 4. Las tres señales de memoria

Tres señales. Las tenés que poder escribir sin pensar.

### El impulso unitario

**Fórmula 1.4, el impulso unitario.**

$$\delta[n] = \begin{cases} 1 & n = 0 \\ 0 & n \neq 0 \end{cases}$${voz: delta de ene, vale uno cuando ene es igual a cero, y vale cero cuando ene es distinto de cero}

Es la delta de Kronecker. Una sola muestra encendida, en el origen, y todo lo demás
apagado. Un golpe seco y nada más.

Y si la querés mover, $\delta[n-m]$ vale uno cuando $n$ es igual a $m$. O sea que
$\delta[n-3]$ es esa misma muestra corrida a la posición tres. El número que le restás
adentro es la posición a la que se va.

### El impulso discreto no es el continuo

Pará acá, porque esta es la pregunta conceptual más fácil de predecir de todo el capítulo.

$\delta(t)$ y $\delta[n]$ no son la misma cosa. Y lo interesante es que la discreta es
muchísimo más simple.

| Si les preguntás… | la continua $\delta(t)$ contesta… | y la discreta $\delta[n]$ contesta… |
|---|---|---|
| ¿qué sos? | una distribución | una secuencia común |
| ¿cuánto valés en el origen? | no tiene valor puntual | vale exactamente uno |
| ¿cómo te definís? | por su integral, que vale uno | muestra a muestra |
| ¿qué unidades tenés? | uno sobre tiempo | ninguna, es adimensional |

La continua necesita teoría de distribuciones para existir. La discreta es un uno rodeado
de ceros. Si en el parcial preguntan la diferencia, eso es la respuesta.

Y cuidado con el error inverso, que es el que más se ve: decir que $\delta[n]$ vale
infinito en el origen. No. Esa es la continua. La discreta vale uno.

### El escalón unitario

**Fórmula 1.5, el escalón unitario.**

$$u[n] = \begin{cases} 1 & n \geq 0 \\ 0 & n < 0 \end{cases}$${voz: u de ene, vale uno cuando ene es mayor o igual que cero, y vale cero cuando ene es menor que cero}

Atención al mayor o igual: $u[0]$ vale uno. El escalón discreto ya está prendido en el
origen, no se prende después. Es un detalle chiquito que arruina cuentas.

### Las dos relaciones entre la delta y el escalón

Son la versión discreta de lo que ya sabés: que la delta es la derivada del escalón y que
el escalón es la integral de la delta.

**Fórmula 1.6, el escalón como suma de deltas.** Es la ecuación 5.10 del libro.

$$u[n] = \sum_{m=0}^{\infty} \delta[n-m]$${voz: u de ene, igual a sumatoria desde eme igual a cero hasta infinito de «delta de ene menos eme»}

Tiene sentido si lo pensás: si vas apilando un uno en la posición cero, otro en la uno,
otro en la dos, lo que queda prendido de ahí en adelante es un escalón.

Desarrollada, que es como se entiende sola:

$$u[n] = \delta[n] + \delta[n-1] + \delta[n-2] + \delta[n-3] + \cdots$${voz: u de ene, igual a delta de ene, más delta de ene menos uno, más delta de ene menos dos, más delta de ene menos tres, más puntos suspensivos}

Probala en una muestra cualquiera, por ejemplo la dos. Ahí la única delta que está
encendida es $\delta[n-2]$, porque es la única cuyo paréntesis se hace cero. Todas las
demás valen cero. Así que la suma da uno, que es justo lo que tiene que valer el escalón
en la muestra dos. Y en la muestra menos uno no se enciende ninguna, porque todas las
deltas de la lista están en posiciones mayores o iguales que cero: la suma da cero.

**Fórmula 1.7, la delta como diferencia de escalones.** Es la ecuación 5.11, y es la más
útil de las dos.

$$\delta[n] = u[n] - u[n-1]$${voz: delta de ene, igual a u de ene, menos u de ene menos uno}

El escalón menos el escalón corrido un lugar. En todos lados se cancelan porque valen lo
mismo, y solo sobrevive el origen. Quedate con esta idea, que es linda: derivar en discreto
es restarle el valor anterior.

### La rampa

**Fórmula 1.8, la rampa.**

$$r[n] = n\,u[n]$${voz: erre de ene, igual a ene por u de ene}

Vale $n$ para $n$ mayor o igual que cero, y cero para $n$ negativo. Sube de a uno por
muestra.

## 5. La propiedad de muestreo

Llegamos a lo más importante del punto 1. Si de todo esto te llevás una sola cosa, que sea
esta.

**Fórmula 1.9, la propiedad de muestreo.** Es la ecuación 5.12 del libro.

$$x[n] = \sum_{m=-\infty}^{\infty} x[m]\,\delta[n-m]$${voz: equis de ene, igual a sumatoria desde eme igual a menos infinito hasta más infinito de «equis de eme por delta de ene menos eme»}

En palabras: cualquier secuencia se puede escribir como una suma de impulsos desplazados,
donde cada impulso está multiplicado por el valor que la señal tiene en ese lugar.

Antes de seguir, parate en un detalle que después se cobra caro: ahí hay **dos letras
distintas y hacen cosas distintas**. La $n$ es la muestra que estás mirando, la que te
queda sola del lado izquierdo del igual. La $m$ es un índice mudo: corre por todas las
posiciones, vive adentro de la sumatoria, y cuando terminás de sumar ya no está en ninguna
parte. Podrías llamarla $k$ o $p$ y la fórmula diría exactamente lo mismo.

Por eso $x[m]$ y $\delta[n-m]$ no cumplen el mismo papel. El $x[m]$ es un número, el valor
que la señal tiene en la posición $m$. El $\delta[n-m]$ es un interruptor que se enciende
solo cuando $n$ y $m$ coinciden. El error que se ve es escribir la $n$ donde va la $m$: ahí
la sumatoria deja de tener sentido, porque estarías sumando sobre la misma letra que
querés dejar libre.

Suena abstracto. Desarrollada se entiende sola:

$$x[n] = \cdots + x[-1]\delta[n+1] + x[0]\delta[n] + x[1]\delta[n-1] + x[2]\delta[n-2] + \cdots$${voz: equis de ene, igual a puntos suspensivos, más equis de menos uno por delta de ene más uno, más equis de cero por delta de ene, más equis de uno por delta de ene menos uno, más equis de dos por delta de ene menos dos, más puntos suspensivos}

Cada delta enciende un único instante y lo multiplica por el valor que la señal tiene ahí.
Es descomponer la señal en sus muestras y volver a armarla.

Si querés una analogía, es lo mismo que la notación posicional de los números. Trescientos
cuarenta y siete es tres por cien, más cuatro por diez, más siete por uno. Cada cifra es un
valor y la posición dice dónde va. Acá igual: cada delta marca una posición y el
coeficiente dice cuánto vale ahí.

### Por qué esto importa tanto

Porque de esta sola ecuación sale, en tres renglones, toda la suma de convolución del
punto 2.

El libro lo hace así en la sección 5.4. Agarra la señal escrita como suma de deltas, la
mete adentro del sistema, usa linealidad para sacar la sumatoria afuera, y lo que queda es
la convolución.

**Fórmula 1.10, la suma de convolución.**

$$y_{zs}[n] = \sum_{m} x[m]\,h[n-m]$${voz: i griega sub zeta ese de ene, igual a sumatoria sobre eme de «equis de eme por hache de ene menos eme»}

Compará esa fórmula con la 1.9 y vas a ver que es la misma, con un solo cambio: donde
había una delta ahora hay una $h$. Ese cambio es todo el punto 2.

Dicho de otro modo: si sabés cómo responde el sistema a un solo golpe, y sabés que tu señal
es una suma de golpes, entonces ya sabés cómo responde a cualquier cosa. Eso es la
convolución entera, y nace acá. Si entendés la propiedad de muestreo, el punto 2 lo tenés
medio hecho.

### Escribir una secuencia en deltas

Es mecánico. Te dan la secuencia dos, menos uno, cero, tres, para $n$ desde cero hasta
tres. La escribís así:

$$x[n] = 2\delta[n] - \delta[n-1] + 3\delta[n-3]$${voz: equis de ene, igual a dos por delta de ene, menos delta de ene menos uno, más tres por delta de ene menos tres}

Lo único que hay que entender: el coeficiente es el valor y el desplazamiento es la
posición. El término de la posición dos no se escribe, porque ahí la señal vale cero.

### Escribir un pulso con escalones

Y cerramos con el error clásico de toda la sección.

Querés un pulso que valga uno desde la muestra cero hasta la muestra cuatro, las dos
inclusive. La tentación es escribir $u[n] - u[n-4]$, y está mal: eso te da un pulso que
termina en la muestra tres. Lo correcto es:

$$p[n] = u[n] - u[n-5]$${voz: pe de ene, igual a u de ene, menos u de ene menos cinco}

¿Por qué cinco y no cuatro? Pensalo como la salida de un hotel. Si reservás hasta el día
cuatro inclusive, no te vas el cuatro: te vas el cinco. El día cinco es el primer día que
ya no estás. Con el escalón pasa igual: **el escalón que resta arranca en la primera
muestra que ya no forma parte del pulso.**

Y verificalo siempre evaluando los dos bordes, que son dos cuentas de cinco segundos. En
la muestra cuatro, $u[4] - u[-1] = 1 - 0 = 1$, está adentro. En la muestra cinco,
$u[5] - u[0] = 1 - 1 = 0$, está afuera.

**Fórmula 1.11, el pulso de $N${voz: ene mayúscula} muestras.**

$$p[n] = u[n] - u[n-N]$${voz: pe de ene, igual a u de ene, menos u de ene menos ene mayúscula}

Dura $N${voz: ene mayúscula} muestras, que van desde la cero hasta la $N-1${voz: ene mayúscula menos uno}. Acá vuelve la advertencia del
principio: la ene minúscula es la muestra que estás mirando y la ene mayúscula es el largo
del pulso, y las dos suenan igual. En esta fórmula la mayúscula aparece una sola vez,
adentro del segundo escalón, y es el número que tenés que elegir bien.

### La verificación de los bordes, despacio

Vamos de nuevo con esas dos cuentas, pero sin saltear nada.

Evaluar el pulso en una muestra es reemplazar la $n$ por ese número. En la muestra cuatro:

$$p[4] = u[4] - u[4-5] = u[4] - u[-1]$${voz: pe de cuatro, igual a u de cuatro, menos u de cuatro menos cinco, igual a u de cuatro, menos u de menos uno}

Ese $u[-1]$ no sale de la nada. Sale de que el segundo escalón está corrido: adentro dice
$n-5$, y con $n$ igual a cuatro queda cuatro menos cinco, menos uno.

Y para saber cuánto vale cada escalón, la única regla es la definición: el escalón vale uno
si lo que tiene adentro es mayor o igual que cero, y vale cero si es negativo. No hay que
mirar otra cosa que el signo de lo que quedó entre corchetes.

En la muestra cuatro, $u[4]$ vale uno porque cuatro es positivo, y $u[-1]$ vale cero porque
menos uno es negativo. Uno menos cero, uno. Está adentro.

En la muestra cinco queda $u[5] - u[0]$. $u[5]$ vale uno. Y $u[0]$ también vale uno: acá
vuelve el mayor o igual de la sección anterior, el escalón ya está prendido en el origen.
Uno menos uno, cero. Está afuera.

Si querés ver la película entera, esta es la tabla:

| $n$ | $n-5$ | $u[n]$ | $u[n-5]$ | $p[n]$ |
|---|---|---|---|---|
| −1 | −6 | 0 | 0 | **0** |
| 0 | −5 | 1 | 0 | **1** |
| 1 | −4 | 1 | 0 | **1** |
| 2 | −3 | 1 | 0 | **1** |
| 3 | −2 | 1 | 0 | **1** |
| 4 | −1 | 1 | 0 | **1** |
| 5 | 0 | 1 | 1 | **0** |
| 6 | 1 | 1 | 1 | **0** |

Mirala y vas a ver tres zonas. Antes del cero, los dos escalones están apagados: cero menos
cero. Del cero al cuatro, el primero ya se prendió y el segundo todavía no: uno menos cero.
Ese es el pulso. Y del cinco en adelante están prendidos los dos y se cancelan: uno menos
uno.

### Por qué alcanza con los bordes

Porque adentro de cada zona no puede pasar nada raro: el resultado es el mismo en todas sus
muestras. Lo único que puede salir mal es dónde se pasa de una zona a la otra. Y eso pasa en
los bordes.

Entonces mirás solo dos muestras: la última que tiene que estar adentro, que tiene que dar
uno, y la primera que tiene que estar afuera, que tiene que dar cero. Si las dos dan bien,
el pulso está bien. Con el borde de la izquierda podés hacer lo mismo: $p[0]$ da uno menos
cero, uno, y $p[-1]$ da cero menos cero, cero.

### La prueba de que sirve

Hacele la misma verificación a la versión tentadora, $u[n] - u[n-4]$, en la muestra cuatro:

$$u[4] - u[0] = 1 - 1 = 0$${voz: u de cuatro, menos u de cero, igual a uno menos uno, igual a cero}

Da cero. La muestra cuatro quedó afuera, así que ese pulso termina en la tres. Dos cuentas
de cinco segundos y te diste cuenta antes de entregar.

Y de ahí sale la regla, ahora entendida y no memorizada: en $u[n] - u[n-N]${voz: u de ene, menos u de ene menos ene mayúscula}, el segundo
escalón se prende recién cuando $n - N${voz: ene menos ene mayúscula} vale cero, o sea en la muestra $N${voz: ene mayúscula}. Esa es la
primera muestra que se cancela. Así que el pulso va de cero a $N-1${voz: ene mayúscula menos uno}, que son $N${voz: ene mayúscula} muestras.
Con $N${voz: ene mayúscula} igual a cinco: cero, uno, dos, tres y cuatro.

## 6. Los errores que más se cobran

Repaso rápido de lo que conviene no hacer.

- Escribir la señal con paréntesis en vez de corchetes. Gratis y evitable.
- Equivocar el índice del pulso en escalones. Acordate del hotel.
- Decir que $\delta[n]$ vale infinito en el origen. Eso es la continua: la discreta vale uno.
- Olvidar que $u[0]$ vale uno. El escalón discreto ya está prendido en el origen.
- Usar menos condiciones iniciales que el orden de la ecuación.
- Dar valores numéricos cuando te piden la fórmula cerrada, o al revés.
- Confundir el orden con la cantidad de términos. El orden es la distancia entre el índice más alto y el más bajo.
- Usar el criterio de estabilidad del continuo. En discreto el sistema es estable cuando el módulo de $z$ es menor que uno.

## 7. Lo que hay que llevarse

Cinco cosas y terminamos.

Primero: $n$ es entero y va entre corchetes. El álbum de fotos, no la película.

Segundo: el orden, que es la fórmula 1.3, es la distancia entre el índice más alto y el más
bajo, y manda cuántas condiciones iniciales necesitás.

Tercero: el método recursivo, que es la fórmula 1.2 con los números adentro, resuelve
valores numéricos con aritmética simple, y siempre, siempre se chequea con el valor de
régimen permanente.

Cuarto: $\delta[n]$ vale uno en el origen, que es la fórmula 1.4. Esa es la diferencia con
la continua, y es una pregunta conceptual muy probable.

Y quinto, el más importante: la propiedad de muestreo, que es la fórmula 1.9, descompone
cualquier señal en deltas, y de ahí sale la convolución entera del punto 2.

Y ahora, la autoevaluación: son cinco ejercicios cortos y están acá abajo. Si los sacás,
este punto está cerrado.

## Autoevaluación

Primero van las cinco preguntas y después, en otra sección, las respuestas. Pausá después
de cada pregunta y resolvela en papel antes de seguir.

### Las preguntas

1. ¿De qué orden es $y[n+1] - 2y[n] + y[n-2] = x[n]$? ¿Cuántas condiciones iniciales
   necesita?
2. Una secuencia vale uno en la muestra menos uno, cero en la muestra cero, menos dos en
   la muestra uno y cuatro en la muestra dos. Escribila como suma de deltas.
3. Escribí con escalones un pulso que valga uno desde la muestra dos hasta la muestra seis,
   las dos inclusive.
4. Resolvé recursivamente $y[n] = 0.8\,y[n-1] + x[n]$, con $y[-1] = 0$ y entrada
   $x[n] = \delta[n]$, para $n$ igual a cero, uno, dos y tres. ¿Hacia dónde tiende?
5. En una frase: ¿por qué la delta discreta es más simple que la continua?

### Las respuestas

**Respuesta uno.** Es de orden tres. El índice más alto es $n+1$ y el más bajo es $n-2$, y
la distancia entre los dos es $(n+1) - (n-2) = 3$. Entonces necesita tres condiciones
iniciales.

**Respuesta dos.**

$$x[n] = \delta[n+1] - 2\delta[n-1] + 4\delta[n-2]$${voz: equis de ene, igual a delta de ene más uno, menos dos por delta de ene menos uno, más cuatro por delta de ene menos dos}

El coeficiente es el valor y el corrimiento es la posición. La muestra uno negativa va con
$\delta[n+1]$, porque la delta se prende donde lo de adentro vale cero. Y la muestra cero no
aparece, porque ahí la señal vale cero.

**Respuesta tres.**

$$p[n] = u[n-2] - u[n-7]$${voz: pe de ene, igual a u de ene menos dos, menos u de ene menos siete}

El primer escalón arranca donde empieza el pulso, en la dos. El que resta arranca en la
primera muestra que ya no está, que es la siete, no la seis. Verificalo en los bordes, como
en la sección 5: en la muestra seis queda $u[4] - u[-1] = 1 - 0 = 1$, adentro. En la siete,
$u[5] - u[0] = 1 - 1 = 0$, afuera.

**Respuesta cuatro.** Con entrada impulso, la entrada vale uno en la muestra cero y cero en
todas las demás. Entonces:

$$y[0] = 0.8 \cdot 0 + 1 = 1$${voz: i griega de cero, igual a cero coma ocho por cero, más uno, igual a uno}

$$y[1] = 0.8 \cdot 1 + 0 = 0.8$${voz: i griega de uno, igual a cero coma ocho por uno, más cero, igual a cero coma ocho}

$$y[2] = 0.8 \cdot 0.8 = 0.64$${voz: i griega de dos, igual a cero coma ocho por cero coma ocho, igual a cero coma sesenta y cuatro}

$$y[3] = 0.8 \cdot 0.64 = 0.512$${voz: i griega de tres, igual a cero coma ocho por cero coma sesenta y cuatro, igual a cero coma quinientos doce}

Tiende a cero, porque después del golpe no entra nada más y cada paso multiplica por 0.8,
que es menor que uno. Y fijate que lo que acabás de calcular es la respuesta al impulso:
$h[n] = (0.8)^n u[n]$. Ese es justamente el tema del punto 2.

**Respuesta cinco.** Porque la delta discreta es una secuencia común que vale uno en el
origen, mientras que la continua no tiene valor en ningún punto y solo se define por su
integral.
