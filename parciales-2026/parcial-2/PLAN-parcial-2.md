# Plan de estudio — Parcial 2

[TOC]

> **Archivo histórico (8/12/2026).** Este plan registra cómo se fue armando el material y
> qué se encontró en cada sesión; la bitácora del final sigue valiendo. Pero los archivos
> que nombra, los de `teoria/` y los de `chapra-parte3/`, **ya no se usan**: están en
> `obsoletos/`. El material de estudio es únicamente el de `resumenes-hablados/`, que tiene
> los mismos nombres. No se actualizan las rutas de más abajo a propósito, para no
> falsear lo que pasó en cada fecha.

## El dato duro

> **Actualización 4/12:** el alumno no se presentó al Parcial 2 del 25/11. El objetivo
> ahora es el **recuperatorio: miércoles 9 de diciembre de 2026, 17:00**, con el mismo
> alcance escrito (ojo: el P2 real metió EDO numéricas, fuera de ese alcance; ver bitácora del 29/11). Si lo aprueba, puede recuperar el P1. El plan comprimido de 5 días está en
> "Calendario del recuperatorio", más abajo.

**Parcial 2: miércoles 25 de noviembre de 2026, 17:00.**

Desde hoy (5/11) quedan **20 días**. El alcance sale de la foto
`temas-parcial-2.jpeg`, transcripta tal cual:

> Parcial 2 — 25/11 — 17:00
> Cap. 5 (todo) ⎫
> Cap. 7 (1 a 4) ⎬ **Práctica**
> Cap. 9 (1, 2, 3, 4, 6, 7) — Chapra Canale **(teoría)**

Tres cosas que esa foto define y conviene no perder de vista:

1. **Los capítulos 5 y 7 son de Mata Hernández** (el libro de Señales) y entran como
   **práctica**: hay que resolver ejercicios.
2. **El capítulo 9 es de Chapra** y entra como **teoría**: preguntas conceptuales, no
   necesariamente una eliminación de Gauss completa a mano.
3. El parcial es **mixto**. Es el primero de la materia que cruza las dos mitades.

## Alcance exacto, sección por sección

### Mitad 1 — Señales (práctica)

**Capítulo 5 — Representación de Sistemas en Tiempo Discreto** (pp. 170–215). Entra
**todo**:

| Sección | Título | Pág. libro |
|---|---|---|
| 5.1 | Introducción | 171 |
| 5.2 | Ecuaciones en diferencias | 172 |
| 5.3 | La función unitaria y la secuencia unitaria | 176 |
| 5.4 | La respuesta al impulso o función unitaria (incluye la **suma de convolución**) | 180 |
| 5.5 | Ecuaciones en diferencias lineales con coeficientes constantes | 198 aprox. |
| 5.6 | Estabilidad | 210 aprox. |

El índice del libro solo lista hasta 5.4, pero el cuerpo del capítulo tiene **seis**
secciones. La 5.5 y la 5.6 existen y entran, porque la consigna dice "todo".

**Capítulo 7 — La Serie y la Transformada de Fourier en Tiempo Continuo**, **solo
secciones 1 a 4** (pp. 256–283):

| Sección | Título | Pág. libro | ¿Entra? |
|---|---|---|---|
| 7.1 | Introducción | 257 | ✅ |
| 7.2 | Función propia del sistema | 259 | ✅ |
| 7.3 | Serie de Fourier de señales periódicas continuas | 266 | ✅ |
| 7.4 | Propiedades de la Serie de Fourier | 270 | ✅ |
| 7.5 | Transformada de Fourier | 284 | ❌ |
| 7.6 | Propiedades de la Transformada de Fourier | 287 | ❌ |
| 7.7 | Transformada de Fourier aplicada a sistemas LIT | 300 | ❌ |

> **La transformada de Fourier queda afuera. Solo entra la serie.** Es un corte limpio:
> todo lo de 7.1 a 7.4 es señal **periódica** y espectro **discreto**.

**Nota sobre el capítulo 6 (transformada Z): no está en la lista.** Y el 8, 9 y 10
tampoco. Es un alcance más chico de lo que preveía el `CLAUDE.md` de la carpeta.

### Mitad 2 — Chapra (teoría)

**Capítulo 9 — Eliminación de Gauss**, secciones **1, 2, 3, 4, 6 y 7**:

