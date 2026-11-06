# Ejemplo 7.6 explicado — serie de Fourier de la señal cuadrada

[TOC]

## Por qué este ejemplo importa

Está en las pp. 271–273 del libro de Mata Hernández (278–280 del PDF) y es **el ejemplo
más importante de la sección 7.3** para el Parcial 2, por tres razones:

1. Es el molde de *"calculá los coeficientes de Fourier de esta señal periódica"*, que es
   el ejercicio más probable del parcial.
2. Resuelve aparte el caso $k=0$, que es donde todo el mundo se traba.
3. Es **el único lugar del libro donde se aplica la Ec. (7.11)**, una de las dos que el
   profe marcó.

Y tiene una **errata en un renglón**, así que conviene rehacerlo a mano en vez de
copiarlo.

## El enunciado

Señal cuadrada $x(t)$ de período $T$ y ancho de pulso $2T_1$, centrada en el origen:

$$x(t) = \begin{cases} 1 & -T_1 < t < T_1 \\ 0 & \text{en el resto del período} \end{cases}$$

Se pide: (a) los coeficientes $a_k$ en términos de $T$ y $T_1$; (b) los coeficientes con
$T=4$ y $T_1=1$ hasta $k=\pm 10$; (c) la expresión de $x(t)$ en cosenos.

> **El truco de arranque:** el período se puede tomar de $0$ a $T$, pero conviene tomarlo
> de $-T/2$ a $T/2$. Así el pulso queda **centrado** y los límites de integración salen
> simétricos, $-T_1$ a $T_1$. Esto es lo que después hace que los $a_k$ salgan reales.

## Inciso (a) — los coeficientes

### Paso 1: el caso $k=0$, aparte

La ecuación de análisis, Ec. (7.9), con $k=0$ deja la exponencial en 1:

$$a_0 = \frac{1}{T}\int_{-T_1}^{T_1} 1\,dt = \frac{2T_1}{T}$$

Es el **valor promedio** de la señal: el área del pulso dividida por el período. Esto sale
mirando el dibujo, sin integrar.

### Paso 2: la integral para $k \neq 0$

$$a_k = \frac{1}{T}\int_{-T_1}^{T_1} 1\cdot e^{-jk\omega_0 t}\,dt$$

La primitiva de una exponencial es ella misma dividida por lo que multiplica a la $t$:

$$\int e^{\alpha t}\,dt = \frac{e^{\alpha t}}{\alpha}$$

Acá $\alpha = -jk\omega_0$ — **todo eso junto**, con la $j$ y el signo menos incluidos:

$$\int e^{-jk\omega_0 t}\,dt = \frac{e^{-jk\omega_0 t}}{-jk\omega_0} = -\,\frac{e^{-jk\omega_0 t}}{jk\omega_0}$$

El signo menos que queda adelante sale de dar vuelta el $-jk\omega_0$ del denominador. Así
que:

$$a_k = -\frac{1}{T}\cdot\frac{e^{-jk\omega_0 t}}{jk\omega_0}\Bigg|_{-T_1}^{T_1}$$

> ### ⚠️ Acá está la errata del libro
>
> El libro imprime este renglón con el denominador $k\omega_0 T$, y tiene **dos errores**:
>
> | Lo que imprime | Lo que va | Qué pasó |
> |---|---|---|
> | $k\omega_0 T$ | $jk\omega_0$ | **falta la $j$** y **sobra una $T$** |
>
> La $T$ sobra porque ya está afuera, en el $\frac{1}{T}$. En ese renglón aparecería dos
> veces.
>
> **El renglón siguiente ya lo escribe bien**, con $jk\omega_0$. O sea que es un error de
> transcripción de un solo renglón, no del razonamiento, y el resultado final es
> correcto. Lo más probable es que se haya copiado el denominador $k\omega_0T$ del
> resultado final hacia el paso intermedio.

### Paso 3: evaluar los límites

Arriba menos abajo. En $t=T_1$ queda $e^{-jk\omega_0 T_1}$; en $t=-T_1$, el doble signo
menos da $e^{+jk\omega_0 T_1}$:

