# Punto 3 — Entrada cero, estado cero y estabilidad en TD

Secciones 5.5 y 5.6 de Mata Hernández (pp. 187–205 del libro, 194–212 del PDF).
Cierra el capítulo 5. Es **práctica**, y la tabla comparativa TC ↔ TD del final
es media respuesta conceptual del parcial.

[TOC]

## Si tenés veinte minutos

1. La variable de la ecuación característica en discreto es **`z`**, y se supone
   $y_{zi}[n] = z^n$. (En continuo era `s` y se suponía $e^{st}$.)
2. $y[n] = y_{zi}[n] + y_{zs}[n]$ — Ec. (5.26). Mismo corte que en el capítulo 3:
   **por origen**, condiciones iniciales contra entrada.
3. $y_{zi}[n] = \sum_m C_m (z_m)^n$ — Ec. (5.30). Las $C_m$ salen de las CI.
4. **Estabilidad: $|z_i| < 1$**, dentro del círculo unitario. **No** es
   $\operatorname{Re} < 0$. Ese era el criterio continuo.
5. Criterio equivalente con $h$: $\sum_k |h[k]| < \infty$ (absolutamente
   sumable) — Ec. (5.57). Es **necesaria y suficiente**.

---

## 1. La ecuación en diferencias general

Ec. (5.25):

$$\sum_{m=0}^{N} a_m\, y[n+m] \;=\; \sum_{m=0}^{M} b_m\, x[n+m] \;=\; x_f[n]$$

- $x_f[n]$ es la **excitación** o **función forzada**: combinación lineal de la
  entrada y sus diferencias. Mismo papel que $x_f(t)$ en el capítulo 3.
- Es **lineal** porque $y[n]$ no está elevada a potencias ni multiplicada por sí
  misma.
- Es de **orden $N$** si $a_0$ y $a_N$ no son nulos: el orden es el máximo
  desplazamiento de $y[n]$ que aparece.
- Coeficientes constantes ⟹ **invariante en el tiempo**.

### La trampa de los dos índices

El libro usa **dos convenciones de coeficientes** y las numera al revés:

| Ecuación | Forma | $a_m$ es el coeficiente de |
|---|---|---|
| (5.25) | $\sum a_m\,y[n+m]$ | $y[n+m]$ — **adelantos** |
| (5.44) | $\sum a_k\,y[n-k]$ | $y[n-k]$ — **atrasos** |

Para el **mismo** sistema $y[n+2] + 3y[n+1] + 2y[n] = \dots$, el libro escribe:

- en el Ejemplo 5.11 (con la 5.25): $a_0 = 2$, $a_1 = 3$, $a_2 = 1$;
- en el Ejemplo 5.7 (con la 5.44): $a_0 = 1$, $a_1 = 3$, $a_2 = 2$.

**Están dados vuelta.** Y no es un error: son dos ecuaciones distintas.

> **Por qué importa:** la Ec. (5.35), que es la que fija las condiciones para
> hallar $h_f[n]$, usa **$a_N$ de la Ec. (5.25)**, o sea el coeficiente del
> **adelanto más alto**, $y[n+N]$. Si tomás el de la otra convención, te queda
> $1/a_N$ al revés y toda la respuesta al impulso sale mal escalada.
>
> **Regla operativa:** escribí siempre el sistema con adelantos
> ($y[n+N] + \dots$) antes de aplicar la 5.35, y ahí $a_N$ es el coeficiente del
> término de mayor índice — normalmente 1.

### Las dos formas son el mismo sistema

Como el sistema es invariante, se puede reemplazar $n$ por $n-N$ y pasar de una
a otra. Ejemplo 5.6 → 5.7:

$$y[n+2] + 3y[n+1] + 2y[n] = x[n+2] + x[n+1]$$
$$y[n] + 3y[n-1] + 2y[n-2] = x[n] + x[n-1]$$

La segunda es la que sirve para **despejar y recursar**:

$$y[n] = -3y[n-1] - 2y[n-2] + x[n] + x[n-1]$$

---

## 2. Respuesta de entrada cero

### El corte conceptual

Ec. (5.26), idéntica al caso continuo:

$$y[n] = y_{zi}[n] + y_{zs}[n]$$