| Sección | Título | Pág. libro | ¿Entra? |
|---|---|---|---|
| 9.1 | Solución de sistemas pequeños de ecuaciones | 247 | ✅ |
| 9.2 | Eliminación de Gauss simple | 254 | ✅ |
| 9.3 | Dificultades en los métodos de eliminación | 261 | ✅ |
| 9.4 | Técnicas para mejorar las soluciones | 267 | ✅ |
| 9.5 | Sistemas complejos | 275 | ❌ |
| 9.6 | Sistemas de ecuaciones no lineales | 275 | ✅ |
| 9.7 | Gauss-Jordan | 277 | ✅ |

Suma la página impresa + 24 para ubicarlas en el PDF.

> **Los capítulos 10, 11 y 12 de Chapra NO entran.** Quedan afuera LU, la matriz inversa,
> el número de condición, Thomas, Cholesky, Gauss-Seidel y los casos de ingeniería. Eso
> deja la mitad del `chapra-parte3/PLAN.md` fuera de este parcial — no está perdido, pero
> no es prioridad hasta el final.

## Lo que ya tenemos hecho

No se arranca de cero. El material existente cubre buena parte del lado de Chapra:

| Archivo | Qué cubre del alcance |
|---|---|
| `chapra-parte3/00-contexto-parte3.md` | marco general, álgebra matricial, objetivos PT3.1 |
| `chapra-parte3/01-eliminacion-de-gauss.md` | **9.1, 9.2** completas y el pivoteo de 9.4 |
| `chapra-parte3/02-metodos-de-eliminacion.md` | gráfico y Cramer (9.1), **9.7 Gauss-Jordan** |

Falta, del lado de Chapra: **9.3 entera**, **9.4 completa** (escalamiento, pivoteo
completo) y **9.6** (que no estaba en ningún punto del plan viejo).

### El material de `Parcial/` vuelve a servir, y mucho

Esto es importante. Los parciales de 2025 en `Parcial/` incluían **serie exponencial de
Fourier** y **convolución discreta con deltas** — justo los dos temas centrales de este
parcial. Hasta ahora estaban marcados como "quedaron sin usar"; **ahora son el molde más
parecido que hay** a lo que viene.

Dos avisos al usarlos:

- `Parcial/ejercicio4-rec2.jpg` **está mal resuelto** (convolución discreta: arranca la
  sumatoria en `m=0` y descarta los índices negativos). La resolución correcta está
  anotada en el `CLAUDE.md` de la carpeta. Es un buen ejercicio para rehacer bien.
- En `Parcial/Parciales-resueltos.docx`, el ej. 3 dice `x(t)=e^{j3t}` donde el original
  dice `e^{j\sqrt{3}t}`.

## Los 10 puntos del plan

Un punto por sesión. Cada uno deja un `.md` en esta carpeta (o en `chapra-parte3/` si es
de Chapra).

### Estado

- [x] **1.** Ecuaciones en diferencias y secuencias (5.1–5.3) → `teoria/01-ecuaciones-en-diferencias.md` (24/11)
- [x] **2.** Respuesta al impulso y suma de convolución (5.4) → `teoria/02-convolucion-discreta.md` (24/11), incluye `ejercicio4-rec2.jpg` rehecho
- [x] **3.** Entrada cero, estado cero y estabilidad en TD (5.5–5.6) → `teoria/03-respuestas-tiempo-discreto.md` (24/11)
- [x] **4.** Función propia y valor propio (7.1–7.2) → `teoria/04-funcion-propia.md` (24/11)
- [x] **5.** Serie de Fourier: las tres formas (7.3, con 7.11 y 7.16) → `teoria/05-serie-de-fourier.md` (24/11)
- [x] **6.** Propiedades de la serie y espectros (7.4) → `teoria/06-propiedades-serie-fourier.md` (4/12)
- [x] **7.** Chapra 9.3 y 9.4: dificultades, pivoteo, escalamiento → `chapra-parte3/03-dificultades-y-condicion.md` (4/12)
- [x] **8.** Chapra 9.6 y 9.7 + repaso de 9.1–9.2 → `chapra-parte3/04-no-lineales-y-jordan.md` (4/12)
- [x] **9.** El resumen único: hoja de fórmulas del Parcial 2 → `teoria/RESUMEN-parcial-2.md` (4/12)
- [x] **10.** Simulacros con resolución → `simulacros/simulacro-1` a `-3` (24/11), `-4` a `-6` con el molde real de cuatro ejercicios (29/11) y `-7` (4/12), cada uno con su `-resuelto.md`

---

### 1. Ecuaciones en diferencias y secuencias

**Libro:** 5.1–5.3 (pp. 171–179) · **Deja:** `teoria/01-ecuaciones-en-diferencias.md`

