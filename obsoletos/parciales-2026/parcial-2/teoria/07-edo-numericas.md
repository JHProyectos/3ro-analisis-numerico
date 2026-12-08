# EDO numéricas: Euler, Heun, punto medio y Runge-Kutta

[TOC]

> **Por qué está este archivo.** Los métodos para resolver EDO **no estaban en el alcance
> anunciado** (el pizarrón decía "Chapra cap. 9") y **cayeron igual** en el Ej. 4c del
> Parcial 2 del 25/11. Son la **Parte 7 de Chapra**: cap. 25 (métodos de Runge-Kutta) y
> cap. 26 (rigidez y pasos múltiples), pp. 719–790 del libro (743–814 del PDF). Para el
> recuperatorio se estudian **como teoría**: preguntas cortas a desarrollar, de media
> carilla, igual que el resto de Chapra.

## 1. El problema y la idea común

Se quiere resolver una **ecuación diferencial ordinaria de primer orden con valor
inicial**:

$$\frac{dy}{dx} = f(x, y), \qquad y(x_0) = y_0$$

No se busca la fórmula de $y(x)$, sino sus **valores en una grilla de puntos**
$x_0, x_1, x_2, \dots$ separados por un **tamaño de paso** $h = x_{i+1} - x_i$.

Todos los métodos del cap. 25 tienen la misma forma (Ec. 25.1):

$$y_{i+1} = y_i + \phi\, h$$

> **Valor nuevo = valor viejo + pendiente × tamaño de paso.**

$\phi$ es una **estimación de la pendiente** en el intervalo $[x_i, x_{i+1}]$. Lo único que
distingue a un método de otro es **cómo estima esa pendiente**:

| Método | De dónde saca $\phi$ |
|---|---|
| Euler | la pendiente **al principio** del intervalo |
| Heun | el **promedio** de la pendiente al principio y al final |
| Punto medio | la pendiente **en el medio** del intervalo |
| Runge-Kutta 4 | un **promedio ponderado de cuatro** pendientes |

Se llaman **métodos de un paso** porque para calcular $y_{i+1}$ solo usan el punto
anterior $(x_i, y_i)$.

**Notación.** Chapra usa $x$ como variable independiente; la resolución del parcial
tomado usa $t$. Es lo mismo: $\frac{dy}{dt} = f(t, y)$.

## 2. Método de Euler

### La fórmula

Se usa la derivada en el punto inicial como pendiente para todo el intervalo (Ec. 25.2):

$$y_{i+1} = y_i + f(x_i, y_i)\, h$$

Gráficamente: se traza la **recta tangente** en $(x_i, y_i)$ y se avanza sobre ella una
distancia $h$. También se lo llama **método de Euler-Cauchy** o **de punto pendiente**.

### Ejemplo 25.1 (los dos primeros pasos)

$\frac{dy}{dx} = -2x^3 + 12x^2 - 20x + 8.5$, con $y(0) = 1$ y $h = 0.5$. La solución exacta
es $y = -0.5x^4 + 4x^3 - 10x^2 + 8.5x + 1$.

**Paso 1.** Pendiente en $x = 0$: $f(0) = 8.5$.

$$y(0.5) = 1 + 8.5(0.5) = 5.25$$

El valor verdadero es $3.21875$: $\varepsilon_t = \frac{3.21875 - 5.25}{3.21875} = -63.1\%$.

**Paso 2.** Pendiente en $x = 0.5$:
$f(0.5) = -2(0.125) + 12(0.25) - 20(0.5) + 8.5 = 1.25$.

$$y(1) = 5.25 + 1.25(0.5) = 5.875$$

El verdadero es $3.0$: $\varepsilon_t = -95.8\%$. **El error se arrastra**: el paso 2 parte
de un $y$ que ya estaba mal.

### Los dos tipos de error

1. **Error de truncamiento** (o de discretización): sale de aproximar la curva con una
   recta. Tiene dos partes:
   - **local**: el que comete un solo paso, partiendo de un valor exacto;
   - **propagado**: el que arrastran los pasos anteriores.

   **Local + propagado = global.**
2. **Error de redondeo**: sale de trabajar con un número finito de cifras.

### Orden del método

Euler es la **serie de Taylor cortada en el término de primer orden**:

$$y_{i+1} = y_i + f(x_i, y_i)\,h + \underbrace{\frac{f'(x_i, y_i)}{2!}h^2 + \cdots}_{\text{lo que Euler descarta}}$$

Por eso (Ecs. 25.7–25.9):

- **error local** $= O(h^2)$;
- **error global** $= O(h)$.

Es un **método de primer orden**: el orden de un método es el exponente de $h$ en el
**error global**. Consecuencia práctica (Ej. 25.3): **si se divide $h$ por 2, el error
global se divide por 2** y el local por 4.

Euler da el resultado **exacto** solo si la solución es una **recta** (en ese caso la
derivada es constante y la tangente coincide con la curva).

### Ventaja y limitación

- **Ventaja:** es el más simple de entender y de programar; sirve para análisis rápidos.
- **Limitación:** supone que la pendiente del principio vale para todo el intervalo. Para
  bajar el error hace falta un $h$ muy chico y, por lo tanto, **muchísimos pasos**: en el
  problema del Ej. 25.1, aun con $h = 0.001$ (5 000 pasos) el error en $x = 5$ sigue por
  encima del 0.1 % (Fig. 25.5).
- Además puede ser **inestable** si $h$ es grande (sección 7).

## 3. Método de Heun (predictor-corrector)

### La idea

El defecto de Euler es usar **una sola** pendiente, la del principio. Heun usa **dos**
(una al principio y otra al final) y las promedia.

Pero la pendiente al final, $f(x_{i+1}, y_{i+1})$, necesita $y_{i+1}$, que es justo lo que
no se conoce. Solución: **primero se lo estima con Euler** y después se corrige.

**Predictor** (Ec. 25.15) — Euler común:

$$y^0_{i+1} = y_i + f(x_i, y_i)\, h$$

**Corrector** (Ec. 25.16) — promedio de las dos pendientes:

$$y_{i+1} = y_i + \frac{f(x_i, y_i) + f(x_{i+1}, y^0_{i+1})}{2}\, h$$

### Qué significa "predictor-corrector"

El **predictor** da una primera estimación (gruesa) de $y_{i+1}$. El **corrector** la usa
para calcular la pendiente al final y producir una estimación mejor.

Como $y_{i+1}$ aparece de los dos lados del corrector, se puede **iterar**: meter el $y_{i+1}$
corregido de nuevo en el lado derecho, hasta que el error relativo aproximado

$$\varepsilon_a = \left|\frac{y^j_{i+1} - y^{j-1}_{i+1}}{y^j_{i+1}}\right| 100\%$$

baje de la tolerancia (Ec. 25.17). **Ojo:** iterar converge a un valor con error de
truncamiento finito, **no** al valor verdadero, y con pasos grandes alguna iteración
puede incluso empeorar el resultado.

### Ejemplo 25.5 (primer paso)

$y' = 4e^{0.8x} - 0.5y$, $y(0) = 2$, $h = 1$. Valor verdadero: $y(1) = 6.194631$.

**Paso 1 — pendiente al principio:** $f(0, 2) = 4e^0 - 0.5(2) = 3$.

**Paso 2 — predictor** (Euler): $y^0_1 = 2 + 3(1) = 5$. Error: 19.3 % (el libro imprime 25.3 %, pero $\frac{6.194631 - 5}{6.194631} = 19.3\%$, que es además lo que cuadra con el "factor 2.4" del paso 5).

**Paso 3 — pendiente al final**, con el valor predicho:
$f(1, 5) = 4e^{0.8} - 0.5(5) = 8.902164 - 2.5 = 6.402164$.

**Paso 4 — pendiente promedio:** $\frac{3 + 6.402164}{2} = 4.701082$.

**Paso 5 — corrector:** $y_1 = 2 + 4.701082(1) = 6.701082$. Error: $-8.18\%$.

Sin iterar, **Heun reduce el error 2.4 veces respecto de Euler**. Iterando el corrector:
$6.275811$ (1.31 %), $6.382129$ (3.03 %: empeoró), … hasta converger en $6.360865$ (2.68 %)
después de 15 iteraciones.

### Orden y relación con el trapecio

Si $f$ depende solo de $x$, el corrector es exactamente la **regla del trapecio**
(Ec. 25.23). Por eso:

- error local $O(h^3)$, error global $O(h^2)$: **segundo orden**;
- exacto cuando la solución es una **cuadrática**;
- dividir $h$ por 2 divide el error global por 4.

**Costo:** dos evaluaciones de $f$ por paso (Euler, una).

## 4. Método del punto medio (polígono mejorado)

Otra mejora de Euler: en vez de promediar dos extremos, usar la pendiente **en el centro
del intervalo**.

1. Avanzar **medio paso** con Euler (Ec. 25.25):
   $y_{i+1/2} = y_i + f(x_i, y_i)\,\frac{h}{2}$.
2. Calcular la pendiente ahí (Ec. 25.26): $f(x_{i+1/2},\, y_{i+1/2})$.
3. Usar esa pendiente para el paso **completo**, **desde $y_i$** (Ec. 25.27):

$$y_{i+1} = y_i + f(x_{i+1/2},\, y_{i+1/2})\, h$$

**Ej. 25.6** (el polinomio del Ej. 25.1): $f(0.25) = 4.21875$, así que
$y(0.5) = 1 + 4.21875(0.5) = 3.109375$, con error 3.4 % (Euler tenía 63.1 %).

- Error local $O(h^3)$, global $O(h^2)$: también **segundo orden**.
- Funciona mejor que Euler por la misma razón por la que la **diferencia centrada**
  aproxima mejor la derivada que la diferencia hacia adelante.
- Se corresponde con la **regla del punto medio** de integración, así como Heun con el
  trapecio.
- A diferencia de Heun, **no se puede iterar**: $y_{i+1}$ no aparece del lado derecho.

## 5. Métodos de Runge-Kutta

### La forma general

Los métodos de Runge-Kutta (RK) **logran la exactitud de la serie de Taylor de orden alto
sin calcular derivadas de orden superior**: solo evalúan $f$ en varios puntos del
intervalo. Forma general (Ecs. 25.28–25.29):

$$y_{i+1} = y_i + \phi\, h, \qquad \phi = a_1 k_1 + a_2 k_2 + \cdots + a_n k_n$$

$\phi$ se llama **función incremento** (una pendiente representativa del intervalo), y cada
$k$ es una pendiente evaluada en un punto que depende de la $k$ anterior:

$$k_1 = f(x_i, y_i), \qquad k_2 = f(x_i + p_1 h,\ y_i + q_{11} k_1 h), \qquad \dots$$

Las constantes $a$, $p$, $q$ se eligen **igualando con la serie de Taylor**. Con $n = 1$
sale **Euler**: Euler es el RK de primer orden.

### RK de segundo orden: una familia entera

Con $n = 2$, igualar con Taylor da **tres ecuaciones para cuatro incógnitas**:

$$a_1 + a_2 = 1, \qquad a_2 p_1 = \tfrac12, \qquad a_2 q_{11} = \tfrac12$$

Sobra un grado de libertad: se elige $a_2$ y salen **infinitas versiones**. Las tres que
da el libro:

| $a_2$ | Método | Fórmula |
|---|---|---|
| $\tfrac12$ | **Heun** sin iterar (Ec. 25.36) | $y_{i+1} = y_i + \left(\tfrac12 k_1 + \tfrac12 k_2\right)h$, con $k_2 = f(x_i + h,\ y_i + k_1 h)$ |
| $1$ | **Punto medio** (Ec. 25.37) | $y_{i+1} = y_i + k_2 h$, con $k_2 = f(x_i + \tfrac12 h,\ y_i + \tfrac12 k_1 h)$ |
| $\tfrac23$ | **Ralston** (Ec. 25.38) | $y_{i+1} = y_i + \left(\tfrac13 k_1 + \tfrac23 k_2\right)h$, con $k_2 = f(x_i + \tfrac34 h,\ y_i + \tfrac34 k_1 h)$ |

O sea que **Heun y punto medio son dos casos de RK2**. Ralston es el que **minimiza el
error de truncamiento** dentro de la familia.

Comparación con el polinomio del Ej. 25.1, $h = 0.5$ (Tabla 25.3 del libro y Tabla 25.1
para Euler):

```grafico
tipo: lineas
titulo: Euler y los tres RK de segundo orden (h = 0.5)

x, Verdadera, Euler, Heun, Punto medio, Ralston
0, 1, 1, 1, 1, 1
0.5, 3.21875, 5.25, 3.4375, 3.109375, 3.277344
1, 3, 5.875, 3.375, 2.8125, 3.101563
1.5, 2.21875, 5.125, 2.6875, 1.984375, 2.347656
2, 2, 4.5, 2.5, 1.75, 2.140625
2.5, 2.71875, 4.75, 3.1875, 2.484375, 2.855469
3, 4, 5.875, 4.375, 3.8125, 4.117188
3.5, 4.71875, 7.125, 4.9375, 4.609375, 4.800781
4, 3, 7, 3, 3, 3.03125
```

Euler se despega enseguida; los tres de segundo orden siguen la curva de cerca.

### RK de cuarto orden clásico (RK4)

Es **el más usado** (Ec. 25.40):

$$y_{i+1} = y_i + \frac{1}{6}\left(k_1 + 2k_2 + 2k_3 + k_4\right) h$$

$$k_1 = f(x_i,\ y_i)$$

$$k_2 = f\!\left(x_i + \tfrac12 h,\ y_i + \tfrac12 k_1 h\right)$$

$$k_3 = f\!\left(x_i + \tfrac12 h,\ y_i + \tfrac12 k_2 h\right)$$

$$k_4 = f\!\left(x_i + h,\ y_i + k_3 h\right)$$

Qué es cada $k$ (Fig. 25.15):

- $k_1$: pendiente **al principio** (la de Euler).
- $k_2$: pendiente **en el medio**, llegando con $k_1$.
- $k_3$: pendiente **en el medio otra vez**, pero llegando con $k_2$ (una estimación mejor).
- $k_4$: pendiente **al final**, llegando con $k_3$.

Los pesos $1, 2, 2, 1$ (suman 6) son los de la **regla de Simpson 1/3**: si $f$ depende
solo de $x$, RK4 **es** Simpson 1/3.

**Ej. 25.7a** (el polinomio): $k_1 = 8.5$, $k_2 = k_3 = 4.21875$, $k_4 = 1.25$.

$$y(0.5) = 1 + \frac{8.5 + 2(4.21875) + 2(4.21875) + 1.25}{6}(0.5) = 1 + 4.4375(0.5) = 3.21875$$

**Exacto**, porque la solución es de cuarto grado y RK4 es exacto hasta cuárticas.

**Ej. 25.7b**: $y' = 4e^{0.8x} - 0.5y$, $y(0) = 2$, $h = 0.5$.

**Paso 1.** $k_1 = f(0, 2) = 4 - 1 = 3$.

**Paso 2.** Ir al medio con $k_1$: $y = 2 + 3(0.25) = 2.75$.
$k_2 = f(0.25,\ 2.75) = 4e^{0.2} - 1.375 = 3.510611$.

**Paso 3.** Ir al medio con $k_2$: $y = 2 + 3.510611(0.25) = 2.877653$.
$k_3 = f(0.25,\ 2.877653) = 4e^{0.2} - 1.438827 = 3.446785$.

**Paso 4.** Ir al final con $k_3$: $y = 2 + 3.446785(0.5) = 3.723392$.
$k_4 = f(0.5,\ 3.723392) = 4e^{0.4} - 1.861696 = 4.105603$.

**Paso 5.** Promedio ponderado:

$$\phi = \frac{3 + 2(3.510611) + 2(3.446785) + 4.105603}{6} = 3.503399$$

$$y(0.5) = 2 + 3.503399(0.5) = 3.751700$$

Verdadero: $3.751521$. Error: 0.005 %.

> **Dos erratas en el libro (p. 748).** En el paso 4 imprime
> $y(0.5) = 2 + 3.071785(0.5)$: el número correcto es $k_3 = 3.446785$ (con $3.071785$ no
> da el $3.723392$ que el propio libro escribe a la derecha). Y al final imprime
> $3.751669$; con su propio $\phi = 3.503399$ da $3.751700$. Ninguna de las dos cambia la
> conclusión.

### Por qué RK4 es el estándar

1. **Es de cuarto orden**: error local $O(h^5)$, global $O(h^4)$. Dividir $h$ por 2 divide
   el error **por 16** (Euler: por 2).
2. **Solo usa la $f$ de la EDO**: no hace falta derivarla, a diferencia del método de
   Taylor de orden alto, que con $f(x, y)$ exige regla de la cadena cada vez más pesada.
3. **Es de un paso, o sea autoiniciable**: arranca con la condición inicial sola, y se
   puede cambiar $h$ en cualquier momento.
4. **Mejor relación exactitud/trabajo**: por cada evaluación de $f$, da mucho más
   exactitud que los de orden menor (Ej. 25.8, Fig. 25.16). Y pasar a quinto orden
   (Butcher) cuesta **seis** evaluaciones en vez de cinco, con ganancias cada vez menores:
   cuatro es el punto de equilibrio.

**Costo:** cuatro evaluaciones de $f$ por paso.

## 6. Tabla comparativa

| Método | Evaluaciones de $f$ por paso | Error local | Error global | Exacto si la solución es | ¿Iterable? |
|---|---|---|---|---|---|
| Euler (RK1) | 1 | $O(h^2)$ | $O(h)$ | recta | no |
| Heun (RK2) | 2 | $O(h^3)$ | $O(h^2)$ | cuadrática | **sí**, el corrector |
| Punto medio (RK2) | 2 | $O(h^3)$ | $O(h^2)$ | cuadrática | no |
| Ralston (RK2) | 2 | $O(h^3)$ | $O(h^2)$ | cuadrática | no |
| RK3 | 3 | $O(h^4)$ | $O(h^3)$ | cúbica | no |
| **RK4 clásico** | 4 | $O(h^5)$ | $O(h^4)$ | cuártica | no |

**Regla para recordar:** el error global es una potencia **menos** que el local (cada paso
mete un error local, y hay $\sim 1/h$ pasos).

```mermaid
flowchart TD
    A["dy/dx = f(x,y), y(x0) = y0"] --> B{"¿Usa solo el punto anterior?"}
    B -->|Sí: un paso| C["Runge-Kutta"]
    B -->|No: varios puntos previos| D["Pasos múltiples: Heun sin autoinicio, Adams, Milne"]
    C --> E["RK1 = Euler"]
    C --> F["RK2 = Heun, punto medio, Ralston"]
    C --> G["RK4 clásico"]
    A --> H{"¿Tiene partes muy rápidas y muy lentas?"}
    H -->|Sí: rígida| I["Métodos implícitos: Euler hacia atrás, Gear"]
```

## 7. Estabilidad: el puente con tiempo discreto

Aplicar Euler a la EDO de prueba $y' = -ay$ (con $a > 0$, cuya solución exacta
$y_0 e^{-ax}$ tiende a cero):

$$y_{i+1} = y_i + (-a y_i) h = (1 - ah)\, y_i$$

**Esto es una ecuación en diferencias de primer orden**, como las del cap. 5 de Señales.
Su valor característico es $z = 1 - ah$ y la solución es $y_i = y_0 (1 - ah)^i$.

Con el criterio del cap. 5 (estable si $|z| < 1$):

$$|1 - ah| < 1 \iff 0 < h < \frac{2}{a}$$

Es exactamente lo que dice Chapra (sección 26.1): **si $h > 2/a$, Euler explota**, aunque la
solución verdadera tienda a cero. Además, si $1/a < h < 2/a$, $z$ es negativo y la solución
numérica **oscila** cambiando de signo (es lo que muestra la Fig. 26.2a con $h = 0.0015$).

**Por qué importa:** un método numérico para EDO convierte una ecuación diferencial (TC) en
una ecuación en diferencias (TD). La estabilidad del método es la estabilidad de esa
ecuación en diferencias.

## 8. Rigidez y métodos implícitos (26.1)

Una EDO (o un sistema) es **rígida** cuando tiene componentes que cambian **muy rápido**
junto con otros que cambian **muy lento**. Ejemplo del libro (Ec. 26.1):

$$\frac{dy}{dt} = -1000y + 3000 - 2000e^{-t}, \qquad y = 3 - 0.998e^{-1000t} - 2.002e^{-t}$$

El término $e^{-1000t}$ desaparece en menos de 0.005 unidades de tiempo, pero **por
estabilidad** obliga a Euler a usar $h < 2/1000 = 0.002$ en **todo** el intervalo. Ni el
paso adaptativo lo salva: el límite es de estabilidad, no de exactitud.

**La salida: métodos implícitos.** Euler **hacia atrás** (o implícito) evalúa la pendiente
en el punto **nuevo**:

$$y_{i+1} = y_i + f(x_{i+1}, y_{i+1})\, h$$

Para $y' = -ay$ da $y_{i+1} = \dfrac{y_i}{1 + ah}$: ahora $z = \dfrac{1}{1 + ah}$, que tiene
módulo menor que 1 **para cualquier $h > 0$**. Es **incondicionalmente estable**.

**El precio:** la incógnita queda de los dos lados, así que en cada paso hay que **despejar**
(una ecuación; en un sistema, un **sistema de ecuaciones**, y si es no lineal, por
Newton-Raphson). Es de primer orden. El más usado para sistemas rígidos es el **método de
Gear**, implícito y basado en diferencias hacia atrás.

| | Explícito | Implícito |
|---|---|---|
| Pendiente evaluada en | el punto conocido $(x_i, y_i)$ | el punto nuevo $(x_{i+1}, y_{i+1})$ |
| Cálculo por paso | directo | hay que resolver una ecuación |
| Estabilidad | condicionada a $h$ | incondicional (Euler implícito) |
| Ejemplos | Euler, Heun, RK4 | Euler hacia atrás, Gear |

## 9. Un paso vs pasos múltiples (26.2)

**Métodos de un paso:** para calcular $y_{i+1}$ usan **solo** $(x_i, y_i)$. Las pendientes
adicionales que necesitan (las $k$) las evalúan **dentro** del intervalo. Ejemplos: Euler,
Heun, punto medio, Ralston, RK4.

**Métodos de pasos múltiples (multipaso):** usan **varios puntos anteriores**
$y_i, y_{i-1}, y_{i-2}, \dots$, ya calculados. La curvatura que dibujan esos puntos da
información sobre la trayectoria, que se aprovecha sin evaluar $f$ en puntos nuevos.

El ejemplo más simple es el **Heun sin autoinicio** (Ec. 26.12). Mejora el predictor de
Heun usando el punto **anterior** y un paso doble:

$$\text{Predictor: } y^0_{i+1} = y_{i-1} + f(x_i, y_i)\, 2h \qquad \text{(punto medio, } O(h^3)\text{)}$$

$$\text{Corrector: } y_{i+1} = y_i + \frac{f(x_i, y_i) + f(x_{i+1}, y^0_{i+1})}{2}\, h \qquad \text{(trapecio)}$$

Otros ejemplos: **Adams-Bashforth** (predictor) y **Adams-Moulton** (corrector), **Milne**.

| | Un paso | Pasos múltiples |
|---|---|---|
| Información que usa | solo $(x_i, y_i)$ | varios puntos previos |
| ¿Arranca solo? | **sí**, autoiniciable | **no**: necesita valores previos, que se sacan con un método de un paso (p. ej. RK4) |
| Cambiar $h$ | fácil | engorroso (los puntos previos quedan mal espaciados) |
| Evaluaciones de $f$ | varias por paso | pocas: reutiliza las ya calculadas |
| Estimación del error | no sale gratis | sale de comparar predictor y corrector |
| Ejemplos | Euler, Heun, RK4 | Heun sin autoinicio, Adams, Milne |

> **Objetivo 13 de la Parte 7 (Tabla PT7.1):** todos los métodos de pasos múltiples
> son **predictor-corrector**, pero **no al revés**. Heun es predictor-corrector y es de un
> solo paso.

## 10. Sistemas y EDO de orden superior (25.4)

**Una EDO de orden $n$ se convierte en un sistema de $n$ EDO de primer orden.** Ejemplo:
$y'' + 3y' + 2y = 0$ con $y_1 = y$ y $y_2 = y'$:

$$y_1' = y_2, \qquad y_2' = -2y_1 - 3y_2$$

Hacen falta $n$ condiciones iniciales ($y(0)$ y $y'(0)$).

Después se aplica el método **a cada ecuación en el mismo paso**, calculando **todas** las
pendientes con los valores del principio antes de avanzar. **Ej. 25.9** (Euler, $h = 0.5$,
$y_1(0) = 4$, $y_2(0) = 6$):

$$\frac{dy_1}{dx} = -0.5y_1, \qquad \frac{dy_2}{dx} = 4 - 0.3y_2 - 0.1y_1$$

$$y_1(0.5) = 4 + [-0.5(4)](0.5) = 3$$

$$y_2(0.5) = 6 + [4 - 0.3(6) - 0.1(4)](0.5) = 6.9$$

En la segunda ecuación se usa $y_1 = 4$, **no** el $3$ recién calculado. (Al revés que en
Gauss-Seidel: acá todas las pendientes se evalúan en el **mismo** punto $x_i$.) Con RK4 es
igual: primero todas las $k_1$, después todas las $k_2$, etc.

## 11. Paso adaptativo (25.5), en una línea

Usar $h$ chico donde la solución cambia rápido y grande donde es suave. Se estima el error
de cada paso (por ejemplo, **RK-Fehlberg** combina un RK4 y un RK5 que comparten las
mismas evaluaciones de $f$ y compara los resultados) y se agranda o achica $h$ según si el
error quedó por debajo o por encima de la tolerancia.

## 12. Respuestas modelo (media carilla cada una)

### "Explique los métodos numéricos para resolver EDO" (parcial del 25/11, Ej. 4c)

Resuelven $\frac{dy}{dx} = f(x, y)$ con $y(x_0) = y_0$, calculando la solución en puntos
separados por un paso $h$. Todos avanzan con $y_{i+1} = y_i + \phi h$, donde $\phi$ es una
estimación de la pendiente en el intervalo; se diferencian en cómo la estiman. **Euler**
usa la pendiente al principio: es simple pero de primer orden (error global $O(h)$).
**Heun** promedia la pendiente al principio y al final, prediciendo el final con Euler y
corrigiendo con el promedio (predictor-corrector, segundo orden). **Punto medio** usa la
pendiente en el centro del intervalo (segundo orden). Los **Runge-Kutta** generalizan la
idea combinando varias pendientes; el **RK4 clásico** promedia cuatro con pesos 1-2-2-1, es
de cuarto orden y es el más usado. Todos estos son **de un paso**; los **de pasos
múltiples** (Adams, Milne) aprovechan además puntos anteriores. Para EDO **rígidas** se
usan métodos **implícitos**, que son estables con cualquier $h$.

### "Explique el método de Euler. Fórmula y principal limitación" (simulacro 4)

Aproxima la solución avanzando sobre la recta tangente: $y_{i+1} = y_i + f(x_i, y_i)h$. Es
la serie de Taylor cortada en el término lineal, por eso su error local es $O(h^2)$ y el
global $O(h)$: es de primer orden. **Limitación:** supone que la pendiente del principio
del intervalo vale para todo el intervalo; el error crece paso a paso y para hacerlo chico
hay que usar $h$ muy pequeño, o sea muchísimos pasos (dividir $h$ por 2 solo divide el
error por 2). Además, con $h$ grande puede volverse inestable: para $y' = -ay$ explota si
$h > 2/a$.

### "Explique Heun. ¿Qué es predictor-corrector y qué ventaja tiene sobre Euler?" (simulacro 5)

Heun estima la pendiente como el promedio de la del principio y la del final del
intervalo. Como la del final necesita el $y_{i+1}$ desconocido, primero lo **predice** con
Euler ($y^0_{i+1} = y_i + f(x_i, y_i)h$) y después lo **corrige** con el promedio
($y_{i+1} = y_i + \frac{f(x_i, y_i) + f(x_{i+1}, y^0_{i+1})}{2}h$). Eso es un método
**predictor-corrector**: una fórmula da una estimación inicial y otra la mejora; el
corrector incluso se puede iterar. **Ventaja:** es de segundo orden (error global
$O(h^2)$ contra $O(h)$ de Euler), equivale a la regla del trapecio y es exacto para
soluciones cuadráticas. En el Ej. 25.5 del libro, un solo paso baja el error de 19.3 % a
8.2 %. Cuesta dos evaluaciones de $f$ por paso en vez de una.

### "Explique RK4 y por qué es el más usado" (simulacro 6)

Calcula cuatro pendientes por paso: $k_1$ al principio, $k_2$ y $k_3$ en el medio (cada una
llegando con la anterior) y $k_4$ al final, y las promedia con pesos 1-2-2-1:
$y_{i+1} = y_i + \frac16(k_1 + 2k_2 + 2k_3 + k_4)h$. Es el más usado porque: es de **cuarto
orden** (error global $O(h^4)$: dividir $h$ por 2 divide el error por 16); logra la
exactitud de la serie de Taylor de cuarto orden **sin derivar** $f$; es **de un paso**, así
que arranca solo con la condición inicial y permite cambiar $h$ cuando se quiera; y tiene
la mejor relación entre exactitud y evaluaciones de $f$: los de orden mayor cuestan más
evaluaciones de las que ganan.

### "Diferencia entre métodos de un paso y de pasos múltiples. Un ejemplo de cada uno" (simulacro 6)

Los **de un paso** calculan $y_{i+1}$ usando solo el punto anterior $(x_i, y_i)$; si
necesitan más información, evalúan $f$ en puntos intermedios del intervalo. Son
autoiniciables y permiten cambiar $h$ fácilmente. Ejemplo: **RK4** (o Euler, o Heun). Los
**de pasos múltiples** usan varios puntos ya calculados ($y_i, y_{i-1}, \dots$) para
aprovechar la curvatura de la solución, y así necesitan menos evaluaciones de $f$ por
paso y dan una estimación del error comparando predictor y corrector. **No son
autoiniciables**: los primeros valores hay que sacarlos con un método de un paso. Ejemplo:
**Heun sin autoinicio**, cuyo predictor es $y^0_{i+1} = y_{i-1} + f(x_i, y_i)2h$, o
**Adams-Bashforth-Moulton**. Todos los multipaso son predictor-corrector, pero no al revés.

## 13. Errores típicos

- **Confundir error local con global.** El orden de un método se dice por el **global**:
  Euler es de primer orden aunque su error local sea $O(h^2)$.
- **En punto medio, avanzar el paso completo desde $y_{i+1/2}$.** El paso completo sale
  **desde $y_i$** con la pendiente del medio.
- **En RK4, ir al medio con $h$ entero.** $k_2$ y $k_3$ usan $\tfrac12 h$; solo $k_4$ usa $h$.
- **En RK4, calcular $k_3$ con $k_1$.** $k_3$ llega al medio con $k_2$; $k_4$ llega al final
  con $k_3$.
- **Olvidar el $\tfrac16$** o los pesos 2 de $k_2$ y $k_3$.
- **Creer que iterar el corrector de Heun da el valor exacto.** Converge a un valor con
  error de truncamiento (Ej. 25.5: 2.68 %), y una iteración puede empeorar.
- **Decir que Heun es multipaso porque es predictor-corrector.** Es de un paso.
- **En sistemas, usar el valor nuevo de $y_1$ para la pendiente de $y_2$** en el mismo paso.
- **Pensar que un $h$ más chico solo mejora la exactitud.** También decide la
  **estabilidad**: Euler con $h > 2/a$ diverge aunque la solución verdadera tienda a cero.

## 14. Autoevaluación

**1.** Con $y' = -2y$, $y(0) = 1$ y $h = 0.1$, calcule $y(0.1)$ con Euler.

**2.** Mismo problema con Heun sin iterar.

**3.** Mismo problema con punto medio.

**4.** Mismo problema con RK4. Compare con el valor exacto $e^{-0.2} = 0.818731$.

**5.** ¿Para qué valores de $h$ el método de Euler aplicado a $y' = -2y$ es estable? ¿Y sin
oscilaciones?

**6.** Si con RK4 y $h = 0.2$ el error global es $10^{-4}$, ¿cuánto se espera con $h = 0.1$?
¿Y con Euler, si con $h = 0.2$ fuera $10^{-2}$?

**7.** Escriba $y'' + 3y' + 2y = 0$, $y(0) = 1$, $y'(0) = 0$ como sistema y dé un paso de
Euler con $h = 0.1$.

**8.** ¿Por qué un método de pasos múltiples no puede arrancar solo?

### Respuestas

**1.** $y_1 = 1 + (-2)(0.1) = 0.8$. Error: 2.3 %.

**2.** Predictor: $y^0 = 0.8$. Pendiente al final: $-2(0.8) = -1.6$. Promedio:
$\frac{-2 - 1.6}{2} = -1.8$. $y_1 = 1 - 1.8(0.1) = 0.82$. Error: 0.16 %.

**3.** Medio paso: $y_{1/2} = 1 + (-2)(0.05) = 0.9$. Pendiente ahí: $-1.8$.
$y_1 = 1 - 1.8(0.1) = 0.82$. (Para esta EDO lineal coincide con Heun.)

**4.** $k_1 = -2$; $k_2 = -2(1 - 0.1) = -1.8$; $k_3 = -2(1 - 0.09) = -1.82$;
$k_4 = -2(1 - 0.182) = -1.636$.
$\phi = \frac{-2 - 3.6 - 3.64 - 1.636}{6} = -1.812667$; $y_1 = 1 - 0.181267 = 0.818733$.
Error: $2 \times 10^{-6}$, o sea 0.0003 %.

**5.** $z = 1 - 2h$; $|z| < 1 \iff 0 < h < 1$. Sin oscilar hace falta además $z \geq 0$, o
sea $h \leq 0.5$.

**6.** RK4 es de cuarto orden: $10^{-4} / 2^4 \approx 6 \times 10^{-6}$. Euler es de primer
orden: $10^{-2} / 2 = 5 \times 10^{-3}$.

**7.** $y_1' = y_2$, $y_2' = -2y_1 - 3y_2$, con $y_1(0) = 1$, $y_2(0) = 0$.
$y_1(0.1) = 1 + 0(0.1) = 1$; $y_2(0.1) = 0 + (-2 - 0)(0.1) = -0.2$.

**8.** Porque su fórmula necesita valores anteriores ($y_{i-1}$, …) que al principio no
existen: solo se conoce $y_0$. Los primeros puntos se calculan con un método de un paso.

---

**Fuentes:** Chapra & Canale, 5ª ed., cap. 25 (secciones 25.1 a 25.5, Ejs. 25.1, 25.3,
25.5 a 25.9) y cap. 26 (secciones 26.1 y 26.2, Ej. 26.1). El parcial tomado está resuelto
en `../parcial-tomado/parcial-2-2026-resuelto.md`; las preguntas de práctica, en
`../simulacros/simulacro-4.md` a `simulacro-6.md`.
