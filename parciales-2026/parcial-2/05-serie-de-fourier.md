# Punto 5 — Serie de Fourier: las tres formas

[TOC]

**Libro:** Mata Hernández, sección 7.3 (pp. 266–269 del libro, 273–276 del PDF), más el Ejemplo 7.6 (pp. 271–273).

**Mitad:** Señales. Entra como **práctica**. **Es el punto central del parcial:** el profe marcó por nombre las **Ecs. (7.11) y (7.16)**, y las dos están acá.

**Prerrequisito:** punto 4 (función propia y Euler para pasar senos a exponenciales).

**Complemento:** el Ejemplo 7.6 está resuelto entero en `ejemplo-7-6-explicado.md`. Este archivo lo resume y agrega dos ejemplos más.

## 1. La idea

En el punto 4 viste que, si la entrada es una suma de exponenciales $e^{jk\omega_0 t}$, la respuesta permanente sale evaluando $H$ en cada frecuencia. Pero ahí las entradas eran senos y cosenos sueltos, que se pasaban a exponenciales con Euler.

La serie de Fourier hace eso con **cualquier señal periódica**: un pulso, una cuadrada, un diente de sierra. La escribe como suma de exponenciales (o de cosenos) cuyas frecuencias son **múltiplos enteros** de una frecuencia fundamental.

| Símbolo | Qué es |
|---|---|
| $T$ | período de la señal |
| $\omega_0 = 2\pi/T$ | frecuencia fundamental (rad/s) |
| $k\omega_0$ | frecuencia de la **armónica $k$** |
| $a_k$ | coeficiente de la armónica $k$, en general **complejo** |
| $a_0$ | componente continua ("de directa", como dice el libro) |

## 2. El par síntesis / análisis (Ecs. 7.4 y 7.9)

**Ecuación de síntesis**, Ec. (7.4): arma la señal a partir de los coeficientes.

$$x(t) = \sum_{k=-\infty}^{\infty} a_k\, e^{jk\omega_0 t}$$

**Ecuación de análisis**, Ec. (7.9): calcula los coeficientes a partir de la señal.

$$a_k = \frac{1}{T}\int_{T} x(t)\, e^{-jk\omega_0 t}\, dt$$

La integral es sobre **un período cualquiera**: de $0$ a $T$, o de $-T/2$ a $T/2$, o el que convenga. Elegir bien el intervalo ahorra mucho trabajo: si la señal tiene un pulso centrado en el origen, conviene $-T/2$ a $T/2$.

### De dónde sale la ecuación de análisis

El libro multiplica la síntesis por $e^{-jm\omega_0 t}$ e integra en un período (Ec. 7.7). La clave es la Ec. (7.8):

$$\int_0^T e^{j\omega_0 t(k-m)}\, dt = \begin{cases} T & k = m \\ 0 & k \neq m \end{cases}$$

Una exponencial que da un número entero de vueltas en un período **integra cero**. Por eso, de toda la suma sobrevive un solo término, el de $k = m$, y de ahí se despeja $a_k$.

Las exponenciales de distinta frecuencia son **ortogonales**: no se "mezclan" al integrar en un período.

### El caso $k = 0$: el valor promedio

Con $k = 0$ la exponencial vale 1:

$$a_0 = \frac{1}{T}\int_T x(t)\, dt$$

Es el **valor promedio** de la señal: el área en un período dividida por el período. **Sale mirando el dibujo, sin integrar.**

Además, muchas veces la fórmula general de $a_k$ da $0/0$ en $k = 0$. Por eso **$a_0$ se calcula siempre aparte**.

## 3. Las tres formas de la serie

Es la misma serie escrita de tres maneras. El parcial puede pedir cualquiera, o pasar de una a otra.

### (a) Exponencial — Ec. (7.4)

$$x(t) = \sum_{k=-\infty}^{\infty} a_k\, e^{jk\omega_0 t}$$

Usa frecuencias positivas **y negativas**, con coeficientes complejos.

### (b) Cosenoidal o armónica — Ec. (7.11) ⭐

Para una señal **real** vale $a_{-k} = a_k^*$ (el coeficiente en $-k$ es el conjugado del de $k$). Entonces cada par de términos, el de $k$ y el de $-k$, se junta en un solo coseno. Ec. (7.10) y después (7.11):