- Qué es una ecuación en diferencias y cómo se lee el orden.
- El salto de notación: `t → n`, `y(t) → y[n]`, `δ(t) → δ[n]`, `u(t) → u[n]`.
- La delta de Kronecker `δ[n]` y por qué **sí** vale 1 en `n=0` (a diferencia de `δ(t)`,
  que es una distribución y no tiene valor puntual). Esta diferencia es pregunta de
  examen.
- Escribir secuencias en términos de `u[n]` y en términos de deltas desplazadas.
- Resolución **recursiva** (iterativa) de una ecuación en diferencias: calcular
  `y[0], y[1], y[2]…` a mano. Es el método más rápido y el que más cae.

**Por qué va primero:** sin la notación discreta instalada, todo el capítulo 5 cuesta el
doble.

**Pedilo así:** *"Punto 1 del plan del Parcial 2: ecuaciones en diferencias."*

### 2. Respuesta al impulso y suma de convolución

**Libro:** 5.4 (pp. 180–197) · **Deja:** `teoria/02-convolucion-discreta.md`

- `h[n]` como respuesta a `δ[n]` con el sistema en reposo.
- La **suma de convolución** (Ec. 5.19):

  $$y_{zs}[n] = \sum_{m=-\infty}^{\infty} x[m]\,h[n-m]$$

- **Los límites de la sumatoria**: de dónde salen y por qué no siempre van de `0` a `n`.
  Acá es donde falla la hoja `ejercicio4-rec2.jpg`.
- Los tres métodos: sustitución directa, **tabla de productos** y **convolución gráfica**
  (reflejar, desplazar, multiplicar, sumar). Ejemplos 5.4 y 5.5 del libro.
- Convolución con señales expresadas como suma de deltas: el atajo
  $x[n] * \delta[n-k] = x[n-k]$.
- Rehacer bien `Parcial/ejercicio4-rec2.jpg`.

**Por qué es el punto más pesado del capítulo 5:** es el análogo discreto de la
convolución gráfica que ya cayó en el Parcial 1, así que la cátedra ya mostró que le
gusta.

**Pedilo así:** *"Punto 2 del plan del Parcial 2: convolución discreta."*

### 3. Entrada cero, estado cero y estabilidad en TD

**Libro:** 5.5–5.6 (pp. 198–214) · **Deja:** `teoria/03-respuestas-tiempo-discreto.md`

- La ecuación característica en TD: se supone $y_{zi}[n] = z^n$ y queda un polinomio en
  `z`. **Ojo: la variable del libro es `z`, no `r` ni `s`** (verificado en las Ecs. 5.28–5.30 y en los Ejemplos 5.9 y 5.13). El `s` era de tiempo continuo.
- $y_{zi}[n]$, $y_{zs}[n]$ y total, con el mismo corte conceptual del capítulo 3 pero en
  discreto.
- Raíces repetidas y raíces complejas: qué forma toma la solución.
- **Estabilidad en TD (5.6):** el criterio es $|z_i| < 1$ (dentro del círculo unitario),
  **no** `Re < 0`. Confundirlos es el error clásico.
- Tabla comparativa TC ↔ TD de una página: es media respuesta conceptual del parcial.

**Pedilo así:** *"Punto 3 del plan del Parcial 2: respuestas y estabilidad en discreto."*

### 4. Función propia y valor propio

**Libro:** 7.1–7.2 (pp. 257–265) · **Deja:** `teoria/04-funcion-propia.md`

- Por qué $e^{j\omega_0 t}$ es **función propia** de todo sistema LIT: entra una
  exponencial compleja y sale la misma exponencial multiplicada por un número.
- El **valor propio** es $H(s)|_{s=j\omega_0}$ — la función de transferencia de Laplace
  (que ya sabés del Parcial 1) evaluada en la frecuencia de la entrada. Ec. (7.3) y (7.5).
- Cómo se obtiene: por Laplace, o metiendo $e^{st}$ y sus derivadas directo en la ecuación
  diferencial.
- Magnitud y fase: $|H(j\omega_0)|$ escala la amplitud, $\angle H(j\omega_0)$ corre la
  fase. Ejemplos 7.1 y 7.2.

**Por qué este punto es el puente:** conecta Laplace (Parcial 1, ya aprobado) con Fourier.
Es el ejercicio más barato de todo el parcial si se entiende bien, y es exactamente el
tipo `|H|=2, ∠=−π/3` del ej. 3 de los parciales viejos.

**Pedilo así:** *"Punto 4 del plan del Parcial 2: función propia y valor propio."*

### 5. Serie de Fourier: las tres formas — sesión doble

