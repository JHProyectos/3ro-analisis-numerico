# Resumen único — Recuperatorio del Parcial 2 (9/12, 17:00)

[TOC]

**Para qué es:** leerlo el día anterior y la mañana del parcial, o transcribirlo a mano si se permite hoja. Junta lo esencial de los puntos 1 a 8, más las EDO numéricas que cayeron en el P2. El desarrollo de cada tema está en el archivo que se cita.

**Alcance** (foto `../temas-parcial-2.jpeg`):

| Bloque | Libro | Cómo entra |
|---|---|---|
| Cap. 5 completo: tiempo discreto | Mata Hernández | **práctica** |
| Cap. 7, secciones 7.1 a 7.4: serie de Fourier | Mata Hernández | **práctica** |
| Cap. 9: 9.1, 9.2, 9.3, 9.4, 9.6, 9.7 | Chapra | **teoría** |

El profe marcó las **Ecs. (7.11) y (7.16)**.

> **Ojo:** el P2 real del 25/11 incluyó **métodos numéricos para EDO** (Parte 7 de Chapra, caps. 25 y 26), que no figuraban en el alcance escrito. Están en la **sección 5** de este resumen y desarrollados en `07-edo-numericas.md`.

## 1. Notación: continuo ↔ discreto

| | Continuo (caps. 3–4) | Discreto (cap. 5) |
|---|---|---|
| Variable | $t$ real | $n$ entero |
| Señales | $x(t)$, $y(t)$ | $x[n]$, $y[n]$ (**corchetes**) |
| Impulso | $\delta(t)$: área 1, sin valor en 0 | $\delta[n]$: **vale 1** en $n = 0$ |
| Escalón | $u(t)$ | $u[n]$, con **$u[0] = 1$** |
| Relación | $\delta = du/dt$ | $\delta[n] = u[n] - u[n-1]$ (5.11) |
| Ecuación | diferencial | en diferencias |
| Condiciones iniciales | $y(0^-)$, $y'(0^-)$ | $y[-1]$, $y[-2]$ |
| Modo natural | $C e^{st}$ | $C z^n$ |
| Ecuación característica | en $s$ | en **$z$** (nunca $\lambda$ ni $r$) |
| Estado cero | $\int x(\tau)h(t-\tau)\,d\tau$ | $\sum x[m]h[n-m]$ |
| **Estable si** | $\mathrm{Re}(s_i) < 0$ | **$\lvert z_i \rvert < 1$** |

## 2. Capítulo 5 — Tiempo discreto

Archivos: `01-ecuaciones-en-diferencias.md`, `02-convolucion-discreta.md`, `03-respuestas-tiempo-discreto.md`.

### Iteración (resolución recursiva)

Despejar $y[n]$ y avanzar: $y[n] = x[n] - a_1y[n-1] - a_2y[n-2] + \dots$. Siempre sirve para **chequear** las primeras muestras de una forma cerrada.

### Propiedad de muestreo (5.12)

$$x[n] = \sum_{m} x[m]\,\delta[n-m]$$

Toda secuencia es una suma de deltas corridas y escaladas.

### Suma de convolución (5.19)

$$y_{zs}[n] = x[n] * h[n] = \sum_{m=-\infty}^{\infty} x[m]\,h[n-m]$$

| Condición | Límites |
|---|---|
| General | $-\infty$ a $\infty$ (5.19) |
| $h$ causal | $-\infty$ a $n$ (5.18) |
| $h$ causal **y** $x$ arranca en 0 | $0$ a $n$ (5.22) |

**Regla de las deltas:** $\delta[n-a] * \delta[n-b] = \delta[n-(a+b)]$. Los corrimientos **se suman**. Todos contra todos.

**Tabla:** el índice de arranque es la suma de los arranques, y la longitud es $L_x + L_h - 1$.

**Chequeo gratis:** $\sum y = \left(\sum x\right)\left(\sum h\right)$.

**Serie geométrica:** $\displaystyle\sum_{m=0}^{n} a^m = \frac{1 - a^{n+1}}{1 - a}$.

