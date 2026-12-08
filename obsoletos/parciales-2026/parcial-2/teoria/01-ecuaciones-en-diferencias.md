# Punto 1 — Ecuaciones en diferencias y secuencias

[TOC]

> **Cubre:** secciones 5.1, 5.2 y 5.3 del libro de Mata Hernández (pp. 171–179).
> **Para qué sirve:** es la base de notación del capítulo 5 entero. Sin esto, los puntos
> 2 (convolución) y 3 (entrada cero / estado cero) cuestan el doble.

## Lo primero: el diccionario TC → TD

Todo el capítulo 5 es el capítulo 3 **traducido a discreto**. Si ya rendiste el Parcial 1,
no estás aprendiendo conceptos nuevos: estás aprendiendo a escribirlos de otra forma.

| Tiempo continuo (cap. 3) | Tiempo discreto (cap. 5) | Qué cambia |
|---|---|---|
| $t$, variable real | $n$, variable **entera** | $n$ cuenta muestras, no segundos |
| $x(t)$, $y(t)$ | $x[n]$, $y[n]$ | **corchetes**, no paréntesis |
| ecuación **diferencial** | ecuación **en diferencias** | derivadas → términos retrasados |
| $\delta(t)$ | $\delta[n]$ | de distribución a número |
| $u(t)$ | $u[n]$ | igual, pero con escalones |
| $\int$ convolución | $\sum$ convolución | integral → sumatoria |
| modos $e^{st}$ | modos $z^n$ | **la variable es $z$, no $s$** |
| estable: $\mathrm{Re}(s) < 0$ | estable: $\lvert z \rvert < 1$ | **semiplano → círculo** |

> **Los corchetes no son decoración.** $x[n]$ solo existe para $n$ entero. Preguntar
> cuánto vale $x[1.5]$ no tiene sentido. Escribir $x(n)$ con paréntesis en el parcial es
> el error más barato que podés cometer y el más fácil de evitar.

## Qué es una ecuación en diferencias

Una ecuación que relaciona la salida $y[n]$ con **la entrada** y con **sus propios valores
anteriores**:

$$y[n] = (1+i)\,y[n-1] + x[n]$$

Ese es el Ejemplo 5.3 del libro: una cuenta de ahorro, donde $y[n]$ es el capital al final
del mes $n$, $i$ la tasa de interés y $x[n]$ el depósito del mes. Que la salida dependa de
**ella misma** es lo que hace que el sistema sea **dinámico**: tiene memoria.

### Recursiva vs no recursiva

El libro abre con un modelo de la utilidad promedio de los últimos 100 días:

$$y[n] = \frac{1}{100}\sum_{m=0}^{99} x[n-m] \qquad \text{Ec. (5.1)}$$

**No es recursiva**: la salida depende solo de la entrada. Funciona, pero es ineficiente —
recalcula 100 términos cada vez. Reescrita de forma **recursiva**:

$$y[n] = y[n-1] + \frac{1}{100}\left\{x[n] - x[n-100]\right\} \qquad \text{Ec. (5.2)}$$

Ahora cada paso cuesta una suma y una resta: aprovecha lo ya calculado. **Las dos
ecuaciones describen el mismo sistema.**

| | Recursiva | No recursiva |
|---|---|---|
| La salida depende de | entrada **y salidas anteriores** | solo de la entrada |
| Otro nombre | IIR (respuesta infinita) | FIR (respuesta finita) |
| Necesita condiciones iniciales | **sí** | no |

### El orden

**El orden es la diferencia entre el índice más alto y el más bajo de $y$.**

| Ecuación | Orden |
|---|---|
| $y[n] = (1+i)y[n-1] + x[n]$ | $n - (n-1) = $ **1** |
| $v[n+2] - 3v[n+1] + v[n] = 0$ | $(n+2) - n = $ **2** |

Y el orden dice **cuántas condiciones iniciales hacen falta**: una de primer orden necesita
un dato, una de segundo orden necesita dos. Igual que en las diferenciales.

