# Punto 5 — Serie de Fourier: las tres formas

[TOC]

> **Cubre:** sección 7.3 del libro (pp. 266–269), con las **Ecs. (7.11) y (7.16)** que el
> profe marcó por nombre. Es el tema más seguro del parcial.
> **Complemento obligatorio:** `ejemplo-7-6-explicado.md`, que resuelve el ejemplo de la
> señal cuadrada paso a paso.

## Si tenés veinte minutos, leé solo esto

Una señal periódica se escribe de **tres formas equivalentes**. Son la misma serie con
distinto maquillaje.

$$\textbf{Exponencial:}\quad x(t) = \sum_{k=-\infty}^{\infty} a_k e^{jk\omega_0 t}
\qquad a_k = \frac{1}{T}\int_0^T x(t)e^{-jk\omega_0 t}\,dt$$

$$\textbf{Cosenoidal (7.11):}\quad x(t) = a_0 + 2\sum_{k=1}^{\infty} A_k\cos(k\omega_0 t + \phi_k)
\qquad a_k = A_k e^{j\phi_k}$$

$$\textbf{Trigonométrica (7.16):}\quad x(t) = \frac{b_0}{2} + \sum_{k=1}^{\infty} b_k\cos(k\omega_0 t) + \sum_{k=1}^{\infty} c_k\sin(k\omega_0 t)$$

$$b_k = \frac{2}{T}\int_0^T x(t)\cos(k\omega_0 t)\,dt \qquad c_k = \frac{2}{T}\int_0^T x(t)\sin(k\omega_0 t)\,dt$$

Y tres cosas que ahorran la mitad de las cuentas:

1. $a_0 = \dfrac{1}{T}\displaystyle\int_0^T x(t)\,dt$ es **el valor promedio**: sale mirando
   el dibujo, sin integrar.
2. Si $x(t)$ es **real y par** → los $a_k$ salen **reales** y todos los $c_k = 0$.
   Si es **real e impar** → los $a_k$ salen **imaginarios puros** y todos los $b_k = 0$.
3. $\omega_0 = \dfrac{2\pi}{T}$. Siempre.

## Por qué existen tres formas

La exponencial es la que se calcula más fácil (una sola integral, una sola fórmula). Pero
una señal real escrita con exponenciales complejas es incómoda de interpretar: aparecen
frecuencias negativas y coeficientes complejos.

Las otras dos son **la misma señal escrita con funciones reales**. La cosenoidal muestra
directo la **amplitud y la fase** de cada armónica; la trigonométrica separa en senos y
cosenos.

| Forma | Cuándo conviene | Qué muestra bien |
|---|---|---|
| **Exponencial** | para **calcular** | una sola integral, y el espectro $\lvert a_k\rvert$ |
| **Cosenoidal (7.11)** | para **interpretar** | amplitud y fase de cada armónica |
| **Trigonométrica (7.16)** | para señales con simetría | separa la parte par de la impar |

## Forma 1: exponencial

### La ecuación de síntesis (7.4)

$$x(t) = \sum_{k=-\infty}^{\infty} a_k e^{jk\omega_0 t} = \sum_{k=-\infty}^{\infty} a_k e^{jk(2\pi/T)t}$$

Dice que cualquier señal periódica es una **suma de exponenciales complejas armónicamente
relacionadas**: todas las frecuencias son múltiplos enteros de $\omega_0$.

### La ecuación de análisis (7.9)

$$a_k = \frac{1}{T}\int_0^T x(t)\,e^{-jk\omega_0 t}\,dt$$

**De dónde sale**, porque a veces lo preguntan: se multiplican los dos lados de la
síntesis por $e^{-jm\omega_0 t}$ y se integra en un período. La clave es la Ec. (7.8):

$$\int_0^T e^{j\omega_0 t(k-m)}\,dt = \begin{cases} T & k = m \\ 0 & k \neq m \end{cases}$$

