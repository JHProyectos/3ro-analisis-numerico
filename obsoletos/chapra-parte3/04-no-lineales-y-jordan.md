# Sistemas no lineales y Gauss-Jordan (Chapra 9.6 y 9.7)

[TOC]

**Libro:** Chapra & Canale, 5ª ed., sección 9.6 (pp. 275–277) y 9.7 (pp. 277–279); PDF = página + 24. La 9.6 se apoya en las secciones **6.2** (Newton-Raphson de una variable, p. 148) y **6.5** (sistemas no lineales, pp. 162–167), así que acá van resumidas.

**Mitad:** Chapra. Entra como **teoría**, así que este archivo deja **respuestas modelo redactadas** para la hoja. Las cuentas están para entender, y por si cae una iteración.

**Es el punto 8 del plan del Parcial 2.**

## 1. Dónde encaja

Todo el cap. 9 resuelve sistemas **lineales**: $a_1x_1 + a_2x_2 + \dots + a_nx_n = b$, con $a$ y $b$ constantes. Un sistema es **no lineal** si alguna ecuación no tiene esa forma: aparecen productos de incógnitas, potencias, senos, exponenciales.

Ejemplo del libro (Ec. 6.16), que se usa en toda la sección:

$$u(x, y) = x^2 + xy - 10 = 0 \qquad v(x, y) = y + 3xy^2 - 57 = 0$$

Una solución es $x = 2$, $y = 3$.

**La idea central de 9.6:** un sistema no lineal no se resuelve directo, pero se puede **linealizar** alrededor de un valor aproximado. Eso da un sistema **lineal**, que se resuelve con **Gauss**, y se repite. Por eso la sección está en este capítulo: la eliminación de Gauss es el motor de cada iteración.

## 2. Repaso: Newton-Raphson de una variable (6.2)

**Si no viste el cap. 6, esta sección es lo mínimo indispensable.**

Para encontrar una raíz de $f(x) = 0$: desde un valor $x_i$, se traza la **tangente** a la curva en $[x_i, f(x_i)]$. Donde la tangente corta el eje $x$ está la nueva aproximación.