> **Un detalle del Ejemplo 5.1 que conviene tener visto.** Es un circuito en escalera de
> $N$ secciones, y aplicando Kirchhoff al nodo $(n+1)$ sale $v[n+2] - 3v[n+1] + v[n] = 0$.
> Lo llamativo: **acá $n$ no es tiempo, es una posición** (el número de nodo). Y los datos
> no son "condiciones iniciales" sino **condiciones de frontera**: $v[0] = V_0$ en un
> extremo y $v[N+1] = 0$ en el otro. Si el parcial trae un ejercicio de este tipo, no
> busques el "instante cero".

## El método recursivo: la forma más rápida de resolver

Esto es lo más importante de la sección 5.2 para el parcial. **Una ecuación en diferencias
se puede resolver con aritmética de primaria**: se despeja $y[n]$ y se va evaluando.

### Ejemplo resuelto

Resolver $y[n] - 0{,}5\,y[n-1] = x[n]$ con $y[-1] = 4$ y $x[n] = u[n]$.

**Paso 1 — despejar la salida actual.**

$$y[n] = 0{,}5\,y[n-1] + x[n]$$

**Paso 2 — anotar los datos.** La condición inicial es $y[-1] = 4$. La entrada es el
escalón, así que $x[n] = 1$ para todo $n \geq 0$.

**Paso 3 — iterar.** Cada valor nuevo usa el anterior:

$$y[0] = 0{,}5\,y[-1] + x[0] = 0{,}5(4) + 1 = 3$$
$$y[1] = 0{,}5\,y[0] + x[1] = 0{,}5(3) + 1 = 2{,}5$$
$$y[2] = 0{,}5\,y[1] + x[2] = 0{,}5(2{,}5) + 1 = 2{,}25$$
$$y[3] = 0{,}5(2{,}25) + 1 = 2{,}125$$
$$y[4] = 0{,}5(2{,}125) + 1 = 2{,}0625$$

```grafico
tipo: lineas
titulo: Respuesta recursiva, converge a 2
unidad: y[n]

n, y[n], Valor final
-1, 4, 2
0, 3, 2
1, 2.5, 2
2, 2.25, 2
3, 2.125, 2
4, 2.0625, 2
5, 2.03125, 2
6, 2.015625, 2
```

**Paso 4 — el chequeo.** En régimen permanente la salida se estabiliza, así que
$y[n] = y[n-1] = y_\infty$:

$$y_\infty = 0{,}5\,y_\infty + 1 \;\Longrightarrow\; 0{,}5\,y_\infty = 1 \;\Longrightarrow\; y_\infty = 2$$

Y los valores van cayendo hacia 2. **Cierra.** Este chequeo es gratis y detecta errores de
cuenta al instante: hacelo siempre.

> **Lo que el método recursivo te da y lo que no.** Te da los primeros valores
> numéricos, rápido y sin margen de error. **No te da la fórmula cerrada** de $y[n]$ para
> todo $n$: eso es el punto 3 (sección 5.5), con la ecuación característica. Si el
> enunciado dice *"determine los primeros cuatro valores"* o *"bosqueje la salida"*, usá
> recursión. Si dice *"determine $y[n]$"*, quiere la fórmula.

## Las tres señales que hay que saber de memoria

### El impulso unitario $\delta[n]$

$$\delta[n] = \begin{cases} 1 & n = 0 \\ 0 & n \neq 0 \end{cases} \qquad\qquad \delta[n-m] = \begin{cases} 1 & n = m \\ 0 & n \neq m \end{cases}$$

Es la **delta de Kronecker**. Una sola muestra que vale 1, en $n=0$, y cero en todo el
resto. $\delta[n-3]$ es esa misma muestra corrida a $n=3$.