### Entrada cero, estado cero, total

1. **Ecuación característica:** cada $y[n-k]$ pasa a $z^{N-k}$. Ejemplo: $y[n] + a_1y[n-1] + a_2y[n-2]$ da $z^2 + a_1z + a_2 = 0$.
2. **Forma de $y_{zi}$:**

| Raíces | $y_{zi}[n]$ |
|---|---|
| distintas | $C_1z_1^n + C_2z_2^n$ (5.30) |
| doble | $(C_1n + C_2)z_1^n$ (5.31) |
| complejas $re^{\pm j\theta}$ | $r^n(A\cos\theta n + B\sin\theta n)$ |

3. **Constantes:** con $y_{zi}[-1] = y[-1]$ y $y_{zi}[-2] = y[-2]$. **Toda la condición inicial va a $y_{zi}$.** Ojo: $z^{-1} = 1/z$.
4. **$h[n]$:** misma forma que $y_{zi}$; las constantes salen de **iterar en reposo** con $\delta[n]$ ($h[0]$, $h[1]$).
5. **$y_{zs}$:** convolución. Con $x = u[n]$, $y_{zs}[n] = \sum_{m=0}^{n} h[m]$.
6. **Total:** $y = y_{zi} + y_{zs}$. **Transitoria** = lo que tiende a 0; **permanente** = lo que no.

**Permanente ante escalón:** $H(1)$, que se obtiene reemplazando $z = 1$ en (coeficientes de $x$) / (coeficientes de $y$).

### Estabilidad (5.6)

Tres criterios equivalentes:

- $\sum \lvert h[k] \rvert < \infty$ (5.57), condición necesaria y suficiente;
- todas las raíces con $\lvert z_i \rvert < 1$ (dentro del círculo unitario);
- $h[n] \to 0$.

$z = -0.5$ es **estable** y $z = -2$ es **inestable**: el signo no importa, importa el módulo. Con $\lvert z \rvert = 1$, marginalmente estable.

**Causal:** $h[n] = 0$ para $n < 0$. Causalidad y estabilidad son independientes.

## 3. Capítulo 7 — Serie de Fourier en tiempo continuo

Archivos: `04-funcion-propia.md`, `05-serie-de-fourier.md`, `06-propiedades-serie-fourier.md`, `ejemplo-7-6-explicado.md`.

### Función propia y valor propio (7.2)

$$x(t) = e^{j\omega_0 t} \;\Longrightarrow\; y(t) = H(j\omega_0)\,e^{j\omega_0 t}$$

$e^{j\omega_0 t}$ es **función propia** (sale igual); $H(j\omega_0)$ es el **valor propio** (Ec. 7.3: Laplace de $h$ evaluada en $s = j\omega_0$).

**Atajo para $H(s)$:** en la ecuación diferencial, cada $\frac{d^k}{dt^k}$ pasa a $s^k$.

**Regla del coseno:**

$$A\cos(\omega_0t + \phi) \;\longrightarrow\; A\,\lvert H(j\omega_0)\rvert\cos\!\big(\omega_0t + \phi + \angle H(j\omega_0)\big)$$

El módulo multiplica, el ángulo se suma, **la frecuencia no cambia**. Una constante se multiplica por $H(0)$. Vale para la respuesta **permanente** de un sistema **estable**.

### Síntesis y análisis (7.4 y 7.9)

$$x(t) = \sum_{k=-\infty}^{\infty} a_k\,e^{jk\omega_0 t} \qquad a_k = \frac{1}{T}\int_T x(t)\,e^{-jk\omega_0 t}\,dt \qquad \omega_0 = \frac{2\pi}{T}$$

- **$a_0$ siempre aparte:** es el **promedio** (área en un período / $T$).
- Primitiva: $\displaystyle\int e^{-jk\omega_0 t}dt = \frac{e^{-jk\omega_0 t}}{-jk\omega_0}$.
- Truco de la mitad del ángulo: $1 - e^{-j\theta} = e^{-j\theta/2}\cdot 2j\sin(\theta/2)$.
- Euler: $e^{j\theta} - e^{-j\theta} = 2j\sin\theta$, y $e^{j\theta} + e^{-j\theta} = 2\cos\theta$.
- $e^{-jk\pi} = (-1)^k$.

