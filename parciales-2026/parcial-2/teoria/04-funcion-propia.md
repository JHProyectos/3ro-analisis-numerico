# Punto 4 — Función propia y valor propio

Secciones 7.1 y 7.2 de Mata Hernández (pp. 257–265 del libro, 264–272 del PDF).
Es **práctica**, y es **el ejercicio más barato de todo el parcial** si se
entiende bien: conecta Laplace (que ya rendiste en el Parcial 1) con Fourier.

[TOC]

## Si tenés quince minutos

Esto resuelve el ejercicio entero:

1. Una exponencial compleja $e^{j\omega_0 t}$ es **función propia** de todo
   sistema LIT: entra y sale **la misma exponencial**, multiplicada por un número
   complejo.
2. Ese número es el **valor propio**: $H(s)\big|_{s=j\omega_0}$, o sea **la
   función de transferencia de Laplace evaluada en la frecuencia de la
   entrada**. Nada nuevo que calcular: es la $H(s)$ del Parcial 1.
3. La receta, para una entrada sinusoidal:

$$x(t) = A\cos(\omega_0 t + \varphi) \ \Longrightarrow\
y(t) = A\,\lvert H(j\omega_0)\rvert\,\cos\!\big(\omega_0 t + \varphi + \angle H(j\omega_0)\big)$$

   **La magnitud multiplica, la fase se suma.** El libro lo dice textual al
   cerrar el Ejemplo 7.5.
4. Para varias armónicas, se hace lo mismo con cada una y se suma — Ec. (7.5).
5. Acá **no hay `u(t)`**: es respuesta **permanente**, válida para todo $t$.

---

## 1. De dónde sale: la respuesta permanente

El capítulo arranca recordando que $y(t) = y_{zi}(t) + y_{zs}(t)$ y que, **si el
sistema es estable**, $y_{zi}(t) \to 0$ cuando $t \to \infty$. Así que a la larga
sólo queda la parte de estado cero.

Con entrada $x(t) = e^{j\omega_0 t}u(t)$ y $h(t)$ causal y absolutamente
integrable, la convolución da:

$$y_{zs}(t) = \int_0^{t} h(\tau)\,e^{j\omega_0(t-\tau)}\,d\tau
= \int_0^{\infty} h(\tau)e^{j\omega_0(t-\tau)}d\tau - \int_t^{\infty} h(\tau)e^{j\omega_0(t-\tau)}d\tau$$

El **segundo término tiende a cero** conforme $t$ crece, porque $h$ es
absolutamente integrable. Lo que queda es la **respuesta permanente**, Ec. (7.1):

$$y_p(t) = e^{j\omega_0 t}\int_0^{\infty} h(\tau)\,e^{-j\omega_0\tau}\,d\tau$$

> **Mirá la forma de esa ecuación.** La integral **no depende de $t$**: es un
> número (complejo) que depende sólo de $\omega_0$. Así que la salida es
> literalmente *"la entrada por una constante"*. Ahí está todo el punto 4.

### Dos consecuencias de notación

- **La entrada y la salida no llevan `u(t)`.** El libro lo advierte: como se
  trabaja con la respuesta permanente, $x(t)$ e $y(t)$ no se multiplican por el
  escalón. Es lo opuesto al capítulo 3 y al capítulo 5, donde el $u(t)$ marcaba
  el dominio de validez.
- **Se omite el subíndice $p$.** De acá en más $y(t)$ *significa* $y_p(t)$.

**La estabilidad es la hipótesis que sostiene todo el capítulo.** Si el sistema
fuera inestable, $y_{zi}$ no se iría y no existiría "la respuesta permanente".

---

## 2. Función propia y valor propio — Ecs. (7.2) y (7.3)

> **Definición del libro.** Las exponenciales complejas $e^{j\omega_0 t}$ son
> **funciones propias** de los sistemas LIT, porque al aplicarlas la respuesta
> permanente es **la misma entrada multiplicada por una constante compleja**. A
> esa constante se le llama **valor propio** del sistema.

