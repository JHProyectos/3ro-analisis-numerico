# Simulacro 2 — Resolución

> No abrir hasta haber resuelto `simulacro-2.md`.

Puntaje sugerido: 20 puntos cada ejercicio. Aprobás con 60.

[TOC]

---

## 1) Ecuación en diferencias de segundo orden

$$y[n+2] - y[n+1] + 0{,}25\,y[n] = x[n], \qquad y[-1] = 2, \quad y[-2] = -4$$

### a) Ecuación característica

Suponiendo $y_{zi}[n] = z^n$ en la homogénea y cancelando $z^n$:

$$z^2 - z + 0{,}25 = 0$$

Discriminante: $1 - 4(0{,}25) = 0$, así que hay **una raíz doble**:

$$z^2 - z + 0{,}25 = (z - 0{,}5)^2 = 0 \ \Longrightarrow\ \boxed{\,z_1 = z_2 = 0{,}5\,}$$

**Raíz real doble** (múltiple de orden 2).

### b) Estabilidad

$|z| = 0{,}5 < 1$, dentro del círculo unitario ⟹ **estable**.

**Por qué el factor $n$ no lo arruina.** Por la Ec. (5.31), una raíz doble mete
un término $C_1\,n\,(0{,}5)^n$, que crece por un lado ($n$) y decae por otro
($0{,}5^n$). Gana el decaimiento:

$$\lim_{n\to\infty} n\,(0{,}5)^n = 0$$

**Una exponencial con $|z|<1$ le gana a cualquier potencia de $n$.** Lo mismo
pasaba en continuo con $t\,e^{st}$ y $\operatorname{Re}(s)<0$. Lo que decide la
estabilidad es **sólo la magnitud de la raíz**, no los factores polinómicos que
la acompañen.

### c) Respuesta de entrada cero

Paso 1. Por la Ec. (5.31), para una raíz doble:

$$y_{zi}[n] = C_1\,n\,(0{,}5)^n + C_2\,(0{,}5)^n$$

Paso 2. Imponer las condiciones iniciales. Ojo con los exponentes negativos:
$(0{,}5)^{-1} = 2$ y $(0{,}5)^{-2} = 4$.

$$y_{zi}[-1] = C_1(-1)(2) + C_2(2) = -2C_1 + 2C_2 = 2 \ \Longrightarrow\ -C_1 + C_2 = 1$$

$$y_{zi}[-2] = C_1(-2)(4) + C_2(4) = -8C_1 + 4C_2 = -4$$

Paso 3. De la primera, $C_2 = 1 + C_1$. Sustituyendo:

$$-8C_1 + 4(1 + C_1) = -4 \ \Longrightarrow\ -4C_1 + 4 = -4 \ \Longrightarrow\ C_1 = 2, \quad C_2 = 3$$

$$\boxed{\,y_{zi}[n] = 2n\,(0{,}5)^n + 3\,(0{,}5)^n = (2n+3)\,(0{,}5)^n\,}$$

**Chequeo.** Primeros valores: $y_{zi}[0] = 3$, $y_{zi}[1] = 5(0{,}5) = 2{,}5$,
$y_{zi}[2] = 7(0{,}25) = 1{,}75$, $y_{zi}[3] = 9(0{,}125) = 1{,}125$.

Y recursando la homogénea $y[n+2] = y[n+1] - 0{,}25\,y[n]$ desde las CI:

| $n$ | Cuenta | Resultado | Fórmula |
|---|---|---|---|
| 0 | $y[-1] - 0{,}25\,y[-2] = 2 - 0{,}25(-4)$ | $3$ | $3$ ✓ |
| 1 | $y[0] - 0{,}25\,y[-1] = 3 - 0{,}5$ | $2{,}5$ | $2{,}5$ ✓ |
| 2 | $2{,}5 - 0{,}25(3)$ | $1{,}75$ | $1{,}75$ ✓ |
| 3 | $1{,}75 - 0{,}25(2{,}5)$ | $1{,}125$ | $1{,}125$ ✓ |