$$a_k = -\frac{1}{T}\left(\frac{e^{-jk\omega_0 T_1} - e^{jk\omega_0 T_1}}{jk\omega_0}\right)$$

### Paso 4: de dónde sale el 2

**Este es el paso que el libro se saltea**, y es el que explica por qué de golpe aparece
un 2 que antes no estaba.

Las dos formas de Euler:

$$e^{j\theta} = \cos\theta + j\sin\theta \qquad\qquad e^{-j\theta} = \cos\theta - j\sin\theta$$

Si las **restás**, los cosenos se cancelan y los senos **se suman**:

$$e^{j\theta} - e^{-j\theta} = \underbrace{(\cos\theta - \cos\theta)}_{0} + \underbrace{(j\sin\theta + j\sin\theta)}_{2j\sin\theta} = 2j\sin\theta$$

Ahí está el 2, y es literalmente **dos senos sumados**. No es un factor que caiga del
cielo: restar las dos exponenciales duplica la parte imaginaria y mata la parte real.

En nuestro paréntesis el orden está invertido (primero el de exponente negativo), así que
hay que dar vuelta el signo. Con $\theta = k\omega_0 T_1$:

$$e^{-j\theta} - e^{j\theta} = -\left(e^{j\theta} - e^{-j\theta}\right) = -2j\sin\theta$$

### Paso 5: reemplazar y simplificar

$$a_k = -\frac{1}{T}\cdot\frac{-2j\sin(k\omega_0T_1)}{jk\omega_0}$$

Pasan dos cancelaciones:

- los **dos signos menos** se cancelan entre sí;
- la **$j$** se cancela arriba con abajo.

$$\boxed{\;a_k = \frac{2}{k\omega_0 T}\,\sin(k\omega_0 T_1)\;}$$

> **Que la $j$ se cancele no es casualidad.** La señal es **real y par**, y la Tabla 7.1
> (p. 270) dice que en ese caso los $a_k$ tienen que salir **reales y pares**. Si al
> resolver un ejercicio así te queda una $j$ suelta en el resultado, es señal de que hay
> un error: volvé sobre los pasos.

Y fijate de dónde salió la $T$ del denominador final: **del $\frac{1}{T}$ de afuera**, no
de la integración. Esa es la pista que delata la errata del paso 2.

### La forma con sinc: las dos fórmulas en una

La fórmula de arriba **no sirve para $k=0$**: da $\frac{0}{0}$. Por eso el libro calcula
$a_0$ aparte. Pero si multiplicás y dividís por $T_1$:

$$a_k = \frac{2T_1}{T}\cdot\frac{\sin(k\omega_0 T_1)}{k\omega_0 T_1}$$

Ahora se ve que la envolvente del espectro es una **sinc**. Y como $\operatorname{sinc}(0) = 1$,
el límite cuando $k \to 0$ da exactamente $\frac{2T_1}{T}$, que es el $a_0$ que habíamos
calculado por separado. **Los dos casos quedan en una sola fórmula.**

El libro no lo escribe así, pero es la forma en que vas a encontrarlo en cualquier otro
texto, y es la que hace evidente por qué el espectro de un pulso tiene esa forma de lóbulos
que decaen.

## Inciso (b) — con $T=4$ y $T_1=1$

Primero la frecuencia fundamental:

$$\omega_0 = \frac{2\pi}{T} = \frac{2\pi}{4} = \frac{\pi}{2}$$

El valor medio:

$$a_0 = \frac{2T_1}{T} = \frac{2}{4} = \frac{1}{2}$$

Y el resto, reemplazando en la fórmula del inciso (a):

$$a_k = \frac{2}{k\cdot\frac{\pi}{2}\cdot 4}\sin\!\left(k\cdot\frac{\pi}{2}\cdot 1\right) = \frac{2}{2\pi k}\sin\!\left(\frac{k\pi}{2}\right) = \frac{1}{k\pi}\sin\!\left(\frac{k\pi}{2}\right)$$

> **Esta es la verificación de que el resultado del inciso (a) está bien**, errata y todo:
> es la misma fórmula que el libro usa después para sacar los valores numéricos.

