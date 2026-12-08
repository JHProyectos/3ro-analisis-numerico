# Parte 3 de Chapra — Ecuaciones algebraicas lineales

[TOC]

## Antes que nada: la materia cambió de tema

Todo lo que veníamos trabajando (entrada cero, convolución, Laplace, polos) salía del
libro de **Mata Hernández** y era, en los hechos, *Señales y Sistemas*. Eso fue el
Parcial 1.

Lo que arranca ahora es **métodos numéricos clásicos de verdad**, con el libro de
**Chapra & Canale, *Métodos numéricos para ingenieros*, 5ª edición** (McGraw-Hill, 2007),
que ya está en la carpeta. La **Parte Tres** va de la **página 233 a la 351** e incluye
los **capítulos 9 a 12**.

Son dos mundos distintos: acá no hay `h(t)`, ni `H(s)`, ni `u(t)`. Acá hay **matrices,
pivotes y cifras significativas**. No busques continuidad con lo anterior, no la hay.

## El problema que resuelve toda la Parte 3

Uno solo, y conviene tenerlo clavado:

$$[A]\{x\} = \{b\}$$

Es decir, encontrar los valores $x_1, x_2, \dots, x_n$ que satisfacen **simultáneamente**
un sistema de $n$ ecuaciones lineales:

$$
\begin{aligned}
a_{11}x_1 + a_{12}x_2 + \cdots + a_{1n}x_n &= b_1 \\
a_{21}x_1 + a_{22}x_2 + \cdots + a_{2n}x_n &= b_2 \\
&\ \ \vdots \\
a_{n1}x_1 + a_{n2}x_2 + \cdots + a_{nn}x_n &= b_n
\end{aligned}
$$

El contraste que hace el libro: en la **Parte 2** (raíces de ecuaciones) se buscaba *un*
valor de $x$ que cumpliera *una* ecuación $f(x)=0$. Acá son $n$ incógnitas y $n$
ecuaciones **acopladas**: no se pueden resolver de a una porque cada parte del sistema
depende de las otras.

Lo que significa cada letra, en la interpretación física del libro:

| Símbolo | Qué representa |
|---|---|
| $x_i$ | la **respuesta** de cada componente (lo que buscás) |
| $a_{ij}$ | las **propiedades del sistema**: cómo interactúan los componentes entre sí |
| $b_i$ | las **funciones forzadas**: los estímulos externos que entran al sistema |

Esta lectura "propiedades / estímulo / respuesta" es la misma de Señales y Sistemas, solo
que ahora es matricial y estática. Es el único puente real entre las dos mitades de la
materia.

## El mapa de los cuatro capítulos

| Cap. | Título | Páginas | Qué aporta |
|---|---|---|---|
| **9** | Eliminación de Gauss | 247–281 | El método base. Todo lo demás se cuelga de acá |
| **10** | Descomposición LU e inversión de matrices | 282–304 | Gauss reformulado para reusar; inversa; condición |
| **11** | Matrices especiales y Gauss-Seidel | 305–326 | Casos eficientes + el método iterativo |
| **12** | Estudio de casos | 327–348 | Aplicaciones: reactores, armaduras, circuitos, masa-resorte |

Y además:

- **PT3.1 Motivación** (p. 233) — por qué importa.
- **PT3.2 Antecedentes matemáticos** (p. 236) — **repaso de álgebra matricial**. Si las
  matrices te quedaron lejas, esto es lectura obligada antes de cualquier otra cosa.
- **PT3.3 Orientación** (p. 244) — el libro mismo lista los **14 objetivos de estudio**
  de la parte (tabla PT3.1). Es, literalmente, el temario.
- **Epílogo PT3.4–PT3.6** (p. 349) — **tabla PT3.2** comparativa de métodos y **tabla
  PT3.3** con todos los algoritmos resumidos. El libro dice textual que esa sección
  *"puede usarse antes de los exámenes"*. Tomarle la palabra.

## Lo que hay que saber de antes (PT3.2)

