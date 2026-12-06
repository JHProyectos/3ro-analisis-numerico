# Punto 5 hablado — La serie de Fourier y sus tres formas

> Versión para escuchar del archivo equivalente en la carpeta de teoría. Las fórmulas están en KaTeX
> porque el lector las pronuncia.

## Antes de arrancar

Sección 7.3 del libro, páginas 266 a 269. Y acá hay un dato que vale más que cualquier
consejo: **el profesor marcó dos ecuaciones por nombre, la 7.11 y la 7.16.** Cuando un
profesor te dice el número de la ecuación que va a tomar, ese es el tema más seguro del
parcial.

Y efectivamente cayó: el ejercicio tres del parcial del 25 de noviembre pedía la 7.11 hasta
el quinto armónico.

Son tres formas de escribir lo mismo. Vamos.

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

La **exponencial**, que es la que se calcula más fácil:

$$x(t) = \sum_{k=-\infty}^{\infty} a_k e^{jk\omega_0 t}, \qquad a_k = \frac{1}{T}\int_0^T x(t)e^{-jk\omega_0 t}\,dt$$

La **cosenoidal**, que es la Ecuación 7.11:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} A_k\cos(k\omega_0 t + \phi_k), \qquad a_k = A_k e^{j\phi_k}$$

Y la **trigonométrica**, que es la Ecuación 7.16:

$$x(t) = \frac{b_0}{2} + \sum_{k=1}^{\infty} b_k\cos(k\omega_0 t) + \sum_{k=1}^{\infty} c_k\sin(k\omega_0 t)$$

con sus coeficientes, que son la Ecuación 7.14:

$$b_k = \frac{2}{T}\int_0^T x(t)\cos(k\omega_0 t)\,dt, \qquad c_k = \frac{2}{T}\int_0^T x(t)\sin(k\omega_0 t)\,dt$$

| Esta forma… | conviene para… | y muestra bien… |
|---|---|---|
| exponencial | **calcular**, porque es una sola integral | el espectro de magnitud |
| cosenoidal, la 7.11 | **interpretar** | la amplitud y la fase de cada armónica |
| trigonométrica, la 7.16 | señales con simetría | la parte par separada de la impar |

### Tres cosas que ahorran la mitad del trabajo

Memorizá estas tres y vas a terminar el ejercicio en la mitad de tiempo.

**Uno: el coeficiente cero es el valor promedio de la señal.** Área bajo la curva en un
período, dividido el período. En casi todos los ejercicios **sale mirando el dibujo, sin
integrar nada**. Si la señal sube y baja lo mismo, vale cero y listo.

**Dos: la simetría tacha la mitad de las integrales.** Si la señal es par, los coeficientes
salen reales y los de seno son todos cero. Si es impar, salen imaginarios puros y los de
coseno son todos cero.

**Tres: la frecuencia fundamental es dos pi sobre el período.** Siempre. No es uno sobre
el período, ni dos pi por el período.

## 3. La forma exponencial, en detalle

### La síntesis y el análisis

Hay dos ecuaciones y conviene tener clara la diferencia, porque los nombres se confunden.

La **síntesis** es la que **arma** la señal a partir de los coeficientes: la suma infinita
de exponenciales. La **análisis** es la que **saca** los coeficientes a partir de la señal:
la integral. Síntesis construye, análisis descompone.

### De dónde sale la integral

Esto a veces lo preguntan, así que escuchalo.

Agarrás la ecuación de síntesis, multiplicás los dos lados por una exponencial de signo
contrario, e integrás en un período. Y acá entra la propiedad clave, que es la Ecuación
7.8:

$$\int_0^T e^{j\omega_0 t(k-m)}\,dt = \begin{cases} T & k = m \\ 0 & k \neq m \end{cases}$$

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

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} A_k \cos(k\omega_0 t + \phi_k)$$

Donde $A_k$ es la magnitud del coeficiente, o sea la **amplitud** de esa armónica, y
$\phi_k$ es su ángulo, o sea la **fase**.

### El atajo que vale oro en el parcial

Escuchá esto con atención, porque te ahorra toda la discusión de fases.

