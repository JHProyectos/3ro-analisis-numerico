# Punto 2 — Respuesta al impulso y suma de convolución

Sección 5.4 de Mata Hernández (pp. 180–187 del libro, 187–194 del PDF).
Es **práctica** y es el punto más pesado del capítulo 5: es el análogo discreto
de la convolución gráfica que ya cayó en el Parcial 1.

[TOC]

## Si tenés quince minutos

Esto es lo mínimo:

1. $h[n]$ es la salida cuando entra $\delta[n]$ **con el sistema en reposo** (CI nulas).
   Por eso $h[n]$ es de **estado cero**, siempre.
2. La **suma de convolución**, Ec. (5.19):
   $y_{zs}[n] = \sum_{m=-\infty}^{\infty} x[m]\,h[n-m]$
3. Los límites $-\infty$ a $\infty$ son los **verdaderos**. Que queden $0$ a $n$ es
   una *consecuencia* de que $x$ y $h$ sean causales, no un punto de partida.
   **Acá es donde se pierde el ejercicio.**
4. Atajo con deltas: $x[n] * \delta[n-k] = x[n-k]$. Convolucionar con una delta
   corrida **es** correr la señal.
5. El resultado lleva $u[n]$ (o el rango de $n$ donde vale) escrito explícitamente.

---

## 1. Qué es `h[n]` y de dónde sale

| | Tiempo continuo | Tiempo discreto |
|---|---|---|
| Entrada de prueba | $\delta(t)$ | $\delta[n]$ |
| Respuesta | $h(t)$ | $h[n]$ |
| Caso general (variante) | $h(t,\tau)$ | $h[n,m]$ — Ec. (5.15) |
| Operación | integral de convolución | **suma** de convolución |

El libro arranca del caso general, Ec. (5.15):

$$H\{\delta[n-m]\} = h[n,m]$$

Se lee: $h[n,m]$ es la salida **en el instante $n$** cuando el impulso se aplicó
**en el instante $m$**. Dos índices porque, en general, el sistema puede
responder distinto según cuándo lo golpees.

Y de ahí salen las cuatro versiones, en orden de hipótesis crecientes:

| Ec. | Fórmula | Hipótesis |
|---|---|---|
| (5.17) | $y_{zs}[n] = \sum\limits_{m=-\infty}^{\infty} x[m]h[n,m]$ | lineal |
| (5.18) | $y_{zs}[n] = \sum\limits_{m=-\infty}^{n} x[m]h[n,m]$ | lineal + **causal** |
| (5.19) | $y_{zs}[n] = \sum\limits_{m=-\infty}^{\infty} x[m]h[n-m]$ | lineal + **invariante** |
| (5.22) | $y_{zs}[n] = \sum\limits_{m=0}^{n} x[m]h[n-m]$ | lineal + invariante + causal + entrada que arranca en $n=0$ |

**El salto clave es de (5.17) a (5.19):** si el sistema es invariante en el
tiempo, la respuesta no depende de *cuándo* entró el impulso sino de **cuánto
tiempo pasó desde entonces**, o sea de la diferencia $n-m$. Entonces
$h[n,m] = h[n-m]$ y los dos índices colapsan en uno.

> **Qué justifica cada límite.** El $m \le n$ de la (5.18) es **causalidad**: el
> sistema no puede responder antes de que le apliquen la entrada. El $m \ge 0$
> de la (5.22) es que **la entrada arranca en $n=0$**. Son dos cosas distintas y
> hay que poder decir cuál es cuál.

### Notación

$$y_{zs}[n] = x[n] * h[n] = h[n] * x[n] \qquad \text{Ec. (5.23)}$$

### Conmutatividad — cómo la demuestra el libro

Cambio de variable $l = n - m$ en la Ec. (5.19). Cuando $m \to -\infty$,
$l \to +\infty$, así que los límites se dan vuelta:

$$y_{zs}[n] = \sum_{l=+\infty}^{-\infty} x[n-l]\,h[l]$$

Pero sumar de $+\infty$ a $-\infty$ es lo mismo que sumar de $-\infty$ a
$+\infty$ (a diferencia de una integral, **la suma no cambia de signo** al dar
vuelta los límites: es una suma de términos, no un área orientada). Entonces,
Ec. (5.20):

$$y_{zs}[n] = \sum_{l=-\infty}^{\infty} x[n-l]\,h[l] = \sum_{m=-\infty}^{\infty} x[n-m]\,h[m]$$

**Interpretación física** (figura 5.7): dos sistemas con la respuesta al impulso
y la entrada intercambiadas dan la misma salida.