El libro da por supuesto, y si no lo tenés fresco conviene repasarlo primero:

- **Notación matricial**: $a_{ij}$ = renglón $i$, columna $j$. El primer subíndice **siempre** es la fila.
- Tipos: fila, columna, cuadrada, **diagonal**, **identidad**, triangular superior / inferior, **bandeada**, **simétrica**.
- Operaciones: suma, producto por escalar, **multiplicación de matrices** (y que **no es conmutativa**: $[A][B] \neq [B][A]$).
- **Transpuesta** $[A]^T$, **traza**, **determinante**.
- **Inversa** $[A]^{-1}$, definida por $[A][A]^{-1} = [I]$.
- **Matriz aumentada** $[A\,|\,b]$: es el formato de trabajo de todo el capítulo 9.

De la **Parte 1** se reciclan dos ideas que vuelven todo el tiempo:

- **Cifras significativas** y **error relativo porcentual**.
- **Error de redondeo**: acá deja de ser una curiosidad y se vuelve el enemigo principal.

## Capítulo 9 — Eliminación de Gauss

### 9.1 Sistemas chicos ($n \leq 3$)

Tres métodos "de lápiz", que el libro presenta como didácticos:

- **Método gráfico**: cada ecuación es una recta; la solución es la intersección. Sirve
  sobre todo para **ver** qué es un sistema singular (rectas paralelas) y uno **mal
  condicionado** (rectas casi paralelas).
- **Regla de Cramer**: $x_i = D_i / D$, donde $D_i$ es el determinante con la columna $i$
  reemplazada por $\{b\}$. Inviable para $n > 3$.
- **Eliminación de incógnitas**: el antepasado directo de Gauss.

### 9.2 Eliminación de Gauss simple

Dos fases. Esto es **el** algoritmo de toda la parte:

1. **Eliminación hacia adelante**: convertir $[A]$ en triangular superior. Para cada
   pivote $a_{kk}$ y cada fila $i > k$:

   $$f = \frac{a_{ik}}{a_{kk}} \qquad \text{fila}_i \leftarrow \text{fila}_i - f \cdot \text{fila}_k$$

2. **Sustitución hacia atrás**: desde la última ecuación hacia arriba.

   $$x_n = \frac{b_n}{a_{nn}}, \qquad
   x_i = \frac{b_i - \displaystyle\sum_{j=i+1}^{n} a_{ij}x_j}{a_{ii}}$$

**Vocabulario que el libro pide de memoria** (objetivo 2 de la tabla PT3.1): *eliminación
hacia adelante*, *sustitución hacia atrás*, *ecuación pivote*, *coeficiente pivote*.

### 9.3 Dificultades

Las cuatro que lista:

- **División entre cero**: el pivote da 0. Puede pasar aunque el sistema tenga solución.
- **Errores de redondeo**: se acumulan porque cada fila arrastra las operaciones anteriores.
- **Sistemas mal condicionados**: un cambio chico en los coeficientes produce un cambio
  **enorme** en la solución. Gráficamente: rectas casi paralelas.
- **Sistemas singulares**: no tienen solución única. **Su determinante es cero.**

**El truco del determinante** (objetivo 4): una vez triangularizada la matriz, el
determinante es el **producto de la diagonal**, con un cambio de signo por cada
intercambio de renglones hecho en el pivoteo.

$$D = (-1)^{p} \cdot a_{11} \cdot a'_{22} \cdot a''_{33} \cdots$$

### 9.4 Cómo arreglarlo

- **Más cifras significativas** — paliativo, no solución.
- **Pivoteo parcial**: antes de eliminar con la fila $k$, buscar en la columna $k$ el
  elemento de **mayor valor absoluto** de ahí hacia abajo e **intercambiar renglones**.
  Es la técnica central del capítulo. El **pivoteo completo** también intercambia
  columnas; casi nunca se usa porque obliga a renumerar incógnitas.
