# Simulacro 7 — Resolución

[TOC]

> No abrir hasta haber resuelto `simulacro-7.md`.

Puntaje sugerido: 20 puntos por ejercicio. Aprobás con 60. Al corregir, anotá **en qué paso** te equivocaste y buscá ese error en la lista de `../resumenes-hablados/RESUMEN-parcial-2.md`.

---

## 1) Ecuación en diferencias

$$y[n] - 0.75\,y[n-1] + 0.125\,y[n-2] = x[n], \qquad y[-1] = 1,\; y[-2] = 0,\; x[n] = u[n]$$

### a) Iteración

**Paso 1 — Despejar** $y[n]$:

$$y[n] = x[n] + 0.75\,y[n-1] - 0.125\,y[n-2]$$

**Paso 2 — Iterar** desde $n = 0$, con $x[n] = 1$ para $n \ge 0$:

| $n$ | cuenta | $y[n]$ |
|---|---|---|
| 0 | $1 + 0.75(1) - 0.125(0)$ | $1.75$ |
| 1 | $1 + 0.75(1.75) - 0.125(1)$ | $2.1875$ |
| 2 | $1 + 0.75(2.1875) - 0.125(1.75)$ | $2.421875$ |

### b) Entrada cero

**Paso 1 — Ecuación característica.** Con $y[n] \to z^2$, $y[n-1] \to z$ y $y[n-2] \to 1$:

$$z^2 - 0.75z + 0.125 = 0 \;\Longrightarrow\; z = \frac{0.75 \pm \sqrt{0.5625 - 0.5}}{2} = \frac{0.75 \pm 0.25}{2}$$

$$z_1 = 0.5 \qquad z_2 = 0.25$$

**Paso 2 — Forma** (raíces distintas, Ec. 5.30):

$$y_{zi}[n] = C_1(0.5)^n + C_2(0.25)^n$$

**Paso 3 — Constantes.** Toda la condición inicial va a $y_{zi}$. Recordá que $(0.5)^{-1} = 2$ y $(0.25)^{-1} = 4$:

$$y_{zi}[-1] = 2C_1 + 4C_2 = 1 \qquad y_{zi}[-2] = 4C_1 + 16C_2 = 0$$

De la segunda, $C_1 = -4C_2$. En la primera: $-8C_2 + 4C_2 = 1$, así que $C_2 = -0.25$ y $C_1 = 1$.

$$\boxed{\,y_{zi}[n] = (0.5)^n - 0.25\,(0.25)^n, \quad n \ge 0\,}$$

**Chequeo:** iterando la homogénea, $y_{zi}[0] = 0.75(1) - 0.125(0) = 0.75$, y la fórmula da $1 - 0.25 = 0.75$. ✔

### c) Respuesta al impulso

**Paso 1 — Forma:** la misma que $y_{zi}$, con otras constantes: $h[n] = A(0.5)^n + B(0.25)^n$.

**Paso 2 — Iterar en reposo** con $x[n] = \delta[n]$:

- $h[0] = 1$
- $h[1] = 0.75(1) = 0.75$

**Paso 3 — Ajustar:**

$$A + B = 1 \qquad 0.5A + 0.25B = 0.75$$

Reemplazando $B = 1 - A$: $0.5A + 0.25 - 0.25A = 0.75$, así que $0.25A = 0.5$, $A = 2$ y $B = -1$.

$$\boxed{\,h[n] = \left[2(0.5)^n - (0.25)^n\right]u[n]\,}$$

**Chequeo:** iterando, $h[2] = 0.75(0.75) - 0.125(1) = 0.4375$, y la fórmula da $2(0.25) - 0.0625 = 0.4375$. ✔

### d) Estado cero

**Paso 1 — Plantear.** $h$ es causal y $x = u[n]$ arranca en 0, así que valen los límites de $0$ a $n$ (Ec. 5.22). Usando la conmutatividad:

$$y_{zs}[n] = \sum_{m=0}^{n} h[m]\,x[n-m] = \sum_{m=0}^{n} h[m] = 2\sum_{m=0}^{n}(0.5)^m - \sum_{m=0}^{n}(0.25)^m$$

**Paso 2 — Serie geométrica:**

$$2\cdot\frac{1 - 0.5^{n+1}}{0.5} = 4 - 2(0.5)^n \qquad \frac{1 - 0.25^{n+1}}{0.75} = \frac{4}{3} - \frac{1}{3}(0.25)^n$$