**Para qué sirve en el parcial:** conviene **reflejar y desplazar la señal más
simple**. Si $h[n]$ tiene tres muestras y $x[n]$ tiene diez, reflejá $h$. El
libro mismo refleja $h$ en el Ejemplo 5.5.

---

## 2. De dónde salen los límites de la sumatoria

Este es *el* tema del punto. La receta:

```mermaid
flowchart TD
    A["y_zs[n] = suma de x[m]·h[n−m], m de −inf a +inf"] --> B["De x[m] sale una condicion sobre m"]
    A --> C["De h[n−m] sale otra condicion sobre m"]
    B --> D["Interseccion de las dos: ese es el rango real de m"]
    C --> D
    D --> E["Si queda vacio para algun n, y_zs[n] = 0 ahi"]
```

**Ejemplo concreto.** $x[n] = u[n]$ y $h[n] = a^n u[n]$:

- de $x[m] = u[m]$ sale $m \ge 0$;
- de $h[n-m] = a^{n-m}u[n-m]$ sale $n - m \ge 0$, o sea $m \le n$.

Intersección: $0 \le m \le n$. Y si $n < 0$ el rango es **vacío**, así que
$y_{zs}[n] = 0$ para $n < 0$ — de ahí sale el $u[n]$ del resultado. No se agrega
al final: **se deduce**.

### Las tres situaciones

| Situación | Rango de $m$ | De dónde sale el límite |
|---|---|---|
| $x$ y $h$ causales | $0 \le m \le n$ | $x$ arranca en 0, $h$ obliga $m \le n$ |
| $x$ arranca en $n_0$ (p. ej. $u[n+2]$) | $n_0 \le m \le n$ | el soporte de $x$, **no 0** |
| $x$ de soporte finito, $x[m] \ne 0$ sólo en $[a,b]$ | $\max(a,\,n-N_h) \le m \le \min(b,\,n)$ | hay que partir en regiones, igual que en TC |

> **Advertencia.** Escribir $\sum_{m=0}^{n}$ de arranque, sin mirar el soporte, es
> exactamente el error de la hoja `Parcial/ejercicio4-rec2.jpg`. Ahí la entrada
> es $x[n+2]$, que tiene muestras en $n=-2$ y $n=-1$, y arrancar la suma en
> $m=0$ las tira a la basura. Está rehecho en la sección 5.

### Regla de los extremos (para controlar el resultado)

Si $x[n]$ vive en $[n_x^{\min},\,n_x^{\max}]$ y $h[n]$ en $[n_h^{\min},\,n_h^{\max}]$,
entonces $y[n]$ vive en:

$$[\,n_x^{\min} + n_h^{\min},\ \ n_x^{\max} + n_h^{\max}\,]$$

y tiene $N_x + N_h - 1$ muestras. **Los índices se suman.** Es el chequeo más
rápido que hay: si el resultado tiene muestras fuera de ese rango, está mal.

---

## 3. Los tres métodos

### Método A — sustitución directa en la sumatoria

El del Ejemplo 5.4. Se plantea la suma, se reducen los límites y se evalúa
término a término hasta reconocer el patrón.

> **Ejemplo 5.4.** $h[n] = u[n]$, $x[n] = n\,u[n]$. Hallar $y_{zs}[n]$.

$$y_{zs}[n] = \sum_{m=-\infty}^{\infty} m\,u[m]\,u[n-m] = \sum_{m=0}^{n} m$$

($u[m] \Rightarrow m \ge 0$; $u[n-m] \Rightarrow m \le n$; y el $1$ de $h$ no
aporta factor.) Los primeros términos:

$$y_{zs}[0]=0,\quad y_{zs}[1]=1,\quad y_{zs}[2]=3,\quad y_{zs}[3]=6,\quad y_{zs}[4]=10$$

Son los números triangulares, así que

$$\boxed{\,y_{zs}[n] = \frac{n(n+1)}{2}\,u[n]\,}$$

El libro aclara textual que el $u[n]$ se multiplica *"para indicar que dicha
respuesta tiene validez únicamente para $n \ge 0$"*. Mismo criterio que el
$u(t)$ en tiempo continuo: **marca el dominio, no es un factor para evaluar**.

**Interpretación:** $h[n] = u[n]$ es un **acumulador**. Convolucionar con el
escalón es sumar todo lo anterior de la entrada — el análogo discreto de
integrar.

```grafico
tipo: barras
titulo: y_zs[n] = n(n+1)/2 · u[n]

n, y_zs[n]
0, 0
1, 1
2, 3
3, 6
4, 10
5, 15
```

