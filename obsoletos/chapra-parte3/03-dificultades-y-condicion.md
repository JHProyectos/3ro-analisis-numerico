# Dificultades de la eliminación y técnicas para mejorarla (Chapra 9.3 y 9.4)

[TOC]

**Libro:** Chapra & Canale, 5ª ed., secciones 9.3 y 9.4 (pp. 261–274 del libro, 285–298 del PDF).

**Mitad:** Chapra. En el Parcial 2 entra como **teoría**. Por eso este archivo deja las respuestas **redactadas en prosa**, listas para escribir en la hoja, además de los ejemplos del libro.

**Es el punto 7 del plan del Parcial 2** y el punto 4 de `PLAN.md` de esta carpeta.

**Prerrequisito:** `01-eliminacion-de-gauss.md` (Gauss simple y el Ejemplo 9.5).

## 1. El contexto en dos líneas

La eliminación de Gauss del Ejemplo 9.5 se llama **"simple"** porque no hace nada para protegerse: divide por el pivote que le toque y trabaja con las cifras que tenga. La sección 9.3 enumera **qué puede salir mal**, y la 9.4, **cómo se arregla**.

| Problema (9.3) | Remedio (9.4) |
|---|---|
| 9.3.1 División entre cero | 9.4.2 **Pivoteo** |
| 9.3.2 Errores de redondeo | 9.4.1 Más cifras significativas · 9.4.2 Pivoteo · 9.4.3 Escalamiento |
| 9.3.3 Sistemas mal condicionados | 9.4.1 Más cifras · pivoteo (en parte) |
| 9.3.4 Sistemas singulares | **Detectarlos**: un cero en la diagonal después de eliminar |

Los dos problemas del medio son de **precisión numérica**. Los de los extremos son de **estructura**: un pivote nulo o un sistema sin solución única.

## 2. División entre cero (9.3.1)

Ejemplo del libro:

$$\begin{aligned} 2x_2 + 3x_3 &= 8 \\ 4x_1 + 6x_2 + 7x_3 &= -3 \\ 2x_1 + x_2 + 6x_3 &= 5 \end{aligned}$$

El primer pivote es $a_{11} = 0$, así que el primer factor, $f = a_{21}/a_{11}$, no se puede calcular. **El sistema tiene solución**: el problema es el orden de las ecuaciones, no el sistema.

El libro agrega que también hay problemas cuando el pivote es **cercano a cero**, aunque no sea exactamente cero. Eso se ve en la sección 6.

> **Respuesta modelo.** *En Gauss simple, si un elemento pivote es cero, el factor de eliminación requiere dividir por cero y el método falla, aunque el sistema tenga solución. Si el pivote es muy pequeño, no falla pero amplifica los errores de redondeo. Ambos casos se evitan con el pivoteo.*

## 3. Errores de redondeo (9.3.2)

- En el Ejemplo 9.5, trabajar con **seis cifras significativas** dejó un error de $-0.00043\,\%$ en $x_3$. Con fracciones exactas no habría error.
- El problema crece con el **tamaño** del sistema, porque cada paso usa el resultado del anterior: **un error temprano se propaga**.
- Regla general del libro: el redondeo empieza a importar en sistemas de **100 ecuaciones o más**, aunque depende de la computadora y de las ecuaciones.
- **Siempre conviene sustituir la solución en las ecuaciones originales.** Pero, como se ve en la sección siguiente, en un sistema mal condicionado esa prueba puede engañar.

> **Respuesta modelo.** *Como la computadora trabaja con un número limitado de cifras significativas, cada operación introduce un pequeño error de redondeo. En la eliminación de Gauss cada paso depende del anterior, así que esos errores se propagan y se acumulan; por eso el problema es más grave cuanto mayor es el sistema (en general, desde unas 100 ecuaciones).*

## 4. Sistemas mal condicionados (9.3.3)

### Definición

> *Un sistema está **bien condicionado** si un pequeño cambio en uno o más coeficientes provoca un cambio también pequeño en la solución. Está **mal condicionado** si pequeños cambios en los coeficientes provocan grandes cambios en la solución.*

El libro da otra lectura equivalente: en un sistema mal condicionado, **un amplio rango de soluciones satisface las ecuaciones de manera aproximada**.

Por qué importa: el redondeo **es** un pequeño cambio en los coeficientes. En un sistema mal condicionado, ese pequeño cambio artificial produce un error grande en la solución.

### Ejemplo 9.6 — Un cambio del 5 % que duplica la solución