Evaluando, y usando que $\sin(k\pi/2)$ vale $1, 0, -1, 0, 1, \ldots$ para
$k = 1, 2, 3, 4, 5, \ldots$:

| $k$ | $\sin(k\pi/2)$ | $a_k$ |
|---|---|---|
| 0 | — | $1/2$ |
| $\pm 1$ | $1$ | $1/\pi$ |
| $\pm 2$ | $0$ | $0$ |
| $\pm 3$ | $-1$ | $-1/3\pi$ |
| $\pm 4$ | $0$ | $0$ |
| $\pm 5$ | $1$ | $1/5\pi$ |
| $\pm 7$ | $-1$ | $-1/7\pi$ |
| $\pm 9$ | $1$ | $1/9\pi$ |

**Todas las armónicas pares se anulan** y las impares van alternando el signo, decayendo
como $1/k$. Que $a_k = a_{-k}$ confirma otra vez que la señal es real y par.

```grafico
tipo: barras
titulo: Espectro de la senal cuadrada (T=4, T1=1)
unidad: ak

k, Coeficiente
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

## Inciso (c) — la señal en cosenos, con la Ec. (7.11)

Acá se usa la ecuación que el profe marcó:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} A_k \cos(k\omega_0 t + \phi_k)$$

Como los $a_k$ salieron **reales**, la fase es trivial: $\phi_k = 0$ cuando $a_k > 0$ y
$\phi_k = \pi$ cuando $a_k < 0$. Y como $\cos(\theta + \pi) = -\cos\theta$, se puede
escribir directo con el signo de $a_k$ adentro:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} a_k \cos(k\omega_0 t)$$

Reemplazando los valores de la tabla, con $\omega_0 = \pi/2$:

$$x(t) = \frac{1}{2} + \frac{2}{\pi}\cos\!\left(\frac{\pi}{2}t\right) - \frac{2}{3\pi}\cos\!\left(\frac{3\pi}{2}t\right) + \frac{2}{5\pi}\cos\!\left(\frac{5\pi}{2}t\right) - \frac{2}{7\pi}\cos\!\left(\frac{7\pi}{2}t\right) + \frac{2}{9\pi}\cos\!\left(\frac{9\pi}{2}t\right) + \cdots$$

## El chequeo final

Igual que en Señales se evalúa en $t=0$ contra la condición inicial, acá se evalúa la
serie en un punto donde sabemos cuánto vale la señal. En $t=0$ estamos adentro del pulso,
así que tiene que dar $x(0) = 1$. Todos los cosenos valen 1:

$$x(0) = \frac{1}{2} + \frac{2}{\pi}\left(1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \frac{1}{9} - \cdots\right)$$

El paréntesis es la **serie de Leibniz**, que converge a $\pi/4$:

$$x(0) = \frac{1}{2} + \frac{2}{\pi}\cdot\frac{\pi}{4} = \frac{1}{2} + \frac{1}{2} = 1 \quad ✓$$

Cierra. La serie reconstruye la señal.

## Resumen de lo que hay que llevarse

```mermaid
flowchart TD
    A["Senal periodica x(t)"] --> B["Centrar el periodo en el origen"]
    B --> C["k=0 aparte: a0 es el valor promedio"]
    B --> D["k distinto de 0: integrar la exponencial"]
    D --> E["Evaluar limites: queda una resta de exponenciales"]
    E --> F["Euler: restar suma los dos senos. AHI SALE EL 2"]
    F --> G["Cancelar la j y los dos signos menos"]
    G --> H["ak sale real, porque la senal es real y par"]
    C --> I["Verificar evaluando en t=0"]
    H --> I
```

- **El 2 sale de Euler**, de que restar las dos exponenciales suma los dos senos.
- **La $j$ se tiene que cancelar** si la señal es real y par. Es un control de errores
  gratis.
- **$k=0$ va aparte**, o se usa la forma con sinc que cubre los dos casos.
- **El renglón de la primitiva del libro está mal** (falta la $j$, sobra una $T$). El
  resto está bien.
- **Verificar siempre evaluando la serie en un punto** donde se conozca el valor de la
  señal.
