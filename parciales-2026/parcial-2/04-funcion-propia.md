# Punto 4 — Función propia y valor propio

[TOC]

**Libro:** Mata Hernández, secciones 7.1 y 7.2 (pp. 257–265 del libro, 264–272 del PDF).

**Mitad:** Señales. Entra como **práctica**.

**Cambio de capítulo:** volvemos a **tiempo continuo**. Se terminan los corchetes: otra vez $x(t)$, $y(t)$, $H(s)$.

**Por qué este punto rinde tanto:** es el puente entre lo que ya sabés (la $H(s)$ de Laplace del Parcial 1) y la serie de Fourier del punto 5. El ejercicio tipo es corto y mecánico: evaluar $H$ en un número complejo y pasarlo a módulo y ángulo.

## 1. De qué respuesta se habla acá (7.1)

En todo el capítulo 7 se busca la **respuesta permanente**, no la total.

El razonamiento del libro: si el sistema es **estable**, la respuesta de entrada cero se va a 0, y de la de estado cero también se va a 0 la parte transitoria. Para $t$ grande queda solo la parte permanente, Ec. (7.1):

$$y_p(t) = e^{j\omega_0 t}\int_0^{\infty} h(\tau)\,e^{-j\omega_0 \tau}\,d\tau$$

Dos consecuencias que el libro aclara y conviene respetar en la hoja:

- **La entrada y la salida se escriben sin $u(t)$.** Se piensa la entrada como presente desde siempre, y se mira solo el régimen permanente.
- **Se omite el subíndice $p$:** de ahora en más, $y(t)$ es la respuesta permanente.

> **Condición:** todo esto vale solo si el sistema es **estable** (polos con $\mathrm{Re} < 0$). Si no, no hay régimen permanente que calcular.

## 2. Función propia y valor propio (7.2)

### La propiedad

Si a un sistema LIT estable le entra una exponencial compleja, **sale la misma exponencial**, solo multiplicada por un número complejo. Ec. (7.2):

$$x(t) = e^{j\omega_0 t} \quad\Longrightarrow\quad y(t) = H(s)\big|_{s = j\omega_0}\; e^{j\omega_0 t}$$

- $e^{j\omega_0 t}$ es una **función propia** del sistema: el sistema no le cambia la forma.
- $H(j\omega_0)$ es el **valor propio**: el número complejo que la multiplica.

El nombre viene del álgebra lineal: es la misma idea que $[A]\{v\} = \lambda\{v\}$, donde la matriz no cambia la dirección del vector propio y solo lo escala. Acá "el sistema" hace de matriz, $e^{j\omega_0 t}$ hace de vector propio y $H(j\omega_0)$ hace de $\lambda$.

### Qué hace el valor propio

Como $H(j\omega_0)$ es complejo, se escribe en forma polar, $H(j\omega_0) = \lvert H \rvert\,e^{j\angle H}$:

$$y(t) = \lvert H(j\omega_0) \rvert\; e^{\,j\left(\omega_0 t + \angle H(j\omega_0)\right)}$$

- $\lvert H(j\omega_0) \rvert$ **escala la amplitud**.
- $\angle H(j\omega_0)$ **corre la fase**.
- **La frecuencia no cambia.** Un sistema LIT nunca crea frecuencias nuevas.

### De dónde sale

Ec. (7.3): el valor propio es la integral

$$H(s)\big|_{s=j\omega_0} = \int_0^{\infty} h(\tau)\,e^{-j\omega_0\tau}\,d\tau$$

que es justo la transformada de Laplace de $h(t)$ evaluada en $s = j\omega_0$. Por eso el libro dice que se interpreta como **la función de transferencia evaluada a la frecuencia de la entrada**.

## 3. Tres formas de obtener $H(j\omega)$

| Si te dan… | Hacé… |
|---|---|
| $h(t)$ | Laplace de $h(t)$, y después $s = j\omega$. O la integral (7.3) directo (Ejemplo 7.1) |
| la ecuación diferencial | Laplace con condiciones iniciales **nulas**, y $H(s) = Y(s)/X(s)$ |
| la ecuación diferencial (atajo del libro) | Proponer $y = H(s)\,e^{st}$ y meterlo en la ecuación (Ejemplo 7.5) |