### Método B — tabla de productos

Práctico cuando las dos señales tienen pocas muestras y no hay fórmula cerrada.
Se arma una tabla con $x$ en las filas y $h$ en las columnas, se llenan los
productos, y **cada antidiagonal (índices que suman lo mismo) es una muestra de
$y$**. Es la multiplicación de polinomios de toda la vida.

Con $x = \{1,\,2,\,3\}$ desde $n=0$ y $h = \{1,\,1\}$ desde $n=0$:

| $x \backslash h$ | $h[0]=1$ | $h[1]=1$ |
|---|---|---|
| $x[0]=1$ | 1 | 1 |
| $x[1]=2$ | 2 | 2 |
| $x[2]=3$ | 3 | 3 |

Antidiagonales: $y[0]=1$, $y[1]=1+2=3$, $y[2]=2+3=5$, $y[3]=3$.
Rango $[0+0,\ 2+1] = [0,3]$, cuatro muestras ✓ ($3+2-1=4$).

### Método C — convolución gráfica

El del Ejemplo 5.5, que es el Ejemplo 5.4 rehecho de otra forma. Cuatro
operaciones, textual del libro: **"trasponer o reflejar, desplazar, multiplicar
y sumar"**.

```mermaid
flowchart LR
    A["h[m]"] --> B["Reflejar: h[−m]"]
    B --> C["Desplazar n: h[n−m]"]
    C --> D["Multiplicar por x[m], muestra a muestra"]
    D --> E["Sumar todos los productos → y_zs[n]"]
    E --> F["Repetir para el n siguiente"]
```

Así lo hace el libro, con $h[n]=u[n]$ y $x[m]=m\,u[m]$ (figuras 5.9 y 5.10):

| $n$ | Productos no nulos | $y_{zs}[n]$ |
|---|---|---|
| 0 | todos nulos | 0 |
| 1 | $0\cdot1 + 1\cdot1$ | 1 |
| 2 | $0\cdot1 + 1\cdot1 + 2\cdot1$ | 3 |
| 3 | $0\cdot1 + 1\cdot1 + 2\cdot1 + 3\cdot1$ | 6 |

Mismo $y_{zs}[n] = [n(n+1)/2]\,u[n]$.

> **Diferencia con el caso continuo.** En TC la convolución gráfica exige
> **partir en regiones** y resolver una integral por región. Acá no: cada $n$ es
> una cuenta cerrada de sumas y productos. Más tedioso, pero no se puede errar
> un límite de integración. La *estructura* del dibujo es la misma.

### Cuándo usar cada uno

| Caso | Método |
|---|---|
| Alguna señal tiene fórmula ($a^n$, $n$, $u[n]$) y querés expresión cerrada | **A** — sustitución directa |
| Las dos son de soporte finito y corto (3 a 6 muestras) | **B** — tabla de productos |
| Te piden "por el método gráfico" o pide dibujo | **C** — gráfico |
| Todo está escrito como suma de deltas | **el atajo de la sección 4** |

---

## 4. El atajo de las deltas

Es la herramienta que resuelve los ejercicios tipo parcial en tres renglones.
Sale de la propiedad de desplazamiento:

$$\boxed{\,x[n] * \delta[n-k] = x[n-k]\,}$$

Convolucionar con una delta corrida en $k$ **es** correr la señal en $k$.
Con $k=0$: $x[n] * \delta[n] = x[n]$, o sea **$\delta[n]$ es el elemento neutro
de la convolución**.

Y como la convolución es lineal, si las dos señales son sumas de deltas:

$$\Big(\sum_i A_i\,\delta[n-p_i]\Big) * \Big(\sum_j B_j\,\delta[n-q_j]\Big)
= \sum_{i,j} A_i B_j\,\delta[n - (p_i+q_j)]$$

### La receta, en palabras

1. Cada par de deltas da **una** delta.
2. Las **amplitudes se multiplican**.
3. Los **corrimientos se suman**.
4. Al final, **se agrupan** las que cayeron en el mismo índice.

Con $N_x$ y $N_h$ deltas salen $N_x \cdot N_h$ productos. Conviene tabla.

**Chequeo de un renglón:** la suma de las amplitudes de $y$ tiene que dar el
producto de las sumas de amplitudes de $x$ y de $h$:

$$\sum_n y[n] = \Big(\sum_n x[n]\Big)\Big(\sum_n h[n]\Big)$$

(Es evaluar la transformada en $z=1$, aunque la Z no entre en el parcial.)

---

## 5. El ejercicio del recuperatorio, bien resuelto