> ### ⚠️ $\delta[n]$ y $\delta(t)$ NO son la misma cosa
>
> Es la pregunta conceptual más probable de todo el capítulo 5.
>
> | | $\delta(t)$ continua | $\delta[n]$ discreta |
> |---|---|---|
> | Qué es | una **distribución** | una **secuencia** común |
> | ¿Cuánto vale en el origen? | **no tiene valor puntual** (se suele decir "infinito") | vale **1**, sin vueltas |
> | Cómo se define | por su integral: $\int \delta(t)\,dt = 1$ | muestra a muestra |
> | Unidades | $1/\text{tiempo}$ | adimensional |
>
> O sea: la discreta es **mucho más simple** que la continua. $\delta(t)$ necesita teoría
> de distribuciones; $\delta[n]$ es "un 1 y el resto ceros". Si en el parcial preguntan la
> diferencia, esto es la respuesta.

### El escalón unitario $u[n]$

$$u[n] = \begin{cases} 1 & n \geq 0 \\ 0 & n < 0 \end{cases} \qquad\qquad u[n-m] = \begin{cases} 1 & n \geq m \\ 0 & n < m \end{cases}$$

Ojo con el $\geq$: **$u[0] = 1$**, el escalón ya vale 1 en el origen.

### Las dos relaciones entre ellos

Son la versión discreta de "la delta es la derivada del escalón" y "el escalón es la
integral de la delta":

$$u[n] = \sum_{m=0}^{\infty} \delta[n-m] \qquad \text{Ec. (5.10): el escalón es una suma de deltas}$$

$$\delta[n] = u[n] - u[n-1] \qquad \text{Ec. (5.11): la delta es una diferencia de escalones}$$

La Ec. (5.11) es la más útil de las dos en ejercicios: **derivar en discreto es restar el
valor anterior.**

### La rampa $r[n]$

$$r[n] = \begin{cases} n & n \geq 0 \\ 0 & n < 0 \end{cases} \qquad\qquad r[n] = n\,u[n]$$

## La propiedad de muestreo: el corazón del capítulo

**Cualquier secuencia se puede escribir como una suma de impulsos desplazados**, cada uno
pesado por el valor de la señal en ese punto:

$$x[n] = \sum_{m=-\infty}^{\infty} x[m]\,\delta[n-m] \qquad \text{Ec. (5.12)}$$

Desarrollada, se entiende sola:

$$x[n] = \cdots + x[-1]\delta[n+1] + x[0]\delta[n] + x[1]\delta[n-1] + x[2]\delta[n-2] + \cdots$$

Cada $\delta[n-m]$ "enciende" un único instante, y lo multiplica por el valor que la señal
tiene ahí. Es como descomponer la señal en sus muestras y volver a armarla.

> **Por qué importa tanto.** De la Ec. (5.12) sale, en tres renglones, **toda la suma de
> convolución** del punto 2. El libro lo hace así en la sección 5.4: mete la Ec. (5.12)
> dentro del operador $H\{\cdot\}$, usa linealidad para sacar la sumatoria afuera, y lo
> que queda es $y_{zs}[n] = \sum x[m]\,h[n-m]$. **Si entendés esta ecuación, el punto 2 ya
> está medio hecho.**

### Escribir una secuencia en deltas

Dada la secuencia $x[n] = \{2,\,-1,\,0,\,3\}$ para $n = 0, 1, 2, 3$:

$$x[n] = 2\delta[n] - \delta[n-1] + 3\delta[n-3]$$

El término de $n=2$ no se escribe porque vale cero. **El coeficiente es el valor y el
desplazamiento es la posición.** Nada más que eso.

### Escribir un pulso en escalones

Un pulso que vale 1 desde $n=0$ hasta $n=4$ **inclusive**:

$$p[n] = u[n] - u[n-5]$$

> **El error clásico está en ese 5.** Uno escribe $u[n] - u[n-4]$ pensando "llega hasta
> 4", y queda un pulso que termina en $n=3$. La regla: **el escalón que resta arranca en
> la primera muestra que ya NO forma parte del pulso.** Verificá siempre evaluando los dos
> bordes:
>
> - $n=4$: $u[4] - u[-1] = 1 - 0 = 1$ ✓ (adentro)
> - $n=5$: $u[5] - u[0] = 1 - 1 = 0$ ✓ (afuera)

## Errores típicos de esta sección

- **Escribir $x(n)$ con paréntesis** en vez de $x[n]$. Gratis y evitable.
- **Equivocar el índice del pulso** en escalones: $u[n] - u[n-N]$ dura $N$ muestras, de
  $0$ a $N-1$.