**Paso 3 — Restar:**

$$\boxed{\,y_{zs}[n] = \left[\frac{8}{3} - 2(0.5)^n + \frac{1}{3}(0.25)^n\right]u[n]\,}$$

**Chequeo:** $y_{zs}[0] = \frac{8}{3} - 2 + \frac{1}{3} = 1 = h[0]$ ✔ y $y_{zs}[1] = \frac{8}{3} - 1 + \frac{1}{12} = 1.75 = h[0] + h[1]$ ✔.

### e) Total, transitoria y permanente

$$y[n] = y_{zi} + y_{zs} = \frac{8}{3} + (1 - 2)(0.5)^n + \left(\frac{1}{3} - \frac{1}{4}\right)(0.25)^n$$

$$\boxed{\,y[n] = \frac{8}{3} - (0.5)^n + \frac{1}{12}(0.25)^n, \quad n \ge 0\,}$$

- **Permanente:** $\dfrac{8}{3}$, lo que no tiende a cero. Coincide con $H(1) = \dfrac{1}{1 - 0.75 + 0.125} = \dfrac{1}{0.375} = \dfrac{8}{3}$.
- **Transitoria:** $-(0.5)^n + \dfrac{1}{12}(0.25)^n$, que tiende a cero.

**Verificación con a):**

| $n$ | fórmula | iteración |
|---|---|---|
| 0 | $2.66667 - 1 + 0.08333 = 1.75$ | $1.75$ ✔ |
| 1 | $2.66667 - 0.5 + 0.02083 = 2.1875$ | $2.1875$ ✔ |
| 2 | $2.66667 - 0.25 + 0.00521 = 2.421875$ | $2.421875$ ✔ |

### f) Estabilidad

Las dos raíces cumplen $\lvert z_1 \rvert = 0.5 < 1$ y $\lvert z_2 \rvert = 0.25 < 1$: están dentro del círculo unitario, así que el sistema es **estable**. Se confirma con $h$:

$$\sum_{n=0}^{\infty} \lvert h[n] \rvert \le 2\sum (0.5)^n + \sum (0.25)^n = 4 + \frac{4}{3} < \infty$$

---

## 2) Convolución discreta

$$x[n] = \delta[n+1] + 2\delta[n] - \delta[n-2] \qquad h[n] = \delta[n] - \delta[n-1] + 3\delta[n-2]$$

### a) Método de las deltas

**Regla:** $\delta[n-a] * \delta[n-b] = \delta[n-(a+b)]$. Los corrimientos se suman, y se multiplica todos contra todos.

**Paso 1 — Primer término de $x$**, $\delta[n+1]$ (corrimiento $-1$):

$$\delta[n+1] - \delta[n] + 3\delta[n-1]$$

**Paso 2 — Segundo término**, $2\delta[n]$:

$$2\delta[n] - 2\delta[n-1] + 6\delta[n-2]$$

**Paso 3 — Tercer término**, $-\delta[n-2]$:

$$-\delta[n-2] + \delta[n-3] - 3\delta[n-4]$$

**Paso 4 — Juntar términos iguales:**

$$\boxed{\,y[n] = \delta[n+1] + \delta[n] + \delta[n-1] + 5\delta[n-2] + \delta[n-3] - 3\delta[n-4]\,}$$

**Verificación por tabla.** $x$ arranca en $n = -1$ con valores $[1,\ 2,\ 0,\ -1]$; $h$ arranca en $n = 0$ con $[1,\ -1,\ 3]$. La salida arranca en $-1 + 0 = -1$ y tiene $4 + 3 - 1 = 6$ muestras:

| $n$ | productos | $y[n]$ |
|---|---|---|
| −1 | $1\cdot1$ | 1 |
| 0 | $1(-1) + 2(1)$ | 1 |
| 1 | $1(3) + 2(-1) + 0(1)$ | 1 |
| 2 | $2(3) + 0(-1) + (-1)(1)$ | 5 |
| 3 | $0(3) + (-1)(-1)$ | 1 |
| 4 | $(-1)(3)$ | −3 |

**Chequeo de sumas:** $\sum x = 1 + 2 - 1 = 2$ y $\sum h = 1 - 1 + 3 = 3$, así que $\sum y$ tiene que dar 6. Y da $1 + 1 + 1 + 5 + 1 - 3 = 6$. ✔

### b) $y[2]$ por el método gráfico