Ec. (7.2):

$$x(t) = e^{j\omega_0 t} \ \Longrightarrow\ y(t) = H(s)\big|_{s=j\omega_0}\,e^{j\omega_0 t}$$

Ec. (7.3), el valor propio:

$$H(s)\big|_{s=j\omega_0} = \int_0^{\infty} h(\tau)\,e^{-j\omega_0\tau}\,d\tau$$

Con $\omega_0 = 2\pi/T$.

### El vocabulario, en una tabla

| Término | Qué es | Dónde lo viste antes |
|---|---|---|
| **Función propia** | la señal que atraviesa el sistema sin cambiar de forma: $e^{j\omega_0 t}$ | — |
| **Valor propio** | el número complejo por el que queda multiplicada: $H(j\omega_0)$ | es la $H(s)$ del Parcial 1, evaluada en $j\omega_0$ |
| **Función de transferencia** | $H(s)$, la transformada de $h(t)$ | capítulo 4 |
| **Respuesta en frecuencia** | $H(j\omega)$ como función de $\omega$ | lo mismo, sobre el eje imaginario |

> **Es el mismo vocabulario del álgebra lineal.** Un autovector de una matriz es
> el vector que la matriz no rota, sólo escala: $A\mathbf{v} = \lambda\mathbf{v}$.
> Acá el sistema es el operador, $e^{j\omega_0 t}$ es el autovector y
> $H(j\omega_0)$ es el autovalor. Por eso la Ec. (7.2) tiene exactamente esa
> forma.

### Por qué la exponencial compleja y no el seno

Un seno **no** es función propia: si entra $\sin(\omega_0 t)$, sale una
combinación de seno y coseno, no el mismo seno escalado. La exponencial compleja
sí, y por eso es la base de todo el capítulo. El truco es **pasar el seno o el
coseno a exponenciales** (Euler), procesar cada una, y volver.

---

## 3. Las dos formas de conseguir el valor propio

```mermaid
flowchart TD
    A["Te dan el sistema"] --> B{"Como te lo dan?"}
    B -->|"h(t)"| C["Transformar: H(s) = integral de h con e^(−st)"]
    B -->|"ecuacion diferencial"| D["Meter y = H(s)·e^(st) y sus derivadas"]
    C --> E["Evaluar en s = j·omega_0"]
    D --> E
    E --> F["Valor propio: magnitud y fase"]
```

### Camino A — desde `h(t)`, por Laplace

Es la Ec. (7.3), pero el libro aclara que **conviene transformar primero y
evaluar después**: se obtiene $H(s)$ con Laplace unilateral y recién ahí se pone
$s = j\omega_0$. Más corto que integrar con el $\omega_0$ adentro.

### Camino B — desde la ecuación diferencial

Es el camino del Ejemplo 7.5, y el más rápido cuando te dan la EDO. Se supone
$y(t) = H(s)e^{st}$ y se derivan:

$$y(t) = H(s)e^{st}, \qquad \frac{dy}{dt} = H(s)\,s\,e^{st}, \qquad \frac{d^2y}{dt^2} = H(s)\,s^2 e^{st}$$

Se sustituye en la ecuación, sale $e^{st}$ de factor común y se despeja $H(s)$.

> **Es lo mismo que Laplace con CI nulas, pero sin transformar.** Cada derivada
> de $y$ aporta una potencia de $s$ y cada derivada de $x$ también. En la
> práctica: **reemplazá $d^k/dt^k$ por $s^k$ en los dos lados y despejá**. Si en
> el Parcial 1 sacabas $H(s) = Y(s)/X(s)$ con CI nulas, es exactamente eso.

---

## 4. Magnitud y fase: la receta operativa

Escribí el valor propio en forma polar:

$$H(j\omega_0) = \lvert H(j\omega_0)\rvert\; e^{\,j\angle H(j\omega_0)}$$

Y entonces, para una entrada sinusoidal real:

$$\boxed{\;x(t) = A\cos(\omega_0 t + \varphi) \ \Longrightarrow\
y(t) = A\,\lvert H(j\omega_0)\rvert\,\cos\!\big(\omega_0 t + \varphi + \angle H(j\omega_0)\big)\;}$$

| Lo que hace el sistema | Lo decide |
|---|---|
| Escalar la amplitud | $\lvert H(j\omega_0)\rvert$ — **multiplica** |
| Correr la fase | $\angle H(j\omega_0)$ — **se suma** |
| Cambiar la frecuencia | **nada: la frecuencia no cambia** |

**La frecuencia de salida es la misma que la de entrada.** Eso es lo que
significa "función propia", y es lo que un sistema no lineal no cumpliría.

### Cómo sacar magnitud y fase sin equivocarse

Si $H(j\omega_0) = \dfrac{N}{D}$ con $N$ y $D$ complejos:

$$\lvert H\rvert = \frac{\lvert N\rvert}{\lvert D\rvert}, \qquad \angle H = \angle N - \angle D$$

Para $D = a + jb$: $\lvert D\rvert = \sqrt{a^2+b^2}$ y
$\angle D = \arctan(b/a)$ **mirando el cuadrante**. Si $N$ es un real positivo
(el caso habitual), $\angle N = 0$ y queda $\angle H = -\angle D$: **el ángulo
del denominador, cambiado de signo**. De ahí salen las fases negativas de casi
todos los ejercicios.

### Por qué los dos términos conjugados se recombinan en un coseno real

Si $h(t)$ es real, entonces $H(-j\omega_0) = \overline{H(j\omega_0)}$: misma
magnitud, fase opuesta. Entonces el par $k = \pm 1$ de la entrada
$\tfrac{A}{2}e^{j\varphi}e^{j\omega_0 t} + \tfrac{A}{2}e^{-j\varphi}e^{-j\omega_0 t}$
sale como dos términos conjugados, y la suma de un complejo con su conjugado es
real. Por eso siempre cierra en un coseno, y por eso **no hace falta llevar las
dos ramas**: basta la de $k=+1$ y escribir el coseno al final.

---

## 5. De una exponencial a una señal periódica

Como $e^{j\omega_0 t}$ es función propia, una señal periódica se puede escribir
como **superposición de exponenciales armónicamente relacionadas** — Ec. (7.4),
la **serie exponencial**:

$$x(t) = \sum_{k=-\infty}^{\infty} a_k\,e^{jk\omega_0 t}
= \dots + a_{-2}e^{-j2\omega_0 t} + a_{-1}e^{-j\omega_0 t} + a_0 + a_1 e^{j\omega_0 t} + a_2 e^{j2\omega_0 t} + \dots$$

Y la respuesta permanente, Ec. (7.5):

$$y(t) = \sum_{k=-\infty}^{\infty} a_k\,H(s_k)\,e^{jk\omega_0 t}, \qquad H(s_k) = H(s)\big|_{s=jk\omega_0}$$

> **Lo importante: el valor propio se evalúa en cada armónica por separado.**
> $H(j\omega_0)$ para la fundamental, $H(j2\omega_0)$ para la segunda, y así. No
> es un solo número: **es uno por armónica**, y en general distintos. Ahí está
> todo el sentido de "filtrar".

Con $a_k = A_k e^{j\theta_k}$, la Ec. (7.6):

$$y(t) = \sum_k A_k\,H(s_k)\,e^{\,j(k\omega_0 t + \theta_k)}$$

A los $a_k$ el libro los llama **coeficientes espectrales** o coeficientes de la
serie exponencial de Fourier. **Cómo calcularlos es el punto 5** (la ecuación de
análisis, Ec. 7.9). Acá todavía se leen "a ojo", pasando senos y cosenos a
exponenciales.

### Leer los `a_k` a ojo (Ejemplos 7.2 y 7.3)

Las identidades que hacen falta:

$$\cos\theta = \frac{e^{j\theta} + e^{-j\theta}}{2}, \qquad
\sin\theta = \frac{e^{j\theta} - e^{-j\theta}}{2j}$$