- $y_{zi}[n]$: la que producen **las condiciones iniciales**, con la entrada
  apagada. Satisface la **ecuación homogénea**, Ec. (5.27):
  $\sum a_m y_{zi}[n+m] = 0$.
- $y_{zs}[n]$: la que produce **la entrada**, con CI nulas. Es la del punto 2,
  por suma de convolución.

### La ecuación característica

Se supone $y_{zi}[n] = z^n$ y se sustituye en la homogénea, Ec. (5.28):

$$\sum_{m=0}^{N} a_m z^{\,n+m} = z^n \sum_{m=0}^{N} a_m z^{\,m} = 0$$

Como no interesa la solución trivial, $z^n \ne 0$, y queda la **ecuación
característica**, Ec. (5.29):

$$\sum_{m=0}^{N} a_m z^{\,m} = 0$$

Sus raíces son los **valores característicos** $z_1, \dots, z_N$.

> **La variable es `z`, no `s` ni `λ`.** En tiempo continuo se suponía
> $y_{zi}(t) = e^{st}$ y la variable era `s`, la misma de Laplace. Acá se supone
> $y_{zi}[n] = z^n$ y la variable es `z`, la misma de la transformada Z. El
> paralelismo es exacto, pero **el símbolo cambia y el criterio de estabilidad
> también**.

### Raíces simples — Ec. (5.30)

$$y_{zi}[n] = \sum_{m=1}^{N} C_m\,(z_m)^n$$

Las $C_m$ salen de las condiciones iniciales (o de frontera). *"El problema de
calcular la respuesta de entrada cero se reduce a un problema de
factorización"*, dice el libro.

### Raíces múltiples — Ec. (5.31)

Si la raíz $z_m$ es múltiple de orden $i$, sus términos son:

$$A_1 n^{\,i-1} z_m^{\,n} + A_2 n^{\,i-2} z_m^{\,n} + \dots + A_{i-1}\, n\, z_m^{\,n} + A_i\, z_m^{\,n}$$

Para una raíz doble (el caso que cae): $C_1 n\,z_m^{\,n} + C_2\,z_m^{\,n}$.

Mismo patrón que en continuo, donde una raíz doble daba
$C_1 t\,e^{st} + C_2 e^{st}$: **se multiplica por potencias de la variable
independiente**, que acá es $n$ y allá era $t$.

### Raíces complejas

El libro no lo escribe explícito en esta sección, pero sale de la Ec. (5.30)
agrupando el par conjugado. Si $z_{1,2} = \rho\,e^{\pm j\theta}$:

$$y_{zi}[n] = \rho^{\,n}\big(A\cos(\theta n) + B\sin(\theta n)\big)$$

- $\rho = |z|$ es la **envolvente**: decide si crece o decae.
- $\theta = \angle z$ es la **frecuencia** de la oscilación, en radianes por
  muestra.

El análogo continuo era $e^{\sigma t}(A\cos\omega t + B\sin\omega t)$: allá la
envolvente la daba $\operatorname{Re}(s)$, acá la da $|z|$. **Es el mismo cambio
que en el criterio de estabilidad.**

---

## 3. La respuesta al impulso por el método del libro

Hay dos caminos. El de recursividad (punto 1) y el de esta sección, que da
expresión cerrada.

### Camino A — recursividad (Ejemplo 5.6)

Se despeja $h[n]$ de la forma con atrasos, con $x[n] = \delta[n]$ y CI nulas, y
se evalúa hasta reconocer el patrón. Para
$y[n] + 3y[n-1] + 2y[n-2] = x[n] + x[n-1]$:

$$h[n] = -3h[n-1] - 2h[n-2] + \delta[n] + \delta[n-1]$$

Con $h[-1] = h[-2] = 0$:

| $n$ | Cuenta | $h[n]$ |
|---|---|---|
| 0 | $0 - 0 + 1 + 0$ | $1$ |
| 1 | $-3(1) - 0 + 0 + 1$ | $-2$ |
| 2 | $-3(-2) - 2(1)$ | $4$ |
| 3 | $-3(4) - 2(-2)$ | $-8$ |
| 4 | $-3(-8) - 2(4)$ | $16$ |
| 5 | $-3(16) - 2(-8)$ | $-32$ |

Patrón: $h[n] = (-2)^n u[n]$.