- **Escalamiento**: normalizar cada ecuación por su coeficiente mayor. Ojo: el libro
  advierte que conviene usarlo **solo como criterio para elegir pivote**, conservando los
  coeficientes originales para las cuentas, porque escalar de verdad **mete** error de
  redondeo.

### 9.7 Gauss-Jordan

Variante: en lugar de triangular, se normaliza y se elimina **hacia arriba y hacia
abajo**, llegando a la **identidad**. No hace falta sustitución hacia atrás, pero cuesta
**~50 % más de operaciones**. Pregunta típica de examen: *cuál es más eficiente y por
qué* (objetivo 6).

## Capítulo 10 — Descomposición LU e inversa

### 10.1 LU

La idea: separar la eliminación (que solo toca $[A]$) de la sustitución (que toca
$\{b\}$).

$$[A] = [L][U]$$

con $[L]$ triangular inferior y $[U]$ triangular superior. Entonces $[A]\{x\}=\{b\}$ se
parte en dos pasos baratos:

$$[L]\{d\} = \{b\} \quad \text{(sustitución hacia adelante)}$$
$$[U]\{x\} = \{d\} \quad \text{(sustitución hacia atrás)}$$

**Para qué sirve**: si tenés que resolver el mismo $[A]$ con **muchos $\{b\}$ distintos**,
descomponés una sola vez y después cada $\{b\}$ cuesta casi nada. Con Gauss común
repetirías toda la eliminación cada vez.

Los factores de eliminación de Gauss **son** los elementos de $[L]$ — ese es el
"reconocer cómo Gauss se formula como LU" del objetivo 7. El libro también ve el método
de **Crout**.

### 10.2 La matriz inversa

Se calcula resolviendo $n$ sistemas con el mismo $[A]$ y como lado derecho las columnas
de la identidad:

$$[A]\{x\} = \{e_j\} \quad \Rightarrow \quad \text{columna } j \text{ de } [A]^{-1}$$

Acá se ve por qué LU vale la pena: son $n$ lados derechos sobre la misma matriz.

**Interpretación física** (objetivo 9): el elemento $a^{-1}_{ij}$ dice **cuánto responde
el componente $i$ ante un estímulo unitario aplicado en el componente $j$**. Es un
análisis de respuesta al estímulo, columna por columna.

### 10.3 Condición del sistema

**Normas** (una medida del "tamaño" de una matriz) y el **número de condición**:

$$\text{Cond}[A] = \|A\| \cdot \|A^{-1}\| \ \geq 1$$

Cuanto más grande, peor condicionado. La regla práctica del libro: si
$\text{Cond}[A] \approx 10^{c}$ y los coeficientes se conocen con $t$ cifras
significativas, la solución puede ser confiable solo hasta $t - c$ cifras.

## Capítulo 11 — Matrices especiales y Gauss-Seidel

### 11.1 Matrices especiales

- **Bandeadas**: $a_{ij} = 0$ si $|i - j| > \text{HBW}$. Se definen el **ancho de banda**
  $BW$ y el **ancho de media banda** $HBW$, con $BW = 2\,HBW + 1$.
- **Tridiagonales** ($BW = 3$) → **algoritmo de Thomas**: es una LU adaptada, con los
  mismos tres pasos (descomposición, sustitución adelante, sustitución atrás), pero
  guardando solo **tres vectores** en lugar de la matriz entera. Aparecen todo el tiempo
  al discretizar ecuaciones diferenciales.
- **Simétricas** → **descomposición de Cholesky**: $[A] = [L][L]^T$. Los factores son
  traspuestos uno del otro, así que se hace **la mitad del trabajo**. Fórmulas de
  recurrencia para el renglón $k$:

  $$l_{ki} = \frac{a_{ki} - \displaystyle\sum_{j=1}^{i-1} l_{ij}\,l_{kj}}{l_{ii}}
  \qquad
  l_{kk} = \sqrt{\,a_{kk} - \sum_{j=1}^{k-1} l_{kj}^{2}\,}$$

  Si la matriz es **definida positiva** nunca hay raíz de negativo y **no hace falta
  pivotear**.