$$x_1 + 2x_2 = 10 \qquad 1.1\,x_1 + 2x_2 = 10.4$$

Por Cramer, el denominador es $D = 1(2) - 2(1.1) = -0.2$, y la solución es $x_1 = 4$, $x_2 = 3$.

Cambiando **solo** $a_{21}$ de $1.1$ a $1.05$, el denominador pasa a $1(2) - 2(1.05) = -0.1$:

$$x_1 = \frac{2(10) - 2(10.4)}{-0.1} = 8 \qquad x_2 = \frac{1(10.4) - 1.05(10)}{-0.1} = 1$$

**Un cambio de menos del 5 % en un coeficiente duplicó $x_1$ y dividió $x_2$ por tres.**

> **Errata menor del libro (p. 263):** en el numerador de $x_2$ con el coeficiente modificado, el libro imprime $1.1(10)$ en lugar de $1.05(10)$. Con $1.1$ daría $6$, no $1$. El resultado que imprime ($x_2 = 1$) es el correcto.

**La causa**, según el libro: el denominador es la **resta de dos números casi iguales** ($2$ y $2.2$, o $2$ y $2.1$), y esas restas son muy sensibles a cualquier variación.

**La trampa de la sustitución.** Si se reemplaza la solución equivocada ($x_1 = 8$, $x_2 = 1$) en el sistema **original**:

$$8 + 2(1) = 10 \;✔ \qquad 1.1(8) + 2(1) = 10.8 \approx 10.4$$

Las ecuaciones se cumplen **casi** bien con una solución que está muy lejos de la verdadera. **En un sistema mal condicionado, que la sustitución "cierre" no garantiza que la solución sea buena.**

### La imagen gráfica

Cada ecuación de 2×2 es una recta. Despejando $x_2$:

$$x_2 = -\frac{a_{11}}{a_{12}}x_1 + \frac{b_1}{a_{12}} \qquad x_2 = -\frac{a_{21}}{a_{22}}x_1 + \frac{b_2}{a_{22}}$$

Mal condicionado significa **pendientes casi iguales**: las rectas son casi paralelas y es difícil ver dónde se cortan. Un pequeño movimiento de una de ellas corre mucho el punto de corte.

Si las pendientes son casi iguales, $\frac{a_{11}}{a_{12}} \approx \frac{a_{21}}{a_{22}}$, y multiplicando en cruz:

$$a_{11}a_{22} - a_{12}a_{21} \approx 0 \qquad \text{(Ec. 9.26)}$$

Eso es el **determinante**. Conclusión del libro: **un sistema mal condicionado tiene determinante cercano a cero.**

### El problema: "cercano a cero" depende de la escala (Ejemplo 9.7)

| Sistema | Determinante |
|---|---|
| a) $3x_1 + 2x_2 = 18$; $-x_1 + 2x_2 = 2$ (**bien** condicionado) | $8$ |
| b) $x_1 + 2x_2 = 10$; $1.1x_1 + 2x_2 = 10.4$ (**mal** condicionado) | $-0.2$ |
| c) el b) multiplicado por 10 (**sigue mal** condicionado) | $-20$ |

Multiplicar una ecuación por una constante **no cambia la solución ni el condicionamiento** (las rectas son las mismas), pero **sí cambia el determinante**. En el caso c), el sistema mal condicionado tiene un determinante más grande que el bien condicionado.

**El determinante solo no sirve para medir el condicionamiento**, porque depende de la magnitud de los coeficientes.

### La solución: escalar antes de comparar (Ejemplo 9.8)

**Escalar** es dividir cada ecuación por su coeficiente de mayor valor absoluto, de modo que **el máximo de cada renglón sea 1**.

| Sistema | Escalado | Determinante |
|---|---|---|
| a) | $x_1 + 0.667x_2 = 6$; $-0.5x_1 + x_2 = 1$ | $1.333$ |
| b) | $0.5x_1 + x_2 = 5$; $0.55x_1 + x_2 = 5.2$ | $-0.05$ |
| c) | queda igual que b) | $-0.05$ |

Ahora sí la comparación es justa: el bien condicionado da $1.333$ y el mal condicionado, $-0.05$. Y el efecto de multiplicar por 10 **desaparece**.

### Cómo calcular el determinante en la práctica (Cuadro 9.1)

Para más de 3 ecuaciones, el desarrollo por menores no es práctico. Pero la eliminación hacia adelante **no cambia el determinante** y deja una matriz triangular, cuyo determinante es el **producto de la diagonal**:

$$D = a_{11}\, a'_{22}\, a''_{33} \cdots a_{nn}^{(n-1)}$$

Los apóstrofos indican cuántas veces se modificó cada elemento durante la eliminación.

**Con pivoteo, cada intercambio de renglones cambia el signo:**

$$D = a_{11}\, a'_{22}\, a''_{33} \cdots a_{nn}^{(n-1)}\,(-1)^p \qquad \text{(Ec. C9.1.3)}$$

donde $p$ es la **cantidad de intercambios**.

### Otras formas de detectar el mal condicionamiento

El libro menciona tres:

1. Normalizar (escalar) y mirar el determinante, como arriba.
2. Con la **matriz inversa y las normas** (número de condición, sección 10.3; no entra en este parcial).
3. **Perturbar los coeficientes un poco y volver a resolver.** Si la solución cambia mucho, el sistema está mal condicionado. Es simple pero consume tiempo.

Y una tranquilidad: **la mayoría de los sistemas que salen de problemas de ingeniería son, por naturaleza, bien condicionados.**

> **Respuesta modelo.** *Un sistema está mal condicionado cuando pequeños cambios en sus coeficientes producen grandes cambios en la solución. Gráficamente, en un sistema de 2×2, las rectas son casi paralelas; algebraicamente, su determinante es cercano a cero. Es peligroso porque los errores de redondeo actúan como pequeños cambios en los coeficientes y se amplifican en la solución, y además la sustitución en las ecuaciones originales puede parecer correcta aun con una solución muy errónea. Como el determinante depende de la escala de los coeficientes, para usarlo como indicador conviene primero escalar las ecuaciones de modo que el coeficiente máximo de cada renglón sea 1.*

## 5. Sistemas singulares (9.3.4)

**Singular** es el caso extremo del mal condicionamiento: dos o más ecuaciones son **idénticas** (o una es combinación de las otras). Se pierde un grado de libertad y queda un caso imposible de $n-1$ ecuaciones con $n$ incógnitas.

- Gráficamente, en 2×2: rectas **paralelas** (no hay solución) o **coincidentes** (infinitas soluciones).
- Algebraicamente: **el determinante es exactamente cero**.

**Cómo se detecta automáticamente:** como el determinante es el producto de la diagonal después de eliminar, **si aparece un cero en la diagonal durante la eliminación, el sistema es singular**. El programa puede detenerse ahí y avisar.

### Singular vs mal condicionado vs bien condicionado

| | Bien condicionado | Mal condicionado | Singular |
|---|---|---|---|
| Rectas (2×2) | se cortan claramente | casi paralelas | paralelas o coincidentes |
| Determinante (escalado) | lejos de 0 | cercano a 0 | **exactamente 0** |
| Solución | única y estable | única, pero muy sensible | ninguna o infinitas |
| ¿Se resuelve? | sí | sí, con cuidado (más cifras, pivoteo) | no tiene solución única |

> **Respuesta modelo.** *Un sistema singular tiene determinante cero porque al menos una ecuación es combinación de las otras: no tiene solución única (no tiene ninguna, o tiene infinitas). Uno mal condicionado sí tiene solución única, pero su determinante es cercano a cero y la solución es muy sensible a pequeños cambios en los coeficientes. En la eliminación de Gauss, la singularidad se detecta porque aparece un cero en la diagonal.*

## 6. Remedio 1: más cifras significativas (9.4.1)

Es **el remedio más simple** contra el mal condicionamiento: con más cifras, el redondeo es más chico. El precio es **más cálculo y más memoria** (precisión extendida).

## 7. Remedio 2: pivoteo (9.4.2)

### Qué es

> **Pivoteo parcial:** *antes de eliminar con el renglón $k$, buscar en la columna $k$, desde el renglón $k$ hacia abajo, el elemento de **mayor valor absoluto**, e intercambiar renglones para que ese elemento quede como pivote.*

> **Pivoteo completo:** *buscar el mayor elemento en todas las filas **y columnas** restantes, e intercambiar ambas.*

El completo **casi no se usa**: intercambiar columnas cambia el orden de las incógnitas $x$, y eso agrega una complejidad al programa que en general no se justifica.

### Para qué sirve (tres cosas)

1. **Evita la división entre cero.**
2. **Minimiza el error de redondeo**, porque divide por el pivote más grande posible.
3. **Ayuda en parte con el mal condicionamiento.**

### Ejemplo 9.9 — Un pivote chico arruina la solución

