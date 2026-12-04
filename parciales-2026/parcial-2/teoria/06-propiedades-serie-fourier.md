# Punto 6 — Propiedades de la serie y espectros

[TOC]

**Libro:** Mata Hernández, sección 7.4 (pp. 270–283 del libro, 277–290 del PDF): la Tabla 7.1 y los Ejemplos 7.6 a 7.9.

**Mitad:** Señales. Entra como **práctica**.

**Prerrequisito:** punto 5. Acá se usan los $a_k$ ya calculados para sacar los de **otras** señales sin integrar.

## 1. Para qué sirven las propiedades

El libro lo dice al presentar la Tabla 7.1: las propiedades *"facilitan el cálculo de los coeficientes en lugar de aplicar directamente la ecuación de análisis"*.

La estrategia es siempre la misma:

1. Reconocer la señal nueva como una **operación** sobre una señal conocida: corrida, invertida, sumada con algo, derivada, integrada.
2. Aplicarle a los $a_k$ conocidos la operación que dice la tabla.

La señal "conocida" casi siempre es la **cuadrada del Ejemplo 7.6**, que ya tenés resuelta:

$$a_0 = \frac{2T_1}{T}, \qquad a_k = \frac{2}{k\omega_0 T}\sin(k\omega_0 T_1)$$

## 2. La Tabla 7.1, ordenada por utilidad

Notación: $x(t) \leftrightarrow a_k$ e $y(t) \leftrightarrow b_k$, ambas de período $T$ y frecuencia fundamental $\omega_0 = 2\pi/T$.

### Las que más se usan

| Propiedad | Señal | Coeficientes | Lectura |
|---|---|---|---|
| **Linealidad** | $A\,x(t) + B\,y(t)$ | $A\,a_k + B\,b_k$ | se combinan igual |
| **Desplazamiento en el tiempo** | $x(t - t_0)$ | $a_k\, e^{-jk\omega_0 t_0}$ | el módulo **no cambia**; la fase se corre $-k\omega_0 t_0$ |
| **Inversión en el tiempo** | $x(-t)$ | $a_{-k}$ | se espeja el espectro |
| **Diferenciación** | $\dfrac{dx}{dt}$ | $jk\omega_0\, a_k$ | las altas frecuencias crecen |
| **Integración** | $\int x\,dt$ (solo si $a_0 = 0$) | $\dfrac{a_k}{jk\omega_0}$ | las altas frecuencias se achican |
| **Parseval** | $\dfrac{1}{T}\int_T \lvert x(t) \rvert^2 dt$ | $\sum_k \lvert a_k \rvert^2$ | la potencia se reparte entre las armónicas |

**Una constante sumada** (por linealidad): $x(t) + C$ solo cambia $a_0$, que pasa a ser $a_0 + C$. Todos los demás $a_k$ quedan iguales.

### Las de simetría (sirven de control)

| Si $x(t)$ es… | Entonces… |
|---|---|
| real | $a_{-k} = a_k^*$: $\lvert a_k \rvert$ es par en $k$ y $\angle a_k$ es impar |
| real y par | $a_k$ **real y par** |
| real e impar | $a_k$ **imaginario puro e impar** |
| real: su parte par | da $\mathrm{Re}\{a_k\}$ |
| real: su parte impar | da $j\,\mathrm{Im}\{a_k\}$ |

### Las que casi no se usan en ejercicios

| Propiedad | Señal | Coeficientes |
|---|---|---|
| Desplazamiento en frecuencia | $e^{jM\omega_0 t}\,x(t)$ | $a_{k-M}$ |
| Conjugación | $x^*(t)$ | $a_{-k}^*$ |
| Escalamiento en el tiempo | $x(\alpha t)$, $\alpha > 0$ | $a_k$ (pero el período pasa a ser $T/\alpha$) |
| Convolución periódica | $\int_T x(\tau)\,y(t-\tau)\,d\tau$ | $T\,a_k\,b_k$ |
| Multiplicación | $x(t)\,y(t)$ | $\sum_l a_l\, b_{k-l}$ |

