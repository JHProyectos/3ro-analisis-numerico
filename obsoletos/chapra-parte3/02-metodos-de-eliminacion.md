# Los métodos de eliminación, uno por uno

[TOC]

## El panorama

Todos los métodos de la Parte 3 resuelven lo mismo, $[A]\{x\}=\{b\}$, pero se parten en
**dos familias con filosofías opuestas**:

```mermaid
flowchart TD
    A["[A]{x} = {b}"] --> B["METODOS EXACTOS<br/>buscan la respuesta exacta<br/>el redondeo la ensucia"]
    A --> C["METODOS APROXIMADOS<br/>suponen e iteran<br/>el redondeo no importa"]
    B --> D["Precursores<br/>grafico · Cramer<br/>eliminacion de incognitas"]
    B --> E["Eliminacion de Gauss<br/>simple · con pivoteo"]
    B --> F["Gauss-Jordan"]
    B --> G["Descomposicion LU<br/>Thomas · Cholesky"]
    C --> H["Jacobi"]
    C --> I["Gauss-Seidel<br/>con relajacion"]
```

La diferencia de fondo:

| | **Exactos** (eliminación) | **Aproximados** (iterativos) |
|---|---|---|
| Idea | manipular las ecuaciones hasta despejar | adivinar y corregir hasta que deje de cambiar |
| Pasos | un número **fijo** y conocido de antemano | los que hagan falta hasta cumplir $\varepsilon_s$ |
| Enemigo | el **error de redondeo**, que se acumula | la **divergencia**, si no hay dominancia diagonal |
| Precisión | la que permita la aritmética | **la que vos pidas** |
| Funcionan con | cualquier sistema no singular | solo los bien portados |

> Lo que sigue cubre la familia **exacta**. Gauss-Seidel y Jacobi son otra cosa y van
> aparte.

## El tronco común: eliminar incógnitas

Todos los métodos exactos son **la misma idea** llevada a distintos niveles de
sistematización. La idea, en dos pasos:

1. **Combinar ecuaciones** para hacer desaparecer incógnitas, hasta quedarte con una
   ecuación de una sola incógnita.
2. **Despejarla** y **volver hacia atrás** sustituyendo.

Lo único que cambia de un método al otro es **cuán lejos se lleva la eliminación** y
**qué se guarda del camino**.

### Por qué está permitido

Las tres **operaciones elementales de renglón** no cambian el conjunto solución:

1. Multiplicar una ecuación por una constante $\neq 0$.
2. Sumarle a una ecuación un múltiplo de otra.
3. Intercambiar dos ecuaciones.

Todo lo que viene usa solo estas tres.

## 1. Los precursores (sección 9.1)

Chapra los presenta como **didácticos**: sirven para entender, no para resolver.

### Método gráfico

Cada ecuación es una recta (en 2D) o un plano (en 3D); la solución es la intersección.
Para $n > 3$ no existe.

**Para qué sirve de verdad:** para *ver* los tres casos patológicos.

| Situación gráfica | Qué es | Determinante |
|---|---|---|
| Rectas que se cruzan | solución única | $D \neq 0$ |
| Rectas **paralelas** | no hay solución → **singular** | $D = 0$ |
| Rectas **superpuestas** | infinitas soluciones → **singular** | $D = 0$ |
| Rectas **casi paralelas** | **mal condicionado** | $D \approx 0$ |

Ésta es la imagen mental que hay que tener de "mal condicionado": el punto de corte
existe, pero moverle un pelo a una recta lo manda a la loma del orto.

### Regla de Cramer

$$x_i = \frac{D_i}{D}$$

donde $D_i$ es el determinante de $[A]$ con **la columna $i$ reemplazada por $\{b\}$**.

Para $2\times2$:

$$x_1 = \frac{b_1a_{22} - a_{12}b_2}{a_{11}a_{22} - a_{12}a_{21}}
\qquad
x_2 = \frac{a_{11}b_2 - b_1a_{21}}{a_{11}a_{22} - a_{12}a_{21}}$$

**Por qué no se usa:** hay que calcular $n+1$ determinantes de $n\times n$. Para $n=10$
eso son miles de millones de operaciones. El libro la califica de *"excesiva complejidad
de cálculo para más de tres ecuaciones"*.

**Pero sí hay que saberla**, porque deja claro de dónde sale todo: si $D = 0$ se divide
por cero (**singular**), y si $D \approx 0$ se divide por algo minúsculo
(**mal condicionado**). Cramer explica *por qué* el determinante es el termómetro del
sistema.