$$0.0003\,x_1 + 3.0000\,x_2 = 2.0001 \qquad 1.0000\,x_1 + 1.0000\,x_2 = 1.0000$$

Solución exacta: $x_1 = 1/3$, $x_2 = 2/3$.

**Sin pivoteo** (pivote $0.0003$): se obtiene bien $x_2 = 2/3$, pero al despejar

$$x_1 = \frac{2.0001 - 3(2/3)}{0.0003}$$

el numerador es la **resta de dos números casi iguales** ($2.0001 - 2$), y encima se divide por un número muy chico, que amplifica el error.

| Cifras | $x_1$ | Error relativo de $x_1$ |
|---|---|---|
| 3 | $-3.33$ | $1099\,\%$ |
| 4 | $0.0000$ | $100\,\%$ |
| 5 | $0.30000$ | $10\,\%$ |
| 6 | $0.330000$ | $1\,\%$ |
| 7 | $0.3330000$ | $0.1\,\%$ |

**Con pivoteo** (se intercambian las ecuaciones y el pivote es $1$): $x_1 = \dfrac{1 - 2/3}{1}$, sin divisiones peligrosas.

| Cifras | $x_1$ | Error relativo de $x_1$ |
|---|---|---|
| 3 | $0.333$ | $0.1\,\%$ |
| 4 | $0.3333$ | $0.01\,\%$ |
| 5 | $0.33333$ | $0.001\,\%$ |

Con 3 cifras, el pivoteo pasa de un error del $1099\,\%$ a uno del $0.1\,\%$.

### Detalle de implementación

Intercambiar renglones físicamente en matrices grandes lleva tiempo. Por eso los programas suelen **no moverlos**: guardan en un **vector de índices** cuál es el renglón pivote de cada paso, y lo usan durante la eliminación y la sustitución. El libro dice que así las operaciones se hacen **in situ**.

Y recordar: **cada intercambio cambia el signo del determinante.**

> **Respuesta modelo.** *El pivoteo parcial consiste en elegir como pivote, en cada paso de la eliminación, el elemento de mayor valor absoluto de la columna (desde la diagonal hacia abajo), intercambiando renglones. Evita la división entre cero y reduce los errores de redondeo, porque un pivote pequeño genera factores grandes y restas de números casi iguales. El pivoteo completo busca también en las columnas, pero casi no se usa porque intercambiar columnas cambia el orden de las incógnitas y complica el programa sin una ganancia que lo justifique.*

## 8. Remedio 3: escalamiento (9.4.3)

### El problema que resuelve

Cuando las ecuaciones usan **unidades muy distintas** (el libro da el ejemplo de circuitos con tensiones de microvoltios a kilovoltios), los coeficientes difieren mucho en magnitud. Eso confunde al pivoteo, que compara valores absolutos sin tener en cuenta la escala de cada ecuación.

### Ejemplo 9.10 — El pivoteo se equivoca sin escalar

$$2x_1 + 100\,000\,x_2 = 100\,000 \qquad x_1 + x_2 = 2$$

Solución correcta a 3 cifras: $x_1 = x_2 = 1.00$. Se trabaja con **3 cifras significativas**.

**a) Pivoteo sin escalar.** En la columna 1, $\lvert 2 \rvert > \lvert 1 \rvert$, así que **no se intercambia**. La eliminación da $-50\,000\,x_2 = -50\,000$:

- $x_2 = 1.00$ ✔
- $x_1 = 0.00$ ✗ (100 % de error)

El 2 parecía "grande", pero en su renglón está al lado de un 100 000: en proporción es chiquísimo.

**b) Escalando todo.** Dividiendo cada renglón por su máximo:

$$0.00002\,x_1 + x_2 = 1 \qquad x_1 + x_2 = 2$$

Ahora se ve que hay que pivotear. Intercambiando y eliminando sale $x_1 = x_2 = 1$. ✔

**c) Escalando solo para decidir.** Se usan los valores escalados **para decidir si pivotear**, pero las cuentas se hacen con los **coeficientes originales**. Se pivotea, y con las ecuaciones originales en el nuevo orden se obtiene $x_1 = x_2 = 1$. ✔

### Por qué conviene la opción c)

**El escalamiento también introduce redondeo.** Ejemplo del libro, con 3 cifras:

$$2x_1 + 300\,000\,x_2 = 1 \;\longrightarrow\; 0.00000667\,x_1 + x_2 = 0.00000333$$

Al escalar, el primer coeficiente y el término independiente quedaron redondeados.