Del escalamiento hay que entender bien qué pasa: **los $a_k$ no cambian**, pero ahora corresponden a frecuencias $k\,\alpha\,\omega_0$. La señal comprimida tiene las mismas proporciones de armónicas, más separadas en frecuencia.

## 3. Por qué cada una es así (en una línea)

- **Desplazamiento:** en la síntesis, cambiar $t$ por $t - t_0$ convierte $e^{jk\omega_0 t}$ en $e^{jk\omega_0 t}\,e^{-jk\omega_0 t_0}$. Ese factor constante se pega al coeficiente.
- **Diferenciación:** derivar $e^{jk\omega_0 t}$ multiplica por $jk\omega_0$. Es lo mismo que en el punto 4, donde cada derivada se cambiaba por $s$.
- **Integración:** es la inversa: se divide por $jk\omega_0$. Hace falta $a_0 = 0$ porque integrar una constante daría una rampa, que no es periódica.
- **Parseval:** las exponenciales son ortogonales (Ec. 7.8), así que al integrar $\lvert x \rvert^2$ los productos cruzados se anulan y solo quedan los $\lvert a_k \rvert^2$.

## 4. El espectro discreto

El libro lo define al final de 7.3: los $a_k$ se dibujan como **palitos** contra $k$. Hay dos maneras:

- **Magnitud y fase:** $\lvert a_k \rvert$ vs $k$ y $\angle a_k$ vs $k$. Es la forma general.
- **Parte real e imaginaria:** $\mathrm{Re}\{a_k\}$ e $\mathrm{Im}\{a_k\}$ vs $k$. Conviene cuando los $a_k$ son reales (señal par) o imaginarios (señal impar), porque alcanza con un solo gráfico.

**$k$ es la frecuencia normalizada:** el palito en $k$ está en la frecuencia $k\omega_0$. Con $T = 4$, $k = 1$ es $\omega = \pi/2$ y $k = 2$ es $\omega = \pi$.

Para señales reales, **la magnitud es simétrica y la fase es antisimétrica**. Alcanza con calcular $k \geq 0$ y espejar.

### El efecto del período (Ejemplo 7.7)

El libro compara la misma cuadrada (pulso de ancho 2) con $T = 4$ y con $T = 8$. Con $T$ más grande, $\omega_0 = 2\pi/T$ es más chica, así que **los palitos quedan más juntos** y entran más en el mismo rango de frecuencias. La envolvente (la forma de sinc) es la misma.

Es la puerta hacia la transformada de Fourier (7.5), que **no entra** en el parcial.

En el mismo ejemplo reconstruye la señal con 6, 15 y 30 armónicas. Con más armónicas se parece más a la cuadrada, pero cerca de los saltos queda siempre un pequeño sobrepico que no desaparece (se conoce como **fenómeno de Gibbs**; el libro no lo nombra).

## 5. Ejemplo 7.8 — Desplazamiento en el tiempo

> La cuadrada del Ejemplo 7.6 ($T = 4$, $T_1 = 1$) desplazada una unidad: $x_1(t) = x(t - 1)$. Hallar sus coeficientes $b_k$.

**Paso 1 — Coeficientes conocidos.** Del Ejemplo 7.6: $a_0 = \frac{1}{2}$ y $a_k = \dfrac{\sin(k\pi/2)}{k\pi}$. Además $\omega_0 = \pi/2$.

**Paso 2 — Aplicar la propiedad con $t_0 = 1$.**

$$b_k = a_k\, e^{-jk\omega_0 \cdot 1} = \frac{\sin(k\pi/2)}{k\pi}\; e^{-jk\pi/2}$$

y $b_0 = a_0 = \frac{1}{2}$, porque correr la señal no cambia su promedio.