El atajo del Ejemplo 7.5 es el más rápido. Cada derivada de $e^{st}$ multiplica por $s$, así que **cada $\frac{d^k}{dt^k}$ se cambia por $s^k$**:

$$y'' + 2y' + 5y = 5x \;\Longrightarrow\; H(s)\left(s^2 + 2s + 5\right) = 5 \;\Longrightarrow\; H(s) = \frac{5}{s^2 + 2s + 5}$$

Es lo mismo que Laplace con condiciones iniciales nulas, pero sin escribir transformadas.

## 4. Muchas exponenciales a la vez: superposición

Si la entrada es una suma de exponenciales, cada una pasa por el sistema **por separado**, con su propio valor propio. Ecs. (7.4) y (7.5):

$$x(t) = \sum_{k} a_k\, e^{jk\omega_0 t} \quad\Longrightarrow\quad y(t) = \sum_{k} a_k\, H(jk\omega_0)\, e^{jk\omega_0 t}$$

Esto es **la razón de ser de la serie de Fourier** (punto 5): si una señal periódica se escribe como suma de exponenciales, su respuesta permanente sale evaluando $H$ en cada frecuencia y multiplicando.

**Un caso que se olvida:** la componente continua ($k = 0$, una constante $a_0$) también pasa por el sistema, y se multiplica por $H(0)$, la "ganancia de continua".

## 5. El caso que más cae: entrada senoidal

Para un sistema con $h(t)$ real (todos los del curso):

$$x(t) = A\cos(\omega_0 t + \phi) \quad\Longrightarrow\quad y(t) = A\,\lvert H(j\omega_0) \rvert \cos\!\left(\omega_0 t + \phi + \angle H(j\omega_0)\right)$$

**Regla práctica: el módulo multiplica la amplitud y el ángulo se suma a la fase.** El libro lo dice al cerrar el Ejemplo 7.5.

### Por qué funciona

Por Euler, $\cos(\omega_0 t + \phi) = \tfrac{1}{2}e^{j(\omega_0 t + \phi)} + \tfrac{1}{2}e^{-j(\omega_0 t + \phi)}$: dos exponenciales, en $+\omega_0$ y en $-\omega_0$.

- La de $+\omega_0$ se multiplica por $H(j\omega_0)$.
- La de $-\omega_0$ se multiplica por $H(-j\omega_0)$, que para $h$ real es el **conjugado**: mismo módulo, ángulo opuesto.

Al volver a juntarlas con Euler, queda el coseno escalado y corrido. Así lo hace el libro en el Ejemplo 7.5, con $k = -1$ y $k = 1$.

## 6. Ejemplos resueltos

### Ejemplo 1 — Exponencial compleja, 1er orden

> $y' + 2y = x$, con $x(t) = e^{j2t}$. Hallar la respuesta permanente.

**Paso 1 — $H(s)$.** Cambiando $\frac{d}{dt}$ por $s$: $H(s)(s + 2) = 1$, así que $H(s) = \dfrac{1}{s + 2}$. El polo está en $-2$: es estable, así que hay régimen permanente.

**Paso 2 — Valor propio en $\omega_0 = 2$.**

$$H(j2) = \frac{1}{2 + j2}$$

**Paso 3 — Polar.** Del denominador: módulo $\sqrt{2^2 + 2^2} = 2\sqrt{2}$, ángulo $\arctan(2/2) = \pi/4$. El valor propio es la inversa:

$$H(j2) = \frac{1}{2\sqrt{2}}\,e^{-j\pi/4}$$

**Paso 4 — Respuesta.**

$$y(t) = \frac{1}{2\sqrt{2}}\,e^{\,j(2t - \pi/4)}$$

La misma exponencial, con la amplitud dividida por $2\sqrt{2} \approx 2.83$ y atrasada $\pi/4$.

### Ejemplo 2 — Coseno, mismo sistema

> Mismo sistema, $x(t) = \cos(2t)$.

Con la regla de la sección 5 y el valor propio del ejemplo anterior:

$$y(t) = \frac{1}{2\sqrt{2}}\cos\!\left(2t - \frac{\pi}{4}\right) \approx 0.354\cos\!\left(2t - \frac{\pi}{4}\right)$$

**Chequeo por sustitución.** Desarrollando el coseno de la resta, $y = \tfrac{1}{4}(\cos 2t + \sin 2t)$. Entonces $y' = \tfrac{1}{4}(-2\sin 2t + 2\cos 2t)$, y