**Lo bueno:** siempre funciona, es sumar y multiplicar.
**Lo malo:** *"no siempre es posible encontrar en una forma sencilla expresiones
cerradas"*, avisa el libro. Si el patrón no se ve, quedaste con una lista de
números.

### Camino B — vía la respuesta de entrada cero

Es el método propio de la sección 5.5. Tres pasos.

```mermaid
flowchart TD
    A["Ecuacion caracteristica → raices z_m"] --> B["Forma de y_zi[n] con constantes D_m"]
    B --> C["Imponer las condiciones de la Ec. 5.35"]
    C --> D["h_f[n] = y_zi[n−1]·u[n−1]   (Ec. 5.34)"]
    D --> E["h[n] = suma de b_m·h_f[n+m]   (Ec. 5.41)"]
```

**Paso 1 — la forma de $y_{zi}[n]$**, con las constantes renombradas $D_m$ para
no confundirlas con las de la respuesta real.

**Paso 2 — las condiciones de la Ec. (5.35)**, que son artificiales (no son las
CI del problema, son las que hacen que $h_f$ salga bien):

$$y_{zi}[0] = 0,\quad y_{zi}[1] = 0,\quad \dots,\quad y_{zi}[N-2] = 0,\quad y_{zi}[N-1] = \frac{1}{a_N}$$

O sea: **todas nulas menos la última, que vale $1/a_N$.** Para $N=2$ son dos:
$y_{zi}[0] = 0$ y $y_{zi}[1] = 1/a_2$.

**Paso 3 — Ec. (5.34):**

$$h_f[n] = y_{zi}[n-1]\,u[n-1]$$

Es $y_{zi}$ **corrida una muestra** y recortada. Esta $h_f[n]$ es la respuesta a
la **excitación** $x_f[n] = \delta[n]$, no a la entrada.

**Paso 4 — Ec. (5.41)**, para pasar de $h_f$ a $h$:

$$h[n] = \sum_{m=0}^{M} b_m\, h_f[n+m]$$

Los $b_m$ son los coeficientes del lado derecho de la Ec. (5.25).

> **Por qué hacen falta dos respuestas al impulso.** $h_f[n]$ responde a
> $x_f[n] = \delta[n]$, donde $x_f$ ya es la combinación lineal del lado derecho.
> $h[n]$ responde a $x[n] = \delta[n]$, la entrada de verdad. Si el lado derecho
> fuera sólo $b_0 x[n]$, las dos coincidirían salvo el factor. Cuando hay
> diferencias de la entrada ($x[n+2] + x[n+1]$, por ejemplo), no.

### El método B sobre el mismo sistema (Ejemplos 5.9 a 5.11)

Sistema: $y[n+2] + 3y[n+1] + 2y[n] = x[n+2] + x[n+1]$.
Entonces $N = 2$, $a_0 = 2$, $a_1 = 3$, $a_2 = 1$, $M = 2$, $b_0 = 0$,
$b_1 = 1$, $b_2 = 1$.

**Característica:** $z^2 + 3z + 2 = 0 \Rightarrow (z+1)(z+2) = 0 \Rightarrow z_1 = -1,\ z_2 = -2$.

$$y_{zi}[n] = D_1(-1)^n + D_2(-2)^n$$

**Condiciones (5.35)**, con $a_2 = 1$:

$$y_{zi}[0] = 0 = D_1 + D_2$$
$$y_{zi}[1] = 1 = -D_1 - 2D_2$$

De la primera $D_1 = -D_2$; reemplazando: $D_2 - 2D_2 = 1 \Rightarrow D_2 = -1$,
$D_1 = 1$.

**Ec. (5.34):**

$$h_f[n] = \big[(-1)^{n-1} - (-2)^{n-1}\big]u[n-1]$$

**Ec. (5.41)**, con $b_1 = b_2 = 1$: $h[n] = h_f[n+2] + h_f[n+1]$. Después de
desarrollar (el libro usa la Ec. 5.11 y la propiedad de muestreo para limpiar los
términos en $n=-1$):

$$h[n] = (-2)^n u[n]$$

**Idéntico al camino A.** Ese es el chequeo: los dos caminos tienen que cerrar.

---

## 4. Respuesta completa

Ecs. (5.42) y (5.43):

$$y[n] = \sum_{m=1}^{N} C_m (z_m)^n \;+\; \sum_{m} x_f[m]\,h_f[n-m]$$