```grafico
tipo: barras
titulo: y_zi[n] = (2n+3)(0,5)^n

n, y_zi[n]
0, 3
1, 2.5
2, 1.75
3, 1.125
4, 0.6875
5, 0.40625
```

Crece un poco al principio (por el $n$) y después decae: eso es lo que hace una
raíz doble estable.

### d) Respuesta al impulso por el método de la sección 5.5

Paso 1. **Identificar los coeficientes de la Ec. (5.25)**, en la forma con
adelantos. Acá $N = 2$ con

$$a_0 = 0{,}25, \qquad a_1 = -1, \qquad a_2 = 1$$

y el lado derecho es $x[n]$ solo, o sea $M = 0$ y $b_0 = 1$.

> **Lo único que importa para el paso siguiente es $a_N = a_2 = 1$**, el
> coeficiente del adelanto más alto.

Paso 2. **Las condiciones de la Ec. (5.35)**, con las constantes renombradas
$D_m$. Para $N = 2$ son dos: $y_{zi}[0] = 0$ e $y_{zi}[1] = 1/a_2 = 1$.

$$y_{zi}[n] = D_1\,n\,(0{,}5)^n + D_2\,(0{,}5)^n$$

$$y_{zi}[0] = D_2 = 0$$
$$y_{zi}[1] = D_1(0{,}5) + D_2(0{,}5) = 0{,}5\,D_1 = 1 \ \Longrightarrow\ D_1 = 2$$

Paso 3. **Ec. (5.34):**

$$h_f[n] = y_{zi}[n-1]\,u[n-1] = 2\,(n-1)\,(0{,}5)^{\,n-1}u[n-1]$$

Paso 4. **Ec. (5.41):** como $M = 0$ y $b_0 = 1$, es simplemente
$h[n] = b_0\,h_f[n] = h_f[n]$:

$$\boxed{\,h[n] = 2\,(n-1)\,(0{,}5)^{\,n-1}\,u[n-1]\,}$$

> **Cuándo coinciden $h$ y $h_f$.** Cuando el lado derecho es $b_0\,x[n]$ y nada
> más: ahí la excitación y la entrada son la misma cosa salvo un factor. Si
> hubiera diferencias de la entrada ($x[n+1]$, $x[n+2]$…), habría que aplicar la
> Ec. (5.41) en serio.

### Verificación recursando

Paso 1. Pasar a la forma con atrasos ($n \to n-2$):

$$y[n] - y[n-1] + 0{,}25\,y[n-2] = x[n-2]$$

Paso 2. Despejar con $x[n] = \delta[n]$ y reposo:

$$h[n] = h[n-1] - 0{,}25\,h[n-2] + \delta[n-2]$$

| $n$ | Cuenta | $h[n]$ recursando | Fórmula $2(n{-}1)(0{,}5)^{n-1}$ |
|---|---|---|---|
| 0 | $0 - 0 + 0$ | $0$ | $0$ (el $u[n-1]$ lo anula) ✓ |
| 1 | $0 - 0 + 0$ | $0$ | $2(0)(1) = 0$ ✓ |
| 2 | $0 - 0 + 1$ | $1$ | $2(1)(0{,}5) = 1$ ✓ |
| 3 | $1 - 0{,}25(0)$ | $1$ | $2(2)(0{,}25) = 1$ ✓ |
| 4 | $1 - 0{,}25(1)$ | $0{,}75$ | $2(3)(0{,}125) = 0{,}75$ ✓ |
| 5 | $0{,}75 - 0{,}25(1)$ | $0{,}5$ | $2(4)(0{,}0625) = 0{,}5$ ✓ |

Los dos caminos cierran. **Notar el arranque en $n = 2$**, no en $n = 0$: el
$\delta[n-2]$ del lado derecho lo retrasa dos muestras, y eso lo refleja el
$u[n-1]$ combinado con el factor $(n-1)$, que anula también $n=1$.

---