- **Decir que $\delta[n]$ "vale infinito" en el origen.** Eso es la continua. La discreta
  vale 1.
- **Olvidar que $u[0] = 1$.** El escalón discreto ya está prendido en el origen.
- **Usar menos condiciones iniciales que el orden** de la ecuación.
- **Dar la respuesta recursiva cuando piden la fórmula cerrada** (o al revés). Leé qué
  pide el enunciado.
- Confundir el **orden** con la cantidad de términos: $y[n] - y[n-2] = x[n]$ es de orden
  **2**, aunque tenga dos términos de $y$ nada más.

## Autoevaluación

Hacelos antes de mirar las respuestas.

1. ¿De qué orden es $y[n+1] - 2y[n] + y[n-2] = x[n]$? ¿Cuántas condiciones iniciales
   necesita?
2. Escribí $x[n] = \{1,\,0,\,-2,\,4\}$ para $n = -1, 0, 1, 2$ como suma de deltas.
3. Escribí en escalones un pulso que valga 1 entre $n=2$ y $n=6$ inclusive.
4. Resolvé recursivamente $y[n] = 0{,}8\,y[n-1] + x[n]$ con $y[-1] = 0$ y $x[n] = \delta[n]$,
   para $n = 0, 1, 2, 3$. ¿Hacia dónde tiende?
5. En una frase: ¿por qué $\delta[n]$ es más simple que $\delta(t)$?

### Respuestas

1. **Orden 3.** El índice más alto es $n+1$, el más bajo es $n-2$:
   $(n+1) - (n-2) = 3$. Necesita **3** condiciones iniciales.

2. $x[n] = \delta[n+1] - 2\delta[n-1] + 4\delta[n-2]$.
   El término de $n=0$ no aparece porque $x[0] = 0$.

3. $p[n] = u[n-2] - u[n-7]$.
   Chequeo: en $n=6$, $u[4] - u[-1] = 1 - 0 = 1$ ✓; en $n=7$, $u[5] - u[0] = 1 - 1 = 0$ ✓.

4. Con entrada impulso, $x[0] = 1$ y $x[n] = 0$ para $n \geq 1$:
   $$y[0] = 0{,}8(0) + 1 = 1$$
   $$y[1] = 0{,}8(1) + 0 = 0{,}8$$
   $$y[2] = 0{,}8(0{,}8) = 0{,}64$$
   $$y[3] = 0{,}8(0{,}64) = 0{,}512$$
   **Tiende a cero**, porque después del impulso no hay más entrada y cada paso multiplica
   por $0{,}8 < 1$. De paso: esta salida **es la respuesta al impulso $h[n]$**, y se ve que
   vale $h[n] = (0{,}8)^n u[n]$. Ese es exactamente el tema del punto 2.

5. Porque $\delta[n]$ es una secuencia común que vale 1 en el origen, mientras que
   $\delta(t)$ no tiene valor puntual y solo se define por su integral.

## Lo que hay que llevarse

```mermaid
flowchart TD
    A["Ecuacion en diferencias"] --> B["Orden = indice mayor menos indice menor"]
    B --> C["Tantas condiciones iniciales como el orden"]
    A --> D["Despejar y[n] e iterar: metodo recursivo"]
    D --> E["Da valores numericos, NO la formula cerrada"]
    E --> F["La formula cerrada es el punto 3"]
    G["delta[n]: vale 1 en n=0"] --> H["Propiedad de muestreo, Ec. 5.12"]
    H --> I["De aca sale la convolucion del punto 2"]
```

- **$n$ es entero y va entre corchetes.**
- **El orden** manda cuántas condiciones iniciales hacen falta.
- **El método recursivo** resuelve valores numéricos con aritmética simple, y siempre se
  chequea con el valor de régimen.
- **$\delta[n]$ vale 1** en el origen: es la diferencia con la continua.
- **La Ec. (5.12)** descompone cualquier señal en deltas, y es la puerta de entrada a la
  convolución.