Es la **ortogonalidad** de las exponenciales: toda la sumatoria se borra salvo un término,
el que tiene $k=m$, y queda $a_m T$. Despejando sale la Ec. (7.9). Es el mismo truco que
en álgebra lineal se usa para sacar la componente de un vector sobre una base ortogonal.

### El caso $k=0$

$$a_0 = \frac{1}{T}\int_0^T x(t)\,dt$$

**Es el valor promedio de la señal**, también llamado componente de directa. En casi todos
los ejercicios sale mirando el gráfico: área bajo la curva en un período, dividido el
período. **No lo integres si podés contarlo.**

### Las componentes armónicas

Desarrollando la síntesis y agrupando por frecuencia:

| Términos | Qué son |
|---|---|
| $a_0$ | componente de directa |
| $a_{-1}e^{-j\omega_0 t} + a_1 e^{j\omega_0 t}$ | primera armónica, a $\omega_0$ |
| $a_{-2}e^{-j2\omega_0 t} + a_2 e^{j2\omega_0 t}$ | segunda armónica, a $2\omega_0$ |
| $a_{-k}e^{-jk\omega_0 t} + a_k e^{jk\omega_0 t}$ | $k$-ésima armónica, a $k\omega_0$ |

Cada armónica real necesita **dos** términos exponenciales, el de $k$ y el de $-k$. Por
eso el 2 de la Ec. (7.11): al juntar el par en un coseno, las dos mitades se suman.

## Forma 2: cosenoidal — la Ec. (7.11)

Si $x(t)$ es real se cumple $a_{-k} = a_k^{*}$, y el par de términos de cada armónica se
junta en un coseno. Escribiendo $a_k = A_k e^{j\phi_k}$:

$$\boxed{\;x(t) = a_0 + 2\sum_{k=1}^{\infty} A_k \cos(k\omega_0 t + \phi_k)\;} \qquad \text{Ec. (7.11)}$$

- $A_k = \lvert a_k\rvert$ es la **amplitud** de la armónica $k$.
- $\phi_k = \angle a_k$ es su **fase**.
- El **2** sale de juntar los términos $k$ y $-k$.

> **El atajo que vale en el parcial.** Si los $a_k$ salen **reales** (señal par), la fase
> es $0$ cuando $a_k > 0$ y $\pi$ cuando $a_k < 0$. Como $\cos(\theta + \pi) = -\cos\theta$,
> podés escribir directo
> $$x(t) = a_0 + 2\sum_{k=1}^{\infty} a_k \cos(k\omega_0 t)$$
> con el signo de $a_k$ adentro, sin hablar de fases. Es lo que hace el libro en el
> inciso (c) del Ejemplo 7.6.

## Forma 3: trigonométrica — la Ec. (7.16)

$$\boxed{\;x(t) = \frac{b_0}{2} + \sum_{k=1}^{\infty} b_k\cos(k\omega_0 t) + \sum_{k=1}^{\infty} c_k\sin(k\omega_0 t)\;} \qquad \text{Ec. (7.16)}$$

con los coeficientes de la **Ec. (7.14)**:

$$b_k = \frac{2}{T}\int_0^T x(t)\cos(k\omega_0 t)\,dt \qquad\qquad c_k = \frac{2}{T}\int_0^T x(t)\sin(k\omega_0 t)\,dt$$

Esta es la serie de Fourier **generalizada** o trigonométrica. El libro aclara que para
análisis de sistemas se prefiere la exponencial, pero esta es la que aparece en casi
cualquier otro texto.