### Las tres formas

**Exponencial (7.4):** la de arriba.

**Cosenoidal (7.11) ⭐**, con $a_k = A_ke^{j\theta_k}$:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} A_k\cos(k\omega_0 t + \theta_k)$$

**Trigonométrica (7.16) ⭐**, con coeficientes de la (7.14):

$$x(t) = \frac{b_0}{2} + \sum_{k=1}^{\infty} b_k\cos k\omega_0t + \sum_{k=1}^{\infty} c_k\sin k\omega_0t$$

$$b_k = \frac{2}{T}\int_T x\cos(k\omega_0 t)\,dt \qquad c_k = \frac{2}{T}\int_T x\sin(k\omega_0 t)\,dt \qquad \frac{b_0}{2} = a_0$$

**Puentes (7.15):**

$$a_k = \tfrac{1}{2}(b_k - jc_k) \qquad b_k = 2\,\mathrm{Re}\{a_k\} \qquad c_k = -2\,\mathrm{Im}\{a_k\} \qquad 2A_k = \sqrt{b_k^2 + c_k^2}$$

⚠️ **El menos de $c_k$:** un renglón del libro (p. 268) dice $+2\,\mathrm{Im}$, y está mal. Prueba: con $\sin\omega_0 t$, $a_1 = -j/2$, y tiene que dar $c_1 = 1$.

### Simetría (control y atajo)

| Señal real… | $a_k$ | En la (7.16) |
|---|---|---|
| par | **reales** | solo cosenos ($c_k = 0$) |
| impar | **imaginarios puros**, $a_0 = 0$ | solo senos ($b_k = 0$) |
| par/impar **más una constante** | igual, salvo $a_0$ | igual, salvo $b_0$ |

### Dirichlet

Absolutamente integrable en un período; finitos máximos y mínimos; finitas discontinuidades. **En un salto, la serie converge al promedio** de los dos lados.

### Propiedades útiles (Tabla 7.1)

| Señal | Coeficientes |
|---|---|
| $Ax + By$ | $Aa_k + Bb_k$ |
| $x(t - t_0)$ | $a_ke^{-jk\omega_0t_0}$ (mismo módulo, fase corrida) |
| $x(-t)$ | $a_{-k}$ |
| $dx/dt$ | $jk\omega_0a_k$ |
| $\int x\,dt$ (si $a_0 = 0$) | $a_k/(jk\omega_0)$ |
| **Parseval** | $\frac{1}{T}\int_T \lvert x\rvert^2dt = \sum \lvert a_k\rvert^2$ |

**Respuesta a una periódica (7.6):** $y(t) = \sum a_k\,H(jk\omega_0)\,e^{jk\omega_0 t}$. Cada armónica pasa sola.

### Resultados de memoria

- **Cuadrada centrada** (Ej. 7.6, alto 1, ancho $2T_1$): $a_0 = 2T_1/T$ y $a_k = \dfrac{2\sin(k\omega_0T_1)}{k\omega_0T}$. Con $T = 4$, $T_1 = 1$: $a_k = \dfrac{\sin(k\pi/2)}{k\pi}$.
- **Cuadrada impar** $\pm1$: $c_k = \dfrac{4}{k\pi}$ para $k$ impar, y 0 para $k$ par.
- **Pulso corrido:** el mismo $a_k$ del centrado, por $e^{-jk\omega_0t_0}$.

## 4. Capítulo 9 de Chapra — Definiciones listas para la hoja

Archivos: `../../../chapra-parte3/03-dificultades-y-condicion.md` y `04-no-lineales-y-jordan.md`; antes, `01-` y `02-`. Todo el capítulo junto y explicado está en `../resumenes-hablados/08-eliminacion-de-gauss.md`. Los simulacros están en `../simulacros/` (el 4 a 6 siguen el molde real del P2) y el parcial tomado, resuelto, en `../parcial-tomado/`.