$$y[n] = \sum_{m=1}^{N} C_m (z_m)^n \;+\; \sum_{m} x[m]\,h[n-m]$$

Las dos son lo mismo; la de abajo usa la entrada y $h$, la de arriba la
excitación y $h_f$.

> **Dónde se imponen las condiciones iniciales.** Sobre la **respuesta total**,
> igual que en el capítulo 3. En la práctica, para $n < 0$ la parte de estado
> cero se anula sola (la suma de convolución queda vacía), así que evaluar la
> total en $n = -1, -2, \dots$ equivale a evaluar $y_{zi}$ ahí. Da lo mismo,
> pero **si piden "como el libro", el orden es: armar la total y recién ahí
> evaluar.**
>
> Ojo con un detalle: las constantes se determinan **al final**, con las $C_m$,
> no con las $D_m$ de la Ec. (5.35). Las $D_m$ eran auxiliares, sólo para
> fabricar $h_f$.

---

## 5. Estabilidad (sección 5.6)

### La definición

> Un sistema discreto es **estable** si y sólo si cualquier entrada acotada
> produce una salida acotada: si $|x[n]| < \infty$ para toda $n$, entonces
> $|y[n]| < \infty$ para toda $n$.

Es BIBO, igual que en continuo.

### El criterio con `h` — Ec. (5.57)

Partiendo de $y[n] = \sum_k h[k]\,x[n-k]$ y acotando $|x[n]| \le M$:

$$|y[n]| \le \sum_k |h[k]|\,|x[n-k]| \le M \sum_k |h[k]|$$

Entonces, si la respuesta al impulso es **absolutamente sumable**:

$$\sum_{k=-\infty}^{\infty} |h[k]| < \infty$$

la salida es acotada. El libro dice que esta condición es **necesaria y
suficiente**.

Es el análogo exacto de $\int_{-\infty}^{\infty} |h(t)|\,dt < \infty$ en
continuo.

### El criterio con las raíces

$$\boxed{\;\text{estable} \iff |z_i| < 1 \ \text{ para todas las raíces}\;}$$

El razonamiento del libro: un sistema es estable si vuelve al reposo cuando se
le saca la entrada, o sea si $h[n] \to 0$ cuando $n \to \infty$; y para eso las
raíces de la característica tienen que tener **magnitud menor que uno**.

Y menciona que *"algunos autores consideran que un sistema discreto es
marginalmente estable si una de las raíces tiene magnitud igual a uno"*.

| Magnitud de la raíz | Qué hace $z_i^{\,n}$ | Sistema |
|---|---|---|
| $\lvert z_i\rvert < 1$ | decae a 0 | **estable** |
| $\lvert z_i\rvert = 1$ | no decae ni crece | marginalmente estable |
| $\lvert z_i\rvert > 1$ | crece sin límite | **inestable** |

> **Por qué círculo unitario y no semiplano izquierdo.** No está en esta sección
> del libro (es del capítulo 6, que no entra), pero ayuda a no mezclarlos: el
> puente entre las dos variables es $z = e^{sT}$, con $T$ el período de muestreo.
> Y $|e^{sT}| = e^{\operatorname{Re}(s)\,T}$, que es menor que 1 exactamente
> cuando $\operatorname{Re}(s) < 0$. **El semiplano izquierdo se mapea en el
> interior del círculo unitario.** Son el mismo criterio escrito en dos
> variables.

**Ojo con el signo de la raíz.** $z = -0{,}5$ es **estable** ($|z| = 0{,}5 < 1$),
aunque sea negativa: la respuesta oscila de signo pero decae. En continuo la
parte real negativa era buena y la positiva mala; acá **el signo no dice nada**,
sólo la magnitud.

### Ejemplo 5.15 — la misma pregunta por cuatro caminos

> ¿Es estable $y[n+1] - y[n] = x[n+1]$?

| Camino | Cuenta | Conclusión |
|---|---|---|
| Raíces | $z - 1 = 0 \Rightarrow z = 1$, con $\lvert z\rvert = 1$ | inestable (o marginal) |
| $h[n] \to 0$ | $h[n] = u[n]$, que no tiende a 0 | inestable |
| Ec. (5.57) | $\sum_k \lvert u[k]\rvert = 1 + 1 + 1 + \dots$ diverge | inestable |
| Entrada acotada | con $x[n] = u[n]$: $y_{zs}[n] = (n+1)u[n]$, no acotada | inestable |