## 2) Convolución discreta por tabla de productos

$$x[n] = \{1,\,2,\,3,\,1\} \ \text{ en } n = -1\ldots 2, \qquad h[n] = \{2,\,-1,\,1\} \ \text{ en } n = 0\ldots 2$$

### a) Predicción del rango

Los índices se **suman** en los extremos:

$$\big[\,n_x^{\min} + n_h^{\min},\ \ n_x^{\max} + n_h^{\max}\,\big] = [\,-1 + 0,\ \ 2 + 2\,] = [-1,\ 4]$$

Cantidad de muestras:

$$N_x + N_h - 1 = 4 + 3 - 1 = 6$$

Y $[-1, 4]$ tiene efectivamente 6 posiciones ✓. **Hacer esto primero cuesta diez
segundos y te dice si el resultado está mal.**

### b) Tabla de productos

$x$ en las filas, $h$ en las columnas. **Cada antidiagonal es una muestra de $y$**
(es la multiplicación de polinomios de toda la vida).

| $x \,\backslash\, h$ | $h_0 = 2$ | $h_1 = -1$ | $h_2 = 1$ |
|---|---|---|---|
| $x_{-1} = 1$ | $2$ | $-1$ | $1$ |
| $x_0 = 2$ | $4$ | $-2$ | $2$ |
| $x_1 = 3$ | $6$ | $-3$ | $3$ |
| $x_2 = 1$ | $2$ | $-1$ | $1$ |

Sumando por antidiagonales, empezando en $n = -1$:

| $n$ | Productos que caen ahí | $y[n]$ |
|---|---|---|
| $-1$ | $2$ | $2$ |
| $0$ | $-1 + 4$ | $3$ |
| $1$ | $1 - 2 + 6$ | $5$ |
| $2$ | $2 - 3 + 2$ | $1$ |
| $3$ | $3 - 1$ | $2$ |
| $4$ | $1$ | $1$ |

$$\boxed{\,y[n] = 2\delta[n+1] + 3\delta[n] + 5\delta[n-1] + \delta[n-2] + 2\delta[n-3] + \delta[n-4]\,}$$

```grafico
tipo: barras
titulo: y[n] = x[n] * h[n]

n, y[n]
-1, 2
0, 3
1, 5
2, 1
3, 2
4, 1
```

### c) Verificación

$$\sum_n x[n] = 1+2+3+1 = 7, \qquad \sum_n h[n] = 2-1+1 = 2$$

Producto: $14$. Y

$$\sum_n y[n] = 2+3+5+1+2+1 = 14 \ \checkmark$$

El rango coincide con lo predicho en (a) ✓.

---

## 3) Serie de Fourier de un pulso periódico par

$$x(t) = 1 \ \text{ para } |t| < 1, \qquad x(t) = 0 \ \text{ para } 1 < |t| < 3, \qquad T = 6$$

O sea: $T_1 = 1$ (semiancho del pulso) y período $T = 6$. **Ciclo de trabajo
$2T_1/T = 1/3$.**

### a) Frecuencia fundamental y valor medio

$$\omega_0 = \frac{2\pi}{T} = \frac{2\pi}{6} = \frac{\pi}{3} \ \ \text{rad/s}$$

$$a_0 = \frac{1}{T}\int_{-T/2}^{T/2} x(t)\,dt = \frac{\text{área del pulso}}{T} = \frac{2T_1}{T} = \frac{2}{6} = \frac{1}{3}$$

**Sin integrar:** $a_0$ es el valor medio, y una señal que vale 1 durante un
tercio del período y 0 el resto promedia $1/3$.

### b) Coeficientes

$$a_k = \frac{1}{T}\int_{-T_1}^{T_1} 1\cdot e^{-jk\omega_0 t}\,dt
= \frac{1}{T}\left[\frac{e^{-jk\omega_0 t}}{-jk\omega_0}\right]_{-1}^{1}
= \frac{1}{T}\cdot\frac{e^{-jk\omega_0} - e^{\,jk\omega_0}}{-jk\omega_0}$$