> **Esta parte no se practica: se redacta.** Es teoría, así que el tiempo rinde leyendo en voz alta hasta sostener media carilla sin mirar, no haciendo cuentas. **Única excepción: un ejercicio de eliminación con pivoteo, una sola vez**, porque "por qué un pivote chico amplifica", "por qué el determinante sale de la diagonal" y "por qué el intercambio cambia el signo" se contestan mucho mejor habiéndolo hecho. Está resuelto en la sección 14 de `../resumenes-hablados/08-eliminacion-de-gauss.md` y, sin resolver, en `../../../chapra-parte3/01-eliminacion-de-gauss.md`.

**Gauss simple (9.2).** Dos fases: **eliminación hacia adelante** ($f = a_{ik}/a_{kk}$, $\text{renglón}_i \leftarrow \text{renglón}_i - f\cdot\text{renglón}_k$) hasta una triangular superior, y **sustitución hacia atrás**. Costo $\approx 2n^3/3$, casi todo en la eliminación. Se llama "simple" porque no evita pivotes nulos.

**División entre cero (9.3.1).** *Si un pivote es cero, el factor de eliminación no se puede calcular y el método falla aunque el sistema tenga solución; si es muy chico, amplifica el redondeo. Se evita con pivoteo.*

**Redondeo (9.3.2).** *Cada operación con cifras limitadas introduce error, y como cada paso usa el anterior, el error se propaga. Importa más cuanto mayor es el sistema (desde unas 100 ecuaciones).*

**Mal condicionado (9.3.3).** *Pequeños cambios en los coeficientes producen grandes cambios en la solución. En 2×2, las rectas son casi paralelas; el determinante es cercano a cero. La sustitución puede engañar: una solución muy errada cumple las ecuaciones casi bien (Ej. 9.6: $x_1 + 2x_2 = 10$, $1.1x_1 + 2x_2 = 10.4$, con solución $(4, 3)$; con $1.05$ pasa a $(8, 1)$).*

**El determinante depende de la escala** (Ej. 9.7). *Multiplicar una ecuación por 10 no cambia el condicionamiento pero sí el determinante. Por eso, antes de compararlo, se **escala**: cada renglón se divide por su coeficiente de mayor valor absoluto (Ej. 9.8).*

**Determinante por eliminación (Cuadro 9.1):** $D = a_{11}a'_{22}\cdots a^{(n-1)}_{nn}\cdot(-1)^p$, donde $p$ es la cantidad de intercambios de renglones.

**Singular (9.3.4).** *Determinante exactamente cero: una ecuación es combinación de las otras; no hay solución única (rectas paralelas o coincidentes). Se detecta con un cero en la diagonal durante la eliminación.*

**Remedios (9.4):** más cifras significativas, pivoteo y escalamiento.

**Pivoteo parcial.** *En cada paso, elegir como pivote el elemento de **mayor valor absoluto de la columna**, de la diagonal hacia abajo, e intercambiar renglones. Evita la división entre cero y reduce el redondeo (los factores quedan con módulo $\le 1$). El completo busca también en las columnas, pero casi no se usa porque reordena las incógnitas.* Ej. 9.9: con 3 cifras, el error de $x_1$ pasa de 1099 % a 0.1 %.

**Escalamiento.** *Sirve cuando los coeficientes tienen magnitudes muy distintas (unidades distintas), porque el pivoteo por valor absoluto puede elegir mal (Ej. 9.10: $2x_1 + 100\,000x_2 = 100\,000$). Como escalar también redondea, se usa **solo para decidir el pivoteo**, y las cuentas se hacen con los coeficientes originales.*

**Newton-Raphson para sistemas no lineales (9.6).** *Taylor de primer orden para cada ecuación, igualado a cero. Queda un **sistema lineal** cuya matriz es el **Jacobiano** $[Z]$, con $z_{kj} = \partial f_k/\partial x_j$:*

$$[Z]\{X_{i+1}\} = -\{F_i\} + [Z]\{X_i\} \quad\Longleftrightarrow\quad [Z]\{\Delta X\} = -\{F_i\}$$