Los cuatro cierran. **Este ejemplo es el molde de una pregunta conceptual:** si
piden justificar estabilidad, cualquiera de los cuatro sirve, y el de las raíces
es el más corto.

Notar que $h[n] = u[n]$ es el acumulador del punto 2: integrar indefinidamente
es inestable, en discreto igual que en continuo.

---

## 6. La tabla TC ↔ TD

El libro lo dice textual en el resumen: *"el enfoque que se ha presentado tiene
una gran similitud con el que se llevó a cabo para los sistemas en tiempo
continuo"*. Esta tabla es ese paralelismo.

| | **Tiempo continuo** (cap. 3–4) | **Tiempo discreto** (cap. 5) |
|---|---|---|
| Modelo | ecuación diferencial | ecuación en diferencias |
| Orden | derivada más alta | desplazamiento más alto de $y$ |
| Forma supuesta para $y_{zi}$ | $e^{st}$ | $z^{\,n}$ |
| Variable característica | $s$ | $z$ |
| Raíces | $s_1, \dots, s_N$ (= polos) | $z_1, \dots, z_N$ |
| Raíz repetida de orden $i$ | $t^{\,i-1}e^{st}$ | $n^{\,i-1}z^{\,n}$ |
| Par complejo | $e^{\sigma t}(A\cos\omega t + B\sin\omega t)$ | $\rho^{\,n}(A\cos\theta n + B\sin\theta n)$ |
| Entrada de prueba | $\delta(t)$ | $\delta[n]$ |
| Respuesta al impulso | $h(t)$ | $h[n]$ |
| $y_{zs}$ | **integral** de convolución | **suma** de convolución |
| Criterio BIBO con $h$ | $\int \lvert h(t)\rvert dt < \infty$ | $\sum \lvert h[k]\rvert < \infty$ |
| **Estabilidad** | $\operatorname{Re}(s_i) < 0$, semiplano izquierdo | $\lvert z_i\rvert < 1$, círculo unitario |
| Marginal | $\operatorname{Re}(s_i) = 0$ | $\lvert z_i\rvert = 1$ |
| Transformada asociada | Laplace (cap. 4, **entró en el Parcial 1**) | Z (cap. 6, **no entra**) |
| Marca de dominio | $u(t)$ | $u[n]$ |

**Las dos filas que más se confunden son las de estabilidad.** Si en el parcial
aparece una ecuación en diferencias y escribís $\operatorname{Re}(z) < 0$, el
ítem se pierde entero.

---

## 7. Ejemplo completo del libro (5.13), paso a paso

> $y[n+2] + 4y[n+1] + 4y[n] = x[n+2] - x[n+1]$, con $x[n] = n\,u[n]$,
> $y[-2] = -1$ y $y[-1] = 1$. Hallar la respuesta completa.

Tiene todo: raíz doble, método B para $h$, convolución y CI.

### Paso 1 — característica y forma de $y_{zi}$

$$z^2 + 4z + 4 = 0 \ \Rightarrow\ (z+2)^2 = 0 \ \Rightarrow\ z_1 = z_2 = -2$$

Raíz doble, así que por la Ec. (5.31):

$$y_{zi}[n] = C_1\,n(-2)^n + C_2(-2)^n$$

**Estabilidad, de paso:** $|z| = 2 > 1$ ⟹ **inestable**. Se ve en el resultado,
que crece.

### Paso 2 — las constantes auxiliares $D_m$

Con $N = 2$ y $a_2 = 1$, las condiciones de la Ec. (5.35) son
$y_{zi}[0] = 0$ y $y_{zi}[1] = 1$:

$$y_{zi}[0] = 0 = D_2$$
$$y_{zi}[1] = 1 = D_1(-2) + D_2(-2) = -2D_1 \ \Rightarrow\ D_1 = -\tfrac{1}{2}$$

### Paso 3 — $h_f[n]$ y $h[n]$

Por la Ec. (5.34):

$$h_f[n] = -\tfrac{1}{2}(n-1)(-2)^{\,n-1}u[n-1]$$

El lado derecho es $x[n+2] - x[n+1]$, o sea $b_2 = 1$, $b_1 = -1$, $b_0 = 0$.
Por la Ec. (5.41):