> ### ⚠️ El problema de signo del libro, resuelto
>
> En la p. 269 el libro llega a la Ec. (7.16) por dos caminos que **no dan el mismo signo
> de $c_k$**, y en el medio se le pierde un menos. Esto es lo que hay que saber:
>
> **El menos perdido.** De $a_k = \frac{1}{T}\int x\,e^{-jk\omega_0 t}dt$, separando Euler:
> $$\mathrm{Re}\{a_k\} = \frac{1}{T}\int_0^T x\cos(k\omega_0 t)dt \qquad
> \mathrm{Im}\{a_k\} = -\frac{1}{T}\int_0^T x\sin(k\omega_0 t)dt$$
> El libro imprime la segunda **sin el signo menos**. Ese menos sale del
> $e^{-jk\omega_0 t}$ y no puede faltar.
>
> **Las dos convenciones.** Por eso quedan dos definiciones de $c_k$ con signo opuesto:
>
> | Camino | $c_k$ | Cómo entra en la serie |
> |---|---|---|
> | Vía la fase (Ecs. 7.12–7.13) | $c_k = 2\,\mathrm{Im}\{a_k\}$ | $\sum[b_k\cos - c_k\sin]$ **restando** |
> | Vía las integrales (Ec. 7.14) | $c_k = \frac{2}{T}\int x\sin$ | $\sum[b_k\cos + c_k\sin]$ **sumando** |
>
> **Las dos son correctas por separado**, porque cada una compensa el signo donde
> corresponde. Lo que no se puede es mezclarlas.
>
> ### Qué usar mañana
>
> **Usá la Ec. (7.16) con el `+` junto con la Ec. (7.14).** Esa pareja es la serie
> trigonométrica clásica, la que está en todos los libros, y es la que el propio libro
> imprime como resultado final. Ignorá el renglón intermedio donde aparece el menos.

### La verificación que lo confirma

Tomemos la señal más simple posible, $x(t) = \sin(\omega_0 t)$, y veamos que la pareja
7.16 + 7.14 la reconstruye bien.

$$c_1 = \frac{2}{T}\int_0^T \sin(\omega_0 t)\sin(\omega_0 t)\,dt = \frac{2}{T}\cdot\frac{T}{2} = 1$$

y $b_k = 0$ para todo $k$ (la integral de seno por coseno en un período da cero). Entonces
la Ec. (7.16) da

$$x(t) = 0 + 0 + 1\cdot\sin(\omega_0 t) = \sin(\omega_0 t) \quad ✓$$

Si en cambio usaras la definición del libro para $\mathrm{Im}\{a_k\}$ (la que perdió el
menos) junto con la serie restando, te daría $-\sin(\omega_0 t)$: **la señal invertida**.
Por eso importa.

## Los puentes entre las tres formas — Ec. (7.15)

$$b_k = 2\,\mathrm{Re}\{a_k\} \qquad\qquad c_k = -2\,\mathrm{Im}\{a_k\}$$

$$a_k = \tfrac{1}{2}\left(b_k - jc_k\right) \qquad\qquad a_{-k} = \tfrac{1}{2}\left(b_k + jc_k\right)$$

$$A_k = \lvert a_k\rvert = \tfrac{1}{2}\sqrt{b_k^2 + c_k^2} \qquad\qquad \phi_k = \angle a_k$$

> El signo menos en $c_k = -2\,\mathrm{Im}\{a_k\}$ es el que el libro pierde. Con él, los
> puentes son consistentes con la Ec. (7.14) y con la Ec. (7.16) sumando.

Y el valor medio aparece distinto en cada forma, cuidado:

| Forma | El término constante |
|---|---|
| Exponencial y cosenoidal | $a_0$ |
| Trigonométrica | $\dfrac{b_0}{2}$ |

Son lo mismo, porque $b_0 = 2a_0$. **Si mezclás las dos notaciones, el valor medio te queda
al doble o a la mitad.** Es el error más común al pasar de una forma a otra.

## Simetrías: la Tabla 7.1 en tres renglones

Esto ahorra integrales enteras. Mirá la señal antes de calcular nada.

| Si $x(t)$ es… | Entonces los $a_k$ son… | Y además |
|---|---|---|
| **real** | $a_{-k} = a_k^{*}$ | $\lvert a_k\rvert$ par, $\angle a_k$ impar |
| **real y par** | **reales y pares** | todos los $c_k = 0$ |
| **real e impar** | **imaginarios puros e impares** | todos los $b_k = 0$ |