*Se resuelve con Gauss en cada iteración.* **Dos desventajas:** (1) el Jacobiano es difícil de evaluar, y se lo aproxima por diferencias finitas; (2) necesita valores iniciales excelentes, y como alternativa más lenta pero más robusta se minimiza $\sum f_i^2$.

**Gauss-Jordan (9.7).** *Elimina cada incógnita de **todas** las ecuaciones y normaliza cada renglón por su pivote: queda la identidad y no hay sustitución hacia atrás. Pero hace $\approx n^3$ operaciones contra $2n^3/3$ de Gauss (50 % más), así que se prefiere Gauss. Se usa, por ejemplo, para la inversa.*

## 5. EDO numéricas (Chapra caps. 25–26) — fuera del alcance escrito, pero cayó

Archivo: `07-edo-numericas.md`.

**Problema:** $\frac{dy}{dx} = f(x, y)$ con $y(x_0) = y_0$; calcular $y$ en puntos separados por $h$. **Todos** avanzan con $y_{i+1} = y_i + \phi h$, donde $\phi$ es una estimación de la pendiente: se diferencian en cómo la estiman.

| Método | Fórmula | Evaluaciones de $f$ | Error global |
|---|---|---|---|
| **Euler** | $y_{i+1} = y_i + f(x_i, y_i)h$ (pendiente al principio) | 1 | $O(h)$ |
| **Heun** | predictor $y^0_{i+1} = y_i + f(x_i, y_i)h$; corrector $y_{i+1} = y_i + \frac{f(x_i, y_i) + f(x_{i+1}, y^0_{i+1})}{2}h$ | 2 | $O(h^2)$ |
| **Punto medio** | $y_{i+1/2} = y_i + f(x_i, y_i)\frac h2$; $y_{i+1} = y_i + f(x_{i+1/2}, y_{i+1/2})h$ | 2 | $O(h^2)$ |
| **RK4** | $y_{i+1} = y_i + \frac16(k_1 + 2k_2 + 2k_3 + k_4)h$ | 4 | $O(h^4)$ |

RK4: $k_1 = f(x_i, y_i)$; $k_2 = f(x_i + \frac h2,\ y_i + \frac12 k_1h)$; $k_3 = f(x_i + \frac h2,\ y_i + \frac12 k_2h)$; $k_4 = f(x_i + h,\ y_i + k_3h)$.

- **Error local** = una potencia más que el global. El orden del método se dice por el **global**.
- **Euler** = Taylor cortado en el término lineal. Limitación: supone la pendiente del principio en todo el intervalo; hace falta $h$ muy chico.
- **Predictor-corrector:** una fórmula estima (Euler) y otra mejora con esa estimación (trapecio). El corrector de Heun se puede iterar, pero no converge al valor exacto.
- **Heun y punto medio son RK de 2º orden** ($a_2 = \frac12$ y $a_2 = 1$); Ralston, $a_2 = \frac23$. Euler es RK1.
- **Por qué RK4:** cuarto orden ($h/2$ divide el error por 16), no deriva $f$, arranca solo, mejor exactitud por evaluación.
- **Un paso** (Euler, Heun, RK4): usan solo $(x_i, y_i)$, arrancan solos. **Pasos múltiples** (Heun sin autoinicio $y^0_{i+1} = y_{i-1} + f(x_i, y_i)2h$, Adams, Milne): usan puntos previos, no arrancan solos. Todo multipaso es predictor-corrector, no al revés.
- **Estabilidad (puente con el cap. 5):** Euler en $y' = -ay$ da $y_{i+1} = (1 - ah)y_i$, o sea $z = 1 - ah$. Estable si $\lvert z\rvert < 1 \iff h < 2/a$.
- **Rígida:** partes muy rápidas y muy lentas; la rápida impone $h$ chico en todo el intervalo. Solución: **implícitos** (Euler hacia atrás $y_{i+1} = y_i + f(x_{i+1}, y_{i+1})h$, incondicionalmente estable, pero hay que despejar en cada paso).
- **Sistemas:** orden $n$ → $n$ EDO de primer orden; en cada paso, todas las pendientes con los valores viejos.