> **`Parcial/ejercicio4-rec2.jpg`** — Dados
> $x[n] = \delta[n] + 2\delta[n-1] - \delta[n-3]$ y
> $h[n] = 2\delta[n+1] + 2\delta[n-1]$, hallar $y[n] = x[n+2] * h[n]$.
>
> **La resolución de esa hoja está mal.** Plantea $\sum_{m=0}^{n}$ y descarta los
> índices negativos, y llega a $y[n] = -2\delta[n] - 2\delta[n-2]$. El problema
> es justamente que $x[n+2]$ tiene muestras en $n=-2$ y $n=-1$: arrancar en
> $m=0$ las borra.

### Paso 1 — correr la entrada

$x[n+2]$ es $x$ **adelantada** 2: cada corrimiento baja en 2.

$$x[n+2] = \delta[n+2] + 2\delta[n+1] - \delta[n-1]$$

Muestras: $x[n+2]$ vale $1$ en $n=-2$, $2$ en $n=-1$, $-1$ en $n=1$.

> **Control de signo.** Reemplazar $n \to n+2$ en $\delta[n-3]$ da
> $\delta[n+2-3] = \delta[n-1]$. Se corre **hacia la izquierda**. Es el error de
> signo más caro del capítulo: $x[n+2]$ se adelanta, $x[n-2]$ se atrasa.

### Paso 2 — las posiciones de `h`

$h[n] = 2\delta[n+1] + 2\delta[n-1]$: amplitud $2$ en $n=-1$ y amplitud $2$ en
$n=+1$. **No es causal** — tiene una muestra en $n=-1$. Un motivo más para no
escribir $\sum_{m=0}^{n}$.

### Paso 3 — todos los productos

Tres deltas por dos deltas = seis productos. Amplitudes se multiplican,
posiciones se suman:

| $p$ (de $x[n+2]$) | $A$ | $q$ (de $h$) | $B$ | $p+q$ | $A\cdot B$ |
|---|---|---|---|---|---|
| $-2$ | $1$ | $-1$ | $2$ | $-3$ | $2$ |
| $-2$ | $1$ | $+1$ | $2$ | $-1$ | $2$ |
| $-1$ | $2$ | $-1$ | $2$ | $-2$ | $4$ |
| $-1$ | $2$ | $+1$ | $2$ | $0$ | $4$ |
| $+1$ | $-1$ | $-1$ | $2$ | $0$ | $-2$ |
| $+1$ | $-1$ | $+1$ | $2$ | $2$ | $-2$ |

### Paso 4 — agrupar

Sólo el índice $0$ se repite: $4 + (-2) = 2$.

$$\boxed{\,y[n] = 2\delta[n+3] + 4\delta[n+2] + 2\delta[n+1] + 2\delta[n] - 2\delta[n-2]\,}$$

```grafico
tipo: barras
titulo: y[n] del ejercicio 4 del recuperatorio

n, y[n]
-3, 2
-2, 4
-1, 2
0, 2
1, 0
2, -2
```

### Chequeos

**Rango.** $x[n+2]$ vive en $[-2,\,1]$ y $h$ en $[-1,\,1]$, así que $y$ tiene que
vivir en $[-2-1,\ 1+1] = [-3,\,2]$ ✓. Son 6 posiciones, y
$N_x + N_h - 1 = 4 + 3 - 1 = 6$ ✓ (contando los huecos interiores).

**Suma de amplitudes.** $\sum x[n+2] = 1+2-1 = 2$ y $\sum h = 2+2 = 4$, producto
$8$. Y $\sum y = 2+4+2+2+0-2 = 8$ ✓.

**Qué le pasó a la hoja mal.** Su resultado $-2\delta[n]-2\delta[n-2]$ son
justamente los dos productos que salen de la **única** muestra de $x[n+2]$ con
índice $\ge 0$ (la de $n=1$, amplitud $-1$). Los otros cuatro se perdieron con
el límite $m=0$. La suma de amplitudes le da $-4$, que no es $8$: el chequeo lo
habría cazado en el acto.

---

## 6. Errores típicos

- **Arrancar en $\sum_{m=0}^{n}$ sin mirar el soporte.** El error del
  recuperatorio. Los límites se **deducen** intersecando soportes.
- **Confundir el sentido del corrimiento.** $x[n+2]$ **adelanta** (va a la
  izquierda), $x[n-2]$ **atrasa**. Al reemplazar en $\delta[n-k]$ hay que hacer
  la cuenta, no el reflejo.
- **Reflejar la señal equivocada.** Conmuta: reflejá la que tenga menos
  muestras. Pero reflejá **una sola**.