> **Usalo como control de errores.** Si la señal es par y te queda una $j$ en el
> resultado, hay un error de cuenta. Si es impar y te quedan cosenos, también. Es gratis y
> se chequea en dos segundos.

## Condiciones de Dirichlet

Son las condiciones que garantizan que la serie converge (p. 269). Si las piden, son tres:

1. En cualquier período, $x(t)$ debe ser **absolutamente integrable**.
2. Debe tener un **número finito de máximos y mínimos** en un intervalo finito.
3. Debe tener un **número finito de discontinuidades** en un intervalo finito.

El libro agrega que todas las señales que trata **las cumplen**, así que en la práctica no
es un filtro: es una pregunta teórica.

## Ejemplo resuelto: onda cuadrada impar

El Ejemplo 7.6 del libro es una señal **par**. Este es el caso complementario, **impar**,
que es donde el signo de $c_k$ realmente importa.

**Enunciado.** Señal cuadrada de período $T$:

$$x(t) = \begin{cases} +1 & 0 < t < T/2 \\ -1 & T/2 < t < T \end{cases}$$

**Paso 1 — mirar la señal antes de integrar.**

El promedio es cero (igual área arriba que abajo), así que $a_0 = 0$ y $b_0 = 0$. La señal
es **impar**, así que todos los $b_k = 0$ y solo hay que calcular los $c_k$. **Ya nos
ahorramos la mitad del trabajo.**

**Paso 2 — calcular $c_k$ con la Ec. (7.14).** Se parte en los dos tramos:

$$c_k = \frac{2}{T}\left[\int_0^{T/2} \sin(k\omega_0 t)\,dt - \int_{T/2}^{T} \sin(k\omega_0 t)\,dt\right]$$

La primitiva del seno es menos coseno:

$$\int_0^{T/2}\sin(k\omega_0 t)\,dt = \left[\frac{-\cos(k\omega_0 t)}{k\omega_0}\right]_0^{T/2} = \frac{1 - \cos(k\pi)}{k\omega_0}$$

usando que $k\omega_0\frac{T}{2} = k\frac{2\pi}{T}\frac{T}{2} = k\pi$. Y del mismo modo:

$$\int_{T/2}^{T}\sin(k\omega_0 t)\,dt = \frac{\cos(k\pi) - \cos(2k\pi)}{k\omega_0} = \frac{\cos(k\pi) - 1}{k\omega_0}$$

**Paso 3 — juntar.** Restando, los dos términos se refuerzan:

$$c_k = \frac{2}{T}\cdot\frac{2\left[1 - \cos(k\pi)\right]}{k\omega_0} = \frac{4\left[1-(-1)^k\right]}{T k \omega_0} = \frac{4\left[1-(-1)^k\right]}{2\pi k} = \frac{2\left[1-(-1)^k\right]}{\pi k}$$

usando $\cos(k\pi) = (-1)^k$ y $T\omega_0 = 2\pi$.

**Paso 4 — separar pares de impares.**

$$c_k = \begin{cases} \dfrac{4}{\pi k} & k \text{ impar} \\[2mm] 0 & k \text{ par} \end{cases}$$

**Paso 5 — escribir la serie con la Ec. (7.16).**

$$x(t) = \frac{4}{\pi}\left[\sin(\omega_0 t) + \frac{1}{3}\sin(3\omega_0 t) + \frac{1}{5}\sin(5\omega_0 t) + \frac{1}{7}\sin(7\omega_0 t) + \cdots\right]$$

**Paso 6 — pasar a exponencial, si lo piden.** Con la Ec. (7.15), y como $b_k = 0$:

$$a_k = \tfrac{1}{2}(b_k - jc_k) = -\,\frac{j\,2}{\pi k} \quad (k \text{ impar})$$

**Imaginario puro**, como anticipaba la tabla de simetrías para una señal real e impar. ✓