## 6. Errores típicos (lista corta)

**Discreto**

- Estabilidad con $\mathrm{Re}(z) < 0$. Es **$\lvert z\rvert < 1$**.
- $\sum_{m=0}^{n}$ sin verificar que $h$ sea causal y que $x$ arranque en 0.
- Restar corrimientos de deltas (se **suman**); $\delta[n+2]$ tiene corrimiento $-2$.
- Condiciones iniciales en $y_{zs}$ (van todas a $y_{zi}$); $h$ con las condiciones del problema (va **en reposo**).
- Raíz doble sin el factor $n$.
- $(0.5)^{-1} = 2$, no $0.5$.

**Fourier**

- $a_0$ con la fórmula general ($0/0$). Va aparte, como promedio.
- Primitiva sin la $j$ o sin el signo: se divide por $-jk\omega_0$.
- Olvidar el **2** de la (7.11) o confundir $b_0/2$ con $b_0$.
- $c_k = +2\,\mathrm{Im}\{a_k\}$. Es **menos**.
- $\omega_0 = 2\pi/T$, no $1/T$.
- Señal par con una $j$ suelta en $a_k$: hay un error.

**Chapra**

- "Mal condicionado = sin solución." No: tiene solución única, pero sensible.
- Juzgar el determinante sin escalar.
- Olvidar el $(-1)^p$.
- Pivotear buscando en el renglón: se busca **en la columna**.
- "Gauss-Jordan es más rápido porque no tiene sustitución hacia atrás." Falso.
- Jacobiano traspuesto (fila = **ecuación**) u olvidar el menos de $-\{F\}$.

**EDO**

- Confundir error local con global: Euler es de **primer** orden (global $O(h)$).
- RK4: ir al medio con $h$ entero, o calcular $k_3$ con $k_1$ (va con $k_2$).
- "Heun es multipaso porque es predictor-corrector." Es de **un** paso.

## 7. Diagrama de decisión

```mermaid
flowchart TD
    A["Leer el enunciado"] --> B{"Corchetes x[n] o delta[n]?"}
    B -- "Si" --> C{"Que piden?"}
    C -- "Primeras muestras" --> C1["Iterar despejando y[n]"]
    C -- "y_zi, y_zs, total" --> C2["Ec. caracteristica en z, CI a y_zi, h iterando en reposo, convolucion"]
    C -- "Convolucion con pocas muestras" --> C3["Deltas o tabla, chequeo suma y = suma x por suma h"]
    C -- "Convolucion con a^n u[n]" --> C4["Sumatoria con limites y serie geometrica"]
    C -- "Estabilidad" --> C5["Modulo de z menor que 1 o suma de modulo de h finita"]
    B -- "No, es t continuo" --> D{"La senal es periodica?"}
    D -- "Si" --> E["Serie de Fourier: T, w0, a0 promedio, a_k por integral, mirar simetria"]
    E --> E1["Pasar a 7.11 con modulo y fase, o a 7.16 con b_k y c_k"]
    D -- "No, es exponencial o coseno" --> F["Valor propio: H(s) con s = jw, el modulo multiplica y el angulo se suma"]
    A --> G{"Matrices o pregunta teorica?"}
    G -- "Si" --> H["Chapra cap. 9: respuesta en prosa con definicion, causa, remedio y ejemplo"]
    A --> I{"Pregunta sobre EDO?"}
    I -- "Si" --> J["Euler, Heun, punto medio, RK4: formula, orden, ventaja y limitacion"]
```

## 8. La mañana del parcial

- [ ] Releer las secciones 2 y 3 de este resumen.
- [ ] Escribir de memoria las Ecs. (7.11), (7.14), (7.15) y (7.16).
- [ ] Escribir de memoria Euler, Heun y RK4 con su orden (sección 5).
- [ ] Repasar la lista de errores típicos.
- [ ] Nada nuevo.