### Eliminación de incógnitas

El método del secundario: multiplicar ecuaciones por constantes, restarlas, despejar. Para
$2\times2$ sale a mano; para $n$ grande se vuelve un caos **porque no tiene un orden
fijo** — cada uno lo hace a su manera.

**Gauss es exactamente esto, pero con un orden sistemático.** Ésa es toda la diferencia.

## 2. Eliminación de Gauss simple (9.2)

El algoritmo. Dos fases sobre la **matriz aumentada** $[A\,|\,b]$:

**Eliminación hacia adelante** — ceros debajo de la diagonal, columna por columna:

$$f = \frac{a_{ik}}{a_{kk}} \qquad \text{fila}_i \leftarrow \text{fila}_i - f\cdot\text{fila}_k$$

**Sustitución hacia atrás** — de abajo hacia arriba:

$$x_n = \frac{b_n}{a_{nn}}, \qquad x_i = \frac{b_i - \sum_{j>i} a_{ij}x_j}{a_{ii}}$$

**"Simple" (*naive*) significa: sin pivoteo.** Se usa la diagonal tal como viene. Es la
versión desnuda, para aprender el mecanismo; el libro aclara que **no sirve como programa
real** porque no evita la división entre cero.

### Lo que sale gratis

El **determinante** es el producto de la diagonal de la matriz triangular:

$$D = a_{11}\cdot a'_{22}\cdot a''_{33}\cdots$$

Y de ahí el chequeo de singularidad: si en algún momento aparece un **cero en la
diagonal**, el determinante es cero y el sistema es singular.

## 3. Gauss con pivoteo parcial (9.4.2)

Mismo algoritmo, con **un paso agregado antes de cada columna**:

> Mirar la columna $k$ desde la fila $k$ **hacia abajo**, encontrar el elemento de **mayor
> valor absoluto**, e intercambiar renglones para que ése quede de pivote.

Resuelve **dos** problemas de un saque:

1. **División entre cero**, si el pivote era 0.
2. **Error de redondeo**, si el pivote era chico. Un pivote chico en el denominador de $f$
   genera factores enormes que amplifican todo lo que arrastren.

**Costo:** prácticamente nada, solo comparaciones. Por eso el libro dice que **todo
programa serio debe tenerlo**.

**Lo único que hay que recordar:** cada intercambio **cambia el signo del determinante**.

$$D = (-1)^p \cdot a_{11}\cdot a'_{22}\cdot a''_{33}\cdots \qquad (p = \text{intercambios})$$

### Pivoteo completo

Busca el mayor en **toda la submatriz** restante, intercambiando renglones **y columnas**.
Mejor numéricamente, pero al mover columnas **se reordenan las incógnitas** y hay que
llevar la cuenta. El libro: *"se usa en muy raras ocasiones"*. Saber que existe y en qué
se diferencia alcanza (es el objetivo 5 de la tabla PT3.1).

### Escalamiento (9.4.3)

Normalizar cada ecuación dividiéndola por su coeficiente mayor, para que coeficientes de
magnitudes muy distintas (microvoltios y kilovoltios en el mismo sistema) no engañen al
criterio de pivoteo.

**La sutileza que el libro remarca:** escalar de verdad **introduce** error de redondeo.
Lo recomendado es usar los valores escalados **solo para decidir el pivote**, y hacer las
cuentas con los coeficientes originales.

## 4. Gauss-Jordan (9.7)

Dos cambios respecto de Gauss:

1. Cada renglón se **normaliza** (se divide por su pivote), así que la diagonal queda de
   unos.
2. La incógnita se elimina de **todas** las otras ecuaciones, no solo de las de abajo —
   también hacia arriba.

Resultado: en vez de una triangular queda la **matriz identidad**, y el lado derecho **es
directamente la solución**. No hace falta sustitución hacia atrás.

$$
\left[\begin{array}{ccc|c}
1 & 0 & 0 & x_1 \\
0 & 1 & 0 & x_2 \\
0 & 0 & 1 & x_3
\end{array}\right]
$$

**Se ve más lindo pero es peor.** El libro: *"la técnica de Gauss-Jordan involucra
aproximadamente **50 por ciento más operaciones**"*. Eliminar hacia arriba es trabajo
extra que la sustitución hacia atrás hace mucho más barato.

> **Pregunta clásica de examen** (objetivo 6 de la tabla PT3.1): *¿cuál es la diferencia
> fundamental entre Gauss y Gauss-Jordan, y cuál es más eficiente?*
> Respuesta: Gauss-Jordan elimina en ambos sentidos y normaliza, llegando a la identidad;
> Gauss solo elimina hacia abajo y termina con sustitución hacia atrás. **Gauss es más
> eficiente**, por ~50 %.