**El subíndice $k$ es el múltiplo de la frecuencia fundamental**, dice el libro.
Si $\omega_0$ es la fundamental, el término en $e^{j2\omega_0 t}$ es $a_2$.

| Señal | Coeficientes |
|---|---|
| $\cos(\omega_1 t)$ | $a_1 = a_{-1} = \tfrac{1}{2}$ |
| $\cos(\omega_1 t) + \sin(2\omega_1 t)$ | $a_{\pm 1} = \tfrac{1}{2}$; $a_2 = \tfrac{1}{2j}$, $a_{-2} = -\tfrac{1}{2j}$ |
| $2 + \cos(\omega_1 t + \tfrac{\pi}{4}) + 3\sin(2\omega_1 t) + 3\cos(2\omega_1 t)$ | $a_0 = 2$; $a_{\pm 1} = \tfrac{1}{2}e^{\pm j\pi/4}$; $a_2 = \tfrac{3}{2} + \tfrac{3}{2j}$ |

> **Dos detalles de los Ejemplos 7.2 y 7.3.**
>
> El coseno da coeficientes **iguales** ($a_k = a_{-k}$); el seno los da
> **opuestos** ($a_{-k} = -a_k$), por el $2j$ del denominador. El libro escribe
> en el 7.2b *"$a_{-2} = a_2 = 1/j2$"* pero del desarrollo de arriba se ve que el
> término en $e^{-j2\omega_1 t}$ lleva signo menos: son **opuestos**.
>
> La fase del coseno se mete como factor: $\cos(\omega_1 t + \tfrac{\pi}{4})$ da
> $a_1 = \tfrac{1}{2}e^{j\pi/4}$. La fase viaja en el coeficiente.
>
> Y $a_0$ es **el valor medio** de la señal, el término constante. En el 7.3,
> $a_0 = 2$.

---

## 6. Los ejemplos, resueltos

### Ejemplo 7.1 — el valor propio desde `h(t)`

> $h(t) = e^{-2t}u(t)$, $x(t) = e^{j(2/3)t}$. Hallar el valor propio.

**Por la Ec. (7.3):**

$$H(s)\big|_{s=j\omega_0} = \int_0^{\infty} e^{-2\tau}e^{-j(2/3)\tau}\,d\tau = \frac{1}{2 + j\tfrac{2}{3}}$$

**Por Laplace** (lo que recomienda el libro):

$$H(s) = \int_0^{\infty} e^{-2\tau}e^{-s\tau}d\tau = \frac{1}{s+2}
\quad\Longrightarrow\quad H(s)\big|_{s=j2/3} = \frac{1}{2 + j\tfrac{2}{3}}$$

**Lo mismo, en tres renglones menos.** Ésa es la moraleja del ejemplo.

En polar:

$$\lvert H\rvert = \frac{1}{\sqrt{2^2 + \left(\tfrac{2}{3}\right)^2}} = \frac{1}{\sqrt{\tfrac{40}{9}}} = \frac{3}{2\sqrt{10}} \approx 0{,}474$$

$$\angle H = -\arctan\!\left(\frac{2/3}{2}\right) = -\arctan\!\left(\tfrac{1}{3}\right) \approx -0{,}322\ \text{rad} \approx -18{,}4^\circ$$

### Ejemplo 7.4 — la respuesta, desde el valor propio

> Mismo sistema, escrito como $\dfrac{dy}{dt} + 2y(t) = x(t)$, con
> $x(t) = e^{j(2/3)t}$.

Como hay **una sola exponencial** ($k=1$, $a_1 = 1$), la Ec. (7.5) da directo:

$$y(t) = H(j\tfrac{2}{3})\,e^{j(2/3)t} = \frac{3}{2\sqrt{10}}\;e^{\,j\left(\tfrac{2}{3}t - \arctan\frac{1}{3}\right)}$$