### 11.2 Gauss-Seidel

El único método **iterativo (aproximado)** de la parte. Cambia por completo de filosofía:
en vez de hacer cuentas exactas afectadas por redondeo, se **supone** una solución y se
**itera** hasta la precisión que vos pidas.

Se despeja cada incógnita de su propia ecuación:

$$x_i^{(nuevo)} = \frac{b_i - \displaystyle\sum_{j \neq i} a_{ij}\,x_j}{a_{ii}}$$

**La clave de Gauss-Seidel**: cada valor recién calculado se usa **inmediatamente** en la
ecuación siguiente, dentro de la misma iteración. (Si en cambio guardás todos los nuevos
valores para la iteración siguiente, eso es **iteración de Jacobi** — más lenta, el libro
la menciona para contrastar.)

**Criterio de paro**, con el error relativo porcentual aproximado de la Parte 1:

$$\varepsilon_{a,i} = \left| \frac{x_i^{\,j} - x_i^{\,j-1}}{x_i^{\,j}} \right| \times 100\,\% < \varepsilon_s$$

**Convergencia** (objetivo 13): está garantizada si el sistema es **diagonalmente
dominante**, es decir, si en cada fila

$$|a_{ii}| > \sum_{j \neq i} |a_{ij}|$$

Si no lo es, puede diverger. A veces alcanza con **reordenar las ecuaciones** para
lograrlo.

**Relajación** (objetivo 14): después de calcular cada $x_i$, se mezcla con el valor viejo

$$x_i^{(nuevo)} \leftarrow \lambda\, x_i^{(nuevo)} + (1 - \lambda)\, x_i^{(viejo)}$$

- $0 < \lambda < 1$ → **bajorrelajación**: frena el cambio. Sirve para hacer converger un
  sistema que oscilaba o divergía.
- $1 < \lambda < 2$ → **sobrerrelajación** (SOR): empuja el cambio. Acelera un sistema que
  ya converge pero lento.
- $\lambda = 1$ → Gauss-Seidel común.

## Capítulo 12 — Estudio de casos

Cuatro aplicaciones, una por rama de la ingeniería. Para Sistemas no son el centro, pero
muestran de dónde salen las matrices:

| Sección | Aplicación |
|---|---|
| 12.1 | Reactores químicos acoplados en estado estacionario |
| 12.2 | Armadura estáticamente determinada |
| 12.3 | **Corrientes y voltajes en circuitos con resistores** |
| 12.4 | Sistemas masa-resorte |

El de **circuitos** (12.3) es el más cercano a lo que ya viste: leyes de Kirchhoff → un
sistema lineal. Es el candidato más probable a caer en un parcial de Sistemas.

## Cómo elegir el método

```mermaid
flowchart TD
    A["Sistema [A]{x}={b}"] --> B{"n <= 3 y es a mano?"}
    B -- "Si" --> C["Grafico o Cramer<br/>solo didactico"]
    B -- "No" --> D{"Un solo lado derecho {b}?"}
    D -- "Si" --> E["Eliminacion de Gauss<br/>con pivoteo parcial"]
    D -- "No, varios b o quiero la inversa" --> F["Descomposicion LU"]
    A --> G{"La matriz es especial?"}
    G -- "Tridiagonal" --> H["Algoritmo de Thomas"]
    G -- "Simetrica definida positiva" --> I["Cholesky"]
    G -- "Grande y dispersa" --> J{"Diagonalmente dominante?"}
    J -- "Si" --> K["Gauss-Seidel<br/>con relajacion si hace falta"]
    J -- "No" --> L["Reordenar filas<br/>o volver a eliminacion"]
```

Resumen de la tabla PT3.2 del libro:

| Método | Precisión | Rango | Comentario del libro |
|---|---|---|---|
| Gráfico | Pobre | Limitado | Didáctico |
| Cramer | Afectada por redondeo | Limitado | Complejidad excesiva para $n>3$ |
| Gauss con pivoteo parcial | Afectada por redondeo | General | Programación moderada |
| **Descomposición LU** | Afectada por redondeo | General | **"Método de eliminación preferido"**; permite la inversa |
| Gauss-Seidel | Excelente | Solo diagonalmente dominantes | Puede no converger |