Paso clave — **la identidad de Euler**, que es el "2 sin explicar" del
Ejemplo 7.6:

$$e^{\,j\theta} - e^{-j\theta} = 2j\sin\theta \ \Longrightarrow\ e^{-j\theta} - e^{\,j\theta} = -2j\sin\theta$$

$$a_k = \frac{1}{T}\cdot\frac{-2j\sin(k\omega_0 T_1)}{-jk\omega_0} = \frac{2\sin(k\omega_0 T_1)}{k\omega_0 T}$$

Sustituyendo $\omega_0 = \pi/3$, $T = 6$, $T_1 = 1$, y notando que
$k\omega_0 T = k\cdot\tfrac{\pi}{3}\cdot 6 = 2\pi k$:

$$\boxed{\,a_k = \frac{\sin(k\pi/3)}{\pi k}\,}$$

**En forma de sinc.** Multiplicando y dividiendo por $T_1$:

$$a_k = \frac{2T_1}{T}\cdot\frac{\sin(k\omega_0 T_1)}{k\omega_0 T_1}
= \frac{1}{3}\cdot\frac{\sin(k\pi/3)}{k\pi/3}$$

> **Por qué conviene la forma sinc.** Porque **cubre también $k = 0$**: cuando
> $k \to 0$, $\dfrac{\sin\theta}{\theta} \to 1$ y queda $a_0 = 2T_1/T = 1/3$, que
> es lo que calculamos aparte. La expresión $\sin(k\pi/3)/(\pi k)$, en cambio, es
> $0/0$ en $k=0$. **Un solo renglón en vez de dos casos.**

### c) Simetría

$x(t)$ es **real y par**. Según la tabla de simetrías (Tabla 7.1), eso obliga a
que los $a_k$ sean **reales y pares**, o sea $a_{-k} = a_k$.

Verificación:

$$a_{-k} = \frac{\sin(-k\pi/3)}{-\pi k} = \frac{-\sin(k\pi/3)}{-\pi k} = \frac{\sin(k\pi/3)}{\pi k} = a_k \ \checkmark$$

Y son reales: no aparece ninguna $j$ ✓. (Comparar con el ejercicio 3 del
simulacro 1, donde la señal era impar respecto de su media y los $a_k$ salieron
**imaginarios puros**.)

### d) Forma cosenoidal, Ec. (7.11)

$$x(t) = a_0 + \sum_{k=1}^{\infty} 2\lvert a_k\rvert\cos\!\big(k\omega_0 t + \theta_k\big)$$

Como los $a_k$ son reales, $\theta_k = 0$ si $a_k > 0$ y $\theta_k = \pi$ si
$a_k < 0$. Eso permite escribirla más corta, metiendo el signo adentro:

$$\boxed{\,x(t) = \frac{1}{3} + 2\sum_{k=1}^{\infty}\frac{\sin(k\pi/3)}{\pi k}\cos\!\left(\frac{k\pi t}{3}\right)\,}$$

**No aparecen senos**, como corresponde a una señal par.

### e) Primeros coeficientes y verificación

| $k$ | $\sin(k\pi/3)$ | $a_k$ |
|---|---|---|
| 0 | — | $1/3 \approx 0{,}3333$ |
| 1 | $\sqrt3/2$ | $0{,}2757$ |
| 2 | $\sqrt3/2$ | $0{,}1378$ |
| 3 | $0$ | $0$ |
| 4 | $-\sqrt3/2$ | $-0{,}0689$ |
| 5 | $-\sqrt3/2$ | $-0{,}0551$ |
| 6 | $0$ | $0$ |

> **Los ceros cada 3 armónicas** no son casualidad: $\sin(k\pi/3) = 0$ cuando $k$
> es múltiplo de 3. En general, el sinc se anula cuando $k\omega_0 T_1$ es
> múltiplo de $\pi$, o sea cada $T/(2T_1) = 3$ armónicas. **El ciclo de trabajo
> decide dónde están los ceros del espectro.**