$$\boxed{\; x(t) = a_0 + 2\sum_{k=1}^{\infty} A_k \cos\left(k\omega_0 t + \theta_k\right) \;}$$

con $a_k = A_k\, e^{j\theta_k}$, es decir:

- $A_k = \lvert a_k \rvert$ (módulo)
- $\theta_k = \angle a_k$ (ángulo)

**Cómo leerla:** cada armónica es **un coseno**, con amplitud $2A_k$ y fase $\theta_k$. Es la forma más "física": dice cuánto hay de cada frecuencia y con qué corrimiento.

**El 2 de adelante** sale de juntar $a_k e^{j\ldots} + a_k^* e^{-j\ldots} = 2\,\mathrm{Re}\{a_k e^{j\ldots}\} = 2A_k\cos(\ldots)$. La suma arranca en $k = 1$ porque las $k$ negativas ya se usaron.

### (c) Trigonométrica — Ec. (7.16) ⭐

$$\boxed{\; x(t) = \frac{b_0}{2} + \sum_{k=1}^{\infty} b_k \cos(k\omega_0 t) + \sum_{k=1}^{\infty} c_k \sin(k\omega_0 t) \;}$$

con los coeficientes de la Ec. (7.14), **todos reales**:

$$b_k = \frac{2}{T}\int_T x(t)\cos(k\omega_0 t)\, dt \qquad c_k = \frac{2}{T}\int_T x(t)\sin(k\omega_0 t)\, dt$$

Ojo: el término constante es $b_0/2$, y $b_0/2 = a_0$. **Es el mismo valor promedio**; el $/2$ aparece porque la fórmula de $b_k$ lleva $2/T$ en vez de $1/T$.

**Cómo leerla:** cada armónica es un coseno más un seno, sin fases. Es la forma que se usa cuando la señal es par o impar, porque una de las dos sumas desaparece.

### Los puentes entre las formas — Ec. (7.15)

$$a_k = \tfrac{1}{2}\left(b_k - j\,c_k\right) \qquad a_{-k} = \tfrac{1}{2}\left(b_k + j\,c_k\right)$$

Y al revés:

$$b_k = 2\,\mathrm{Re}\{a_k\} \qquad c_k = -2\,\mathrm{Im}\{a_k\}$$

Entre la (b) y la (c): la amplitud del coseno de la (7.11) es $2A_k = \sqrt{b_k^2 + c_k^2}$.

| Paso de… | a… | Cómo |
|---|---|---|
| exponencial | cosenoidal (7.11) | $A_k = \lvert a_k \rvert$, $\theta_k = \angle a_k$ |
| exponencial | trigonométrica (7.16) | $b_k = 2\,\mathrm{Re}\{a_k\}$, $c_k = -2\,\mathrm{Im}\{a_k\}$ |
| trigonométrica | exponencial | $a_k = \frac{1}{2}(b_k - jc_k)$ |
| trigonométrica | cosenoidal | amplitud $\sqrt{b_k^2 + c_k^2}$; ángulo de $b_k - jc_k$ |

### ⚠️ El signo de $c_k$ (aclarado contra el libro)

El libro tiene una **inconsistencia de signo** en las pp. 268–269, y conviene saberla antes de copiar fórmulas a la hoja.

- **En el desarrollo intermedio**, Ecs. (7.12) y (7.13), escribe la serie como $a_0 + \sum[b_k\cos - c_k\sin]$, **con menos**, y define $c_k = 2\lvert a_k \rvert\sin\theta_k = 2\,\mathrm{Im}\{a_k\}$.
- **Después** escribe $\mathrm{Im}\{a_k\} = \frac{1}{T}\int x\sin$, sin el signo menos. Pero de $a_k = \frac{1}{T}\int x\,(\cos - j\sin)$ sale $\mathrm{Im}\{a_k\} = -\frac{1}{T}\int x\sin$. **Ese renglón está mal.**
- Por eso, **el $c_k$ de la (7.14) tiene el signo opuesto al de la (7.13)**: son dos cosas distintas con el mismo nombre.

**Lo que sí está bien, y es lo que hay que usar:** las Ecs. **(7.14), (7.15) y (7.16) son coherentes entre sí** y coinciden con cualquier otro libro. Con ellas, $c_k = -2\,\mathrm{Im}\{a_k\}$.