Si los coeficientes te salen **reales** —y salen reales siempre que la señal sea par— la
fase solo puede valer dos cosas: cero si el coeficiente es positivo, y pi si es negativo.
Nada más.

Y como el coseno de algo más pi es menos el coseno, podés meter el signo adentro y escribir
directamente:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} a_k \cos(k\omega_0 t)$$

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

Separando la exponencial con Euler, la parte real y la parte imaginaria del coeficiente son:

$$\operatorname{Re}\{a_k\} = \frac{1}{T}\int_0^T x\cos(k\omega_0 t)\,dt, \qquad \operatorname{Im}\{a_k\} = -\frac{1}{T}\int_0^T x\sin(k\omega_0 t)\,dt$$

El libro imprime la segunda **sin el menos**. Y ese menos no es opcional: sale del
exponente negativo de la ecuación de análisis.

El resultado es que en la misma página quedan dos definiciones del coeficiente de seno con
signos opuestos, y una serie que lo resta y otra que lo suma.

| Por este camino… | el coeficiente de seno sale… | y la serie lo… |
|---|---|---|
| vía la fase, Ecuaciones 7.12 y 7.13 | $c_k = 2\operatorname{Im}\{a_k\}$ | **resta** |
| vía las integrales, Ecuación 7.14 | $c_k = \frac{2}{T}\int_0^T x\sin(k\omega_0 t)\,dt$ | **suma** |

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

Esta es la Ecuación 7.15, y es lo que te permite pasar de una forma a otra sin recalcular
nada:

$$b_k = 2\operatorname{Re}\{a_k\}, \qquad c_k = -2\operatorname{Im}\{a_k\}$$

$$a_k = \tfrac{1}{2}(b_k - jc_k), \qquad a_{-k} = \tfrac{1}{2}(b_k + jc_k)$$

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

$$c_k = \frac{2}{T}\left[\int_0^{T/2} \sin(k\omega_0 t)\,dt - \int_{T/2}^{T} \sin(k\omega_0 t)\,dt\right]$$

La primitiva del seno es menos coseno. Y acá aparece un detalle que conviene tener
anotado: cuando evaluás en la mitad del período, el argumento se simplifica a $k\pi$,
porque la frecuencia fundamental por T sobre dos da exactamente pi.

$$\int_0^{T/2}\sin(k\omega_0 t)\,dt = \frac{1 - \cos(k\pi)}{k\omega_0}$$

El segundo tramo da lo mismo pero con el signo cambiado, así que al **restarlo** los dos se
refuerzan en vez de cancelarse. Eso duplica el resultado.

**Paso tres: juntar y simplificar.**

$$c_k = \frac{4\left[1-(-1)^k\right]}{T k \omega_0} = \frac{2\left[1-(-1)^k\right]}{\pi k}$$

Usé dos cosas: que el coseno de $k\pi$ es menos uno elevado a $k$, y que el período por la
frecuencia fundamental da dos pi.

**Paso cuatro: separar pares de impares.** Mirá el corchete. Si $k$ es par, menos uno
elevado a $k$ da uno, y el corchete da cero. Si $k$ es impar, da menos uno, y el corchete
vale dos.

$$c_k = \begin{cases} \dfrac{4}{\pi k} & k \text{ impar} \\[2mm] 0 & k \text{ par} \end{cases}$$

O sea que **las armónicas pares no existen** en esta señal. Solo la fundamental, la
tercera, la quinta, la séptima.

**Paso cinco: escribir la serie.**

$$x(t) = \frac{4}{\pi}\left[\sin(\omega_0 t) + \frac{1}{3}\sin(3\omega_0 t) + \frac{1}{5}\sin(5\omega_0 t) + \frac{1}{7}\sin(7\omega_0 t) + \cdots\right]$$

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

$$x(T/4) = \frac{4}{\pi}\left[1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots\right] = \frac{4}{\pi}\cdot\frac{\pi}{4} = 1$$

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

Después de esto, escuchá `ejemplo-7-6-explicado.md`, que resuelve entero el ejemplo de la
señal cuadrada par con la errata del libro incluida.