**Libro:** 7.3 (pp. 266–269) · **Deja:** `teoria/05-serie-de-fourier.md`

**Este es el punto central del parcial.** El profe marcó dos ecuaciones por nombre, y las
dos están acá.

Las tres formas de escribir la misma serie:

**(a) Exponencial** — Ecs. (7.4) y (7.9), el par síntesis/análisis:

$$x(t) = \sum_{k=-\infty}^{\infty} a_k e^{jk\omega_0 t} \qquad
a_k = \frac{1}{T}\int_0^T x(t)\,e^{-jk\omega_0 t}\,dt$$

**(b) Cosenoidal o armónica — Ec. (7.11)**, con $a_k = A_k e^{j\phi_k}$:

$$x(t) = a_0 + 2\sum_{k=1}^{\infty} A_k \cos(k\omega_0 t + \phi_k)$$

**(c) Trigonométrica — Ec. (7.16)**, con los coeficientes de la Ec. (7.14):

$$x(t) = \frac{b_0}{2} + \sum_{k=1}^{\infty} b_k \cos(k\omega_0 t) + \sum_{k=1}^{\infty} c_k \sin(k\omega_0 t)$$

$$b_k = \frac{2}{T}\int_0^T x(t)\cos(k\omega_0 t)\,dt \qquad
c_k = \frac{2}{T}\int_0^T x(t)\sin(k\omega_0 t)\,dt$$

Y los puentes entre las tres, Ec. (7.15): $b_k = 2\,\mathrm{Re}\{a_k\}$,
$c_k = -2\,\mathrm{Im}\{a_k\}$ (con menos: ver abajo), $a_k = \tfrac{1}{2}(b_k - jc_k)$.

Lo que la sesión tiene que dejar resuelto:

- Calcular $a_0$ como **valor promedio** de la señal (sale gratis mirando el gráfico).
- Pasar de una forma a otra en los dos sentidos, que es lo que la Ec. (7.15) permite.
- La **condición $a_{-k} = a_k^*$** y de dónde sale (señal real).
- Casos donde los coeficientes salen reales o imaginarios puros según la señal sea par o
  impar.
- Las **condiciones de Dirichlet** (están en la p. 269, justo después de la 7.16).
- **El Ejemplo 7.6 (p. 271–273): la señal cuadrada.** Es el ejemplo más importante de la
  sección, por tres razones: es el molde de "calculá los $a_k$ de esta señal periódica",
  resuelve el caso $k=0$ aparte (el valor promedio $a_0 = 2T_1/T$), y es **el único lugar
  donde el libro aplica la Ec. (7.11)**. Hacerlo entero, a mano, con los tres incisos.
- Los ejercicios de serie exponencial de los parciales de 2025 en `Parcial/`.

> **El Ejemplo 7.6 ya está resuelto y explicado** en
> `teoria/ejemplo-7-6-explicado.md`: los tres incisos paso a paso, de
> dónde sale el 2 (la identidad de Euler), la errata del renglón de la primitiva
> (le falta la $j$ y le sobra una $T$), la forma con sinc que cubre el caso $k=0$, y el
> chequeo final con la serie de Leibniz. **Leerlo antes de encarar este punto**: adelanta
> buena parte de la sesión.

> **El signo de la Ec. (7.16): resuelto.** Lo que estaba en duda ya está zanjado en
> `teoria/05-serie-de-fourier.md`. En resumen: al libro se le pierde el signo menos en
> `Im{a_k} = −(1/T)∫x sin`, y eso deja dos definiciones de `c_k` con signo opuesto en la
> misma página. **Para el parcial: usar la Ec. (7.16) con el `+` junto con la Ec. (7.14).**
> Esa pareja es la serie trigonométrica clásica y es correcta; está verificada con
> $x(t)=\sin(\omega_0 t)$, que la reconstruye bien. El renglón intermedio con el menos es
> el que hay que ignorar.

**Pedilo así:** *"Punto 5 del plan del Parcial 2: serie de Fourier, las tres formas."*

### 6. Propiedades de la serie y espectros

**Libro:** 7.4 (pp. 270–283) · **Deja:** `teoria/06-propiedades-serie-fourier.md` (hecho el 4/12)

- La tabla de propiedades: linealidad, desplazamiento en el tiempo, inversión,
  escalamiento, conjugación, multiplicación, **Parseval**.
- **El espectro discreto:** gráfica de magnitud $|a_k|$ vs $k$ y de fase $\angle a_k$ vs
  $k$. Qué significa `k` como frecuencia normalizada.