$$h[n] = h_f[n+2] - h_f[n+1] = -\tfrac{1}{2}(n+1)(-2)^{\,n+1}u[n+1] + \tfrac{1}{2}n(-2)^n u[n]$$

Sacando factor común $(-2)^n/2$ y notando que $2(n+1)u[n+1]$ se anula en
$n = -1$:

$$h[n] = \frac{(-2)^n}{2}\,(3n+2)\,u[n]$$

### Paso 4 — $y_{zs}$ por convolución

$$y_{zs}[n] = \frac{1}{2}\sum_{m=0}^{n}(n-m)(3m+2)(-2)^m$$

Primeros valores: $y_{zs}[0] = 0$, $y_{zs}[1] = 1$, $y_{zs}[2] = -3$,
$y_{zs}[3] = 9$.

(Acá el libro deja la respuesta **como sumatoria**, sin cerrar. Está bien: a
veces no hay forma cerrada simple y lo que se pide son los primeros términos.)

### Paso 5 — las CI sobre la respuesta total

$$y[n] = C_1 n(-2)^n + C_2(-2)^n + \frac{1}{2}\sum_{m=0}^{n}(n-m)(3m+2)(-2)^m$$

Para $n = -1$ y $n = -2$ la sumatoria está vacía, así que sólo queda la parte de
entrada cero:

$$y[-1] = 1 = C_1(-1)\left(-\tfrac{1}{2}\right) + C_2\left(-\tfrac{1}{2}\right) = \tfrac{C_1}{2} - \tfrac{C_2}{2}$$

$$y[-2] = -1 = C_1(-2)\left(\tfrac{1}{4}\right) + C_2\left(\tfrac{1}{4}\right) = -\tfrac{C_1}{2} + \tfrac{C_2}{4}$$

De la primera, $C_1 - C_2 = 2$. Sustituyendo en la segunda:
$-C_1/2 + (C_1-2)/4 = -1$, y multiplicando por 4: $-C_1 - 2 = -4$, o sea
$C_1 = 2$ y $C_2 = 0$.

$$\boxed{\,y[n] = 2n(-2)^n + \frac{1}{2}\sum_{m=0}^{n}(n-m)(3m+2)(-2)^m\,}$$

### Paso 6 — chequeo

| $n$ | $y_{zi}[n] = 2n(-2)^n$ | $y_{zs}[n]$ | $y[n]$ |
|---|---|---|---|
| 0 | $0$ | $0$ | $0$ |
| 1 | $-4$ | $1$ | $-3$ |
| 2 | $16$ | $-3$ | $13$ |
| 3 | $-48$ | $9$ | $-39$ |

Coincide con el libro ($0$, $-3$, $13$, $-39$). Y los módulos crecen, como
corresponde a $|z| = 2 > 1$ ✓.

**El chequeo rápido:** verificar que $y_{zs}[0] = 0$. Es la propiedad que define
el estado cero, igual que en continuo.

---

## 8. Errores típicos

- **Escribir $\operatorname{Re}(z) < 0$ en discreto.** El error clásico. Es
  $|z| < 1$.
- **Descartar una raíz negativa como inestable.** $z = -0{,}9$ es estable. Sólo
  importa la magnitud.
- **Usar el $a_N$ de la convención equivocada** en la Ec. (5.35). Pasá el
  sistema a la forma con adelantos primero.
- **Confundir las $D_m$ con las $C_m$.** Las $D_m$ son auxiliares, sólo sirven
  para fabricar $h_f$. Las $C_m$ salen de las CI reales, al final.
- **Confundir $h_f[n]$ con $h[n]$.** La primera responde a la excitación, la
  segunda a la entrada. Falta el paso de la Ec. (5.41).
- **Olvidar el corrimiento de la Ec. (5.34):** es $y_{zi}[n-1]u[n-1]$, con los
  dos índices en $n-1$.
- **Olvidar el $n$ en las raíces repetidas** ($C_1 n z^n$).
- **Imponer las CI sobre $y_{zi}$ en vez de sobre la total** cuando el libro
  pide lo contrario. Da lo mismo numéricamente, pero no es el orden del libro.