$$x_{i+1} = x_i - \frac{f(x_i)}{f'(x_i)} \qquad \text{(Ec. 6.6)}$$

**Deducción por Taylor** (la que se generaliza): truncando la serie de Taylor en el primer orden,

$$f(x_{i+1}) \approx f(x_i) + (x_{i+1} - x_i)\,f'(x_i)$$

En la raíz, $f(x_{i+1}) = 0$. Despejando $x_{i+1}$ sale la Ec. 6.6.

**Ejemplo 6.3:** $f(x) = e^{-x} - x$, con $x_0 = 0$ y $f'(x) = -e^{-x} - 1$.

| $i$ | $x_i$ | $\varepsilon_t$ |
|---|---|---|
| 0 | 0 | 100 % |
| 1 | 0.500000000 | 11.8 % |
| 2 | 0.566311003 | 0.147 % |
| 3 | 0.567143165 | 0.0000220 % |

**Converge muy rápido** (cuadráticamente: la cantidad de cifras correctas más o menos se duplica en cada iteración). Pero **no hay un criterio general de convergencia**: puede diverger u oscilar si el valor inicial está lejos, y si $f'(x_i) = 0$ divide por cero (la tangente es horizontal y nunca corta el eje).

## 3. Primer intento: iteración de punto fijo para sistemas (6.5.1)

La sección 9.6 no lo trata (está en 6.5.1), pero el plan lo nombra y sirve de contraste.

**Idea:** despejar una incógnita de cada ecuación y usar el resultado como fórmula de iteración.

**Ejemplo 6.10**, desde $x = 1.5$, $y = 3.5$:

- **Despeje 1:** $x = \dfrac{10 - x^2}{y}$ y $y = 57 - 3xy^2$. Da $x = 2.21429$, $y = -24.37516$, y después $x = -0.20910$, $y = 429.709$. **Diverge.**
- **Despeje 2:** $x = \sqrt{10 - xy}$ y $y = \sqrt{\dfrac{57 - y}{3x}}$. Da $(2.17945,\ 2.86051)$, después $(1.94053,\ 3.04955)$. **Converge** a $(2, 3)$.

**Conclusión del libro:** la convergencia **depende de cómo se despeje**, y aun así puede diverger si los valores iniciales están lejos. Las condiciones suficientes de convergencia son tan restrictivas que el método tiene **utilidad limitada** para sistemas no lineales.

## 4. Newton-Raphson para dos ecuaciones (6.5.2)

### De dónde sale

Se escribe una serie de Taylor de primer orden **para cada ecuación**, ahora con dos variables:

$$u_{i+1} = u_i + (x_{i+1} - x_i)\frac{\partial u_i}{\partial x} + (y_{i+1} - y_i)\frac{\partial u_i}{\partial y}$$

$$v_{i+1} = v_i + (x_{i+1} - x_i)\frac{\partial v_i}{\partial x} + (y_{i+1} - y_i)\frac{\partial v_i}{\partial y}$$

Igual que en una variable, en la raíz $u_{i+1} = v_{i+1} = 0$. Todo lo que tiene subíndice $i$ es conocido, así que las **únicas incógnitas son $x_{i+1}$ e $y_{i+1}$**, y aparecen **linealmente**. Queda un **sistema lineal de 2×2**.

Resolviéndolo por Cramer (Ec. 6.21):

$$x_{i+1} = x_i - \frac{u_i\,\dfrac{\partial v_i}{\partial y} - v_i\,\dfrac{\partial u_i}{\partial y}}{\dfrac{\partial u_i}{\partial x}\dfrac{\partial v_i}{\partial y} - \dfrac{\partial u_i}{\partial y}\dfrac{\partial v_i}{\partial x}}
\qquad
y_{i+1} = y_i - \frac{v_i\,\dfrac{\partial u_i}{\partial x} - u_i\,\dfrac{\partial v_i}{\partial x}}{\dfrac{\partial u_i}{\partial x}\dfrac{\partial v_i}{\partial y} - \dfrac{\partial u_i}{\partial y}\dfrac{\partial v_i}{\partial x}}$$

El denominador común es el **determinante jacobiano** del sistema.

### Ejemplo 6.11 resuelto paso a paso

$u = x^2 + xy - 10$, $v = y + 3xy^2 - 57$, desde $x_0 = 1.5$, $y_0 = 3.5$.

**Paso 1 — Derivadas parciales** (en general, y evaluadas):

| | $\partial/\partial x$ | $\partial/\partial y$ |
|---|---|---|
| $u$ | $2x + y = 6.5$ | $x = 1.5$ |
| $v$ | $3y^2 = 36.75$ | $1 + 6xy = 32.5$ |

**Paso 2 — Jacobiano:** $6.5(32.5) - 1.5(36.75) = 211.25 - 55.125 = 156.125$.

**Paso 3 — Funciones en el punto:**

$$u_0 = 2.25 + 5.25 - 10 = -2.5 \qquad v_0 = 3.5 + 3(1.5)(12.25) - 57 = 1.625$$

**Paso 4 — Nuevos valores:**

$$x_1 = 1.5 - \frac{(-2.5)(32.5) - (1.625)(1.5)}{156.125} = 1.5 + \frac{83.6875}{156.125} = 2.03603$$

$$y_1 = 3.5 - \frac{(1.625)(6.5) - (-2.5)(36.75)}{156.125} = 3.5 - \frac{102.4375}{156.125} = 2.84388$$

Hasta acá llega el libro. **Segunda iteración** (hecha a mano para ver la convergencia), desde $(2.03603,\ 2.84388)$:

| Cantidad | Valor |
|---|---|
| $\partial u/\partial x = 2x + y$ | $6.91593$ |
| $\partial u/\partial y = x$ | $2.03603$ |
| $\partial v/\partial x = 3y^2$ | $24.26288$ |
| $\partial v/\partial y = 1 + 6xy$ | $35.74127$ |
| Jacobiano | $197.78432$ |
| $u_1$ | $-0.06437$ |
| $v_1$ | $-4.75621$ |
| $x_2 = x_1 - 7.38297/197.78432$ | $\mathbf{1.99870}$ |
| $y_2 = y_1 + 31.33172/197.78432$ | $\mathbf{3.00229}$ |

**Errores aproximados** de la segunda iteración:

$$\varepsilon_{a,x} = \left|\frac{1.99870 - 2.03603}{1.99870}\right| \cdot 100 = 1.87\,\% \qquad \varepsilon_{a,y} = \left|\frac{3.00229 - 2.84388}{3.00229}\right| \cdot 100 = 5.28\,\%$$

El error verdadero ya es de $0.065\,\%$ en $x$ y $0.076\,\%$ en $y$. **Compará con punto fijo**: el despeje "bueno" estaba todavía en $(1.94,\ 3.05)$ a la segunda iteración, y el "malo" ni siquiera convergía.

**Chequeo:** con $(2, 3)$, $u = 4 + 6 - 10 = 0$ ✔ y $v = 3 + 54 - 57 = 0$ ✔.

## 5. Newton-Raphson para $n$ ecuaciones (9.6)

Esto es lo que dice la sección 9.6. Con $n$ ecuaciones $f_k(x_1, \dots, x_n) = 0$, Taylor de primer orden para la ecuación $k$:

$$f_{k,i+1} = f_{k,i} + (x_{1,i+1} - x_{1,i})\frac{\partial f_{k,i}}{\partial x_1} + \dots + (x_{n,i+1} - x_{n,i})\frac{\partial f_{k,i}}{\partial x_n} \qquad \text{(Ec. 9.32)}$$

El primer subíndice es la ecuación (o la incógnita); el segundo, la iteración: $i$ es el valor actual e $i+1$ el siguiente.

Igualando $f_{k,i+1} = 0$ para cada $k$, queda un **sistema lineal** en las $x_{\cdot,i+1}$ (Ec. 9.33).

### En forma matricial

La matriz de derivadas parciales es el **Jacobiano** $[Z]$ (Ec. 9.34):

$$[Z] = \begin{bmatrix} \dfrac{\partial f_{1,i}}{\partial x_1} & \dfrac{\partial f_{1,i}}{\partial x_2} & \cdots & \dfrac{\partial f_{1,i}}{\partial x_n} \\ \vdots & & & \vdots \\ \dfrac{\partial f_{n,i}}{\partial x_1} & \dfrac{\partial f_{n,i}}{\partial x_2} & \cdots & \dfrac{\partial f_{n,i}}{\partial x_n} \end{bmatrix}$$

**Fila $k$ = las derivadas de la ecuación $k$; columna $j$ = derivadas respecto de $x_j$.** Es la misma convención de $a_{ij}$.

Con $\{X_i\}$, $\{X_{i+1}\}$ y $\{F_i\}$ (las funciones evaluadas en $X_i$), el sistema queda:

$$[Z]\{X_{i+1}\} = -\{F_i\} + [Z]\{X_i\} \qquad \text{(Ec. 9.35)}$$

**Esto se resuelve con eliminación de Gauss** en cada iteración, y se repite hasta que el error aproximado sea menor que la tolerancia.

### La forma práctica: resolver el incremento

Pasando $[Z]\{X_i\}$ al otro lado, la Ec. 9.35 es lo mismo que

$$[Z]\{\Delta X\} = -\{F_i\} \qquad \{X_{i+1}\} = \{X_i\} + \{\Delta X\}$$

Es más cómoda a mano y muestra la estructura: **la matriz de coeficientes es el Jacobiano y el término independiente es menos el vector de funciones.** Es la versión matricial de $\Delta x = -f/f'$.

**Primera iteración del Ejemplo 6.11, hecha así:**

$$\left[\begin{array}{cc|c} 6.5 & 1.5 & 2.5 \\ 36.75 & 32.5 & -1.625 \end{array}\right]$$

Eliminación con $f_{21} = 36.75/6.5 = 5.653846$:

$$\left[\begin{array}{cc|c} 6.5 & 1.5 & 2.5 \\ 0 & 24.019231 & -15.759615 \end{array}\right]$$

Sustitución hacia atrás: $\Delta y = -15.759615/24.019231 = -0.656125$ y $\Delta x = (2.5 - 1.5(-0.656125))/6.5 = 0.536029$.

Entonces $x_1 = 1.5 + 0.536029 = 2.03603$ y $y_1 = 3.5 - 0.656125 = 2.84388$. **Mismo resultado que por Cramer.** (Con pivoteo parcial se intercambiarían los renglones, porque $36.75 > 6.5$; el resultado es el mismo.)

### Las dos desventajas (el libro las enumera, p. 277)

1. **A menudo no es fácil evaluar el Jacobiano** (Ec. 9.34): hay que derivar cada ecuación respecto de cada incógnita, $n^2$ derivadas, y volver a evaluarlas en cada iteración. **Remedio:** una variante de Newton-Raphson que aproxima las derivadas parciales por **diferencias finitas**.
2. **Necesita excelentes valores iniciales** para converger, y con frecuencia son difíciles de obtener (en una variable se puede graficar; con muchas, no hay un procedimiento simple, y se recurre a prueba y error o al conocimiento del sistema físico). **Remedio:** métodos más lentos pero con mejor convergencia. El más común reformula el sistema como **minimizar**

$$F(x) = \sum_{i=1}^{n} \left[f_i(x_1, x_2, \dots, x_n)\right]^2 \qquad \text{(Ec. 9.36)}$$

Los $x$ que minimizan $F$ son la solución del sistema (en la solución, cada $f_i = 0$, y una suma de cuadrados no puede ser menor que cero). Es un problema de **regresión no lineal** (cap. 17) y se ataca con técnicas de **optimización** (cap. 14).

> **Respuesta modelo — ¿Cómo se resuelve un sistema de ecuaciones no lineales?** *Con la versión multidimensional del método de Newton-Raphson. Para cada ecuación se escribe un desarrollo en serie de Taylor de primer orden alrededor de la aproximación actual y se iguala a cero, como en la raíz. Como los valores de las funciones y de sus derivadas en la aproximación actual son conocidos, resulta un sistema de ecuaciones lineales cuya matriz de coeficientes es el Jacobiano (la matriz de derivadas parciales $\partial f_k/\partial x_j$). Ese sistema lineal se resuelve con eliminación de Gauss para obtener la nueva aproximación, y el proceso se repite hasta que el error sea menor que la tolerancia.*

> **Respuesta modelo — Desventajas.** *Tiene dos desventajas importantes. Primero, a menudo no es fácil evaluar el Jacobiano, porque hay que calcular todas las derivadas parciales en cada iteración; por eso existe una variante que las aproxima por diferencias finitas. Segundo, necesita valores iniciales muy buenos para converger, y con varias variables no hay un método gráfico simple para encontrarlos. Como alternativa, más lenta pero de mejor convergencia, el sistema se puede reformular como la minimización de la suma de los cuadrados de las funciones, que es un problema de optimización.*

> **Respuesta modelo — ¿Qué es el Jacobiano?** *Es la matriz de las derivadas parciales de las funciones del sistema: el elemento de la fila $k$ y columna $j$ es $\partial f_k/\partial x_j$, evaluado en la aproximación actual. En Newton-Raphson multivariable cumple el papel de la derivada $f'(x)$ del caso de una variable: es la matriz de coeficientes del sistema lineal que se resuelve en cada iteración. Su determinante es el denominador de las fórmulas para dos ecuaciones.*

### Punto fijo vs Newton-Raphson

| | Punto fijo | Newton-Raphson |
|---|---|---|
| Qué necesita | despejar cada incógnita | las derivadas parciales (Jacobiano) |
| Cada iteración | evaluar fórmulas | resolver un sistema lineal (Gauss) |
| Convergencia | depende del despeje; condiciones muy restrictivas | rápida (cuadrática) si arranca cerca |
| Si arranca lejos | puede diverger | puede diverger |
| Uso | limitado para no lineales | el método estándar |

## 6. Gauss-Jordan (9.7)

Está desarrollado entero, con el mismo sistema resuelto por Gauss y por Gauss-Jordan lado a lado, en `02-metodos-de-eliminacion.md` (sección 4). Acá va lo que hay que poder escribir.

### Las dos diferencias con Gauss

1. **Elimina cada incógnita de todas las demás ecuaciones**, no solo de las de abajo.
2. **Normaliza** cada renglón dividiéndolo por su pivote.

Resultado: la matriz de coeficientes termina en la **identidad** (no en una triangular), la solución se lee directo en la última columna, y **no hace falta sustitución hacia atrás** (Figura 9.9).

### Ejemplo 9.12 en resumen

El mismo sistema del Ejemplo 9.5:

$$\left[\begin{array}{ccc|c} 3 & -0.1 & -0.2 & 7.85 \\ 0.1 & 7 & -0.3 & -19.3 \\ 0.3 & -0.2 & 10 & 71.4 \end{array}\right] \longrightarrow \cdots \longrightarrow \left[\begin{array}{ccc|c} 1 & 0 & 0 & 3.00000 \\ 0 & 1 & 0 & -2.50001 \\ 0 & 0 & 1 & 7.00003 \end{array}\right]$$

**Dato útil:** en este ejemplo el libro imprime bien el $a_{33}$ antes de normalizar, $10.0120$. Eso confirma la errata del Ejemplo 9.5, donde aparece como $10.0200$ (ver `01-eliminacion-de-gauss.md`).

### El costo

$$\text{Gauss-Jordan: } n^3 + n^2 - n \;\longrightarrow\; n^3 \qquad \text{Gauss: } \frac{2n^3}{3}$$

Gauss-Jordan hace **aproximadamente 50 % más operaciones** ($n^3$ frente a $\tfrac{2}{3}n^3$). Por eso **la eliminación de Gauss es el método preferido**. Gauss-Jordan se presenta porque **todavía se usa** en ingeniería y en algunos algoritmos numéricos. El caso típico es calcular la **matriz inversa** a mano: se aumenta $[A]$ con la identidad y, al llevar $[A]$ a la identidad, del otro lado queda $[A]^{-1}$.

> **Respuesta modelo — Gauss vs Gauss-Jordan.** *El método de Gauss-Jordan es una variación de la eliminación de Gauss con dos diferencias: cada incógnita se elimina de todas las demás ecuaciones (no solo de las siguientes) y cada renglón se normaliza dividiéndolo por su pivote. Así, la matriz de coeficientes se transforma en la identidad y la solución queda directamente en el vector del lado derecho, sin sustitución hacia atrás. Sin embargo, requiere alrededor de un 50 % más de operaciones ($n^3$ contra $2n^3/3$), por lo que la eliminación de Gauss es el método preferido para resolver sistemas. Gauss-Jordan se sigue usando, por ejemplo, para calcular la matriz inversa.*

**Trampa:** "no necesita sustitución hacia atrás" **no** significa "es más rápido". La sustitución hacia atrás cuesta solo $n^2$; lo que Gauss-Jordan agrega en eliminación cuesta $\tfrac{1}{3}n^3$ más.

## 7. Repaso exprés de 9.1 y 9.2

Lo que más probablemente se pregunte en teoría (el detalle está en `01-eliminacion-de-gauss.md` y `02-metodos-de-eliminacion.md`):

- **Método gráfico (9.1.1):** solo sirve para 2 (como mucho 3) ecuaciones, pero muestra los tres casos problemáticos: sin solución (rectas paralelas), infinitas soluciones (coincidentes) y mal condicionado (casi paralelas).
- **Regla de Cramer (9.1.2):** cada incógnita es un cociente de determinantes, con el de $[A]$ en el denominador. Práctica hasta 3 ecuaciones; para más, calcular determinantes consume demasiado tiempo.
- **Eliminación de incógnitas (9.1.3):** multiplicar ecuaciones por constantes y combinarlas para eliminar una incógnita. Es la base de Gauss, pero a mano es tedioso para más de 3 ecuaciones.
- **Gauss simple (9.2):** dos fases. **Eliminación hacia adelante** hasta llegar a una triangular superior, y **sustitución hacia atrás**. Costo: $\tfrac{2n^3}{3}$, casi todo en la eliminación.
- Se llama **"simple"** porque no evita la división entre cero (ver `03-dificultades-y-condicion.md`).

## 8. Preguntas probables

1. ¿Cómo se resuelve un sistema de ecuaciones no lineales? → Sección 5, respuesta modelo.
2. ¿Qué es el Jacobiano y qué papel cumple? → Sección 5.
3. ¿Cuáles son las desventajas de Newton-Raphson multivariable y cómo se atenúan? → Las dos de la p. 277.
4. ¿Por qué la sección de sistemas no lineales está en el capítulo de eliminación de Gauss? → Porque cada iteración de Newton-Raphson resuelve un sistema lineal.
5. ¿Qué relación hay entre la fórmula de una variable y la de $n$ variables? → $f'$ pasa a ser el Jacobiano, y "dividir por $f'$" pasa a ser "resolver un sistema lineal con $[Z]$".
6. ¿En qué se diferencian Gauss y Gauss-Jordan? ¿Cuál conviene? → Sección 6.
7. ¿Por qué falla la iteración de punto fijo en el Ejemplo 6.10? → Depende del despeje.

## 9. Errores típicos

- Armar el Jacobiano **traspuesto**: la fila es la **ecuación**, la columna es la **variable**.
- Olvidar el **signo menos** del término independiente: $[Z]\{\Delta X\} = -\{F\}$.
- Evaluar las derivadas en el punto **nuevo** en vez del actual.
- Decir que Newton-Raphson "siempre converge" o que "converge desde cualquier valor inicial".
- Decir que Gauss-Jordan es más eficiente porque no tiene sustitución hacia atrás.
- Confundir el sistema **no lineal** (lo resuelve Newton-Raphson iterando) con el sistema **lineal de cada iteración** (lo resuelve Gauss).

## 10. Ejercicios

1. Sistema: $u = x^2 + y^2 - 5 = 0$, $v = x - y + 1 = 0$. Hacé **dos iteraciones** de Newton-Raphson desde $x_0 = 1.5$, $y_0 = 2.5$. Armá el Jacobiano y resolvé $[Z]\{\Delta X\} = -\{F\}$. Verificá con la solución exacta.
2. Escribí el Jacobiano general del sistema $f_1 = x_1^2 x_2 - 3 = 0$, $f_2 = x_1 + \sin x_2 = 0$, $f_3 = x_1 x_3 - x_2 = 0$.
3. ¿Qué pasa con Newton-Raphson si en una iteración el determinante del Jacobiano da cero? Relacionalo con la sección 3.4 del cap. 9.
4. Explicá en un párrafo por qué Gauss-Jordan es menos eficiente que Gauss aunque no use sustitución hacia atrás.

## 11. Respuestas

1. **Exacta:** de $v$, $y = x + 1$; en $u$: $2x^2 + 2x - 4 = 0$, así que $x = 1$, $y = 2$ (la otra, $(-2, -1)$, queda lejos del valor inicial).
   **Paso 1:** $\partial u/\partial x = 2x$, $\partial u/\partial y = 2y$, $\partial v/\partial x = 1$, $\partial v/\partial y = -1$.
   **Iteración 1:** $[Z] = \begin{bmatrix} 3 & 5 \\ 1 & -1 \end{bmatrix}$, $u_0 = 2.25 + 6.25 - 5 = 3.5$, $v_0 = 0$. De la segunda ecuación, $\Delta x = \Delta y$; en la primera, $8\Delta x = -3.5$, así que $\Delta x = \Delta y = -0.4375$. Nuevo punto: $(1.0625,\ 2.0625)$.
   **Iteración 2:** $[Z] = \begin{bmatrix} 2.125 & 4.125 \\ 1 & -1 \end{bmatrix}$, $u_1 = 1.12891 + 4.25391 - 5 = 0.38281$, $v_1 = 0$. $6.25\Delta = -0.38281$, así que $\Delta = -0.06125$. Nuevo punto: $(1.00125,\ 2.00125)$.
   **Lectura:** el error pasó de $0.5$ a $0.0625$ y a $0.00125$. Cada vez es más o menos proporcional al **cuadrado** del anterior: es la convergencia cuadrática.
2. $[Z] = \begin{bmatrix} 2x_1x_2 & x_1^2 & 0 \\ 1 & \cos x_2 & 0 \\ x_3 & -1 & x_1 \end{bmatrix}$. Fila = ecuación, columna = variable.
3. El sistema lineal de esa iteración es **singular**: no tiene solución única y Gauss encuentra un cero en la diagonal. Es el equivalente de $f'(x) = 0$ en una variable (tangente horizontal). Si el determinante es **casi** cero, el sistema está mal condicionado y el paso $\Delta X$ sale enorme, lo que aleja la iteración de la raíz.
4. *La sustitución hacia atrás de Gauss es barata: cuesta del orden de $n^2$ operaciones. Gauss-Jordan la evita, pero a cambio elimina cada incógnita también de las ecuaciones de arriba y normaliza todos los renglones, lo que hace que la fase de eliminación cueste del orden de $n^3$ en lugar de $2n^3/3$. Para $n$ grande, el término cúbico domina, así que Gauss-Jordan hace alrededor de un 50 % más de operaciones.*

## Lo que sigue

**Punto 9 del plan del Parcial 2:** el resumen único, una hoja con todas las fórmulas del parcial (cap. 5 y 7 de Señales, cap. 9 de Chapra).