> *"La respuesta del sistema sigue siendo la misma señal de entrada alterada en
> su magnitud y fase por el valor propio"*, cierra el libro. Es la frase que
> conviene tener citada.

### Ejemplo 7.5 — el caso completo, de segundo orden

> $\dfrac{d^2y}{dt^2} + 2\dfrac{dy}{dt} + 5y(t) = 5x(t)$, con
> $x(t) = \cos\!\left(\sqrt{3}\,t + \tfrac{\pi}{8}\right)$.

**Paso 1 — $H(s)$ metiendo $e^{st}$ en la EDO** (camino B):

$$H(s)s^2 e^{st} + 2H(s)s\,e^{st} + 5H(s)e^{st} = 5e^{st}$$
$$H(s)\,(s^2 + 2s + 5) = 5 \ \Longrightarrow\ H(s) = \frac{5}{s^2+2s+5}$$

**Paso 2 — pasar a $j\omega$:**

$$H(j\omega) = \frac{5}{(j\omega)^2 + 2j\omega + 5} = \frac{5}{(5-\omega^2) + j2\omega}$$

**Paso 3 — evaluar en $\omega_0 = \sqrt{3}$:**

$$H(j\sqrt{3}) = \frac{5}{(5-3) + j2\sqrt{3}} = \frac{5}{2 + j2\sqrt{3}}$$

$$\lvert 2 + j2\sqrt{3}\rvert = \sqrt{4 + 12} = 4, \qquad
\angle(2 + j2\sqrt{3}) = \arctan\!\left(\frac{2\sqrt{3}}{2}\right) = \arctan\sqrt{3} = \frac{\pi}{3}$$

$$\boxed{\,H(j\sqrt{3}) = \tfrac{5}{4}\,e^{-j\pi/3}\,}$$

**Paso 4 — la receta.** La entrada tiene $A=1$, $\varphi = \pi/8$,
$\omega_0 = \sqrt{3}$:

$$y(t) = 1 \cdot \frac{5}{4}\cos\!\left(\sqrt{3}\,t + \frac{\pi}{8} - \frac{\pi}{3}\right)$$

$$\frac{\pi}{8} - \frac{\pi}{3} = \frac{3\pi - 8\pi}{24} = -\frac{5\pi}{24}$$

$$\boxed{\,y(t) = \frac{5}{4}\cos\!\left(\sqrt{3}\,t - \frac{5\pi}{24}\right)\,}$$

**Vía larga (la del libro), para comparar.** Con $a_{\pm1} = \tfrac{1}{2}e^{\pm j\pi/8}$:

$$y(t) = \tfrac{1}{2}e^{-j\pi/8}\cdot\tfrac{5}{4}e^{\,j\pi/3}e^{-j\sqrt{3}t}
+ \tfrac{1}{2}e^{\,j\pi/8}\cdot\tfrac{5}{4}e^{-j\pi/3}e^{\,j\sqrt{3}t}$$

Los dos términos son conjugados, y su suma es $2\operatorname{Re}\{\cdot\}$, o
sea el mismo coseno. **Mismo resultado, el doble de renglones.**

> **El libro mismo recomienda la vía corta:** *"la respuesta $y(t)$ se puede
> obtener de manera directa multiplicando y sumando la magnitud y el ángulo,
> respectivamente, del valor propio con la entrada del sistema."* Usala, y dejá
> la vía larga por si piden "justificar".

### Chequeos del Ejemplo 7.5

- **Ganancia de continua:** $H(0) = 5/5 = 1$. A frecuencia cero el sistema no
  atenúa. En $\omega = \sqrt{3}$ amplifica a $1{,}25$: tiene un pico. Coherente
  con polos complejos poco amortiguados ($s^2+2s+5$ tiene polos en $-1 \pm j2$).
- **Estabilidad:** polos en $-1 \pm j2$, con $\operatorname{Re} < 0$ ⟹ estable.
  **Sin eso no habría respuesta permanente** y el ejercicio no tendría sentido.
