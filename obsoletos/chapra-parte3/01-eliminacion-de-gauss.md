# Eliminación de Gauss — método y ejercicio resuelto

[TOC]

## La idea de fondo

Resolver $[A]\{x\} = \{b\}$ a lo bruto es difícil porque las $n$ incógnitas están
**acopladas**: no podés despejar ninguna sin conocer las otras.

Pero hay un caso en el que sí es fácil: cuando el sistema es **triangular superior**.

$$
\begin{aligned}
3x_1 - 0.1x_2 - 0.2x_3 &= 7.85 \\
7x_2 - 0.29x_3 &= -19.56 \\
10x_3 &= 70.08
\end{aligned}
$$

Acá la última ecuación tiene **una sola incógnita**: se despeja $x_3$ directo. Con ese
valor, la segunda queda con una sola incógnita y sale $x_2$. Y así hacia arriba.

**Todo el método es esto:** convertir el sistema en uno triangular que tenga **la misma
solución**, y después despejar de abajo hacia arriba.

### Por qué se puede hacer sin cambiar la solución

Porque hay tres operaciones que **no alteran el conjunto solución** de un sistema
(operaciones elementales de renglón):

1. Multiplicar una ecuación por una constante distinta de cero.
2. Sumarle a una ecuación un múltiplo de otra.
3. Intercambiar dos ecuaciones de lugar.

Gauss usa la **2** para triangular, y la **3** para el pivoteo. Son movimientos legales:
el sistema que queda al final es distinto en apariencia pero tiene exactamente las mismas
$x$.

## Las dos fases

### Fase 1 — Eliminación hacia adelante

Objetivo: poner ceros **debajo de la diagonal**, columna por columna, de izquierda a
derecha.

Para la columna $k$ (con **pivote** $a_{kk}$) y cada fila $i$ que esté **debajo**:

$$f = \frac{a_{ik}}{a_{kk}} \qquad\Longrightarrow\qquad \text{fila}_i \leftarrow \text{fila}_i - f \cdot \text{fila}_k$$

El factor $f$ está elegido justamente para que el elemento $a_{ik}$ se vuelva cero:
$a_{ik} - f \cdot a_{kk} = a_{ik} - \frac{a_{ik}}{a_{kk}} a_{kk} = 0$.

Se trabaja sobre la **matriz aumentada** $[A\,|\,b]$, porque el lado derecho tiene que
recibir las mismas operaciones que el lado izquierdo.

### Fase 2 — Sustitución hacia atrás

$$x_n = \frac{b_n}{a_{nn}}, \qquad
x_i = \frac{b_i - \displaystyle\sum_{j=i+1}^{n} a_{ij}\,x_j}{a_{ii}}$$

De abajo hacia arriba: en cada paso, todo lo que está a la derecha de $x_i$ ya se conoce.

### Vocabulario que la cátedra pide

| Término | Qué es |
|---|---|
| **Eliminación hacia adelante** | la fase 1, triangular la matriz |
| **Sustitución hacia atrás** | la fase 2, despejar desde $x_n$ hasta $x_1$ |
| **Ecuación pivote** | la fila con la que se elimina (la fila $k$) |
| **Coeficiente pivote** | el elemento $a_{kk}$, el que va en el denominador de $f$ |
| **Gauss simple** (*naive*) | sin pivoteo: se usa la diagonal tal como viene |

## Ejercicio resuelto — Ejemplo 9.5 de Chapra (p. 258)

> Resolver por eliminación de Gauss, con **seis cifras significativas**:
>
> $$
> \begin{aligned}
> 3x_1 - 0.1x_2 - 0.2x_3 &= 7.85 \\
> 0.1x_1 + 7x_2 - 0.3x_3 &= -19.3 \\
> 0.3x_1 - 0.2x_2 + 10x_3 &= 71.4
> \end{aligned}
> $$

### Paso 0 — Matriz aumentada

$$
\left[\begin{array}{ccc|c}
3 & -0.1 & -0.2 & 7.85 \\
0.1 & 7 & -0.3 & -19.3 \\
0.3 & -0.2 & 10 & 71.4
\end{array}\right]
$$

Pivote de esta columna: $a_{11} = 3$.

### Paso 1 — Eliminar $x_1$ de la fila 2

$$f_{21} = \frac{a_{21}}{a_{11}} = \frac{0.1}{3} = 0.0333333$$

$\text{fila}_2 \leftarrow \text{fila}_2 - 0.0333333 \cdot \text{fila}_1$, término a término:

$$
\begin{aligned}
a_{22} &= 7 - 0.0333333(-0.1) = 7 + 0.00333333 = 7.00333 \\
a_{23} &= -0.3 - 0.0333333(-0.2) = -0.3 + 0.00666667 = -0.293333 \\
b_2 &= -19.3 - 0.0333333(7.85) = -19.3 - 0.261667 = -19.5617
\end{aligned}
$$

> **Ojo con los signos.** Los coeficientes son negativos y el factor es positivo, así que
> restar un múltiplo negativo **suma**. Es el error número uno en este paso.

### Paso 2 — Eliminar $x_1$ de la fila 3

$$f_{31} = \frac{0.3}{3} = 0.1$$

$$
\begin{aligned}
a_{32} &= -0.2 - 0.1(-0.1) = -0.2 + 0.01 = -0.190000 \\
a_{33} &= 10 - 0.1(-0.2) = 10 + 0.02 = 10.0200 \\
b_3 &= 71.4 - 0.1(7.85) = 71.4 - 0.785 = 70.6150
\end{aligned}
$$

Primera columna lista:

$$
\left[\begin{array}{ccc|c}
3 & -0.1 & -0.2 & 7.85 \\
0 & 7.00333 & -0.293333 & -19.5617 \\
0 & -0.190000 & 10.0200 & 70.6150
\end{array}\right]
$$

### Paso 3 — Eliminar $x_2$ de la fila 3

Nuevo pivote: $a_{22} = 7.00333$.

$$f_{32} = \frac{-0.190000}{7.00333} = -0.0271302$$

$\text{fila}_3 \leftarrow \text{fila}_3 - (-0.0271302)\cdot \text{fila}_2$:

$$
\begin{aligned}
a_{33} &= 10.0200 - (-0.0271302)(-0.293333) = 10.0200 - 0.00795820 = \mathbf{10.0120} \\
b_3 &= 70.6150 - (-0.0271302)(-19.5617) = 70.6150 - 0.530714 = 70.0843
\end{aligned}
$$

> **Doble negativo.** $f_{32}$ es negativo y $a_{23}$ también, así que el producto es
> **positivo** y por lo tanto se **resta**. Si te da 10.0280 en vez de 10.0120, te comiste
> un signo.

Matriz triangular superior:

$$
\left[\begin{array}{ccc|c}
3 & -0.1 & -0.2 & 7.85 \\
0 & 7.00333 & -0.293333 & -19.5617 \\
0 & 0 & 10.0120 & 70.0843
\end{array}\right]
$$

**Termina la eliminación hacia adelante.**

### Paso 4 — Sustitución hacia atrás

Tercera ecuación, una sola incógnita:

$$x_3 = \frac{70.0843}{10.0120} = 7.00003$$

Segunda ecuación, con $x_3$ ya conocido:

$$7.00333\,x_2 - 0.293333(7.00003) = -19.5617$$

$$x_2 = \frac{-19.5617 + 2.05334}{7.00333} = \frac{-17.5084}{7.00333} = -2.50000$$

Primera ecuación, con $x_2$ y $x_3$ conocidos:

$$3x_1 - 0.1(-2.50000) - 0.2(7.00003) = 7.85$$

$$x_1 = \frac{7.85 - 0.250000 + 1.40001}{3} = \frac{9.00001}{3} = 3.00000$$

### Resultado

$$\boxed{\;x_1 = 3.00000 \qquad x_2 = -2.50000 \qquad x_3 = 7.00003\;}$$

La solución exacta es $x_1 = 3$, $x_2 = -2.5$, $x_3 = 7$. La diferencia en $x_3$ es
**error de redondeo** acumulado por trabajar con seis cifras.

### Paso 5 — Chequeo

Sustituir en las **ecuaciones originales**, no en las triangularizadas:

$$
\begin{aligned}
3(3) - 0.1(-2.5) - 0.2(7.00003) &= 9 + 0.25 - 1.40001 = 7.84999 \approx 7.85 \ \checkmark \\
0.1(3) + 7(-2.5) - 0.3(7.00003) &= 0.3 - 17.5 - 2.10001 = -19.3000 \ \checkmark \\
0.3(3) - 0.2(-2.5) + 10(7.00003) &= 0.9 + 0.5 + 70.0003 = 71.4003 \approx 71.4 \ \checkmark
\end{aligned}
$$

### Yapa — el determinante, gratis

Una vez triangularizada, el determinante es el **producto de la diagonal**:

$$D = 3 \times 7.00333 \times 10.0120 = 210.352$$

Como no hubo intercambios de renglones, no hay cambio de signo. Verificación por
cofactores sobre la matriz original:

$$D = 3(69.94) + 0.1(1.09) - 0.2(-2.12) = 209.82 + 0.109 + 0.424 = 210.353 \ \checkmark$$