Dónde **sí** conviene Gauss-Jordan: para calcular la **matriz inversa** a mano, poniendo
$[A\,|\,I]$ y barriendo hasta $[I\,|\,A^{-1}]$.

## 5. Descomposición LU (10.1)

El salto conceptual de la parte.

**La observación:** en Gauss, la eliminación hacia adelante toca **solo a $[A]$**. El lado
derecho $\{b\}$ se limita a recibir las mismas operaciones. Entonces, si vas a resolver el
mismo $[A]$ con varios $\{b\}$ distintos, estás **rehaciendo la misma eliminación una y
otra vez** al pedo.

LU separa las dos cosas:

$$[A] = [L][U]$$

$$[L]\{d\} = \{b\} \quad\text{(hacia adelante)} \qquad [U]\{x\} = \{d\} \quad\text{(hacia atrás)}$$

**Y acá está la clave que hace que todo encaje:** no hay que calcular nada nuevo.

- $[U]$ **es** la matriz triangular con la que terminó la eliminación de Gauss.
- $[L]$ **son los factores $f$** que fuiste usando, puestos en su lugar, con unos en la
  diagonal.

$$[L] = \begin{bmatrix} 1 & 0 & 0 \\ f_{21} & 1 & 0 \\ f_{31} & f_{32} & 1 \end{bmatrix}$$

O sea: **LU es eliminación de Gauss en la que no tirás a la basura los factores**. Mismo
trabajo, misma cuenta; lo único que cambia es que guardás el recibo.

De ahí sale lo demás del capítulo 10:

- **Matriz inversa:** resolver $[A]\{x\} = \{e_j\}$ para cada columna de la identidad. Son
  $n$ lados derechos sobre la misma $[A]$ → el caso exacto para el que LU existe.
- **Thomas** (11.1.1): LU para tridiagonales, guardando tres vectores en vez de la matriz.
- **Cholesky** (11.1.2): LU para simétricas, $[A] = [L][L]^T$ — los factores son
  traspuestos uno del otro, así que se hace **la mitad del trabajo**.

## El mismo sistema por Gauss y por Gauss-Jordan

Para ver la diferencia concreta, el Ejemplo 9.5 (que es también el Ejemplo 9.12 del
libro), con seis cifras significativas:

$$
\begin{aligned}
3x_1 - 0.1x_2 - 0.2x_3 &= 7.85 \\
0.1x_1 + 7x_2 - 0.3x_3 &= -19.3 \\
0.3x_1 - 0.2x_2 + 10x_3 &= 71.4
\end{aligned}
$$

### Por Gauss

Una sola barrida hacia abajo:

$$
\left[\begin{array}{ccc|c}
3 & -0.1 & -0.2 & 7.85 \\
0 & 7.00333 & -0.293333 & -19.5617 \\
0 & 0 & 10.0120 & 70.0843
\end{array}\right]
$$

y después sustitución hacia atrás: $x_3 = 7.00003$, $x_2 = -2.50000$, $x_1 = 3.00000$.

### Por Gauss-Jordan

**Normalizar fila 1** (÷3) y eliminar $x_1$ de las filas 2 y 3:

$$
\left[\begin{array}{ccc|c}
1 & -0.0333333 & -0.0666667 & 2.61667 \\
0 & 7.00333 & -0.293333 & -19.5617 \\
0 & -0.190000 & 10.0200 & 70.6150
\end{array}\right]
$$

**Normalizar fila 2** (÷7.00333) y eliminar $x_2$ de la fila 3 **y también de la fila 1**:

$$
\left[\begin{array}{ccc|c}
1 & 0 & -0.0680629 & 2.52356 \\
0 & 1 & -0.0418849 & -2.79320 \\
0 & 0 & 10.0120 & 70.0843
\end{array}\right]
$$

**Normalizar fila 3** (÷10.0120) y eliminar $x_3$ de las filas 1 **y** 2:

$$
\left[\begin{array}{ccc|c}
1 & 0 & 0 & 3.00000 \\
0 & 1 & 0 & -2.50000 \\
0 & 0 & 1 & 7.00003
\end{array}\right]
$$

La solución se lee directo. **Mismo resultado, más cuentas:** Gauss-Jordan hizo tres
normalizaciones y tres eliminaciones extra hacia arriba.

### Y el LU del mismo sistema, gratis