**Prueba rápida** con $x(t) = \sin(\omega_0 t)$:

- Por la (7.14), $c_1 = 1$, y la (7.16) da $x = 1\cdot\sin(\omega_0 t)$. ✔
- Por Euler, $a_1 = \frac{1}{2j} = -\frac{j}{2}$, así que $\mathrm{Im}\{a_1\} = -\frac{1}{2}$, y efectivamente $c_1 = -2\,\mathrm{Im}\{a_1\} = 1$. ✔
- Con el renglón del libro, $c_1 = 2\,\mathrm{Im}\{a_1\} = -1$, que daría $x = -\sin$. ✗

## 4. Atajos por simetría (ahorran integrales)

| Si la señal es… | Entonces… | En la (7.16) |
|---|---|---|
| **real** | $a_{-k} = a_k^*$ | todos los $b_k$, $c_k$ son reales |
| **real y par**, $x(-t) = x(t)$ | $a_k$ **reales** y $a_{-k} = a_k$ | $c_k = 0$: **solo cosenos** |
| **real e impar**, $x(-t) = -x(t)$ | $a_k$ **imaginarios puros**, $a_{-k} = -a_k$ | $b_k = 0$: **solo senos**, y $a_0 = 0$ |

Sirve de control: si la señal es par y te queda una $j$ suelta en $a_k$, **hay un error**. Así se detecta en el Ejemplo 7.6.

## 5. Condiciones de Dirichlet

El libro las enumera al final de la sección 7.3 (p. 269). Para que la serie converja a $x(t)$:

1. En un período, $x(t)$ es **absolutamente integrable**: $\int_T \lvert x(t) \rvert\, dt < \infty$.
2. Tiene un número **finito de máximos y mínimos** en un período.
3. Tiene un número **finito de discontinuidades** (saltos) en un período.

En un salto, la serie converge al **promedio** de los dos valores. Por eso, en la cuadrada del Ejemplo 7.6, en $t = T_1$ la serie da $1/2$.

## 6. Ejemplo 1 — Señal cuadrada centrada (Ejemplo 7.6 del libro)

> $x(t) = 1$ para $\lvert t \rvert < T_1$ y $0$ en el resto del período $T$.

Resuelto paso a paso en `ejemplo-7-6-explicado.md`. Lo esencial:

- Se integra de $-T/2$ a $T/2$, así que los límites quedan $-T_1$ a $T_1$.
- $a_0 = \dfrac{2T_1}{T}$ (promedio).
- $a_k = \dfrac{2}{k\omega_0 T}\sin(k\omega_0 T_1)$, **real**, porque la señal es par. El 2 sale de Euler: $e^{j\theta} - e^{-j\theta} = 2j\sin\theta$.
- Con $T = 4$, $T_1 = 1$: $a_k = \dfrac{\sin(k\pi/2)}{k\pi}$, y las armónicas pares se anulan.
- **Errata del libro:** en el renglón de la primitiva, el denominador dice $k\omega_0 T$ y tiene que decir $jk\omega_0$.
- En la forma (7.11): $x(t) = \frac{1}{2} + \frac{2}{\pi}\cos\frac{\pi t}{2} - \frac{2}{3\pi}\cos\frac{3\pi t}{2} + \cdots$

## 7. Ejemplo 2 — El mismo pulso, pero sin centrar (fases distintas de cero)

> $x(t) = 1$ para $0 < t < 1$ y $0$ para $1 < t < 4$, con período $T = 4$. Hallar la serie en las tres formas.

Este pulso **no es par**, así que los $a_k$ salen complejos. Es el caso en que la (7.11) y la (7.16) dejan de ser triviales.

**Paso 1 — Datos.** $T = 4$, así que $\omega_0 = \dfrac{2\pi}{4} = \dfrac{\pi}{2}$.

**Paso 2 — $a_0$ (promedio).** Área $1 \cdot 1 = 1$ en un período de 4:

$$a_0 = \frac{1}{4}$$

**Paso 3 — $a_k$, integral.** Solo hay señal entre 0 y 1:

$$a_k = \frac{1}{4}\int_0^1 e^{-jk\frac{\pi}{2}t}\, dt = \frac{1}{4}\cdot\frac{e^{-jk\frac{\pi}{2}t}}{-jk\frac{\pi}{2}}\Bigg|_0^1 = \frac{1 - e^{-jk\pi/2}}{j\,2k\pi}$$

**Paso 4 — Factorizar la mitad del ángulo** (el truco para que aparezca un seno). Con $\theta = k\pi/2$:

$$1 - e^{-j\theta} = e^{-j\theta/2}\left(e^{j\theta/2} - e^{-j\theta/2}\right) = e^{-j\theta/2}\cdot 2j\sin\frac{\theta}{2}$$

Reemplazando, la $j$ se cancela:

$$\boxed{\; a_k = \frac{\sin(k\pi/4)}{k\pi}\; e^{-jk\pi/4} \;}$$

Es un número real (el mismo tipo de fórmula que el pulso centrado) por una **fase** $e^{-jk\pi/4}$. Esa fase viene de que el pulso está **corrido** respecto del origen: es la propiedad de desplazamiento en el tiempo, que se ve en el punto 6.

**Paso 5 — Primera armónica, en las tres formas.** Con $k = 1$, $\sin(\pi/4) = \frac{\sqrt{2}}{2}$:

$$a_1 = \frac{\sqrt{2}}{2\pi}\, e^{-j\pi/4} = \frac{\sqrt{2}}{2\pi}\left(\frac{\sqrt{2}}{2} - j\frac{\sqrt{2}}{2}\right) = \frac{1 - j}{2\pi}$$

- **(7.11):** $A_1 = \frac{\sqrt{2}}{2\pi}$, $\theta_1 = -\frac{\pi}{4}$, así que el término es $2A_1\cos(\omega_0 t + \theta_1) = \dfrac{\sqrt{2}}{\pi}\cos\!\left(\dfrac{\pi}{2}t - \dfrac{\pi}{4}\right)$.
- **(7.16):** $b_1 = 2\,\mathrm{Re}\{a_1\} = \dfrac{1}{\pi}$ y $c_1 = -2\,\mathrm{Im}\{a_1\} = \dfrac{1}{\pi}$, así que el término es $\dfrac{1}{\pi}\cos\dfrac{\pi}{2}t + \dfrac{1}{\pi}\sin\dfrac{\pi}{2}t$.

**Paso 6 — Chequeo de $b_1$ y $c_1$ con la (7.14), integrando directo.**

$$b_1 = \frac{2}{4}\int_0^1 \cos\frac{\pi t}{2}\, dt = \frac{1}{2}\cdot\frac{2}{\pi}\sin\frac{\pi}{2} = \frac{1}{\pi} \;✔$$

$$c_1 = \frac{2}{4}\int_0^1 \sin\frac{\pi t}{2}\, dt = \frac{1}{2}\cdot\frac{2}{\pi}\left(1 - \cos\frac{\pi}{2}\right) = \frac{1}{\pi} \;✔$$

Coinciden con los puentes, **con $c_k = -2\,\mathrm{Im}\{a_k\}$**. Con el renglón del libro ($c_k = 2\,\mathrm{Im}$) habría dado $-1/\pi$.

**Paso 7 — Primeras armónicas, forma (7.11).**

| $k$ | $\sin(k\pi/4)$ | amplitud $2A_k$ | fase |
|---|---|---|---|
| 1 | $\sqrt{2}/2$ | $\sqrt{2}/\pi \approx 0.450$ | $-\pi/4$ |
| 2 | $1$ | $1/\pi \approx 0.318$ | $-\pi/2$ |
| 3 | $\sqrt{2}/2$ | $\sqrt{2}/(3\pi) \approx 0.150$ | $-3\pi/4$ |
| 4 | $0$ | $0$ | — |

$$x(t) = \frac{1}{4} + \frac{\sqrt{2}}{\pi}\cos\!\left(\frac{\pi}{2}t - \frac{\pi}{4}\right) + \frac{1}{\pi}\cos\!\left(\pi t - \frac{\pi}{2}\right) + \frac{\sqrt{2}}{3\pi}\cos\!\left(\frac{3\pi}{2}t - \frac{3\pi}{4}\right) + \cdots$$

**Paso 8 — Chequeo en un punto.** En $t = 0.5$ (adentro del pulso, $x = 1$) todos los ángulos se anulan, porque $k\frac{\pi}{2}\cdot 0.5 = k\frac{\pi}{4}$. Queda:

$$x(0.5) = \frac{1}{4} + \frac{2}{\pi}\sum_{k=1}^{\infty}\frac{\sin(k\pi/4)}{k}$$

Usando la suma conocida $\sum_{k \geq 1} \frac{\sin k\alpha}{k} = \frac{\pi - \alpha}{2}$ (para $0 < \alpha < 2\pi$), con $\alpha = \pi/4$ da $\frac{3\pi}{8}$:

$$x(0.5) = \frac{1}{4} + \frac{2}{\pi}\cdot\frac{3\pi}{8} = \frac{1}{4} + \frac{3}{4} = 1 \;✔$$

## 8. Ejemplo 3 — Onda cuadrada impar (solo senos)

> $x(t) = 1$ para $0 < t < T/2$ y $x(t) = -1$ para $T/2 < t < T$. Hallar la serie trigonométrica (7.16).

**Paso 1 — Simetría.** La señal es **impar** (a la izquierda del origen vale $-1$). Entonces $a_0 = 0$ y $b_k = 0$: **solo hay senos**. No hace falta calcular ninguna integral de cosenos.

**Paso 2 — $c_k$.** Por ser impar, las dos mitades aportan lo mismo, así que alcanza con calcular la primera y duplicar:

$$c_k = 2\cdot\frac{2}{T}\int_0^{T/2}\sin(k\omega_0 t)\, dt = \frac{4}{T}\cdot\frac{1 - \cos(k\omega_0 T/2)}{k\omega_0}$$

Como $\omega_0 T/2 = \pi$ y $\frac{4}{T}\cdot\frac{1}{k\omega_0} = \frac{4}{T}\cdot\frac{T}{2\pi k} = \frac{2}{k\pi}$:

$$c_k = \frac{2}{k\pi}\left(1 - \cos k\pi\right) = \frac{2}{k\pi}\left(1 - (-1)^k\right) = \begin{cases} \dfrac{4}{k\pi} & k \text{ impar} \\ 0 & k \text{ par} \end{cases}$$

**Paso 3 — Serie.**

$$x(t) = \frac{4}{\pi}\left(\sin\omega_0 t + \frac{1}{3}\sin 3\omega_0 t + \frac{1}{5}\sin 5\omega_0 t + \cdots\right)$$

**Paso 4 — En exponencial.** Con $a_k = \frac{1}{2}(b_k - jc_k) = -j\,\frac{2}{k\pi}$ para $k$ impar: **imaginarios puros**, como corresponde a una señal impar. ✔

**Paso 5 — Chequeo.** En $t = T/4$ la señal vale 1, y $\sin(k\omega_0 T/4) = \sin(k\pi/2) = 1, -1, 1, \ldots$ para $k = 1, 3, 5, \ldots$:

$$x(T/4) = \frac{4}{\pi}\left(1 - \frac{1}{3} + \frac{1}{5} - \cdots\right) = \frac{4}{\pi}\cdot\frac{\pi}{4} = 1 \;✔$$

(Es la serie de Leibniz, la misma del chequeo del Ejemplo 7.6.)

## 9. Para qué sirve todo esto: la respuesta a una señal periódica

Junta los puntos 4 y 5. Ec. (7.6): si la entrada es periódica,

$$y(t) = \sum_{k} a_k\, H(jk\omega_0)\, e^{jk\omega_0 t}$$

En la forma (7.11): **cada armónica pasa por el sistema por separado**. Su amplitud se multiplica por $\lvert H(jk\omega_0) \rvert$ y su fase se corre en $\angle H(jk\omega_0)$.

Ejemplo rápido: la cuadrada impar del Ejemplo 3 con $\omega_0 = 1$, entrando a $H(s) = \frac{1}{s+1}$. La primera armónica, $\frac{4}{\pi}\sin t$, sale como $\frac{4}{\pi}\cdot\frac{1}{\sqrt{2}}\sin\!\left(t - \frac{\pi}{4}\right)$, porque $H(j1) = \frac{1}{\sqrt{2}}e^{-j\pi/4}$. Las demás, igual, cada una con su $H(jk)$.

## 10. Errores típicos