- **La frecuencia no cambió:** entró $\sqrt{3}$, salió $\sqrt{3}$ ✓.
- **La fase se atrasó** ($-5\pi/24 < \pi/8$): un sistema físico atrasa. Si te da
  un adelanto, revisá el signo del ángulo del denominador.

---

## 7. El puente con el Parcial 1

Este punto es, literalmente, el Parcial 1 reusado:

| Lo que ya sabés (Parcial 1) | Cómo se usa acá |
|---|---|
| $H(s) = \mathcal{L}\{h(t)\}$ | es la misma $H(s)$; sólo se evalúa en $s = j\omega_0$ |
| $Y(s) = H(s)X(s)$ con CI nulas | es el estado cero; acá nos quedamos con su parte permanente |
| Polos y estabilidad | la estabilidad es la hipótesis que hace existir la permanente |
| Transitoria / permanente (sección 3.4) | acá se trabaja **sólo** con la permanente |
| Números complejos en polar | es toda la cuenta del valor propio |

> **El ejercicio tipo de los parciales viejos.** `Guia_Analisis_Numerico_Parciales.md`
> registra un ejercicio con $x(t) = e^{j\sqrt{3}t}$ cuyo resultado era
> $\lvert H\rvert = 2$ y $\angle H = -\pi/3$. Es **el mismo denominador** del
> Ejemplo 7.5: cualquier $H(s) = K/(s^2+2s+5)$ evaluada en $s = j\sqrt{3}$ da
> ángulo $-\pi/3$ y magnitud $K/4$. Con $K = 8$ sale exactamente
> $\lvert H\rvert = 2$. O sea que **la cátedra ya tomó este ejercicio**, con el
> mismo sistema y otro numerador.

---

## 8. Errores típicos

- **Evaluar en $\omega_0$ en vez de en $j\omega_0$.** Es $s = j\omega_0$: hay que
  poner la $j$. Con $H(s)=5/(s^2+2s+5)$ y $\omega_0=\sqrt3$, poner $s=\sqrt3$ da
  $5/(3+2\sqrt3+5)$, que no tiene nada que ver.
- **Olvidar que $(j\omega)^2 = -\omega^2$.** De ahí sale el $(5-\omega^2)$ del
  Ejemplo 7.5. Si te queda $(5+\omega^2)$, perdiste el signo.
- **Sumar la magnitud y multiplicar la fase.** Es al revés: **magnitud
  multiplica, fase suma**.
- **Poner `u(t)` en el resultado.** Acá no va: la permanente vale para todo $t$.
  Es justo al revés que en los capítulos 3 y 5.
- **Usar un solo valor propio para varias armónicas.** Cada $k$ tiene el suyo,
  $H(jk\omega_0)$.
- **Confundir $a_k$ con $A_k$.** $a_k$ es el coeficiente complejo; $A_k = |a_k|$
  es su magnitud, y $\theta_k$ su fase.
- **Errar el cuadrante del arcotangente.** Si el denominador tiene parte real
  negativa, $\arctan(b/a)$ de la calculadora te da el ángulo equivocado en
  $\pi$.
- **Dar $a_{-k} = a_k$ cuando la señal viene de un seno.** Ahí son **opuestos**.
- **Aplicar todo esto a un sistema inestable.** No hay respuesta permanente si
  $y_{zi}$ no se va.

---

## 9. Autoevaluación

**1.** ¿Qué quiere decir que $e^{j\omega_0 t}$ sea función propia de un sistema
LIT, y qué es el valor propio?

**2.** $h(t) = 3e^{-4t}u(t)$ y $x(t) = \cos(3t)$. Hallar $y(t)$.

**3.** $\dfrac{dy}{dt} + 5y = 10x$, con $x(t) = 4\cos(5t - \tfrac{\pi}{6})$.
Hallar la respuesta permanente.

**4.** ¿Por qué el seno no es función propia y la exponencial compleja sí?

**5.** Un sistema tiene $H(j\omega) = \dfrac{1}{1+j\omega}$. Si la entrada es
$x(t) = 2 + \cos(t)$, ¿cuánto vale la salida permanente? (Ojo con el término
constante.)