- **Dar por cerrada una respuesta que no cierra.** Si no sale forma cerrada,
  dejar la sumatoria y evaluar los primeros términos es una respuesta válida: el
  libro mismo lo hace en el Ejemplo 5.13.

---

## 9. Autoevaluación

**1.** ¿Cuál es la variable de la ecuación característica en tiempo discreto y
qué forma se supone para $y_{zi}[n]$?

**2.** $y[n+2] - 0{,}7y[n+1] + 0{,}12y[n] = x[n]$. Hallar las raíces, escribir
$y_{zi}[n]$ y decir si el sistema es estable.

**3.** Un sistema tiene $h[n] = 3(0{,}8)^n u[n]$. ¿Es estable? Justificar por los
dos caminos (raíces y Ec. 5.57).

**4.** ¿Por qué el criterio de estabilidad es $|z| < 1$ y no
$\operatorname{Re}(z) < 0$? Nombrar los dos lugares geométricos.

**5.** $y[n+2] + y[n] = x[n+1]$. ¿Qué tipo de raíces tiene y qué forma toma
$y_{zi}[n]$? ¿Es estable?

**6.** En la Ec. (5.35), ¿por qué todas las condiciones son nulas menos la
última, y por qué la última vale $1/a_N$?

---

### Respuestas

**1.** La variable es $z$ y se supone $y_{zi}[n] = z^n$. (En continuo eran $s$ y
$e^{st}$.) Las raíces de $\sum a_m z^m = 0$ son los valores característicos.

**2.** $z^2 - 0{,}7z + 0{,}12 = 0$. Discriminante
$0{,}49 - 0{,}48 = 0{,}01$, raíz $0{,}1$:

$$z = \frac{0{,}7 \pm 0{,}1}{2} \Rightarrow z_1 = 0{,}4,\quad z_2 = 0{,}3$$

$$y_{zi}[n] = C_1(0{,}4)^n + C_2(0{,}3)^n$$

**Estable**: $|0{,}4| < 1$ y $|0{,}3| < 1$. Chequeo de la factorización:
$(z-0{,}4)(z-0{,}3) = z^2 - 0{,}7z + 0{,}12$ ✓.

**3.** **Por raíces:** $h[n] = 3(0{,}8)^n u[n]$ corresponde a $z = 0{,}8$, y
$|0{,}8| < 1$ ⟹ estable.

**Por la Ec. (5.57):**

$$\sum_{k=0}^{\infty} \lvert 3(0{,}8)^k\rvert = 3\sum_{k=0}^{\infty}(0{,}8)^k = \frac{3}{1-0{,}8} = 15 < \infty$$

Absolutamente sumable ⟹ estable. Los dos cierran.

**4.** Porque la forma supuesta es $z^n$, no $e^{st}$: lo que hace que $z^n$
decaiga es $|z| < 1$, mientras que lo que hace que $e^{st}$ decaiga es
$\operatorname{Re}(s) < 0$. Los dos lugares: el **semiplano izquierdo** del plano
$s$ y el **interior del círculo unitario** del plano $z$. El puente es
$z = e^{sT}$, que manda uno al otro.

**5.** $z^2 + 1 = 0 \Rightarrow z = \pm j$. Par **imaginario puro conjugado**,
con $\rho = |z| = 1$ y $\theta = \pi/2$:

$$y_{zi}[n] = A\cos\!\left(\frac{\pi n}{2}\right) + B\sin\!\left(\frac{\pi n}{2}\right)$$

**No es estable**: $|z| = 1$, justo sobre el círculo unitario. Es el caso
**marginalmente estable** que menciona el libro — oscila para siempre con
amplitud constante, período 4 muestras. El análogo continuo sería un par de polos
en el eje imaginario.

**6.** Las condiciones de la Ec. (5.35) no son las CI del problema: son las que
hacen que $h_f[n] = y_{zi}[n-1]u[n-1]$ satisfaga
$\sum a_m h_f[n+m] = \delta[n]$. El libro lo demuestra evaluando esa suma en
$n = 0$: los términos con $u[-1]$ se anulan, los $N-1$ primeros se anulan por las
condiciones nulas, y queda sólo $a_N\,y_{zi}[N-1]$. Para que eso dé
$\delta[0] = 1$, hace falta $y_{zi}[N-1] = 1/a_N$. **El $1/a_N$ es exactamente lo
que cancela el $a_N$ que quedó suelto.**