Por eso se recomienda usar el escalamiento **solo como criterio de pivoteo**, y hacer la eliminación y la sustitución con los coeficientes originales.

Contra: el determinante que se calcula queda **sin escalar**. Pero como en la mayoría de las aplicaciones no hace falta el determinante, es el enfoque más común.

> **Respuesta modelo.** *El escalamiento consiste en dividir cada ecuación por su coeficiente de mayor valor absoluto, de modo que el máximo de cada renglón sea 1. Sirve cuando las ecuaciones tienen coeficientes de magnitudes muy distintas (por ejemplo, por usar unidades diferentes), porque en ese caso el pivoteo por valor absoluto puede elegir un pivote que es grande en términos absolutos pero chico en relación con su renglón. Como escalar también introduce errores de redondeo, se recomienda usar los valores escalados solo para decidir el pivoteo y hacer los cálculos con los coeficientes originales.*

## 9. El algoritmo completo (9.4.4, Figura 9.6)

El seudocódigo final de Gauss del libro reúne todo lo anterior. Sus dos mejoras sobre Gauss simple:

1. **Las ecuaciones no se escalan**, pero se calcula $s_i$ (el máximo absoluto de cada renglón) y se pivotea según $\lvert a_{ik}/s_i \rvert$. Es la opción c) del Ejemplo 9.10.
2. **Se vigila la diagonal** con una tolerancia `tol`: si un pivote escalado queda por debajo de `tol`, el sistema se considera **singular**, se devuelve `er = −1` y se detiene el cálculo.

Tiene tres módulos: **eliminación hacia adelante, sustitución hacia atrás y pivoteo**.

## 10. Un dato de 9.2 que se usa en estas preguntas: el costo

Al final de 9.2 (p. 261), el libro cuenta las operaciones de Gauss simple:

$$\underbrace{\frac{2n^3}{3} + O(n^2)}_{\text{eliminación}} + \underbrace{n^2 + O(n)}_{\text{sustitución}} \;\xrightarrow{\;n \text{ grande}\;}\; \frac{2n^3}{3}$$

Dos conclusiones:

1. El tiempo de cálculo **crece muchísimo** con el tamaño: por cada orden de magnitud en $n$, unos tres órdenes en operaciones.
2. **Casi todo el trabajo está en la eliminación** (más del 99 % para $n = 1000$). Para mejorar el método, hay que enfocarse en esa fase.

Esto también explica por qué el redondeo importa más en sistemas grandes: más operaciones, más errores acumulados. Está desarrollado en `02-metodos-de-eliminacion.md`.

## 11. Preguntas probables y cómo encararlas

Como Chapra entra como teoría, estas son las preguntas más probables de 9.3 y 9.4. Las respuestas modelo están en cada sección.

1. ¿Por qué el método se llama "eliminación de Gauss **simple**"? → Porque no tiene protección contra pivotes nulos o pequeños (sección 2).
2. ¿Qué es un sistema mal condicionado? ¿Cómo se ve en forma gráfica? → Sección 4.
3. ¿Qué diferencia hay entre un sistema singular y uno mal condicionado? → Tabla de la sección 5.
4. ¿Por qué el determinante no alcanza para saber si un sistema está mal condicionado? ¿Cómo se corrige? → Ejemplos 9.7 y 9.8: depende de la escala; se escala antes.
5. ¿Por qué no alcanza con sustituir la solución para validarla? → Ejemplo 9.6: en sistemas mal condicionados, una solución muy equivocada puede cumplir las ecuaciones casi bien.
6. ¿Qué es el pivoteo parcial? ¿Para qué sirve? ¿En qué se diferencia del completo? → Sección 7.
7. ¿Qué es el escalamiento? ¿Por qué se recomienda usarlo solo como criterio de pivoteo? → Sección 8.
8. ¿Cómo se calcula el determinante con la eliminación de Gauss? ¿Qué pasa con el pivoteo? → Cuadro 9.1: producto de la diagonal por $(-1)^p$.
9. ¿Cómo detecta un programa que el sistema es singular? → Un cero (o un valor menor que `tol`) en la diagonal.
10. Nombrá tres técnicas para mejorar la solución. → Más cifras significativas, pivoteo y escalamiento.

## 12. Errores típicos