**Paso 3 — Interpretar.** El módulo es el mismo que el de la señal centrada. Lo único nuevo es la fase lineal $-k\pi/2$. El libro lo escribe también con la sinc normalizada, $\mathrm{sinc}(\theta) = \dfrac{\sin(\pi\theta)}{\pi\theta}$:

$$b_k = \frac{1}{2}\,\mathrm{sinc}\!\left(\frac{k}{2}\right) e^{-jk\pi/2}$$

Esa forma cubre también $k = 0$, porque $\mathrm{sinc}(0) = 1$.

En el punto 5 (Ejemplo 2) hiciste un pulso sin centrar integrando y apareció un factor $e^{-jk\pi/4}$. Es esta misma propiedad, con $t_0 = 0.5$.

## 6. Ejemplo 7.9 — Integración: la señal triangular

> Hallar los coeficientes de una triangular de período $T = 4$ que oscila entre $-\frac{1}{2}$ y $\frac{1}{2}$, usando el Ejemplo 7.6.

**La idea del libro:** la triangular es la **integral** de una cuadrada. Pero la propiedad exige $a_0 = 0$, y la cuadrada del 7.6 tiene $a_0 = \frac{1}{2}$.

**Paso 1 — Sacarle la continua a la cuadrada.** $\tilde{x}(t) = x(t) - \frac{1}{2}$ vale $\frac{1}{2}$ adentro del pulso y $-\frac{1}{2}$ afuera. Por linealidad:

- $\tilde{a}_0 = \frac{1}{2} - \frac{1}{2} = 0$
- $\tilde{a}_k = \dfrac{\sin(k\pi/2)}{k\pi}$ para $k \neq 0$ (no cambian)

**Paso 2 — Integrar.** Con $\omega_0 = \pi/2$:

$$b_k = \frac{\tilde{a}_k}{jk\omega_0} = \frac{\sin(k\pi/2)}{k\pi}\cdot\frac{1}{jk\pi/2} = \frac{2\sin(k\pi/2)}{j\,(k\pi)^2} = -j\,\frac{2\sin(k\pi/2)}{(k\pi)^2}$$

con $b_0 = 0$.

**Paso 3 — Valores.** Solo hay armónicas impares:

| $k$ | $b_k$ | $\mathrm{Im}\{b_k\}$ |
|---|---|---|
| $\pm 1$ | $\mp j\,\dfrac{2}{\pi^2}$ | $\mp 0.2026$ |
| $\pm 3$ | $\pm j\,\dfrac{2}{9\pi^2}$ | $\pm 0.0225$ |
| $\pm 5$ | $\mp j\,\dfrac{2}{25\pi^2}$ | $\mp 0.0081$ |

Son **imaginarios puros**: la integral de una señal par es impar, y la tabla dice que una señal real e impar tiene $a_k$ imaginarios. ✔

```grafico
tipo: barras
titulo: Espectro de la triangular, parte imaginaria de bk
unidad: Im bk

k, Im bk
-5, 0.0081
-3, -0.0225
-1, 0.2026
0, 0
1, -0.2026
3, 0.0225
5, -0.0081
```

**Paso 4 — Forma trigonométrica (7.16).** Con $c_k = -2\,\mathrm{Im}\{b_k\} = \dfrac{4\sin(k\pi/2)}{(k\pi)^2}$ y todos los $b_k$ reales en cero:

$$x_1(t) = \frac{4}{\pi^2}\left[\sin\frac{\pi t}{2} - \frac{1}{3^2}\sin\frac{3\pi t}{2} + \frac{1}{5^2}\sin\frac{5\pi t}{2} - \cdots\right]$$

Es la **Ec. (7.17)** del libro. Las armónicas caen como **$1/k^2$**, más rápido que en la cuadrada ($1/k$). Por eso la triangular se reconstruye bien con muy pocas armónicas.