$D \neq 0$ confirma que el sistema **no es singular** y la solución es única.

## ¿Y el pivoteo?

En este ejercicio **no hizo falta**, y conviene saber por qué:

- **Columna 1:** candidatos $|3|$, $|0.1|$, $|0.3|$ → el mayor ya está arriba.
- **Columna 2** (debajo del pivote): $|7.00333|$ vs $|-0.190000|$ → el mayor ya está arriba.

O sea: acá **Gauss simple y Gauss con pivoteo parcial dan exactamente lo mismo**. Pero
igual conviene **escribir en la hoja que verificaste el pivote en cada columna** — es
medio punto gratis y demuestra que sabés que el paso existe.

### Cuándo el pivoteo salva el ejercicio (Ejemplo 9.9, p. 268)

$$
\begin{aligned}
0.0003x_1 + 3.0000x_2 &= 2.0001 \\
1.0000x_1 + 1.0000x_2 &= 1.0000
\end{aligned}
$$

Solución exacta: $x_1 = 1/3$, $x_2 = 2/3$.

**Sin pivotear**, el pivote es $0.0003$, un número chiquito. Al normalizar, los
coeficientes explotan: $x_1 + 10\,000x_2 = 6\,667$. Después, al despejar

$$x_1 = \frac{2.0001 - 3(2/3)}{0.0003}$$

se **restan dos números casi iguales** (cancelación por resta) y se divide por algo
minúsculo, que amplifica el desastre:

| Cifras significativas | $x_1$ obtenido | Error relativo |
|---|---|---|
| 3 | −3.33 | 1 099 % |
| 4 | 0.0000 | 100 % |
| 5 | 0.30000 | 10 % |
| 6 | 0.330000 | 1 % |
| 7 | 0.3330000 | 0.1 % |

**Intercambiando las dos filas** (pivoteo parcial: $|1.0000| > |0.0003|$), el mismo
sistema da:

| Cifras significativas | $x_1$ obtenido | Error relativo |
|---|---|---|
| 3 | 0.333 | 0.1 % |
| 4 | 0.3333 | 0.01 % |
| 5 | 0.33333 | 0.001 % |

**Mismo sistema, mismas cuentas, mismo número de cifras.** Lo único que cambió fue el
orden de las filas. Ésa es toda la justificación del pivoteo parcial.

**La regla, entonces:** antes de eliminar con la columna $k$, mirá la columna $k$ desde la
fila $k$ **hacia abajo**, buscá el de **mayor valor absoluto** e intercambiá renglones
para ponerlo de pivote. Cada intercambio **cambia el signo del determinante**.

## Errores típicos en este tipo de ejercicio

- **Signos al restar múltiplos negativos.** El 90 % de los errores están acá.
- **Olvidar aplicar la operación al lado derecho** $b$. Por eso se trabaja con la matriz
  aumentada y no con $[A]$ sola.
- Pivotear y después **no cambiar el signo del determinante**.
- Buscar el mayor elemento en **toda la columna** en vez de solo **de la fila $k$ hacia
  abajo** (arriba ya hay ceros que no se pueden tocar).
- **Redondear demasiado pronto** en los pasos intermedios y culpar al método del
  resultado.
- Verificar la solución en el sistema **triangularizado** en lugar del **original**: así
  no se detecta un error de eliminación.

## Para practicar

Resolvé este por Gauss con pivoteo parcial, mostrando la matriz aumentada después de cada
columna, y calculá el determinante:

$$
\begin{aligned}
x_1 + x_2 - x_3 &= 4 \\
6x_1 + 2x_2 + 2x_3 &= 8 \\
-3x_1 + 4x_2 + x_3 &= 4
\end{aligned}
$$

Pista: en la primera columna **sí** hay que intercambiar ($|6| > |1|$), así que acordate
del signo del determinante. La solución da entera y los números son cómodos.

> **Respuesta, para chequear recién al final:** $x_1 = 1$, $x_2 = 2$, $x_3 = -1$, con
> $D = -48$. Si te dio $D = +48$, te olvidaste del cambio de signo por el intercambio de
> renglones.

## Nota: errata del libro

En el Ejemplo 9.5, la edición en español imprime el sistema triangular final como

    10.0200 x3 = 70.0843     ← mal

y repite 10.0200 en la división. **El valor correcto es 10.0120.** Se verifica de dos
formas: rehaciendo el paso 3, y dividiendo — el propio libro dice que
$x_3 = 7.00003$, y $70.0843 / 10.0200 = 6.99444$, mientras que
$70.0843 / 10.0120 = 7.00003$. El 10.0200 es el valor que tenía $a_{33}$ **antes** del
paso 3; quedó sin actualizar.