- Cómo las propiedades evitan integrar: si ya tenés los $a_k$ de un pulso, los de un pulso
  desplazado salen multiplicando por una exponencial.
- El ejemplo de la señal triangular (Ec. 7.17) y por qué las armónicas caen como $1/k^2$.

**Pedilo así:** *"Punto 6 del plan del Parcial 2: propiedades de la serie y espectros."*

### 7. Chapra 9.3 y 9.4: dificultades, pivoteo, escalamiento

**Libro:** 9.3 (p. 261) y 9.4 (p. 267) · **Deja:** `chapra-parte3/03-dificultades-y-condicion.md` (hecho el 4/12)

Es el punto 4 del `chapra-parte3/PLAN.md`, que sigue valiendo tal cual:

- División entre cero y cómo el pivoteo la evita.
- **Singular vs mal condicionado:** la diferencia exacta, la imagen gráfica de cada uno y
  la relación con el determinante.
- Errores de redondeo y por qué crecen con el tamaño del sistema.
- **Escalamiento:** para qué sirve y por qué conviene usarlo como criterio de pivoteo y no
  para las cuentas.
- Pivoteo parcial vs completo.

Como el parcial toma Chapra **como teoría**, esta sesión tiene que dejar las explicaciones
redactadas en prosa, listas para escribir en la hoja, no solo las cuentas.

**Pedilo así:** *"Punto 7 del plan del Parcial 2: dificultades de los métodos de
eliminación."*

### 8. Chapra 9.6 y 9.7 + repaso de 9.1–9.2

**Libro:** 9.6 y 9.7 (pp. 275–279) · **Deja:** `chapra-parte3/04-no-lineales-y-jordan.md` (hecho el 4/12)

- **9.6 Sistemas de ecuaciones no lineales:** iteración de punto fijo multidimensional y
  **Newton-Raphson para multiecuaciones** con el **Jacobiano**. Sus dos desventajas, que
  el libro enumera explícitamente.
- **9.7 Gauss-Jordan:** ya está en `chapra-parte3/02-metodos-de-eliminacion.md`; acá solo repasar y
  cerrar la respuesta a "Gauss vs Gauss-Jordan, cuál conviene y por qué".
- Repaso rápido de 9.1 y 9.2 desde `chapra-parte3/01-eliminacion-de-gauss.md`.

> **Alerta de prerrequisito.** La sección 9.6 se apoya en el **método de Newton-Raphson de
> una variable**, que es la Parte 2 de Chapra (cap. 6). Si la cátedra no la dio,
> esta sesión tiene que empezar repasándolo. **Preguntale al profe si Newton-Raphson se da
> por sabido.** Es la incógnita más concreta que queda del alcance.

**Pedilo así:** *"Punto 8 del plan del Parcial 2: sistemas no lineales y Gauss-Jordan."*

### 9. El resumen único: hoja de fórmulas del Parcial 2

**Deja:** `teoria/RESUMEN-parcial-2.md` (hecho el 4/12)

Un solo archivo con **todo** lo del parcial, armado para leer el día antes y para
transcribir a mano si se permite hoja. Estructura propuesta:

1. Tabla de notación TC ↔ TD en una página.
2. Capítulo 5: ecuación característica en `z`, suma de convolución, criterio de
   estabilidad, los tres métodos de convolución.
3. Capítulo 7: las tres formas de la serie (con 7.11 y 7.16 destacadas), el par
   síntesis/análisis, los puentes entre coeficientes, valor propio, Dirichlet.
4. Capítulo 9 de Chapra: las definiciones en prosa, listas para escribir.
5. **Errores típicos** de cada bloque, en una lista corta.
6. Un **diagrama de decisión** para elegir método en cada tipo de ejercicio.

**Pedilo así:** *"Punto 9 del plan del Parcial 2: armá el resumen."*

### 10. Tres simulacros con resolución

> **Hecho el 24/11/2026.** Los tres simulacros están escritos, con resolución paso a paso y verificación en cada ejercicio. Cubren, entre los tres: raíz real simple, raíz doble y par complejo en TD; convolución por deltas, por tabla de productos y con `h[n]` no causal; serie de Fourier de un diente de sierra, de un pulso par y de una señal impar; y valor propio con coseno, con varias armónicas y con seno.

**Deja:** `simulacros/simulacro-1.md` … `simulacros/simulacro-3.md` y sus `-resuelto.md`

Mismo formato que los simulacros del Parcial 1, que funcionaron bien. Estructura de cada
simulacro, calcada de la proporción del alcance:

| Ej. | Tema | De dónde sale |
|---|---|---|
| 1 | Ecuación en diferencias: $y_{zi}$, $y_{zs}$, total | cap. 5.5 |
| 2 | Convolución discreta (gráfica o con deltas) | cap. 5.4 |
| 3 | Serie de Fourier de una señal periódica: $a_k$ y pasarla a la forma 7.11 o 7.16 | cap. 7.3 |
| 4 | Valor propio / respuesta permanente a una exponencial compleja | cap. 7.2 |
| 5 | Preguntas teóricas de Chapra (4 o 5 cortas) | cap. 9 |

Hacer **uno por vez**, con varios días de separación, y corregir antes de pasar al
siguiente. Tres simulacros seguidos en un día no miden nada.

**Pedilo así:** *"Punto 10 del plan del Parcial 2: armá el simulacro 1."*

## El orden y por qué

```mermaid
flowchart TD
    P1["1. Ec. en diferencias"] --> P2["2. Convolucion discreta"]
    P1 --> P3["3. Entrada cero y estabilidad"]
    P2 --> P10["10. Simulacros"]
    P3 --> P10
    P4["4. Funcion propia"] --> P5["5. Serie de Fourier"]
    P5 --> P6["6. Propiedades y espectros"]
    P6 --> P10
    P7["7. Chapra 9.3-9.4"] --> P8["8. Chapra 9.6-9.7"]
    P8 --> P9["9. Resumen"]
    P6 --> P9
    P3 --> P9
    P9 --> P10
```

Los tres bloques —capítulo 5, capítulo 7 y Chapra— son **independientes entre sí**. Se
pueden intercalar como convenga. Lo único rígido es: 1 antes que 2 y 3; 4 antes que 5
antes que 6; el resumen después de los contenidos; los simulacros al final.

## Calendario

> ### 🔴 El calendario original venció
>
> Se armó el 5/11 para veinte días. **El 24/11 el plan arrancó recién por el punto 1**,
> con el parcial al día siguiente. Los diez puntos ya no entran: lo que sigue es el plan
> de las últimas horas, no el original.

### El original (venció, queda como referencia)

| Semana | Días | Puntos | Carga |
|---|---|---|---|
| 1 | 5 al 11/11 | 1, 2, 4 | arranque: cap. 5 base + el puente a Fourier |
| 2 | 12 al 18/11 | 3, 5, 6 | la semana pesada: Fourier entero |
| 3 | 19 al 22/11 | 7, 8, 9 | Chapra y el resumen |
| Final | 23 al 24/11 | 10 | simulacros y repaso del resumen |

### El real: las últimas horas

El parcial es el **25/11 a las 17:00**. Desde la tarde del 24 quedan, con suerte, unas
diez horas útiles. Con eso **no entran diez puntos: entran cuatro o cinco**, y hay que
elegirlos por rendimiento, no por orden.

| Cuándo | Qué | Por qué |
|---|---|---|
| **Tarde del 24** | Punto 1 ✅ · Punto 5 (Fourier) | El 5 es el único tema que el profe nombró por ecuación. Es lo más seguro del parcial. |
| **Noche del 24** | Punto 2 (convolución discreta) | El tema más tomado del cap. 5 y el más parecido a lo que ya cayó. |
| **Mañana del 25** | Punto 3 (entrada cero / estado cero en TD) · Punto 4 (valor propio) | El 3 es el tipo 1 del Parcial 1 traducido; el 4 es media carilla y rinde. |
| **Mediodía del 25** | Leer el resumen y el Ejemplo 7.6 | Repaso, no material nuevo. |

**Lo que se deja afuera conscientemente:** el punto 6 (propiedades de la serie), los
puntos 7 y 8 (Chapra) y el punto 10 (simulacros). Chapra entra como teoría y lo que ya
está en `chapra-parte3/01-eliminacion-de-gauss.md` y `chapra-parte3/02-metodos-de-eliminacion.md` cubre
9.1, 9.2 y 9.7 — leerlos es más barato que estudiar 9.3, 9.4 y 9.6 desde cero.

> **Dormir cuenta como estudiar.** Un parcial a las 17:00 se rinde mejor con seis horas de
> sueño y cuatro temas sólidos que con diez temas leídos por encima a las cuatro de la
> mañana.

```grafico
tipo: barras
titulo: Peso relativo de cada bloque en el parcial
unidad: %

Bloque, Peso estimado
Cap 5 discreto, 35
Cap 7 Fourier, 40
Cap 9 Chapra, 25
```