$$y[2] = \sum_m x[m]\,h[2-m]$$

**Paso 1 — Reflejar y desplazar $h$.** $h[2-m]$ vale $h[0] = 1$ en $m = 2$, $h[1] = -1$ en $m = 1$ y $h[2] = 3$ en $m = 0$.

**Paso 2 — Superponer con $x[m]$** y multiplicar punto a punto:

| $m$ | $x[m]$ | $h[2-m]$ | producto |
|---|---|---|---|
| −1 | 1 | 0 | 0 |
| 0 | 2 | 3 | 6 |
| 1 | 0 | −1 | 0 |
| 2 | −1 | 1 | −1 |

**Paso 3 — Sumar:** $y[2] = 6 - 1 = 5$. ✔

### c) ¿Sirve $\sum_{m=0}^{n}$?

**No.** El límite inferior $m = 0$ exige que $x[m] = 0$ para $m < 0$, y acá $x[-1] = 1$. Se perdería toda la contribución de $\delta[n+1]$: por ejemplo, daría $y[-1] = 0$ en lugar de 1. El límite superior $n$ sí vale, porque $h$ es causal. La sumatoria correcta es $\sum_{m=-1}^{n}$ (o la general, de $-\infty$ a $\infty$). Es el mismo error de la hoja vieja `ejercicio4-rec2.jpg`.

### d) Causalidad y estabilidad

- **Causal:** sí, porque $h[n] = 0$ para todo $n < 0$ (arranca en $n = 0$).
- **Estable:** sí, porque $\sum \lvert h[n] \rvert = 1 + 1 + 3 = 5 < \infty$ (Ec. 5.57). Toda $h$ de duración finita es absolutamente sumable.

---

## 3) Serie de Fourier

$x(t) = 2$ en $0 < t < 1$ y $0$ en $1 < t < 2$, con $T = 2$.

### a) $\omega_0$ y $a_0$

$$\omega_0 = \frac{2\pi}{T} = \pi \qquad a_0 = \frac{\text{área en un período}}{T} = \frac{2\cdot 1}{2} = 1$$

### b) Coeficientes $a_k$

**Paso 1 — Plantear** (Ec. 7.9), integrando solo donde la señal no es cero:

$$a_k = \frac{1}{2}\int_0^1 2\,e^{-jk\pi t}\,dt = \int_0^1 e^{-jk\pi t}\,dt$$

**Paso 2 — Integrar** (se divide por $-jk\pi$ completo):

$$a_k = \frac{e^{-jk\pi t}}{-jk\pi}\Bigg|_0^1 = \frac{e^{-jk\pi} - 1}{-jk\pi} = \frac{1 - e^{-jk\pi}}{jk\pi}$$

**Paso 3 — Usar $e^{-jk\pi} = (-1)^k$:**

$$a_k = \frac{1 - (-1)^k}{jk\pi} = \begin{cases} \dfrac{2}{jk\pi} = -j\,\dfrac{2}{k\pi} & k \text{ impar} \\[2mm] 0 & k \text{ par},\ k \ne 0 \end{cases}$$

Los $a_k$ son **imaginarios puros** (salvo $a_0$). Eso anticipa la simetría del inciso d).

### c) Forma cosenoidal (7.11)

**Paso 1 — Módulo y fase** para $k$ impar positivo: $a_k = \dfrac{2}{k\pi}\,e^{-j\pi/2}$, así que

$$A_k = \frac{2}{k\pi} \qquad \theta_k = -\frac{\pi}{2}$$

**Paso 2 — Armar la (7.11)**, $x(t) = a_0 + 2\sum A_k\cos(k\omega_0 t + \theta_k)$, con amplitud $2A_k = \dfrac{4}{k\pi}$:

$$x(t) = 1 + \frac{4}{\pi}\cos\!\left(\pi t - \frac{\pi}{2}\right) + \frac{4}{3\pi}\cos\!\left(3\pi t - \frac{\pi}{2}\right) + \frac{4}{5\pi}\cos\!\left(5\pi t - \frac{\pi}{2}\right) + \cdots$$

Amplitudes: $1.273$, $0.424$, $0.255$. Caen como $1/k$.

### d) Forma trigonométrica (7.16) y simetría

**Paso 1 — Puentes (7.15):**

$$b_k = 2\,\mathrm{Re}\{a_k\} = 0 \qquad c_k = -2\,\mathrm{Im}\{a_k\} = -2\left(-\frac{2}{k\pi}\right) = \frac{4}{k\pi}\;\;(k \text{ impar})$$