La regla general: **cuanto más suave es la señal, más rápido caen sus armónicas.** Con un salto, $1/k$; con un pico (sin salto), $1/k^2$.

**Paso 5 — Chequeo.** En $t = 1$ la triangular está en su máximo, $\frac{1}{2}$. Ahí $\sin(k\pi/2) = 1, -1, 1, \ldots$ para $k = 1, 3, 5, \ldots$, que se cancela con los signos alternados de la serie:

$$x_1(1) = \frac{4}{\pi^2}\left(1 + \frac{1}{9} + \frac{1}{25} + \cdots\right) = \frac{4}{\pi^2}\cdot\frac{\pi^2}{8} = \frac{1}{2} \;✔$$

(La suma de $1/k^2$ sobre los impares es $\pi^2/8$.)

## 7. Ejemplo extra — Linealidad y desplazamiento juntos

> Obtener los coeficientes de la **cuadrada impar** del punto 5 (Ejemplo 3: vale $1$ en $0 < t < T/2$ y $-1$ en $T/2 < t < T$), con $T = 4$, **sin integrar**.

**Paso 1 — Reconocer la señal.** Es $2\,x_1(t) - 1$, donde $x_1$ es el pulso de 0 a 2: justo la señal del Ejemplo 7.8. Donde $x_1 = 1$ da $2 - 1 = 1$, y donde $x_1 = 0$ da $-1$. ✔

**Paso 2 — Linealidad.**

- $a_0 = 2\cdot\frac{1}{2} - 1 = 0$
- $a_k = 2\,b_k = \dfrac{2\sin(k\pi/2)}{k\pi}\, e^{-jk\pi/2}$ para $k \neq 0$

**Paso 3 — Comparar con el punto 5.** Con $k = 1$: $e^{-j\pi/2} = -j$, así que $a_1 = \frac{2}{\pi}(-j) = -j\frac{2}{\pi}$. Con $k = 3$: $\sin(3\pi/2) = -1$ y $e^{-j3\pi/2} = j$, así que $a_3 = \frac{2(-1)}{3\pi}\cdot j = -j\frac{2}{3\pi}$.

Es exactamente $a_k = -j\,\frac{2}{k\pi}$ (impares), lo que salió integrando en el punto 5. ✔ Dos propiedades reemplazaron todas las integrales.

## 8. Parseval: un chequeo de potencia

La potencia media de la señal (lado izquierdo) tiene que ser igual a la suma de las potencias de sus armónicas (lado derecho):

$$\frac{1}{T}\int_T \lvert x(t) \rvert^2\, dt = \sum_{k=-\infty}^{\infty} \lvert a_k \rvert^2$$

**Con la cuadrada del 7.6** ($T = 4$, $T_1 = 1$):

- **Izquierda:** $x^2$ vale 1 durante 2 unidades de cada 4, así que da $\frac{2}{4} = \frac{1}{2}$.
- **Derecha:** $a_0^2 = \frac{1}{4}$, más los impares, $2\sum_{k\,\text{impar}} \frac{1}{(k\pi)^2} = \frac{2}{\pi^2}\cdot\frac{\pi^2}{8} = \frac{1}{4}$. En total, $\frac{1}{2}$. ✔

Sirve para responder "¿qué porcentaje de la potencia está en la componente continua?" (acá, la mitad) o "¿en la primera armónica?" ($2 \cdot \frac{1}{\pi^2} \approx 0.203$, es decir, cerca del 41 %).

## 9. Errores típicos

- En el desplazamiento, usar $e^{+jk\omega_0 t_0}$. Para $x(t - t_0)$ (corrida a la **derecha**) el signo es **menos**.
- Creer que correr la señal cambia el módulo del espectro. **Solo cambia la fase.**
- Integrar con la propiedad sin sacar antes la continua. Exige $a_0 = 0$.
- Olvidar que, al sumar una constante, **solo cambia $a_0$**.
- Dibujar el espectro solo para $k \geq 0$ cuando piden el espectro de la serie exponencial: lleva $k$ positivos y negativos.
- Confundir $k$ con la frecuencia en rad/s: el palito $k$ está en $k\omega_0$.