$$y' + 2y = \tfrac{1}{4}\left(-2\sin 2t + 2\cos 2t + 2\cos 2t + 2\sin 2t\right) = \cos 2t \;✔$$

### Ejemplo 3 — Constante más coseno

> Mismo sistema, $x(t) = 3 + \cos(2t)$.

Por superposición, cada término por su lado:

- La constante 3 es frecuencia $0$: $H(0) = \tfrac{1}{2}$, así que sale $3 \cdot \tfrac{1}{2} = 1.5$.
- El coseno ya se resolvió en el Ejemplo 2.

$$y(t) = 1.5 + 0.354\cos\!\left(2t - \frac{\pi}{4}\right)$$

**Chequeo de la constante:** si $y = 1.5$ fija, entonces $y' = 0$ y $2 \cdot 1.5 = 3$. ✔

### Ejemplo 4 — El Ejemplo 7.5 del libro (2º orden)

> $y'' + 2y' + 5y = 5x$, con $x(t) = \cos\!\left(\sqrt{3}\,t + \dfrac{\pi}{8}\right)$.

**Paso 1 — $H$.** Con el atajo, $H(s) = \dfrac{5}{s^2 + 2s + 5}$, y con $s = j\omega$:

$$H(j\omega) = \frac{5}{(5 - \omega^2) + j\,2\omega}$$

Separar parte real e imaginaria del denominador así es lo que hace el libro, y conviene copiarlo: ordena la cuenta.

**Paso 2 — Evaluar en $\omega_0 = \sqrt{3}$.** Con $\omega^2 = 3$:

$$H(j\sqrt{3}) = \frac{5}{2 + j\,2\sqrt{3}}$$

**Paso 3 — Polar.** Denominador: módulo $\sqrt{4 + 12} = 4$ y ángulo $\arctan(\sqrt{3}) = \pi/3$. Entonces:

$$H(j\sqrt{3}) = \frac{5}{4}\,e^{-j\pi/3}$$

**Paso 4 — Respuesta.** Amplitud por $5/4$, fase más $(-\pi/3)$:

$$y(t) = \frac{5}{4}\cos\!\left(\sqrt{3}\,t + \frac{\pi}{8} - \frac{\pi}{3}\right) = \frac{5}{4}\cos\!\left(\sqrt{3}\,t - \frac{5\pi}{24}\right)$$

> **Ojo al leer el PDF:** en la versión digital del libro la raíz no siempre se ve, y la frecuencia puede parecer "3". Con $\omega_0 = 3$ las cuentas no dan $5/4$ ni $\pi/3$. Los resultados del libro ($5/4$, $-\pi/3$, $-5\pi/24$) solo cierran con $\omega_0 = \sqrt{3}$. Mirá el Ejemplo 7.5 en la p. 263 del libro y confirmalo.

## 7. Escribir senos y cosenos como exponenciales (Ejemplos 7.2 y 7.3)

Para usar la Ec. (7.5) hay que pasar la entrada a la forma $\sum a_k e^{jk\omega_0 t}$ y **leer los $a_k$**. Las dos identidades de Euler:

$$\cos\theta = \frac{e^{j\theta} + e^{-j\theta}}{2} \qquad \sin\theta = \frac{e^{j\theta} - e^{-j\theta}}{2j}$$

Una más, que ahorra errores: $\dfrac{1}{2j} = -\dfrac{j}{2}$.

**Ejemplo 7.2b del libro.** Con $x(t) = \cos(\omega_1 t) + \sin(2\omega_1 t)$:

$$x(t) = \tfrac{1}{2}e^{j\omega_1 t} + \tfrac{1}{2}e^{-j\omega_1 t} + \tfrac{1}{2j}e^{j2\omega_1 t} - \tfrac{1}{2j}e^{-j2\omega_1 t}$$

Se leen los coeficientes:

- $a_1 = a_{-1} = \tfrac{1}{2}$
- $a_2 = \tfrac{1}{2j}$ y $a_{-2} = -\tfrac{1}{2j}$

**Atención con el signo de $a_{-2}$.** El seno da coeficientes **opuestos** en $k$ y $-k$. En el PDF ese renglón puede leerse como $a_{-2} = a_2$, pero no puede ser: para una señal real siempre vale $a_{-k} = a_k^*$, y el conjugado de $\tfrac{1}{2j}$ es $-\tfrac{1}{2j}$. Verificalo en la p. 261 del libro en papel.