**6.** ¿Qué hipótesis sobre el sistema hace falta para que exista la respuesta
permanente, y en qué parte de la deducción de la Ec. (7.1) se usa?

---

### Respuestas

**1.** Que al aplicarla, la respuesta permanente es **la misma exponencial
multiplicada por una constante compleja**: no cambia de forma ni de frecuencia,
sólo de amplitud y fase. El valor propio es esa constante,
$H(s)\big|_{s=j\omega_0}$, o sea la función de transferencia evaluada en la
frecuencia de la entrada (Ecs. 7.2 y 7.3).

**2.** $H(s) = \dfrac{3}{s+4}$, así que $H(j3) = \dfrac{3}{4+j3}$.

$$\lvert H\rvert = \frac{3}{\sqrt{16+9}} = \frac{3}{5} = 0{,}6, \qquad
\angle H = -\arctan\!\left(\tfrac{3}{4}\right) \approx -0{,}6435\ \text{rad}$$

$$y(t) = 0{,}6\,\cos\!\big(3t - 0{,}6435\big)$$

Chequeo: $H(0) = 3/4$, y en $\omega=3$ bajó a $0{,}6$ — un pasabajos atenúa más a
frecuencia más alta ✓. Y el $4{-}3{-}5$ es el triángulo pitagórico, por eso da
redondo.

**3.** Reemplazando $d/dt \to s$: $H(s)(s+5) = 10$, o sea
$H(s) = \dfrac{10}{s+5}$. En $\omega_0 = 5$:

$$H(j5) = \frac{10}{5+j5}, \qquad \lvert H\rvert = \frac{10}{\sqrt{50}} = \sqrt{2} \approx 1{,}414,
\qquad \angle H = -\arctan(1) = -\frac{\pi}{4}$$

$$y(t) = 4\sqrt{2}\,\cos\!\left(5t - \frac{\pi}{6} - \frac{\pi}{4}\right)
= 4\sqrt{2}\,\cos\!\left(5t - \frac{5\pi}{12}\right)$$

($-\pi/6 - \pi/4 = (-2\pi - 3\pi)/12 = -5\pi/12$.) Notar que **la amplitud 4 de
la entrada se multiplica** por $|H|$: queda $4\sqrt2 \approx 5{,}66$.

**4.** Porque $\dfrac{d}{dt}e^{j\omega_0 t} = j\omega_0\,e^{j\omega_0 t}$: la
derivada devuelve **la misma función** por una constante. En cambio
$\dfrac{d}{dt}\sin(\omega_0 t) = \omega_0\cos(\omega_0 t)$, que es **otra
función**. Como un sistema LIT es una combinación de derivadas, la exponencial
sale escalada y el seno sale mezclado con el coseno.

**5.** Son dos armónicas y **cada una lleva su propio valor propio**:

- **El término constante** es $\omega = 0$: $H(j0) = \dfrac{1}{1+0} = 1$. Así que
  el 2 pasa tal cual. *(Éste es el que se suele olvidar: la constante también
  atraviesa el sistema, multiplicada por $H(0)$.)*
- **El coseno** tiene $\omega = 1$: $H(j1) = \dfrac{1}{1+j}$, con
  $\lvert H\rvert = 1/\sqrt{2}$ y $\angle H = -\pi/4$.

$$y(t) = 2 + \frac{1}{\sqrt{2}}\cos\!\left(t - \frac{\pi}{4}\right)$$

**6.** Hace falta que el sistema sea **estable**, o sea que $h(t)$ sea
absolutamente integrable. Se usa en dos lugares: para que $y_{zi}(t) \to 0$ (y
sólo quede el estado cero), y para que el segundo término de la descomposición
de $y_{zs}$,

$$\int_t^{\infty} h(\tau)e^{j\omega_0(t-\tau)}d\tau,$$

tienda a cero cuando $t \to \infty$ — que es el paso exacto que deja la Ec. (7.1).