```grafico
tipo: barras
titulo: Coeficientes a_k del pulso (T=6, T1=1)

k, a_k
0, 0.3333
1, 0.2757
2, 0.1378
3, 0
4, -0.0689
5, -0.0551
6, 0
```

**Verificación en $t = 0$**, donde $x(0) = 1$:

$$\frac{1}{3} + \frac{2}{\pi}\sum_{k=1}^{\infty}\frac{\sin(k\pi/3)}{k}$$

La suma $\displaystyle\sum_{k=1}^{\infty}\frac{\sin(k\theta)}{k} = \frac{\pi-\theta}{2}$
para $0 < \theta < 2\pi$. Con $\theta = \pi/3$:

$$\sum_{k=1}^{\infty}\frac{\sin(k\pi/3)}{k} = \frac{\pi - \pi/3}{2} = \frac{\pi}{3}$$

$$\frac{1}{3} + \frac{2}{\pi}\cdot\frac{\pi}{3} = \frac{1}{3} + \frac{2}{3} = 1 \ \checkmark$$

*(Si en el parcial no te acordás de esa suma cerrada, sumá los primeros cinco
términos numéricamente: $1/3 + 2(0{,}2757 + 0{,}1378 + 0 - 0{,}0689 - 0{,}0551)
= 1/3 + 2(0{,}2895) = 0{,}913$, que ya va hacia 1. Alcanza como chequeo.)*

---

## 4) Valor propio con varias armónicas

$$h(t) = 4e^{-2t}u(t), \qquad x(t) = 3 + 2\cos(2t)$$

### a) Función de transferencia y estabilidad

$$H(s) = \mathcal{L}\{4e^{-2t}u(t)\} = \frac{4}{s+2}$$

Polo en $s = -2$, con $\operatorname{Re}(s) < 0$ ⟹ **estable**, así que existe
respuesta permanente ✓.

### b) Los valores propios

La entrada tiene **dos frecuencias distintas**:

$$x(t) = \underbrace{3}_{\omega\,=\,0} + \underbrace{2\cos(2t)}_{\omega\,=\,2}$$

Escrita en forma exponencial, Ec. (7.4), con fundamental $\omega_0 = 2$:

$$x(t) = 3 + e^{\,j2t} + e^{-j2t} \ \Longrightarrow\ a_0 = 3, \quad a_1 = a_{-1} = 1$$

Y hay un valor propio **por armónica**:

**Para $\omega = 0$:**

$$H(j0) = \frac{4}{0+2} = 2 \qquad (\text{real positivo: } \lvert H\rvert = 2,\ \angle H = 0)$$

**Para $\omega = 2$:**

$$H(j2) = \frac{4}{2 + j2}$$

$$\lvert 2 + j2\rvert = \sqrt{4+4} = 2\sqrt2 \ \Longrightarrow\ \lvert H(j2)\rvert = \frac{4}{2\sqrt2} = \sqrt2 \approx 1{,}414$$

$$\angle H(j2) = -\arctan\!\left(\frac{2}{2}\right) = -\arctan(1) = -\frac{\pi}{4}$$

$$\boxed{\,H(j0) = 2, \qquad H(j2) = \sqrt2\;e^{-j\pi/4}\,}$$

*(Si se cuentan las exponenciales de la serie hay tres: $k = 0$ y $k = \pm1$.
Pero $H(-j2) = \overline{H(j2)}$ por ser el sistema real, así que **frecuencias
distintas hay dos** y basta con calcular una de las dos ramas.)*

### c) Respuesta permanente

Aplicando la receta a cada armónica por separado y sumando:

$$y(t) = 3\cdot H(j0) + 2\cdot\lvert H(j2)\rvert\cos\!\left(2t + \angle H(j2)\right)$$

$$\boxed{\,y(t) = 6 + 2\sqrt2\,\cos\!\left(2t - \frac{\pi}{4}\right) \approx 6 + 2{,}828\cos(2t - 0{,}7854)\,}$$