Los factores que se usaron en Gauss fueron $f_{21}=0.0333333$, $f_{31}=0.1$,
$f_{32}=-0.0271302$. Entonces, sin calcular nada nuevo:

$$[L] = \begin{bmatrix} 1 & 0 & 0 \\ 0.0333333 & 1 & 0 \\ 0.1 & -0.0271302 & 1 \end{bmatrix}
\qquad
[U] = \begin{bmatrix} 3 & -0.1 & -0.2 \\ 0 & 7.00333 & -0.293333 \\ 0 & 0 & 10.0120 \end{bmatrix}$$

Verificación, $[L][U] = [A]$, elemento por elemento:

$$
\begin{aligned}
(LU)_{22} &= 0.0333333(-0.1) + 1(7.00333) = -0.00333 + 7.00333 = 7 \ \checkmark \\
(LU)_{32} &= 0.1(-0.1) + (-0.0271302)(7.00333) = -0.01 - 0.19 = -0.2 \ \checkmark \\
(LU)_{33} &= 0.1(-0.2) + (-0.0271302)(-0.293333) + 10.0120 = 10.0000 \ \checkmark
\end{aligned}
$$

## Por qué importa el costo

El libro cuenta **FLOP** (operaciones de punto flotante). Para Gauss simple:

$$\text{Eliminación} \approx \frac{2n^3}{3} \qquad \text{Sustitución hacia atrás} \approx n^2$$

Total: $\dfrac{2n^3}{3} + O(n^2)$.

Lo interesante es **cómo se reparte** ese trabajo (tabla 9.1 del libro):

| $n$ | Eliminación | Sustitución | % debido a la eliminación |
|---|---|---|---|
| 10 | 375 | 55 | 87.21 % |
| 100 | 338 250 | 5 050 | 98.53 % |
| 1 000 | 3.34 × 10⁸ | 500 500 | 99.85 % |

**Dos conclusiones que valen para todo el capítulo:**

1. **Casi todo el costo está en la eliminación**, no en la sustitución. Por eso vale la
   pena guardarla (LU) y por eso Gauss-Jordan, que agrega eliminación, es el peor negocio.
2. El costo crece como $n^3$: **duplicar el tamaño del sistema lo hace 8 veces más caro.**
   De ahí que para sistemas enormes se abandone la exactitud y se pase a iterar.

## Tabla comparativa

| Método | Hasta dónde elimina | Termina en | Sustitución atrás | Costo | Cuándo usarlo |
|---|---|---|---|---|---|
| **Gráfico** | — | intersección | — | — | solo para visualizar |
| **Cramer** | — | cocientes de determinantes | — | prohibitivo | $n \leq 3$, o para entender $D$ |
| **Elim. de incógnitas** | ad hoc | una incógnita | sí | — | $n \leq 3$ a mano |
| **Gauss simple** | debajo de la diagonal | triangular | **sí** | $2n^3/3$ | aprender el mecanismo |
| **Gauss + pivoteo** | ídem, con intercambios | triangular | **sí** | $2n^3/3$ | **el estándar a mano** |
| **Gauss-Jordan** | arriba **y** abajo, normalizando | identidad | **no** | +50 % | inversa a mano |
| **LU** | debajo, **guardando los $f$** | $[L]$ y $[U]$ | sí, dos veces | $2n^3/3$ una vez | **varios $\{b\}$**, inversa |
| **Thomas** | solo la subdiagonal | tridiagonal | sí | $O(n)$ | tridiagonales |
| **Cholesky** | debajo, simétrico | $[L][L]^T$ | sí | $n^3/3$ | simétricas definidas positivas |

## Lo que conviene tener claro para el examen

- **Gauss y Gauss-Jordan difieren en dos cosas:** Gauss-Jordan normaliza y elimina en
  ambos sentidos. Gauss es ~50 % más eficiente.
- **LU no es un método nuevo:** es Gauss guardando los factores. $[U]$ es la triangular
  final y $[L]$ son los $f$.
- **El pivoteo es casi gratis** (solo comparaciones) y arregla división entre cero **y**
  redondeo. Cambia el signo del determinante.
- **El determinante sale del producto de la diagonal** de la triangular, con
  $(-1)^{\text{intercambios}}$.
- **$D=0$ ⟺ singular.** $D \approx 0$ ⟺ mal condicionado.
- **El cuello de botella es la eliminación** (más del 87 % del trabajo ya con $n=10$), y
  crece como $n^3$.
- **Escalamiento:** usarlo para **elegir el pivote**, no para hacer las cuentas.