- **Olvidar agrupar** las deltas que cayeron en el mismo índice.
- **Olvidar el $u[n]$** (o el rango de validez) en el resultado cerrado.
- **Suponer que $h$ es causal.** No siempre lo es — este mismo ejercicio tiene
  $h[n]$ con muestra en $n=-1$.
- Usar la convolución con **condiciones iniciales no nulas**: la convolución da
  $y_{zs}$, **nada más**. Si hay CI hay que sumarle $y_{zi}$ (punto 3).
- Al dar vuelta los límites de la suma, **cambiarle el signo** como si fuera una
  integral. Una suma no se orienta.

---

## 7. Autoevaluación

**1.** ¿Por qué $h[n,m]$ se reduce a $h[n-m]$ en un sistema invariante en el
tiempo?

**2.** $x[n] = u[n] - u[n-3]$ y $h[n] = \delta[n] + \delta[n-1]$. Hallar $y[n]$
por tabla de productos y verificar el rango.

**3.** $h[n] = (0{,}5)^n u[n]$ y $x[n] = u[n]$. Plantear la suma, justificar los
límites y hallar la expresión cerrada.

**4.** ¿Qué hipótesis hace falta para escribir $y_{zs}[n] = \sum_{m=-\infty}^{n}$
y cuál para escribir $\sum_{m=0}^{n}$? ¿Son la misma?

**5.** $x[n] = 3\delta[n+1] - \delta[n-2]$, $h[n] = \delta[n-1] + 2\delta[n-2]$.
Hallar $x[n] * h[n]$ y controlar con la suma de amplitudes.

---

### Respuestas

**1.** Porque la respuesta no depende de *cuándo* se aplicó el impulso sino de
cuánto tiempo pasó desde entonces. Si el impulso entró en $m$ y miramos la
salida en $n$, lo único que importa es $n-m$. Los dos índices colapsan en uno.

**2.** $x = \{1,1,1\}$ en $n=0,1,2$ (ojo: $u[n]-u[n-3]$ llega **hasta $n=2$**,
no hasta 3). $h = \{1,1\}$ en $n=0,1$.

| $x \backslash h$ | $1$ | $1$ |
|---|---|---|
| $1$ | 1 | 1 |
| $1$ | 1 | 1 |
| $1$ | 1 | 1 |

Antidiagonales: $y[0]=1$, $y[1]=2$, $y[2]=2$, $y[3]=1$.
$$y[n] = \delta[n] + 2\delta[n-1] + 2\delta[n-2] + \delta[n-3]$$
Rango $[0,\,3]$, cuatro muestras ($3+2-1$) ✓. Suma: $3 \times 2 = 6 = 1+2+2+1$ ✓.

**3.** De $u[m]$ sale $m \ge 0$; de $u[n-m]$ sale $m \le n$. Entonces

$$y_{zs}[n] = \sum_{m=0}^{n} (0{,}5)^{\,n-m} = (0{,}5)^n \sum_{m=0}^{n} (0{,}5)^{-m}
= (0{,}5)^n \cdot \frac{1 - 2^{\,n+1}}{1-2}$$

$$y_{zs}[n] = (0{,}5)^n\,(2^{\,n+1} - 1) = \big(2 - (0{,}5)^n\big)\,u[n]$$

Chequeo: $y[0] = 2-1 = 1$ ✓ (sólo el término $m=0$). $y[1] = 2-0{,}5 = 1{,}5 =
0{,}5+1$ ✓. Y $y[\infty] \to 2 = 1/(1-0{,}5)$, la ganancia de continua ✓.

**4.** $\sum_{m=-\infty}^{n}$ sale de la **causalidad del sistema** (no responde
antes de la entrada). $\sum_{m=0}^{n}$ agrega que **la entrada arranca en
$n=0$**. No son la misma: la primera es del sistema, la segunda de la señal.
Pueden darse por separado — este punto tiene un ejemplo con $h$ no causal.

**5.** Posiciones de $x$: $-1$ (amp 3), $2$ (amp $-1$). De $h$: $1$ (amp 1),
$2$ (amp 2).

| $p+q$ | $A\cdot B$ |
|---|---|
| $0$ | $3$ |
| $1$ | $6$ |
| $3$ | $-1$ |
| $4$ | $-2$ |

$$y[n] = 3\delta[n] + 6\delta[n-1] - \delta[n-3] - 2\delta[n-4]$$

Chequeo: $\sum x = 2$, $\sum h = 3$, producto $6$. Y $3+6-1-2 = 6$ ✓.
Rango esperado $[-1+1,\ 2+2] = [0,\,4]$ ✓.