### d) Por qué el término constante también se ve afectado

Porque **una constante es una exponencial de frecuencia cero**:
$3 = 3\,e^{\,j0\cdot t}$. Entra en la serie como el término $k = 0$, y le
corresponde el valor propio $H(j0) = H(0) = 2$, que se llama **ganancia de
continua**. Por eso el 3 se convierte en 6.

> **Es el error más común de este tipo de ejercicio:** copiar la constante tal
> cual a la salida. Sólo pasaría sin cambios si $H(0) = 1$. Acá, en cambio,
> **el sistema amplifica la continua al doble**, y de hecho más que la armónica
> de $\omega = 2$ (donde $|H| = 1{,}41$): es un pasabajos.

### Chequeos

- **Las frecuencias no cambiaron**: entró continua más $\omega=2$, salió continua
  más $\omega=2$ ✓.
- $\lvert H(0)\rvert = 2 > \lvert H(j2)\rvert = 1{,}41$: atenúa más a mayor
  frecuencia, como corresponde a un polo real ✓.
- **La fase es negativa** (atraso) ✓. Con un solo polo el atraso nunca pasa de
  $90°$, y $45°$ es exactamente el que corresponde a $\omega$ igual a la
  frecuencia del polo ($\omega = 2$, polo en $-2$) — ese caso siempre da
  $-\pi/4$. Vale la pena recordarlo como control.

---

## 5) Teoría — Chapra, capítulo 9

### a) Las tres dificultades de la sección 9.3

| # | Dificultad | En qué consiste | Cómo se ataca |
|---|---|---|---|
| **9.3.1** | **División entre cero** | el pivote $a_{kk}$ puede ser cero, o tan chico que el factor $f = a_{ik}/a_{kk}$ se dispara | **pivoteo** (9.4.2) |
| **9.3.2** | **Errores de redondeo** | se arrastran pocas cifras significativas; **cada resultado depende del anterior**, así que un error temprano se propaga a todos los pasos siguientes | arrastrar más cifras; **sustituir siempre** la solución en las ecuaciones originales |
| **9.3.3** | **Sistemas mal condicionados** | un cambio chico en los coeficientes produce un cambio grande en la solución | escalamiento y evaluación del determinante; en el cap. 10, el **número de condición** |

Sobre la 9.3.2, el libro da una regla práctica: **los errores de redondeo pasan a
ser importantes a partir de unas 100 ecuaciones**, aunque depende de la máquina y
de las propiedades del sistema. Y advierte que, aun sustituyendo, la magnitud de
los coeficientes puede hacer que la prueba de error no asegure un resultado
confiable — que es justamente lo del inciso siguiente.

### b) Por qué el determinante solo no alcanza

Porque **el determinante cambia al escalar las ecuaciones, pero la solución no**.
Multiplicar una ecuación por una constante no altera en nada la solución ni la
condición del sistema, y sin embargo infla el determinante.

El **Ejemplo 9.7** del libro lo muestra:

| Sistema | Determinante |
|---|---|
| a) Bien condicionado: $3x_1+2x_2=18$, $-x_1+2x_2=2$ | $D = 3(2)-2(-1) = 8$ |
| b) Mal condicionado: $x_1+2x_2=10$, $1{,}1x_1+2x_2=10{,}4$ | $D = 1(2)-2(1{,}1) = -0{,}2$ |
| c) El mismo b), multiplicado por 10 | $D = 10(20)-20(11) = -20$ |

El caso c) **sigue estando igual de mal condicionado** —es el mismo sistema— y sin
embargo su determinante es ahora **más del doble** que el del sistema bien
condicionado a). Así que "determinante chico ⟹ mal condicionado" no se sostiene
como criterio absoluto: **el determinante es un valor relativo, influido por la
magnitud de los coeficientes**.

**La solución: escalar.** Se normaliza cada renglón para que su elemento máximo
valga 1, y recién ahí se compara (Ejemplo 9.8):