y $\dfrac{b_0}{2} = a_0 = 1$.

**Paso 2 — Chequeo integrando directo (7.14):**

$$c_k = \frac{2}{2}\int_0^1 2\sin(k\pi t)\,dt = \frac{2\left(1 - \cos k\pi\right)}{k\pi} = \frac{4}{k\pi} \text{ si } k \text{ es impar} \;✔ \qquad b_k = \int_0^1 2\cos(k\pi t)\,dt = \frac{2\sin k\pi}{k\pi} = 0 \;✔$$

**Paso 3 — Serie:**

$$\boxed{\,x(t) = 1 + \frac{4}{\pi}\left(\sin\pi t + \frac{1}{3}\sin 3\pi t + \frac{1}{5}\sin 5\pi t + \cdots\right)\,}$$

Coincide con la (7.11), porque $\cos(\theta - \pi/2) = \sin\theta$.

**Por qué no hay cosenos:** $x(t) - 1$ vale $+1$ en $(0, 1)$ y $-1$ en $(1, 2)$: es una onda cuadrada **impar**. Una señal real e impar tiene $a_k$ imaginarios puros y $b_k = 0$ (solo senos). Sumar la constante 1 solo cambia $a_0$.

### e) Valor en $t = 0$

En $t = 0$ hay un salto: justo antes ($t = 0^-$, que equivale a $t = 2^-$) la señal vale 0, y justo después vale 2. Por las **condiciones de Dirichlet**, en una discontinuidad la serie converge al **promedio** de los dos lados:

$$\frac{0 + 2}{2} = 1$$

Se confirma en la serie: en $t = 0$ todos los senos valen cero y queda $x(0) = 1$. ✔

**Chequeo extra (Parseval):** $\frac{1}{2}\int_0^1 4\,dt = 2$, y $\sum \lvert a_k \rvert^2 = 1 + 2\sum_{k\,\text{impar}}\frac{4}{k^2\pi^2} = 1 + \frac{8}{\pi^2}\cdot\frac{\pi^2}{8} = 2$. ✔

---

## 4) Función propia y valor propio

$$y'' + 2y' + 2y = 2x$$

### a) Definiciones y $H(s)$

*Si a un sistema LIT estable se le aplica una exponencial compleja $e^{j\omega_0 t}$, la salida en estado permanente es la misma exponencial multiplicada por un número complejo: $y(t) = H(j\omega_0)\,e^{j\omega_0 t}$. Por eso $e^{j\omega_0 t}$ es una **función propia** del sistema (no cambia de forma), y $H(j\omega_0)$, la función de transferencia evaluada en la frecuencia de la entrada, es su **valor propio**.*

**$H(s)$:** proponiendo $y = H(s)e^{st}$ (o Laplace con condiciones iniciales nulas), cada derivada pasa a una potencia de $s$:

$$H(s)\left(s^2 + 2s + 2\right) = 2 \;\Longrightarrow\; H(s) = \frac{2}{s^2 + 2s + 2}$$

### b) Entrada $e^{j\sqrt{2}t}$

**Paso 1 — Evaluar en $s = j\sqrt{2}$**, con $s^2 = -2$:

$$H(j\sqrt{2}) = \frac{2}{-2 + 2\sqrt{2}\,j + 2} = \frac{2}{2\sqrt{2}\,j} = \frac{1}{\sqrt{2}\,j} = -\frac{j}{\sqrt{2}}$$

**Paso 2 — Polar:** $\lvert H \rvert = \dfrac{1}{\sqrt{2}}$ y $\angle H = -\dfrac{\pi}{2}$.

**Paso 3 — Salida:**

$$\boxed{\,y(t) = \frac{1}{\sqrt{2}}\,e^{j\left(\sqrt{2}\,t - \frac{\pi}{2}\right)}\,}$$

### c) Entrada $4 + 3\cos(\sqrt{2}t + \pi/6)$

**Paso 1 — Superposición.** Cada componente pasa por separado.

**Paso 2 — Continua:** $H(0) = \dfrac{2}{2} = 1$, así que la constante sale como $4 \cdot 1 = 4$.

**Paso 3 — Coseno:** el módulo multiplica la amplitud y el ángulo se suma a la fase:

$$3\cdot\frac{1}{\sqrt{2}} = \frac{3}{\sqrt{2}} \approx 2.121 \qquad \frac{\pi}{6} - \frac{\pi}{2} = -\frac{\pi}{3}$$

$$\boxed{\,y(t) = 4 + \frac{3}{\sqrt{2}}\cos\!\left(\sqrt{2}\,t - \frac{\pi}{3}\right)\,}$$

**Chequeo del módulo** con la fórmula general: $\lvert H(j\omega) \rvert = \dfrac{2}{\sqrt{(2 - \omega^2)^2 + (2\omega)^2}}$. Con $\omega = \sqrt{2}$ da $\dfrac{2}{\sqrt{0 + 8}} = \dfrac{1}{\sqrt{2}}$. ✔

### d) Por qué hay estado permanente

Los polos son las raíces de $s^2 + 2s + 2 = 0$: $s = -1 \pm j$. Tienen parte real negativa, así que el sistema es **estable**: sus modos naturales, $e^{-t}\cos t$ y $e^{-t}\sin t$, se extinguen. Cuando desaparece el transitorio, solo queda la parte forzada, que es la que da el valor propio. Además, la integral (7.3) que define $H(j\omega_0)$ converge porque $h(t)$ es absolutamente integrable.

Si el sistema fuera **inestable**, los modos naturales crecerían sin límite y dominarían la salida: no habría un estado permanente senoidal, y el resultado $H(j\omega_0)e^{j\omega_0 t}$ no describiría lo que se observa.

---

## 5) Teoría — Chapra, cap. 9

### a) Mal condicionado vs singular

*Un sistema está **mal condicionado** cuando pequeños cambios en sus coeficientes producen grandes cambios en la solución. Tiene solución única, pero es muy sensible al redondeo; su determinante es cercano a cero. Un sistema **singular** tiene determinante exactamente cero, porque al menos una ecuación es combinación de las otras: no tiene solución única (ninguna o infinitas). Gráficamente, en un sistema de 2×2, el mal condicionado son dos rectas **casi paralelas**, cuyo punto de corte es difícil de precisar; el singular son rectas **paralelas** (sin solución) o **coincidentes** (infinitas).*

### b) El sistema numérico

$$4x_1 + 2x_2 = 6 \qquad 2x_1 + 1.01x_2 = 3.01$$

**1. Determinantes.**

- Sin escalar: $D = 4(1.01) - 2(2) = 4.04 - 4 = 0.04$.
- Escalado (cada renglón dividido por su máximo, 4 y 2): $x_1 + 0.5x_2 = 1.5$ y $x_1 + 0.505x_2 = 1.505$, así que $D = 1(0.505) - 0.5(1) = 0.005$.

**Conclusión:** escalado, el determinante es mucho menor que 1 (un sistema bien condicionado da del orden de 1; en el Ej. 9.8, $1.333$). El sistema está **mal condicionado**. Las pendientes, $-2$ y $-2/1.01 \approx -1.98$, son casi iguales.

**2. Eliminación de Gauss.** Pivoteo parcial: en la columna 1, $\lvert 4 \rvert > \lvert 2 \rvert$, así que no hay intercambio.

$$f_{21} = \frac{2}{4} = 0.5 \qquad \left[\begin{array}{cc|c} 4 & 2 & 6 \\ 0 & 1.01 - 0.5(2) & 3.01 - 0.5(6) \end{array}\right] = \left[\begin{array}{cc|c} 4 & 2 & 6 \\ 0 & 0.01 & 0.01 \end{array}\right]$$

Sustitución hacia atrás: $x_2 = \dfrac{0.01}{0.01} = 1$ y $x_1 = \dfrac{6 - 2(1)}{4} = 1$.

**Chequeo:** $4 + 2 = 6$ ✔ y $2 + 1.01 = 3.01$ ✔. Además, $D = 4 \cdot 0.01 = 0.04$, que coincide con el inciso 1 (producto de la diagonal, sin intercambios).

**3. Con $3.02$.** El renglón 2 queda $[0,\ 0.01 \mid 3.02 - 3] = [0,\ 0.01 \mid 0.02]$, así que $x_2 = 2$ y $x_1 = \dfrac{6 - 4}{4} = 0.5$.

**Interpretación:** un cambio del $0.33\,\%$ en un término independiente movió la solución de $(1, 1)$ a $(0.5, 2)$: **la duplicó**. Es la definición de mal condicionado. Y la trampa de la sustitución: $(0.5, 2)$ en el sistema original da $6$ ✔ y $3.02 \approx 3.01$. Parece que "cierra", pero la solución está muy lejos.

