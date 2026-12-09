# Simulacro 4 — Resolución

> No abrir hasta haber resuelto `simulacro-4.md`.

Puntaje sugerido: 25 puntos cada ejercicio. Aprobás con 60.

[TOC]

---

## 1) Respuesta al impulso de tres sistemas

**El método en los tres casos:** reemplazar $x[n]$ por $\delta[n]$ y recursar desde el
**reposo inicial** ($y[n]=0$ para $n<0$). Eso *es* la definición de $h[n]$.

**Ojo con las letras.** $h[n]$ no es otra cosa que la salida $y[n]$ cuando la entrada es
el impulso. Así que al calcularla, en la ecuación **toda $x$ pasa a ser $\delta$ y toda
$y$ pasa a ser $h$**: lo que se recursa es $h[n-1]$, el renglón anterior de la misma
tabla. Escribí la ecuación ya reemplazada antes de armar la tabla.

### a) $y[n] = 3x[n] + x[n-1] - 2x[n-4]$

**No recursivo (FIR):** la salida no depende de salidas anteriores, así que no hay que
recursar nada. Los coeficientes de la entrada **son** la respuesta al impulso:

$$\boxed{\,h[n] = 3\,\delta[n] + \delta[n-1] - 2\,\delta[n-4]\,}$$

$$h[n] = \{\,3,\ 1,\ 0,\ 0,\ -2\,\} \quad \text{para } n = 0,1,2,3,4$$

Longitud finita: 5 muestras, igual al retardo máximo (4) más uno. Un sistema FIR es
**siempre estable**, porque $\sum\lvert h[n]\rvert$ es una suma finita.

### b) $y[n] - 0{,}25\,y[n-1] = x[n] - 2x[n-1]$

Se despeja la salida actual:

$$y[n] = 0{,}25\,y[n-1] + x[n] - 2x[n-1]$$

Con el impulso de entrada:

$$h[n] = 0{,}25\,h[n-1] + \delta[n] - 2\,\delta[n-1]$$

| $n$ | $0{,}25\,h[n-1]$ | $\delta[n]$ | $-2\delta[n-1]$ | $h[n]$ |
|---|---|---|---|---|
| 0 | $0$ | $1$ | $0$ | $\mathbf{1}$ |
| 1 | $0{,}25(1)=0{,}25$ | $0$ | $-2$ | $\mathbf{-1{,}75}$ |
| 2 | $0{,}25(-1{,}75)$ | $0$ | $0$ | $\mathbf{-0{,}4375}$ |
| 3 | $0{,}25(-0{,}4375)$ | $0$ | $0$ | $\mathbf{-0{,}109375}$ |

Desde $n=2$ el sistema evoluciona solo con su modo natural. La ecuación característica,
pasando a adelantos ($y[n+1] - 0{,}25y[n] = x[n+1] - 2x[n]$), es

$$z - 0{,}25 = 0 \ \Longrightarrow\ z = 0{,}25$$

---

**La ecuación característica general, para tenerla a mano.** Con la ecuación escrita en
adelantos, $a_N\,y[n+N] + \cdots + a_1\,y[n+1] + a_0\,y[n] = (\text{lado de la } x)$:

$$a_N z^N + \cdots + a_2 z^2 + a_1 z + a_0 = 0$$

- **El subíndice de cada $a$ es el exponente de la $z$:** el coeficiente de $y[n+2]$ va
  con $z^2$, el de $y[n+1]$ con $z$, el de $y[n]$ solo.
- **Los coeficientes son los del sistema**, no unos: con $y[n+2]+3y[n+1]+2y[n]$ queda
  $z^2+3z+2=0$.
- **El lado de la $x$ no se usa:** la característica describe al sistema sin entrada.
- **Primer orden:** $a_1 z + a_0 = 0$. **Segundo orden:** $a_2 z^2 + a_1 z + a_0 = 0$.
- **Estabilidad:** si todas las raíces tienen $\lvert z\rvert < 1$, la cola se apaga y el
  sistema es estable.