- Decir que un sistema mal condicionado "no tiene solución". **Sí la tiene**, única; lo que pasa es que es muy sensible.
- Decir que un determinante "chico" implica mal condicionamiento **sin escalar** antes.
- Olvidar el $(-1)^p$ del determinante cuando hubo pivoteo.
- Pivotear por el mayor elemento **del renglón**. Se busca en la **columna**, de la diagonal para abajo.
- Creer que el pivoteo completo es "mejor y más usado". Casi no se usa.
- Confiar en la sustitución como prueba definitiva.

## 13. Ejercicios para practicar

1. Clasificar como bien condicionado, mal condicionado o singular, y decir qué pasa con la solución:
   a) $x + 2y = 3$; $2x + 4y = 6$
   b) $x + 2y = 3$; $2x + 4y = 7$
   c) $x + y = 2$; $x + 1.001y = 2.001$
2. En c), cambiá el término independiente de la segunda ecuación de $2.001$ a $2.002$ y volvé a resolver. ¿Qué concluís?
3. Sistema: $3x_1 + 2000x_2 = 2003$; $x_1 + x_2 = 2$. ¿El pivoteo parcial **sin escalar** intercambia los renglones? ¿Y si se decide con los valores escalados? ¿Cuál es la solución?
4. Calcular el determinante de la matriz de la sección 2, $\begin{bmatrix} 0 & 2 & 3 \\ 4 & 6 & 7 \\ 2 & 1 & 6 \end{bmatrix}$, por eliminación de Gauss con pivoteo parcial. Verificarlo por cofactores.
5. Explicá en un párrafo por qué el pivoteo reduce el error de redondeo.

## 14. Respuestas

1. a) **Singular**, con infinitas soluciones: la segunda ecuación es el doble de la primera (rectas coincidentes, $D = 4 - 4 = 0$). b) **Singular**, sin solución: mismas pendientes y distinto término independiente (rectas paralelas, $D = 0$). c) **Mal condicionado**: $D = 1.001 - 1 = 0.001$. Tiene solución única, $x = 1$, $y = 1$.
2. Restando las ecuaciones: $0.001y = 0.002$, así que $y = 2$ y $x = 0$. Un cambio de $0.05\,\%$ en un término independiente movió la solución de $(1, 1)$ a $(0, 2)$. Es la definición de mal condicionado.
3. **Sin escalar:** en la columna 1, $\lvert 3 \rvert > \lvert 1 \rvert$, así que **no intercambia**, y con pocas cifras puede pasar lo mismo que en el Ejemplo 9.10. **Escalado:** el renglón 1 queda $0.0015\,x_1 + x_2$ y el renglón 2, $x_1 + x_2$. Como $0.0015 < 1$, **hay que intercambiar**. Solución: $x_1 = x_2 = 1$ (verificación: $3 + 2000 = 2003$ y $1 + 1 = 2$).
4. **Paso 1:** en la columna 1, el máximo es $4$ (renglón 2). Se intercambian los renglones 1 y 2 ($p = 1$): $\begin{bmatrix} 4 & 6 & 7 \\ 0 & 2 & 3 \\ 2 & 1 & 6 \end{bmatrix}$. **Paso 2:** $f_{31} = 2/4 = 0.5$, y el renglón 3 queda $[0,\; -2,\; 2.5]$. **Paso 3:** en la columna 2, desde la diagonal: $\lvert 2 \rvert$ y $\lvert -2 \rvert$ empatan, así que no se intercambia. $f_{32} = -2/2 = -1$, y el renglón 3 queda $[0,\; 0,\; 2.5 + 3] = [0,\; 0,\; 5.5]$. **Paso 4:** $D = (-1)^1 \cdot 4 \cdot 2 \cdot 5.5 = -44$. **Por cofactores** sobre la matriz original: $0 - 2(4\cdot 6 - 7\cdot 2) + 3(4\cdot 1 - 6\cdot 2) = -20 - 24 = -44$. ✔
5. *Al eliminar, cada renglón se modifica restándole el renglón pivote multiplicado por el factor $f = a_{ik}/a_{kk}$. Si el pivote $a_{kk}$ es pequeño, el factor es grande, y los errores de redondeo del renglón pivote se multiplican por ese factor. Además, en la sustitución hacia atrás se divide por el pivote, lo que vuelve a amplificar el error, y suelen aparecer restas de números casi iguales, que pierden cifras significativas. Eligiendo como pivote el elemento de mayor valor absoluto, los factores quedan con módulo menor o igual a 1 y los errores no se amplifican.*

## Lo que sigue

**Punto 8 del plan del Parcial 2: Chapra 9.6 y 9.7** (sistemas no lineales con Newton-Raphson multivariable, y Gauss-Jordan).