- **Calcular $a_0$ con la fórmula general** y quedarse con $0/0$. Va aparte: es el promedio.
- En la primitiva, olvidar que se divide por **$-jk\omega_0$ completo** (con la $j$ y el signo). Es la errata del Ejemplo 7.6.
- **Confundir $b_0/2$ con $b_0$** en la (7.16).
- Olvidar el **2** delante de la suma en la (7.11).
- Usar $c_k = 2\,\mathrm{Im}\{a_k\}$, el renglón equivocado del libro. Lo correcto es $c_k = -2\,\mathrm{Im}\{a_k\}$.
- No aprovechar la simetría: integrar cosenos de una señal impar, que dan cero.
- Integrar en un intervalo que no es un período completo.
- Equivocar $\omega_0$: es $2\pi/T$, no $1/T$ ni $\pi/T$.

## 11. Ejercicios para practicar

1. Pulso de altura 2 y ancho 1, centrado en el origen, con período $T = 2$. Hallar $a_0$ y $a_k$. (Aprovechá el resultado del Ejemplo 7.6.)
2. Te dan $a_0 = 1$, $a_1 = 1 + j$, $a_{-1} = 1 - j$ y el resto en cero. Escribir $x(t)$ en la forma (7.11) y en la (7.16).
3. Rectificador de onda completa: $x(t) = \lvert\sin t\rvert$. Hallar $T$, $\omega_0$, $a_0$ y $a_k$.
4. Sin hacer cuentas: de una señal par, ¿qué coeficientes de la (7.16) se anulan? ¿Y de una impar?
5. Enunciá las tres condiciones de Dirichlet. ¿A qué valor converge la serie en un salto?

## 12. Respuestas

1. $\omega_0 = \pi$, $T_1 = 0.5$. Es el Ejemplo 7.6 multiplicado por 2. $a_0 = 2\cdot\frac{2T_1}{T} = 1$ y $a_k = 2\cdot\frac{2}{k\pi\cdot 2}\sin\frac{k\pi}{2} = \frac{2\sin(k\pi/2)}{k\pi}$. Valores: $a_{\pm1} = \frac{2}{\pi}$, $a_{\pm2} = 0$, $a_{\pm3} = -\frac{2}{3\pi}$.
2. $a_1 = \sqrt{2}\,e^{j\pi/4}$, así que $A_1 = \sqrt{2}$ y $\theta_1 = \pi/4$. **(7.11):** $x(t) = 1 + 2\sqrt{2}\cos(\omega_0 t + \pi/4)$. **(7.16):** $b_1 = 2$, $c_1 = -2$, así que $x(t) = 1 + 2\cos\omega_0 t - 2\sin\omega_0 t$. Chequeo: $2\sqrt{2}\cos(\theta + \frac{\pi}{4}) = 2\sqrt{2}\cdot\frac{\sqrt{2}}{2}(\cos\theta - \sin\theta) = 2\cos\theta - 2\sin\theta$. ✔
3. $T = \pi$ y $\omega_0 = 2$. $a_0 = \frac{1}{\pi}\int_0^{\pi}\sin t\, dt = \frac{2}{\pi}$. Y $a_k = \frac{1}{\pi}\int_0^{\pi}\sin t\; e^{-j2kt}\, dt = \frac{2}{\pi(1 - 4k^2)}$: reales, porque la señal es par. Pista para la integral: escribir $\sin t = \frac{e^{jt} - e^{-jt}}{2j}$ y quedan dos exponenciales. Chequeo: con $k = 0$ la fórmula da $\frac{2}{\pi}$, que coincide con $a_0$.
4. **Par:** se anulan todos los $c_k$ (no hay senos). **Impar:** se anulan todos los $b_k$, incluido $b_0$ (no hay cosenos ni continua).
5. Absolutamente integrable en un período; finitos máximos y mínimos; finitas discontinuidades. En un salto, la serie converge al **promedio** de los valores de los dos lados.

## Lo que sigue

**Punto 6: propiedades de la serie y espectros (7.4).** En el cronograma queda solo **leído**: la tabla de propiedades y cómo dibujar el espectro $\lvert a_k \rvert$ vs $k$. El Ejemplo 2 de este archivo ya mostró la propiedad más usada: correr la señal en el tiempo solo agrega una fase $e^{-jk\omega_0 t_0}$.