## Qué practicar a mano

Lo que razonablemente puede caer en un parcial, ordenado por probabilidad:

- [ ] **Gauss con pivoteo parcial** sobre un $3\times3$, mostrando la matriz aumentada paso a paso.
- [ ] **Determinante** a partir de la triangular, cuidando el signo por los intercambios.
- [ ] **Descomposición LU** de un $3\times3$ y resolución con **dos** lados derechos distintos.
- [ ] **Matriz inversa** de un $3\times3$ por LU, e interpretar un elemento $a^{-1}_{ij}$.
- [ ] **Gauss-Seidel**: dos o tres iteraciones con $\varepsilon_a$ calculado en cada una.
- [ ] **Verificar dominancia diagonal** y reordenar filas para conseguirla.
- [ ] **Thomas** sobre un sistema tridiagonal chico.
- [ ] **Cholesky** de una simétrica $3\times3$.
- [ ] **Número de condición** y cuántas cifras significativas sobreviven.

## Errores típicos a vigilar

- Olvidar que el **pivoteo cambia el signo del determinante**.
- En Gauss-Seidel, usar los valores **viejos** dentro de la misma iteración: eso es
  Jacobi, no Gauss-Seidel.
- Confundir **diagonalmente dominante** ($|a_{ii}| > \sum|a_{ij}|$, estricto y por fila)
  con "el mayor de la fila".
- Aplicar Gauss-Seidel sin chequear dominancia y dar por buena una divergencia.
- En LU, mezclar cuál sistema se resuelve hacia adelante ($[L]\{d\}=\{b\}$) y cuál hacia
  atrás ($[U]\{x\}=\{d\}$).
- No arrastrar **todas** las cifras en la eliminación y después culpar al método.
- En Cholesky, olvidar que la diagonal lleva **raíz cuadrada**.

## Vocabulario nuevo

| Término | Qué es |
|---|---|
| Eliminación hacia adelante | Fase 1 de Gauss: triangular la matriz |
| Sustitución hacia atrás | Fase 2: despejar desde $x_n$ hacia $x_1$ |
| Ecuación / coeficiente pivote | La fila y el elemento diagonal con los que se elimina |
| Pivoteo parcial | Intercambiar renglones para que el pivote sea el mayor en valor absoluto |
| Escalamiento | Normalizar cada ecuación por su coeficiente mayor |
| Mal condicionado | Pequeño cambio en $[A]$ → gran cambio en $\{x\}$ |
| Singular | Determinante cero, sin solución única |
| Matriz aumentada | $[A\,|\,b]$, la matriz de trabajo |
| Bandeada / HBW | Ceros fuera de una banda alrededor de la diagonal |
| Diagonalmente dominante | $|a_{ii}| > \sum_{j \neq i} |a_{ij}|$ en cada fila |
| Definida positiva | Simétrica con todos los pivotes positivos; Cholesky siempre funciona |
| Norma | Medida del "tamaño" de una matriz o un vector |
| Número de condición | $\|A\| \cdot \|A^{-1}\|$; cuánto amplifica el error |
| Relajación $\lambda$ | Factor de mezcla entre el valor nuevo y el viejo |

## Por dónde empezar a leer

1. **PT3.2** (p. 236) si el álgebra matricial no está fresca.
2. **Tabla PT3.1** (p. 246): los 14 objetivos. Es la lista de control.
3. **9.2** (p. 254): eliminación de Gauss simple, con el ejemplo 9.5 resuelto.
4. **9.4.2** (p. 267): pivoteo parcial.
5. **10.1** (p. 282): LU.
6. **11.2** (p. 310): Gauss-Seidel.
7. **Epílogo** (p. 349): tablas PT3.2 y PT3.3, para repasar antes del parcial.