**De dónde sale la ecuación característica, explicado despacio**

En el libro (Mata Hernández, cap. 5, Ecs. 5.28 a 5.30) y en el hablado 03 (sección 2, "La
ecuación característica", fórmula 3.3) solo dice *"se supone que la respuesta tiene la
forma $z^n$"*, sin decir **por qué**. Este es el porqué.

**Qué quiere decir "evoluciona solo".** Desde $n=2$ las dos deltas valen cero
($\delta[n]$ solo vale 1 en $n=0$ y $\delta[n-1]$ solo en $n=1$), así que la ecuación queda
$h[n] = 0{,}25\,h[n-1]$: ya no entra nada de afuera, cada valor es el anterior por
$0{,}25$. Ese "multiplicarse por $0{,}25$ en cada paso" es el **modo natural**: la forma
propia de moverse del sistema, que no depende de la entrada. Como el eco que se apaga.

**De dónde sale el $0{,}25$ y qué es "pasar a adelantos".** El $0{,}25$ no sale de
ninguna cuenta: **ya está en el enunciado**, es el número que multiplica a $y[n-1]$ en
$y[n] - \mathbf{0{,}25}\,y[n-1] = x[n] - 2x[n-1]$. Los adelantos y la característica
solo lo copian a otro lugar. Mecánicamente:

*Paso a — tirar el lado de la $x$.* La característica describe al sistema sin entrada:
$y[n] - 0{,}25\,y[n-1] = 0$.

*Paso b — pasar a adelantos = sumarle 1 a cada índice*, adentro de cada corchete:

| Lo que estaba | le sumo 1 | y queda |
|---|---|---|
| $y[n]$ | $n+1$ | $y[n+1]$ |
| $y[n-1]$ | $n-1+1$ | $y[n]$ |

$$y[n+1] - 0{,}25\,y[n] = 0$$

**Es la misma ecuación.** Vale para todo $n$, y correr todos los índices a la vez no
cambia la relación. En el instante 5: la original con $n=5$ da
$y[5] - 0{,}25\,y[4] = 0$, y la de adelantos con $n=4$ da
$y[5] - 0{,}25\,y[4] = 0$: **la misma cuenta**, solo cambió el nombre del instante.
Se corre para que el índice más atrasado quede en $y[n]$, sin nada restado.

*Paso c — cambiar cada $y$ por una potencia de $z$.* Lo que le sumás a $n$ adentro del
corchete es el exponente: $y[n+1] \to z^1 = z$, $y[n] \to z^0 = 1$. **Los coeficientes
se quedan donde estaban:**

$$1 \cdot \underbrace{y[n+1]}_{\to\, z} - 0{,}25 \cdot \underbrace{y[n]}_{\to\, 1} = 0 \ \Longrightarrow\ z - 0{,}25 = 0 \ \Longrightarrow\ z = 0{,}25$$

**Por qué tiene sentido que sea justo ese número.** Despejando la original sin entrada,
$y[n] = 0{,}25\,y[n-1]$: "cada valor es $0{,}25$ veces el anterior". El coeficiente del
enunciado **es** el factor por el que se multiplica la salida en cada paso; la
característica es la forma de leerlo, y en 2º orden, donde no se ve a ojo, la única.

**La receta es siempre igual.** Simulacro 5b, $y[n] - y[n-1] + 0{,}24\,y[n-2] = x[n]$:
sin entrada, $y[n] - y[n-1] + 0{,}24\,y[n-2] = 0$; el más atrasado es $n-2$, así que se
le suma **2** a todos: $y[n+2] - y[n+1] + 0{,}24\,y[n] = 0$; y cambiando por potencias,
$z^2 - z + 0{,}24 = 0$. Los coeficientes $1$, $-1$, $0{,}24$ son los del enunciado, en
el mismo orden.

**Atajo para la hoja**, sin pasar por adelantos: $y[n]$ va con la potencia más alta de
$z$ (el orden), y cada atraso le baja uno. O sea, **copiás los coeficientes de la $y$
en orden y les ponés potencias de $z$ bajando hasta cero**:

| Ecuación (lado de la $y$) | Característica |
|---|---|
| $y[n] - 0{,}25\,y[n-1]$ | $z - 0{,}25$ |
| $y[n] - y[n-1] + 0{,}24\,y[n-2]$ | $z^2 - z + 0{,}24$ |

Pasar a adelantos es solo la justificación formal de por qué el atajo está bien.

**Paso 0 — qué significa $z^n$.** Es $z$ multiplicado por sí mismo $n$ veces. Con
$z=0{,}25$:

| $n$ | $z^n$ | cuenta |
|---|---|---|
| 0 | $1$ | cualquier número a la cero da 1 |
| 1 | $0{,}25$ | $0{,}25$ |
| 2 | $0{,}0625$ | $0{,}25 \cdot 0{,}25$ |
| 3 | $0{,}015625$ | $0{,}25 \cdot 0{,}25 \cdot 0{,}25$ |

La propiedad clave: **para pasar de un renglón al siguiente multiplicás por $z$**, o sea
$z^n = z \cdot z^{n-1}$. Una sucesión $z^n$ es justamente "cada valor es $z$ veces el
anterior".

**Paso 1 — por qué se "supone" $z^n$.** La ecuación $h[n] = 0{,}25\,h[n-1]$ dice
literalmente "cada valor es $0{,}25$ veces el anterior", y las sucesiones que cumplen eso
son las potencias $0{,}25^n$ (o un múltiplo). No es una suposición caprichosa: es
reconocer el patrón. El método lo generaliza: *"no sé cuál es ese número, lo llamo $z$ y
que la ecuación me diga cuánto vale"*.

**Paso 2 — preguntarle a la ecuación.** Sin entrada queda $y[n] - 0{,}25\,y[n-1] = 0$.
Probás $y[n] = z^n$; entonces $y[n-1]$ es la misma fórmula con $n-1$, o sea $z^{n-1}$:

$$z^n - 0{,}25\,z^{n-1} = 0$$

**Paso 3 — la "división", que es lo que se ve raro.** Con $z^n = z \cdot z^{n-1}$:

$$z \cdot z^{n-1} - 0{,}25 \cdot z^{n-1} = 0 \ \Longrightarrow\ z^{n-1}\,(z - 0{,}25) = 0$$

Un producto da cero solo si algún factor es cero. $z^{n-1}$ no puede ser cero para todo
$n$ (daría la solución "todo cero", que no sirve), así que:

$$z - 0{,}25 = 0 \ \Longrightarrow\ z = 0{,}25$$

"Dividir por $z^{n-1}$" es esto mismo dicho corto: sacar factor común y descartar ese
factor.

**Paso 4 — comprobar que la ecuación eligió bien.** Con $z=0{,}25$ y $n=3$:
$y[3] = 0{,}015625$ y $0{,}25 \cdot y[2] = 0{,}25 \cdot 0{,}0625 = 0{,}015625$ ✓. Con un
número cualquiera, por ejemplo $z = 0{,}5$: $y[3] = 0{,}125$ pero
$0{,}25 \cdot y[2] = 0{,}25 \cdot 0{,}25 = 0{,}0625$ ✗. La característica encuentra **el
único número que funciona** sin probar a ciegas.

**Paso 5 — para qué sirve, si acá el $0{,}25$ se veía a simple vista.** En primer orden
no hace falta. Paga en **segundo orden**, como el simulacro 5b:
$y[n] - y[n-1] + 0{,}24\,y[n-2] = 0$. Su $h[n]$ da $1,\ 1,\ 0{,}76,\ 0{,}52,\ 0{,}3376\dots$
y **no** hay un factor fijo ($\times 1$, $\times 0{,}76$, $\times 0{,}684$…). Mismo
procedimiento, sacando factor común el más chico, $z^{n-2}$:

$$z^n - z^{n-1} + 0{,}24\,z^{n-2} = 0 \ \Longrightarrow\ z^{n-2}\,(z^2 - z + 0{,}24) = 0$$

$$z^2 - z + 0{,}24 = 0 \ \Longrightarrow\ z = 0{,}6 \ \text{ o } \ z = 0{,}4$$

Dos números que funcionan, y la respuesta es una mezcla de los dos:
$h[n] = 3(0{,}6)^n - 2(0{,}4)^n$. En $n=2$: $3(0{,}36) - 2(0{,}16) = 1{,}08 - 0{,}32 =
0{,}76$ ✓. Debajo de la tabla había dos potencias superpuestas, cosa que la tabla sola
nunca muestra.

**En una frase:** si el sistema sin entrada multiplica por un número fijo en cada paso,
la respuesta es una potencia $z^n$; reemplazar $z^n$ y sacar factor común es la manera
de averiguar ese número. En el Parcial 1 era lo mismo con $e^{st}$.

---

**Volviendo al ejercicio.** La cola arranca en $h[1] = -1{,}75$ y se multiplica por $0{,}25$ en cada paso:

$$\boxed{\,h[n] = \delta[n] - 1{,}75\,(0{,}25)^{\,n-1}u[n-1]\,}$$

**Forma compacta equivalente.** Como $-1{,}75(0{,}25)^{n-1} = -7(0{,}25)^n$, se puede
escribir $h[n] = 8\delta[n] - 7(0{,}25)^n u[n]$. Control: en $n=0$ da $8-7=1$ ✓, en
$n=1$ da $-7(0{,}25) = -1{,}75$ ✓.

**Verificación por el método del libro** (Ecs. 5.34, 5.35, 5.41). Con adelantos: $N=1$,
$a_1=1$, $a_0=-0{,}25$, $b_1=1$, $b_0=-2$.

- Ec. (5.35): $y_{zi}[0] = 1/a_1 = 1$, y como $y_{zi}[n]=D(0{,}25)^n$, sale $D=1$.
- Ec. (5.34): $h_f[n] = (0{,}25)^{n-1}u[n-1]$.
- Ec. (5.41): $h[n] = b_0h_f[n] + b_1h_f[n+1] = -2(0{,}25)^{n-1}u[n-1] + (0{,}25)^nu[n]$.

En $n=0$: $0+1=1$ ✓. En $n=1$: $-2 + 0{,}25 = -1{,}75$ ✓. En $n=2$:
$-0{,}5 + 0{,}0625 = -0{,}4375$ ✓ **Coincide.**

Estable: $\lvert 0{,}25\rvert < 1$.

### c) $y[n] + 0{,}2\,y[n-1] = 5x[n] + x[n-1]$

$$y[n] = -0{,}2\,y[n-1] + 5x[n] + x[n-1]$$

$$h[n] = -0{,}2\,h[n-1] + 5\,\delta[n] + \delta[n-1]$$

| $n$ | $-0{,}2\,h[n-1]$ | $5\delta[n]$ | $\delta[n-1]$ | $h[n]$ |
|---|---|---|---|---|
| 0 | $0$ | $5$ | $0$ | $\mathbf{5}$ |
| 1 | $-0{,}2(5)=-1$ | $0$ | $1$ | $\mathbf{0}$ |
| 2 | $-0{,}2(0)=0$ | $0$ | $0$ | $\mathbf{0}$ |

**Se corta en $n=1$.** El modo natural aporta $-1$ y el término $\delta[n-1]$ aporta $+1$: se
cancelan exactamente.

$$\boxed{\,h[n] = 5\,\delta[n]\,}$$

**Verificación directa.** ¿Cumple $y[n] = 5x[n]$ la ecuación?

$$5x[n] + 0{,}2\cdot 5x[n-1] = 5x[n] + x[n-1] \ \checkmark$$

Es idénticamente igual. El sistema, pese a estar escrito como recursivo de primer orden,
es **un amplificador de ganancia 5 sin memoria**: hay cancelación completa entre su polo
y su cero.

> **Cómo detectarlo de un vistazo:** los coeficientes del lado izquierdo son
> $1,\ 0{,}2$ y los del derecho $5,\ 1$. La razón es $5$ en los dos casos, o sea que un
> lado es múltiplo exacto del otro. Cuando eso pasa, $h[n] = K\delta[n]$ con $K$ igual a
> esa razón.

---

## 2) Respuesta a una exponencial compleja

$$h(t) = 3e^{-2t}u(t), \qquad x(t) = 2e^{\,j2t}$$

### Paso 1 — Función de transferencia

$$H(s) = \int_0^{\infty} 3e^{-2\tau}e^{-s\tau}d\tau = 3\left[\frac{e^{-(s+2)\tau}}{-(s+2)}\right]_0^{\infty} = \frac{3}{s+2}$$

$$\boxed{\,H(s) = \frac{3}{s+2}\,}$$

Polo en $s=-2$, parte real negativa ⟹ **estable**, existe respuesta permanente.

### Paso 2 — Valor propio en $\omega_0 = 2$

$$H(j2) = \frac{3}{j2+2} = \frac{3}{2+j2}$$

$$\lvert 2+j2\rvert = \sqrt{4+4} = 2\sqrt{2} \approx 2{,}8284, \qquad \angle(2+j2) = \arctan\frac{2}{2} = \frac{\pi}{4}$$

El denominador está en el **primer cuadrante**, así que el arcotangente sale directo.

$$\lvert H(j2)\rvert = \frac{3}{2\sqrt2} = \frac{3\sqrt2}{4} \approx 1{,}0607, \qquad \angle H(j2) = -\frac{\pi}{4} = -45^\circ$$

$$\boxed{\,H(j2) = \frac{3\sqrt2}{4}e^{-j\pi/4} \approx 1{,}0607\,e^{-j45^\circ}\,}$$

### Paso 3 — Respuesta

Por la propiedad de función propia, la exponencial compleja sale igual, multiplicada por
el valor propio; el factor 2 de la entrada pasa de largo por linealidad:

$$y(t) = 2\,H(j2)\,e^{j2t} = 2\cdot\frac{3\sqrt2}{4}e^{-j\pi/4}e^{j2t}$$

$$\boxed{\,y(t) = \frac{3\sqrt2}{2}\,e^{\,j(2t - \pi/4)} \approx 2{,}1213\,e^{\,j(2t - 45^\circ)}\,}$$

### En la forma pedida

$$y(t) = \underbrace{1{,}0607}_{\text{amplificación}}\times\underbrace{2e^{j2t}}_{x(t)}\ \text{, desfasada } -45^\circ$$

La salida es **la misma exponencial compleja** que entró, con la amplitud multiplicada
por $1{,}0607$ y la fase atrasada $45^\circ$. La forma de onda no cambia: eso es lo que
significa que $e^{j\omega t}$ sea función propia.

**Chequeo:** $H(0) = 3/2 = 1{,}5$, y $1{,}5/\sqrt2 = 1{,}0607$ ✓ — el factor $1/\sqrt2$
que corresponde a evaluar un polo simple exactamente en $\omega = \lvert\text{polo}\rvert$.

---

## 3) Serie de Fourier de una señal cuadrada

### a) Período y frecuencia angular

$$\boxed{\,T = 2\pi \ \text{s}, \qquad \omega_0 = \frac{2\pi}{T} = 1 \ \text{rad/s}\,}$$

### b) Los coeficientes $a_k$

**El valor medio, sin integrar:** la señal vale $+1$ la mitad del período y $-1$ la otra
mitad, así que

$$\boxed{a_0 = 0}$$

**Para $k \ne 0$**, partiendo la integral en los dos tramos:

$$a_k = \frac{1}{2\pi}\left[\int_0^{\pi} e^{-jkt}dt - \int_{\pi}^{2\pi} e^{-jkt}dt\right]$$

Primera integral:

$$\int_0^{\pi} e^{-jkt}dt = \left[\frac{e^{-jkt}}{-jk}\right]_0^{\pi} = \frac{e^{-jk\pi}-1}{-jk} = \frac{1 - (-1)^k}{jk}$$

usando $e^{-jk\pi} = (-1)^k$.

Segunda integral:

$$\int_{\pi}^{2\pi} e^{-jkt}dt = \frac{e^{-jk2\pi} - e^{-jk\pi}}{-jk} = \frac{1-(-1)^k}{-jk} = -\frac{1-(-1)^k}{jk}$$

Al restarlas, **se suman**:

$$a_k = \frac{1}{2\pi}\cdot\frac{2\big(1-(-1)^k\big)}{jk} = \frac{1-(-1)^k}{jk\pi}$$

Separando por paridad de $k$, y usando $1/j = -j$:

$$\boxed{\,a_k = \begin{cases}\dfrac{-2j}{k\pi}, & k \text{ impar}\\[8pt] 0, & k \text{ par (incluido } k=0)\end{cases}\,}$$

**Controles:**

- Son **imaginarios puros**, que es lo que la tabla de simetrías predice para una señal
  **real e impar** ✓ (y esta lo es: $x(-t) = -x(t)$).
- **Las armónicas pares son todas cero.** Eso pasa porque la señal tiene **simetría de
  media onda**: $x(t+T/2) = -x(t)$.
- Hermítica: $a_{-k} = \dfrac{-2j}{-k\pi} = \dfrac{2j}{k\pi} = \overline{a_k}$ ✓

**Control reconstruyendo.** Agrupando $k$ con $-k$:

$$a_ke^{jkt} + a_{-k}e^{-jkt} = \frac{-2j}{k\pi}\big(e^{jkt}-e^{-jkt}\big) = \frac{-2j}{k\pi}\cdot 2j\sin kt = \frac{4\sin kt}{k\pi}$$

$$x(t) = \frac{4}{\pi}\sum_{k \text{ impar}} \frac{\sin kt}{k}$$

que es la serie clásica de la onda cuadrada. En $t=\pi/2$:
$\frac{4}{\pi}\left(1 - \frac13 + \frac15 - \dots\right) = \frac{4}{\pi}\cdot\frac{\pi}{4} = 1$ ✓
(serie de Leibniz), y la señal ahí vale $1$ ✓

### c) Espectros de magnitud y fase

$$\lvert a_k\rvert = \frac{2}{\pi\lvert k\rvert} \ (k \text{ impar}), \qquad \lvert a_k\rvert = 0 \ (k \text{ par})$$

La fase, mirando en qué eje cae cada coeficiente:

- $k>0$ impar: $-2j/(k\pi)$ es **imaginario negativo** ⟹ $\theta_k = -\pi/2$.
- $k<0$ impar: $-2j/(k\pi)$ con $k$ negativo es **imaginario positivo** ⟹ $\theta_k = +\pi/2$.
- $k$ par: el coeficiente es cero, la fase **no está definida** (se deja en 0).

| $k$ | $-5$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $\lvert a_k\rvert$ | 0,127 | 0 | 0,212 | 0 | 0,637 | 0 | 0,637 | 0 | 0,212 | 0 | 0,127 |
| $\theta_k$ | $+\frac{\pi}{2}$ | — | $+\frac{\pi}{2}$ | — | $+\frac{\pi}{2}$ | — | $-\frac{\pi}{2}$ | — | $-\frac{\pi}{2}$ | — | $-\frac{\pi}{2}$ |

```grafico
tipo: barras
titulo: Espectro de magnitud |a_k|

k, |a_k|
-5, 0.1273
-4, 0
-3, 0.2122
-2, 0
-1, 0.6366
0, 0
1, 0.6366
2, 0
3, 0.2122
4, 0
5, 0.1273
```

```grafico
tipo: barras
titulo: Espectro de fase (radianes)
unidad: rad

k, fase
-5, 1.5708
-4, 0
-3, 1.5708
-2, 0
-1, 1.5708
0, 0
1, -1.5708
2, 0
3, -1.5708
4, 0
5, -1.5708
```

**Lo que hay que nombrar al entregar el gráfico:**

1. **La magnitud es par**: $\lvert a_{-k}\rvert = \lvert a_k\rvert$.
2. **La fase es impar**: $\theta_{-k} = -\theta_k$.
3. Las dos juntas son la **simetría hermítica** $a_{-k} = \overline{a_k}$, que vale para
   toda señal **real**.
4. La magnitud decae como $1/\lvert k\rvert$, el decaimiento típico de una señal **con
   saltos**.

### d) Representación por cosenos hasta el quinto armónico

$$x(t) = a_0 + 2\sum_{k=1}^{5}\lvert a_k\rvert\cos(k\omega_0 t + \theta_k)$$

Con $a_0=0$, $\omega_0=1$, y sólo las armónicas impares (las pares tienen
$\lvert a_k\rvert=0$ y no aportan):

$$x(t) \approx 2\left[\frac{2}{\pi}\cos\!\left(t-\frac{\pi}{2}\right) + \frac{2}{3\pi}\cos\!\left(3t-\frac{\pi}{2}\right) + \frac{2}{5\pi}\cos\!\left(5t-\frac{\pi}{2}\right)\right]$$

$$\boxed{\,x(t) \approx \frac{4}{\pi}\cos\!\left(t-\frac{\pi}{2}\right) + \frac{4}{3\pi}\cos\!\left(3t-\frac{\pi}{2}\right) + \frac{4}{5\pi}\cos\!\left(5t-\frac{\pi}{2}\right)\,}$$

Numéricamente: $1{,}273\cos(t-\tfrac{\pi}{2}) + 0{,}424\cos(3t-\tfrac{\pi}{2}) + 0{,}255\cos(5t-\tfrac{\pi}{2})$.

**Control.** Con $\cos(\alpha - \pi/2) = \sin\alpha$:

$$x(t) \approx \frac{4}{\pi}\left[\sin t + \tfrac13\sin 3t + \tfrac15\sin 5t\right]$$

que es exactamente la serie del inciso b truncada en 5 ✓

En $t = \pi/2$: $\frac{4}{\pi}(1 - \tfrac13 + \tfrac15) = \frac{4}{\pi}(0{,}8667) = 1{,}1035$
contra el valor exacto $1$. El exceso del 10 % es el **fenómeno de Gibbs**: cerca de un
salto, las sumas parciales se pasan, y el exceso no desaparece agregando armónicas.

---

## 4) Teoría

### a) El método de Euler

**El problema que resuelve:** dada una EDO de primer orden con valor inicial,

$$\frac{dy}{dt} = f(t,y), \qquad y(t_0) = y_0$$

encontrar $y(t)$ avanzando de a pasos de tamaño $h$.

**En qué consiste:** usar la pendiente **al principio del intervalo** y suponer que se
mantiene constante en todo el paso. Es decir, reemplazar la curva por su **recta
tangente**:

$$\boxed{\,y_{i+1} = y_i + f(t_i, y_i)\,h\,}$$

Encaja en la forma general de todos los métodos de un paso,
$y_{i+1} = y_i + \phi h$, con $\phi$ = pendiente estimada; Euler es el caso más simple,
$\phi = f(t_i,y_i)$.

**Su principal limitación:** el error es de **primer orden**. Si la solución tiene
curvatura, la tangente se aparta cada vez más de la curva verdadera, y el error de
truncamiento local es proporcional a $h^2$ (global, a $h$). En la práctica eso significa
que **reducir el paso a la mitad reduce el error solo a la mitad**, así que para una
exactitud razonable hacen falta pasos muy chicos y por lo tanto muchísimas evaluaciones.
Por eso en la práctica se prefieren Heun o Runge-Kutta, que estiman mejor la pendiente a
cambio de más evaluaciones por paso.

### b) Sistemas mal condicionados

**Qué son:** aquellos en los que un **cambio pequeño en uno o más coeficientes provoca un
cambio grande en la solución**. (Los bien condicionados son los contrarios: cambio chico
adentro, cambio chico afuera.) Otra forma de decirlo: un rango amplio de resultados
satisface las ecuaciones **en forma aproximada**.

**Por qué importan:** como los errores de redondeo provocan justamente pequeños cambios
en los coeficientes, en un sistema mal condicionado esos cambios artificiales pueden
generar errores enormes en la solución.

**Relación con el determinante.** Escribiendo las dos ecuaciones en forma de rectas, las
pendientes son $-a_{11}/a_{12}$ y $-a_{21}/a_{22}$. Que sean casi iguales equivale a

$$a_{11}a_{22} - a_{12}a_{21} \approx 0$$

y eso es justamente el determinante. Entonces: **un sistema mal condicionado es aquel
cuyo determinante es cercano a cero.** Gráficamente, las dos rectas se cortan con un
ángulo tan chico que es difícil ver dónde. Si el determinante es **exactamente** cero el
sistema es **singular**: las rectas son paralelas (sin solución) o coincidentes
(infinitas soluciones).

**Por qué el determinante solo no alcanza:** porque **"cercano a cero" no es un valor
absoluto, es relativo**. Multiplicar una ecuación por una constante cambia el
determinante **sin cambiar la solución** ni el condicionamiento real. El mismo sistema
puede tener determinante $-0{,}2$ o $-20$ según la escala en que estén escritas sus
ecuaciones. La solución es **escalar** primero: normalizar cada renglón de modo que su
elemento de mayor valor absoluto valga 1, y recién entonces mirar el determinante.

> **El peligro adicional:** en un sistema mal condicionado, **sustituir la solución en
> las ecuaciones originales no alcanza como verificación**. El libro muestra un caso
> (Ejemplo 9.6) donde una solución completamente errónea satisface las ecuaciones casi
> exactamente.

### c) Gauss-Jordan contra Gauss

**El conteo:**

| Método | FLOP aproximados |
|---|---|
| Eliminación de Gauss | $\dfrac{2n^3}{3}$ |
| Gauss-Jordan | $n^3$ |

Gauss-Jordan requiere aproximadamente un **50 % más de operaciones**.

**Por qué.** Gauss elimina solo **por debajo** de la diagonal, dejando una matriz
triangular superior, y después resuelve con sustitución hacia atrás (que cuesta apenas
$n^2$). Gauss-Jordan elimina **por arriba y por abajo** de la diagonal y normaliza cada
renglón, dejando directamente la matriz identidad: las incógnitas quedan despejadas sin
sustitución. Ese trabajo extra de eliminar hacia arriba es lo que cuesta el 50 %
adicional, y no compra nada que la sustitución hacia atrás no diera casi gratis.

**Cuál conviene:** **la eliminación de Gauss**, para resolver sistemas. Gauss-Jordan se
justifica en otro contexto: **calcular la matriz inversa**, donde hay que resolver el
sistema con las $n$ columnas de la identidad como términos independientes y conviene
tener la identidad del lado izquierdo.