**Regla que sirve de chequeo:** para señales reales, **$a_{-k}$ es el conjugado de $a_k$**. Si te dan distintos en módulo, hay un error.

Un detalle del Ejemplo 7.3: **el subíndice $k$ es el múltiplo de la frecuencia fundamental**. Un término en $2\omega_1$ va en $k = \pm 2$, no en $k = \pm 1$.

## 8. Errores típicos

- **Olvidar invertir el ángulo:** si el denominador tiene ángulo $+\pi/4$, el valor propio tiene $-\pi/4$.
- Calcular el ángulo con $\arctan$ **sin mirar el cuadrante**. Si la parte real del denominador es negativa (por ejemplo, $5 - \omega^2 < 0$), hay que sumar $\pi$.
- **Cambiar la frecuencia** de la salida. Un sistema LIT no la cambia nunca.
- Olvidar la componente continua, o multiplicarla por algo que no sea $H(0)$.
- Escribir $u(t)$ en la entrada o en la salida. En el capítulo 7 no va: es régimen permanente.
- Aplicar todo esto a un sistema **inestable**. No hay régimen permanente: chequear los polos primero.
- Equivocar el signo en el seno: el término en $-k$ lleva el signo opuesto.

## 9. Ejercicios para practicar

1. $h(t) = e^{-3t}\,u(t)$. Hallar el valor propio a la frecuencia $\omega_0 = 3$, en forma polar.
2. $y'' + 3y' + 2y = 2x$, con $x(t) = \cos t$. Hallar la respuesta permanente.
3. Escribir $x(t) = 1 + 2\cos t - 4\sin(3t)$ como suma de exponenciales y dar todos los $a_k$ no nulos.
4. $y' + y = x$, con $x(t) = 1 + 2\cos t$. Hallar la respuesta permanente.
5. Explicá con tus palabras por qué en el capítulo 7 la entrada se escribe sin $u(t)$, y por qué hace falta que el sistema sea estable.

## 10. Respuestas

1. Laplace de $h$: $H(s) = \dfrac{1}{s+3}$. Entonces $H(j3) = \dfrac{1}{3 + j3} = \dfrac{1}{3\sqrt{2}}\,e^{-j\pi/4} \approx 0.236\,e^{-j\pi/4}$.
2. $H(j\omega) = \dfrac{2}{(2 - \omega^2) + j3\omega}$, y en $\omega = 1$, $H(j1) = \dfrac{2}{1 + j3}$. El módulo es $2/\sqrt{10} \approx 0.632$ y el ángulo $-\arctan 3 \approx -1.249$ rad ($-71.6°$). Queda $y(t) \approx 0.632\cos(t - 1.249)$. Polos en $-1$ y $-2$: estable. ✔
3. $x(t) = 1 + e^{jt} + e^{-jt} + 2j\,e^{j3t} - 2j\,e^{-j3t}$. Entonces $a_0 = 1$, $a_{\pm 1} = 1$, $a_3 = 2j$ y $a_{-3} = -2j$. Sale de $-4\sin 3t = -4\cdot\frac{e^{j3t} - e^{-j3t}}{2j} = \frac{-2}{j}(\ldots) = 2j(\ldots)$. Chequeo: $a_{-3} = a_3^*$. ✔
4. $H(s) = \dfrac{1}{s+1}$, $H(0) = 1$ y $H(j1) = \dfrac{1}{1+j} = \dfrac{1}{\sqrt{2}}e^{-j\pi/4}$. Queda $y(t) = 1 + \sqrt{2}\cos\!\left(t - \frac{\pi}{4}\right)$.
5. Porque se calcula solo el **régimen permanente**: se piensa la entrada como aplicada desde hace muchísimo tiempo, así que el arranque ya no influye. Y hace falta estabilidad porque, si no, la parte transitoria no se apaga (crece), y no existe un régimen permanente para calcular.

## Lo que sigue

**Punto 5: serie de Fourier, las tres formas (7.3).** Es el centro del parcial: cómo calcular los $a_k$ de **cualquier** señal periódica con una integral, y las Ecs. (7.11) y (7.16) que marcó el profe. El Ejemplo 7.6 ya está resuelto en `ejemplo-7-6-explicado.md`.