Ese reparto es **una estimación**, no un dato de la cátedra: sale de que los capítulos 5 y
7 son práctica (y la práctica ocupa más hoja) y Chapra es teoría. Si el profe aclara el
puntaje, corregirlo acá.

## Calendario del recuperatorio (9/12)

Cinco días para el recuperatorio. Este calendario se armó el 4/12 sobre una copia local que no tenía los commits del 24 al 30/11, así que suponía que no había nada hecho; al integrarlos resultó que los puntos 1 a 5 y seis simulacros ya existían. Igual sirve como guía de prioridades. Criterios:

- **Discreto (cap. 5) primero.** Es el tema donde el profe se equivocó dos veces en clase
  y llenó pizarrones que después anuló, así que los apuntes de esas clases **no son
  confiables**: se estudia del libro y de los `.md` de esta carpeta.
- **Fourier en un día entero**, porque tiene las dos ecuaciones que nombró el profe, y el
  Ejemplo 7.6 ya está resuelto.
- **Chapra en un solo día**, en prosa: entra como teoría.
- **Un solo simulacro**, no tres: con 5 días alcanza para medir una vez y corregir.

| Día | Puntos | Qué queda hecho |
|---|---|---|
| **Vie 4/12** | 1 y 2 | notación discreta, resolución recursiva, **convolución discreta** (incluye rehacer `ejercicio4-rec2.jpg`) |
| **Sáb 5/12** | 3 y 4 | entrada cero / estado cero en TD, estabilidad (módulo de las raíces menor que 1), valor propio `H(jω₀)` |
| **Dom 6/12** | 5 (+ 6 en lectura) | las tres formas de la serie, Ecs. 7.11 y 7.16, Ej. 7.6; la tabla de propiedades solo leída |
| **Lun 7/12** | 7 y 8 | Chapra 9.3, 9.4, 9.6 y 9.7 redactados como respuestas de teoría |
| **Mar 8/12** | 9 y 10 (uno) | resumen único + **un** simulacro corregido |
| **Mié 9/12** | — | a la mañana solo el resumen y los errores típicos. Nada nuevo. 17:00 recuperatorio |

Si un día se atrasa, se recorta en este orden: primero el punto 6, después el 8 (9.6 no
lineales), después el simulacro. **Nunca** los puntos 2, 3 y 5.

## Camino mínimo si el tiempo aprieta

Si hay que recortar, este es el orden de prioridad:

1. **Punto 5** (serie de Fourier) — el profe nombró dos ecuaciones de acá. Es lo más
   seguro de todo el parcial.
2. **Punto 2** (convolución discreta) — el tema más tomado del capítulo 5 y el que más se
   parece a lo que ya cayó.
3. **Punto 3** (entrada cero / estado cero en TD) — es el tipo 1 del Parcial 1 traducido a
   discreto.
4. **Punto 4** (valor propio) — barato y rinde.
5. **Punto 9** (resumen) — aunque sea incompleto.

Lo que se puede dejar para el final: **punto 6** (propiedades, se puede llevar la tabla
del libro) y **punto 8** (9.6 no lineales, que es la sección más exótica del alcance).

## Preguntas abiertas para la cátedra

Tres cosas que conviene preguntar antes de que arranque la semana 2, porque cambian el
plan:

- [ ] **¿Newton-Raphson se da por sabido?** La sección 9.6 lo usa y es de la Parte 2 de
      Chapra, que no sabemos si se dio.
- [ ] **¿Se puede llevar hoja de fórmulas?** Define si el punto 9 es un resumen para
      estudiar o una hoja para transcribir.
- [ ] **¿Qué significa "teoría" para el capítulo 9?** ¿Preguntas a desarrollar,
      multiple choice, o puede caer una eliminación numérica igual?

## Bitácora