### c) Pivoteo parcial

*Antes de eliminar con el renglón $k$, se busca en la columna $k$, de la diagonal hacia abajo, el elemento de mayor valor absoluto, y se intercambian renglones para que quede como pivote. Evita la división entre cero y reduce el error de redondeo: un pivote chico genera factores $f = a_{ik}/a_{kk}$ grandes, que amplifican los errores del renglón pivote, y en la sustitución se divide por él y aparecen restas de números casi iguales. Con el mayor pivote, los factores quedan con módulo $\le 1$. El pivoteo completo busca también en las columnas, pero casi no se usa: intercambiar columnas cambia el orden de las incógnitas y complica el programa sin una ganancia que lo justifique.* Además, **cada intercambio cambia el signo del determinante**.

### d) Escalamiento

*Es dividir cada ecuación por su coeficiente de mayor valor absoluto, de modo que el máximo de cada renglón sea 1. Hace falta cuando los coeficientes tienen magnitudes muy distintas (por ejemplo, por usar unidades diferentes), porque el pivoteo por valor absoluto puede elegir un pivote grande en términos absolutos pero chico en relación con su renglón (Ej. 9.10: $2x_1 + 100\,000x_2 = 100\,000$, $x_1 + x_2 = 2$, que sin escalar da $x_1 = 0$ con 3 cifras). Como el escalamiento también introduce redondeo, se recomienda usar los valores escalados **solo para decidir el pivoteo** y hacer las cuentas con los coeficientes originales.*

### e) Newton-Raphson para sistemas no lineales

*Para cada ecuación $f_k(x_1, \dots, x_n) = 0$ se escribe un desarrollo de Taylor de primer orden alrededor de la aproximación actual $\{X_i\}$ y se lo iguala a cero, como en la raíz. Como los valores de las funciones y sus derivadas en $\{X_i\}$ son conocidos, queda un sistema **lineal**:*

$$[Z]\{X_{i+1}\} = -\{F_i\} + [Z]\{X_i\} \qquad\text{o bien}\qquad [Z]\{\Delta X\} = -\{F_i\}$$

*donde $[Z]$ es el **Jacobiano** (elemento $kj$: $\partial f_k/\partial x_j$ evaluada en $X_i$) y $\{F_i\}$ el vector de funciones evaluadas. Se resuelve por eliminación de Gauss, se actualiza la aproximación y se repite hasta que el error sea menor que la tolerancia.*

**Desventajas:** *(1) a menudo no es fácil evaluar el Jacobiano, y por eso hay una variante que aproxima las derivadas por diferencias finitas; (2) requiere valores iniciales excelentes para converger, y con varias variables no hay un método simple para conseguirlos. Una alternativa más lenta pero de mejor convergencia es minimizar $\sum f_i^2$ (optimización).*

### f) Gauss vs Gauss-Jordan

*Gauss-Jordan elimina cada incógnita de **todas** las demás ecuaciones (no solo de las siguientes) y normaliza cada renglón dividiéndolo por su pivote. La matriz se transforma en la identidad y la solución queda en el vector del lado derecho, sin sustitución hacia atrás. Pero requiere $\approx n^3$ operaciones contra $\approx 2n^3/3$ de Gauss, un 50 % más. La sustitución hacia atrás que se ahorra cuesta solo del orden de $n^2$. Por eso **se prefiere la eliminación de Gauss**; Gauss-Jordan se sigue usando, por ejemplo, para calcular la matriz inversa.*

---

## Autoevaluación

| Ej. | Si fallaste en… | Repasá |
|---|---|---|
| 1 | $(0.5)^{-1}$, constantes, $h$ en reposo | `../resumenes-hablados/03-respuestas-tiempo-discreto.md`, secciones 2 y 3 |
| 2 | corrimientos, límites de la suma | `../resumenes-hablados/02-convolucion-discreta.md`, secciones 2 y 4 |
| 3 | $a_0$, primitiva, signo de $c_k$, el 2 de la (7.11) | `../resumenes-hablados/05-serie-de-fourier.md`, las tres formas y los puentes |
| 4 | $H(j\omega)$, fase | `../resumenes-hablados/04-funcion-propia.md`, secciones 3 y 4 |
| 5 | definiciones | `../resumenes-hablados/RESUMEN-parcial-2.md`, sección 4 |