| Sistema escalado | Determinante |
|---|---|
| a) $x_1 + 0{,}667x_2 = 6$; $-0{,}5x_1 + x_2 = 1$ | $D = 1{,}333$ |
| b) $0{,}5x_1 + x_2 = 5$; $0{,}55x_1 + x_2 = 5{,}2$ | $D = -0{,}05$ |
| c) igual que b) después de escalar | $D = -0{,}05$ |

Ahora sí: $1{,}333$ contra $0{,}05$, y **b) y c) dan lo mismo**, o sea que el
escalamiento **removió el efecto de la multiplicación por el escalar**. El
criterio recupera sentido.

### c) El determinante desde la eliminación de Gauss (Cuadro 9.1)

El método se apoya en dos hechos:

1. El determinante de una matriz **triangular** es el producto de su diagonal.
2. **La eliminación hacia adelante no cambia el determinante** (restar un
   múltiplo de un renglón a otro lo deja igual).

Entonces alcanza con triangularizar y multiplicar la diagonal, aprovechando el
trabajo que ya se hizo:

$$\boxed{\,D = (-1)^p\; a_{11}\,a'_{22}\,a''_{33}\cdots a^{(n-1)}_{nn}\,}$$

| Factor | Qué significa |
|---|---|
| $a_{11}, a'_{22}, a''_{33}, \dots$ | los elementos de la **diagonal del sistema ya triangularizado**; las comas o superíndices indican cuántas veces fue modificado cada elemento durante la eliminación |
| $(-1)^p$ | $p$ es el **número de intercambios de renglones** del pivoteo; cada intercambio **cambia el signo** del determinante |

Es el método práctico para sistemas de más de tres ecuaciones, donde la expansión
por menores y la regla de Cramer dejan de servir. **Olvidar el $(-1)^p$ es el
error típico.**

### d) La interpretación física de `[A]`, `{b}` y `{x}`

En $[A]\{x\} = \{b\}$:

| Elemento | Qué representa | Ejemplo (circuito con resistores) |
|---|---|---|
| $a_{ij}$ | las **propiedades del sistema**: cómo está construido, cómo se conectan sus partes y cuánto interactúan entre sí | las resistencias y la topología de la red |
| $b_i$ | las **funciones forzadas**: los estímulos externos aplicados | las fuentes de tensión o corriente |
| $x_i$ | la **respuesta**: lo que el sistema hace frente a ese estímulo | las corrientes o tensiones de cada nodo |

Consecuencias útiles:

- Si cambia sólo $\{b\}$ (otro estímulo sobre el mismo sistema), **$[A]$ no
  cambia**: por eso conviene descomponer $[A]$ una sola vez y reusarla, que es
  todo el sentido de la **descomposición LU**.
- El elemento $a^{-1}_{ij}$ de la inversa es la **respuesta del componente $i$ a
  un estímulo unitario en $j$**.
- **Es el único puente conceptual con la mitad de Señales:** es exactamente la
  idea de que el sistema (sus coeficientes) y la excitación (la entrada) son
  cosas separadas, y que la respuesta sale de combinarlas. Igual que `s` y `C`
  en el capítulo 3, o `H(s)` y `X(s)` en el 4.

### e) Las dos desventajas del Newton-Raphson multiecuaciones

| # | Desventaja | Alternativa que propone el libro |
|---|---|---|
| 1 | **Evaluar el jacobiano $[Z]$ no suele ser fácil**: hay que derivar $n^2$ expresiones analíticamente | una variante que aproxima las derivadas parciales por **diferencias finitas** |
| 2 | **Requiere excelentes valores iniciales** para asegurar la convergencia, y conseguirlos es difícil | reformular el sistema como **una sola función** $F(x) = \sum_{i=1}^{n}[f_i(x_1,\dots,x_n)]^2$ y **minimizarla**: los $x$ que la minimizan son la solución. Cae en **regresión no lineal** y se ataca con técnicas de optimización. Es más lento, pero converge mejor |