| Fecha | Qué pasó |
|---|---|
| 05/11/2026 | Llega la foto con el alcance del Parcial 2. Se arma este plan. Quedan afuera los caps. 6, 8, 9 y 10 de Señales y los caps. 10, 11 y 12 de Chapra. |
| 24/11/2026 | Se arranca el plan recien hoy, con el parcial al dia siguiente. Se hacen los puntos 1 y 5 y se reemplaza el calendario por el de las ultimas horas. Queda resuelto el signo de la Ec. (7.16): usar 7.16 con + junto con 7.14. Despues se hace el punto 2 (convolucion discreta), con el ejercicio4-rec2 rehecho bien. Despues el punto 3 (respuestas y estabilidad en TD): se confirma que la variable caracteristica del libro es **z**, no **r**, y aparece la trampa de las dos convenciones de indices (Ecs. 5.25 vs 5.44). Despues el punto 4 (funcion propia y valor propio): se verifica que el ejercicio viejo de |H|=2, angulo −pi/3 es el mismo denominador s²+2s+5 del Ejemplo 7.5 con K=8. **Con esto queda completo el calendario de las ultimas horas: puntos 1, 2, 3, 4 y 5 hechos.** Despues se hace el punto 10: los tres simulacros con resolucion. La teoria de Chapra para el ejercicio 5 de cada uno se extrajo del libro en el momento, asi que los `-resuelto` tapan en parte el hueco de los puntos 7 y 8. Sin hacer, conscientemente: 6, 7, 8 y 9. |
| 25/11/2026 | **Se rinde el Parcial 2.** Enunciado real en `parcial-tomado/parcial-2-2026.jpeg`. |
| 29/11/2026 | Se carga la foto del parcial y se resuelve entero en `parcial-tomado/parcial-2-2026-resuelto.md`, con la comparacion contra lo preparado. **Tres de los cuatro ejercicios cayeron dentro de lo practicado.** Los dos huecos: los espectros de magnitud y fase (seccion 7.4, el punto 6 que no se hizo) y los metodos numericos para EDO, que son la Parte 7 de Chapra y **no estaban en el alcance escrito**. Se descubre ademas que el conteo de FLOP correcto es 2n3/3 y no n3/3: estaba mal en el simulacro 3, ya corregido, y la pregunta cayo textual. Se agregan los simulacros 4, 5 y 6 con el molde real de cuatro ejercicios, pensados para el recuperatorio. |
| 04/12/2026 | El alumno no se presentó al P2 del 25/11 (no se sentía preparado). Recuperatorio: **9/12, 17:00**. Si lo aprueba, habilita recuperar el P1. Dato de clase: el profe se equivocó dos veces explicando un tema de **tiempo discreto** (anuló dos pizarrones), así que el cap. 5 se estudia del libro, no de apuntes. |
| 04/12/2026 | Sesión sobre una copia local que **no tenía los commits del 24 al 30/11**: se rehicieron los puntos 1 a 5 y se hicieron del 6 al 10. Al pushear apareció el remoto; se integró quedándose con `teoria/01` a `05` del 24/11 y sumando lo nuevo. Hallazgos de esa sesión que siguen valiendo: en el Ej. 7.5 la frecuencia tiene que ser $\sqrt{3}$ (pdftotext pierde la raíz); en el Ej. 7.2b debe ser $a_{-2} = -a_2$; con la (7.14), $c_k = -2\,\mathrm{Im}\{a_k\}$. |
| 04/12/2026 | Puntos 6 a 9 hechos: `teoria/06-propiedades-serie-fourier.md`, `chapra-parte3/03-dificultades-y-condicion.md`, `chapra-parte3/04-no-lineales-y-jordan.md` y `teoria/RESUMEN-parcial-2.md`. Erratas de Chapra encontradas: Ej. 9.6 (p. 263), con $a_{21} = 1.05$ el numerador de $x_2$ sigue imprimiendo $1.1(10)$; el Ej. 9.12 imprime bien $10.0120$, lo que confirma la errata del Ej. 9.5. La iteración de punto fijo multidimensional **no** está en 9.6 sino en 6.5.1. El punto 5 de `chapra-parte3/PLAN.md` (Gauss-Jordan **e inversa**) queda abierto: la inversa no entra. |
| 04/12/2026 | Se agrega `simulacros/simulacro-7.md` (molde de cinco ejercicios del punto 10, con un 2×2 mal condicionado en la parte de Chapra). **Ojo:** el molde real del P2 fue de cuatro ejercicios y metió métodos numéricos para EDO (ver 29/11), así que para el recuperatorio pesan más los simulacros 4 a 6. El resumen todavía **no** cubre EDO numéricas. |
| 04/12/2026 | Se agrega `teoria/07-edo-numericas.md` (Chapra caps. 25 y 26: Euler, Heun, punto medio, RK2/RK4, estabilidad con el puente $z = 1 - ah$ al cap. 5, rigidez, un paso vs pasos múltiples, sistemas, respuestas modelo y autoevaluación) y una sección de EDO en `teoria/RESUMEN-parcial-2.md`. Erratas de Chapra halladas: Ej. 25.5 (p. 735), el error del predictor $y = 5$ es 19.3 % y no 25.3 %; Ej. 25.7b (p. 748), el paso 4 imprime $3.071785$ donde va $k_3 = 3.446785$, y el resultado final debería ser $3.751700$, no $3.751669$. |