## 10. Ejercicios para practicar

1. Con $x(t) \leftrightarrow a_k$, ¿qué coeficientes tienen: a) $x(t-2)$; b) $x(-t)$; c) $3x(t) + 1$; d) $\dfrac{dx}{dt}$?
2. Usando el Ejemplo 7.6 ($T = 4$, $T_1 = 1$), hallar los coeficientes del pulso que vale 1 entre $t = 1$ y $t = 3$.
3. Verificar Parseval para la cuadrada impar $\pm 1$ del Ejemplo 7 de este archivo.
4. Dibujar el espectro de magnitud y fase, de $k = -3$ a $3$, del pulso del punto 5 (Ejemplo 2): $a_0 = \frac{1}{4}$ y $a_k = \frac{\sin(k\pi/4)}{k\pi}e^{-jk\pi/4}$.
5. ¿Qué señal sale si se **deriva** la triangular del Ejemplo 7.9? Comprobalo con la propiedad de diferenciación.

## 11. Respuestas

1. a) $a_k\,e^{-jk\omega_0 \cdot 2}$. b) $a_{-k}$. c) $3a_k$ para $k \neq 0$, y $3a_0 + 1$ para $k = 0$. d) $jk\omega_0\, a_k$ (y la continua desaparece: $0 \cdot a_0 = 0$).
2. Es la cuadrada centrada corrida $t_0 = 2$. Con $\omega_0 = \pi/2$, $e^{-jk\pi} = (-1)^k$, así que $a_k = (-1)^k\,\frac{\sin(k\pi/2)}{k\pi}$ y $a_0 = \frac{1}{2}$. Como solo sobreviven los impares, y para ellos $(-1)^k = -1$, **todos los $a_k$ cambian de signo**: $a_{\pm 1} = -\frac{1}{\pi}$, $a_{\pm 3} = \frac{1}{3\pi}$. Tiene sentido: el pulso corrido medio período es "el negativo" del original, más una constante.
3. Izquierda: $x^2 = 1$ siempre, así que la potencia es 1. Derecha: $\lvert a_k \rvert^2 = \frac{4}{(k\pi)^2}$ para los impares, y sumando $k$ y $-k$: $2\cdot\frac{4}{\pi^2}\cdot\frac{\pi^2}{8} = 1$. ✔
4. Magnitudes: $\lvert a_0 \rvert = 0.25$; $\lvert a_{\pm1} \rvert = \frac{\sqrt{2}}{2\pi} \approx 0.225$; $\lvert a_{\pm2} \rvert = \frac{1}{2\pi} \approx 0.159$; $\lvert a_{\pm3} \rvert = \frac{\sqrt{2}}{6\pi} \approx 0.075$. Fases: $0$; $\mp\frac{\pi}{4}$; $\mp\frac{\pi}{2}$; $\mp\frac{3\pi}{4}$. La magnitud es simétrica y la fase antisimétrica, como corresponde a una señal real.
5. La derivada de la triangular es la cuadrada sin continua, $\tilde{x}(t) = x(t) - \frac{1}{2}$. Con la propiedad: $jk\omega_0\, b_k = jk\frac{\pi}{2}\cdot\frac{2\sin(k\pi/2)}{j(k\pi)^2} = \frac{\sin(k\pi/2)}{k\pi} = \tilde{a}_k$. ✔ Es el camino del Ejemplo 7.9 al revés.

## Lo que sigue

**Punto 7: Chapra 9.3 y 9.4** (dificultades de los métodos de eliminación, pivoteo y escalamiento). Cambia la mitad y cambia el tipo de examen: es **teoría**, así que el archivo va a dejar las respuestas redactadas para escribir en la hoja.