```grafico
tipo: barras
titulo: Amplitud de las armonicas, onda cuadrada impar
unidad: ck

k, ck
1, 1.2732
2, 0
3, 0.4244
4, 0
5, 0.2546
6, 0
7, 0.1819
9, 0.1415
```

**Paso 7 — el chequeo.** En $t = T/4$ la señal vale $+1$. Ahí $\omega_0 t = \pi/2$, y los
senos valen $1, -1, 1, -1, \ldots$:

$$x(T/4) = \frac{4}{\pi}\left[1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots\right] = \frac{4}{\pi}\cdot\frac{\pi}{4} = 1 \quad ✓$$

El corchete es la **serie de Leibniz**, que suma $\pi/4$. Cierra.

> **Comparación que conviene tener en la cabeza.** La cuadrada **par** del Ejemplo 7.6 da
> solo **cosenos** con coeficientes reales; la cuadrada **impar** de acá da solo **senos**
> con coeficientes imaginarios. Es la misma forma de onda corrida en el tiempo: **la
> simetría no cambia el espectro de magnitud, cambia la fase.**

## Errores típicos

- **Mezclar $a_0$ con $b_0/2$.** Son el mismo número escrito distinto ($b_0 = 2a_0$), pero
  si ponés $b_0$ donde va $a_0$ el valor medio te queda al doble.
- **Olvidar el 2 de la Ec. (7.11).** Viene de juntar los términos $k$ y $-k$; sin él, todas
  las amplitudes salen a la mitad.
- **Integrar para sacar $a_0$** cuando el promedio se ve en el dibujo.
- **No usar las simetrías** y hacer el doble de integrales.
- **Confundir $\omega_0$ con $T$**: $\omega_0 = 2\pi/T$, no $1/T$ ni $2\pi T$.
- **El signo de $c_k$** (ver el recuadro de arriba): Ec. 7.16 con `+` va con Ec. 7.14.
- Evaluar $\cos(k\pi)$ como $1$ siempre: es $(-1)^k$.
- **Dejar la serie sin verificar.** Evaluar en un punto conocido cuesta dos renglones.

## La receta para el parcial

```mermaid
flowchart TD
    A["Senal periodica"] --> B["Calcular w0 = 2pi/T"]
    B --> C["a0 = valor promedio, mirando el dibujo"]
    C --> D{"Tiene simetria?"}
    D -->|Par| E["ak reales, ck = 0: solo cosenos"]
    D -->|Impar| F["ak imaginarios, bk = 0: solo senos"]
    D -->|Ninguna| G["Calcular todo con la Ec. 7.9"]
    E --> H["Integrar un solo tipo de coeficiente"]
    F --> H
    G --> H
    H --> I["Separar k par de k impar si aparece cos(k pi)"]
    I --> J["Escribir con 7.11 o 7.16 segun pidan"]
    J --> K["Verificar evaluando en un punto conocido"]
```

1. **$\omega_0 = 2\pi/T$.**
2. **$a_0$ a ojo**, del dibujo.
3. **Mirar la simetría** y tachar la mitad de las integrales.
4. **Integrar** lo que queda, con la Ec. (7.9) o la (7.14).
5. **Separar pares de impares** si aparece $(-1)^k$.
6. **Escribir** en la forma que pidan: 7.11 si quieren cosenos con fase, 7.16 si quieren
   senos y cosenos.
7. **Verificar** evaluando en un punto donde se conozca el valor.

## Lo que hay que llevarse

- Las **tres formas son la misma serie**; se pasa de una a otra con la Ec. (7.15).
- **La Ec. (7.11)** lleva un **2** y usa amplitud y fase.
- **La Ec. (7.16)** lleva **$b_0/2$** como valor medio y va con los coeficientes de la
  Ec. (7.14), sumando.
- **Las simetrías** son la herramienta que más tiempo ahorra, y el mejor control de
  errores.
- **Siempre verificar** evaluando en un punto.
