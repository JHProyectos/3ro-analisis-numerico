# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es esta carpeta

No es un repositorio de código: es la carpeta de estudio de **Análisis Numérico**
(UTN FRVT, Ingeniería en Sistemas de Información, 3er año).

Idioma de trabajo: español (rioplatense).

## La materia tiene DOS mitades con libros distintos

Esto es lo primero que hay que tener claro, porque son temas sin relación entre sí y cada
uno tiene su propio libro, su propia notación y su propio vocabulario.

| | **Mitad 1 — Señales y Sistemas** | **Mitad 2 — Métodos numéricos** |
|---|---|---|
| **Cuándo** | hasta septiembre de 2026 | desde el **22/10/2026** |
| **Libro** | Mata Hernández, *Análisis de sistemas y señales* (UNAM 2017) | **Chapra & Canale, *Métodos numéricos para ingenieros*, 5ª ed.** |
| **PDF** | `Analisis-de-sistemas-y-señales.pdf` | `Chapra-metodos-numericos-para-ingenieros.pdf` |
| **Temas** | entrada cero / estado cero, convolución, Laplace, polos | Gauss, pivoteo, LU, inversa, Gauss-Seidel |
| **Evaluado en** | Parcial 1 + recuperatorio (ya rendidos) | lo que viene |
| **Sección de acá** | "Mitad 1" (notación, temario, formulario) | "Mitad 2" |

**Ojo con la historia de este archivo:** hasta el 22/10/2026 decía que "el contenido real
es Señales y Sistemas" y que "no entran métodos numéricos clásicos". Eso valía para la
primera mitad; **ahora sí entran** y son el tema activo.

Ante cualquier duda de a qué mitad pertenece un ejercicio: si aparecen `h(t)`, `H(s)`,
`u(t)` o `δ(t)`, es Señales. Si aparecen matrices, pivotes, iteraciones o cifras
significativas, es Chapra.

## TEMA ACTIVO: el Parcial 2 YA SE RINDIÓ (25/11/2026). Ahora apunta al recuperatorio

El enunciado real está en `parciales-2026/parcial-2/parcial-tomado/parcial-2-2026.jpeg` y **resuelto,
comparado con lo que habíamos preparado, en `parcial-2-2026-resuelto.md`**. Leer ese
archivo antes que nada: tiene el molde real de los ejercicios.

**El parcial tuvo CUATRO ejercicios, no cinco**, y fue más mecánico que los simulacros:
pide resultados directos, no justificaciones ni análisis de estabilidad.

| Ej. | Qué pidió |
|---|---|
| 1 | $h[n]$ de tres sistemas en TD (uno FIR, dos recursivos). Sin condiciones iniciales |
| 2 | $h(t)=5e^{-4t}u(t)$ con entrada $\frac12 e^{j4t}$: salida amplificada y desfasada |
| 3 | Diente de sierra: $T$, $\omega_0$, $a_k$, **espectros de $\lvert a_k\rvert$ y $\theta_k$**, y la Ec. (7.11) hasta el 5º armónico |
| 4 | Teoría: FLOP de Gauss · pivoteo parcial · **métodos para resolver EDO** |

**EL ALCANCE ESCRITO NO AGOTÓ LO QUE ENTRÓ.** Dos sorpresas, las dos documentadas en
`parcial-tomado/parcial-2-2026-resuelto.md`:

- **Métodos para EDO** (Euler, Heun, Runge-Kutta) son la **Parte 7 de Chapra, caps. 25
  y 26**, y cayeron igual pese a que el pizarrón decía "cap. 9".
- **Los espectros de magnitud y fase** son la sección **7.4**, que estaba en el alcance
  pero era el punto 6 del plan y había quedado sin cubrir.

Lo que **no** cayó, pese a estar en el alcance escrito: convolución discreta, entrada
cero / estado cero en TD, estabilidad $\lvert z\rvert<1$, Chapra 9.3 y 9.6.

**Para el recuperatorio:** hay tres simulacros nuevos con el molde real
(`simulacros/simulacro-4.md` a `simulacro-6.md`) y los tres viejos siguen sirviendo como práctica
más exigente.

### El alcance que se había anunciado

Foto del pizarrón: `parciales-2026/parcial-2/temas-parcial-2.jpeg`.

| Qué | Libro | Cómo entra |
|---|---|---|
| **Cap. 5 completo** (tiempo discreto) | Mata Hernández | **práctica** |
| **Cap. 7, secciones 1 a 4** (serie de Fourier en TC) | Mata Hernández | **práctica** |
| **Cap. 9, secciones 1, 2, 3, 4, 6 y 7** | Chapra | **teoría** |

El profe marcó además que las **Ecs. (7.11) y (7.16)** del libro de Señales van en el
parcial: son la forma cosenoidal y la forma trigonométrica de la serie de Fourier
(pp. 268–269 del libro, 275–276 del PDF).

**El plan de estudio vive en `parciales-2026/parcial-2/PLAN-parcial-2.md`.** Tiene 10
puntos, uno por sesión, con el estado de cada uno, el calendario y una bitácora. **Leerlo
primero** al empezar cualquier sesión sobre el Parcial 2, igual que se hace con
`chapra-parte3/PLAN.md` para la Parte 3.

Lo que **no** entra: caps. 6, 8, 9 y 10 de Señales (transformada Z, Fourier discreto,
DFT/FFT, muestreo), las secciones 7.5 a 7.7 (transformada de Fourier continua), y los
caps. 10, 11 y 12 de Chapra (LU, inversa, condición, Thomas, Cholesky, Gauss-Seidel,
casos de ingeniería).

---

# MITAD 1 — Señales y Sistemas (Mata Hernández)

## Notación del libro de Señales (verificada contra el PDF)

Usar exactamente esta, que es la del libro base y la de los enunciados de la cátedra:

| Símbolo | Qué es | Dónde lo define el libro |
|---|---|---|
| `x(t)` | **la entrada** al sistema o función de excitación | Ec. (3.1)–(3.2), sección 3.2, p. 99 |
| `y(t)` | la salida / respuesta | Ec. (3.1), p. 99 |
| `u(t)` | **el escalón unitario** (también `u₋₁(t)`) | Ec. (2.55), sección 2.6.2, p. 71 |
| `x_f(t)` | la función forzada: combinación lineal de `x(t)` y sus derivadas | Ec. (3.2), p. 99 |
| `y_zi(t)` | respuesta de entrada cero (*zero input*) | Ec. (3.4), sección 3.3 |
| `y_zs(t)` | respuesta de estado cero (*zero state*) | Ec. (3.4), sección 3.3 |
| `δ(t)`, `δ[n]` | impulso unitario / muestra unitaria | secciones 2.6.1 y 2.9.1 |
| `h(t)` | respuesta al impulso | sección 3.5 |
| `s` | variable de la **ecuación característica** y de Laplace | p. 102 y cap. 4 |
| `s_n` (`s₁`, `s₂`, …) | raíces de la ecuación característica = polos | Ec. (3.6), p. 102 |
| `z` | variable de la ecuación característica **en tiempo discreto** (se supone `y_zi[n] = zⁿ`) | Ecs. (5.28)–(5.30) |
| `z_m` (`z₁`, `z₂`, …) | valores característicos = raíces de `Σ a_m zᵐ = 0` | Ec. (5.29) |
| `x_f[n]`, `h_f[n]` | excitación discreta y su respuesta al impulso (distinta de `h[n]`) | Ecs. (5.25), (5.34) |
| `*` | convolución | sección 3.6 |

**`x(t)` y `u(t)` NO son lo mismo y el libro usa las dos juntas.** Ejemplos textuales del
libro: *"la entrada es un escalón `x(t) = 10u(t)`"* (problema 3.5) y
*"`x(t) = e^{kt}u(t)`"* (problema 3.9). El enunciado del parcial 2026 hace lo mismo:
`x(t) = u(t) − u(t−2)`. No renombrar una por la otra.

**Ecuación característica:** el libro **no usa `λ`**. Supone `y_zi(t) = e^{st}`, así que la
variable es `s` — la misma de Laplace, y por eso las raíces `s_n` son directamente los
polos de `H(s)`. Escribir `s + 2 = 0 ⟹ s = −2`, no `λ`.

**En tiempo discreto (cap. 5) la variable es `z`, no `s`.** El libro supone
`y_zi[n] = zⁿ` y la característica queda `Σ a_m zᵐ = 0` (Ecs. 5.28–5.30). Y el criterio
de estabilidad cambia con ella: en TC es `Re(s) < 0`, en TD es `|z| < 1`. Confundirlos
es el error clásico del capítulo 5.

## Temario de la mitad de Señales

En 2025 el Parcial 1 abarcaba **todo** esto de una vez. En 2026 la cátedra lo partió en
dos. El temario completo sale de unir los parciales viejos con el nuevo:

| Bloque | Libro | ¿Dónde se evalúa en 2026? |
|---|---|---|
| Clasificación de sistemas y señales, funciones singulares | Caps. 1-2 | Parcial 1 (base) |
| Entrada cero / estado cero / total, transitoria y permanente | 3.3, 3.4 | **Parcial 1** |
| Respuesta al impulso e integral de convolución continua | 3.5, 3.6 | **Parcial 1** |
| Transformada de Laplace, transferencia, polos/ceros, estabilidad | Cap. 4 | **Parcial 1** |
| Tiempo discreto: ecuaciones en diferencias, convolución con deltas | Cap. 5 | **Parcial 2** (confirmado, todo) |
| Transformada Z | Cap. 6 | **No entra** |
| Serie de Fourier en TC, función propia, `H(jω)` | 7.1 a 7.4 | **Parcial 2** (confirmado) |
| Transformada de Fourier en TC | 7.5 a 7.7 | **No entra** |
| Fourier en tiempo discreto, DFT, FFT | Caps. 8-9 | **No entra** |
| Muestreo | Cap. 10 | **No entra** |

**La columna se confirmó el 5/11/2026** con la foto del alcance
(`parciales-2026/parcial-2/temas-parcial-2.jpeg`). El Parcial 2 toma, de Señales, el
**cap. 5 completo** y el **cap. 7 solo hasta la sección 7.4**, los dos como *práctica*.
Todo lo demás de Mata Hernández queda afuera.

Eso devuelve valor al material viejo de `Parcial/`: los parciales de 2025 incluían
**serie exponencial de Fourier** y **convolución discreta con deltas**, que son
justamente los temas centrales de este parcial. Vuelven a ser molde, con los reparos
anotados en "Discrepancias conocidas".

## Parcial 1 de 2026 (rendido): el molde de los ejercicios

El enunciado del Parcial 1 original está en `parciales-2026/parcial-1/parcial-1.jpeg` y **resuelto
paso a paso en `parciales-2026/parcial-1/parcial-1-2026-resuelto.md`**; el del recuperatorio, en
`parciales-2026/parcial-1/Recuperatorio-parcial-1.jpg` y `recuperatorio-1-2026-resuelto.md`.

**Alcance oficial que tuvo** (captura provista por el alumno): unidades 1 a 4 del
libro de Mata Hernández, **esencialmente las 3 y 4**. Es decir:

- **Cap. 3** — Análisis de sistemas continuos: 3.3 respuesta de entrada cero / estado cero
  / total · 3.4 transitoria y permanente · 3.5 respuesta al impulso · 3.6 integral de
  convolución · 3.7 estabilidad
- **Cap. 4** — Transformada de Laplace: propiedades, función de transferencia, polos y
  ceros, respuesta del sistema, estabilidad
- Caps. 1 y 2 como base (clasificación de sistemas y señales, funciones singulares)

**Quedó afuera** (y hoy no se sabe si vuelve): Fourier (caps. 7-9), tiempo discreto y
deltas `δ[n]` (cap. 5), transformada Z (cap. 6), muestreo (cap. 10).

## Los 4 tipos de ejercicio del Parcial 1 de 2026

Verificados contra `parciales-2026/parcial-1/parcial-1.jpeg` y contra el índice del libro:

1. **EDO de 1er orden con condición inicial NO nula** → respuesta de entrada cero, de
   estado cero, total, y separación transitoria/permanente.
2. **Convolución continua por método gráfico**, con entrada de soporte finito (pulso
   `u(t) − u(t−T)`) → hay que partir en regiones de superposición y dibujar.
3. **EDO de 2º orden por Laplace** con condiciones iniciales, a veces con entrada `δ(t)`.
4. **Preguntas conceptuales breves** (entrada cero vs estado cero, qué es `h(t)`, para qué
   sirve Laplace).

## Cómo usar el material viejo de `Parcial/`

`Parcial/` contiene los parciales de **2025 y previos**, cuando el Parcial 1 abarcaba todo
el programa de una vez: incluían **serie exponencial de Fourier** y **convolución discreta
con deltas**, y no pedían respuesta de entrada cero.
`Guia_Analisis_Numerico_Parciales.md` y `Parcial/Parciales-resueltos.docx` están
construidos sobre ellos.

Sirven las partes de Laplace, fracciones parciales, estabilidad, polos/ceros y convolución
causal, que son las que efectivamente se tomaron en 2026. Los ejercicios de Fourier y de
convolución discreta quedaron sin usar: **no descartar ese material**, pero tampoco darlo
por seguro para lo que viene (ver la advertencia en el temario de arriba).

## Formulario de Señales (Parcial 1)

**Laplace de derivadas con condiciones iniciales** — el corazón del parcial 2026:

    L{y'}   = sY(s) − y(0⁻)
    L{y''}  = s²Y(s) − s·y(0⁻) − y'(0⁻)
    L{δ(t)} = 1        L{δ(t−t₀)} = e^{−st₀}

**Las dos descomposiciones de la respuesta total** (cortes distintos, no confundir):

    y_total = y_entrada_cero + y_estado_cero      (por origen: CI vs entrada)
    y_total = y_natural + y_forzada  ≈  transitoria + permanente

`y_zi`: resolver la homogénea con los modos `e^{st}` e imponer las CI.
`y_zs`: `Y(s) = H(s)X(s)` con CI nulas, o `x*h`.

**Transitoria / permanente — definición textual del libro** (sección 3.4, p. 106). Citarla
en la hoja: blinda el ítem cuando la permanente crece en vez de tender a una constante.

> *"La respuesta transitoria, si existe, es la parte de la respuesta que tiende a cero
> conforme t → ∞. La respuesta en estado estable o permanente, es la que no es cero cuando
> t → ∞."*

El libro **avisa** que esta separación no equivale a entrada cero / estado cero: al listar
los sinónimos de cada respuesta (sección 3.3) llama a `y_zi` "respuesta transitoria" y a
`y_zs` "respuesta permanente" pero agrega **"(no siempre correcta)"** en ambos casos.

**Toda la condición inicial le toca a `y_zi`**, porque `y_zs(0⁻) = 0` por definición:
de `y(0⁻) = y_zi(0⁻) + y_zs(0⁻)` sale `y_zi(0⁻) = y(0⁻)`. El chequeo de que `y_zs(0) = 0`
es esa propiedad, no una casualidad numérica.

**El libro determina `C` sobre la respuesta TOTAL**, no sobre `y_zi` por separado. Ejemplo
3.3, textual: *"Donde C es una constante que depende de las condiciones iniciales y se
determina en la respuesta total"*; el Ejemplo 3.6 escribe `v = v_zi + v_zs` y recién ahí
evalúa en `0⁻`. Da el mismo resultado (al evaluar la total en `0⁻` el término de estado
cero se anula solo, lleva `u(t)`), pero si piden "como el libro", ése es el orden.

**Atajo/verificación — Ec. (4.12):** Laplace ya separa las dos respuestas solo, sin
resolver ninguna homogénea. El libro parte `Y(s)` en dos mitades rotuladas *"Respuesta de
estado cero `Y_zs(s)`"* y *"Respuesta de entrada cero `Y_zi(s)`"*. Para `y' + a·y = x`:

    sY(s) − y(0⁻) + a·Y(s) = X(s)
    Y(s) = X(s)/(s+a)  +  y(0⁻)/(s+a)
           └─ Y_zs ──┘     └─ Y_zi ─┘

**`s` vs `C`:** `s` lo determina el sistema (sus coeficientes) y no cambia con la CI; `C`
lo determina la CI y no cambia con los coeficientes. `s` es el ADN, `C` es la memoria.

**`0⁻` vs `0⁺`:** en `y_zi` se pueden mezclar (sin entrada no hay salto en el origen). Con
entrada impulsiva **no**: `δ(t)` mete un salto de 1 en `y'`, así que `y'(0⁺) = y'(0⁻) + 1`.
La Tabla 4.1 del libro define la derivación con `f^(m−1)(0⁻)` explícitamente.

**El `u(t)` del resultado es una convención de notación**, no un factor para evaluar en
`0⁻` (si lo evaluás ahí da 0 y parece contradecir la CI). Marca el dominio de validez: el
libro lo aclara en el caso discreto, *"para indicar que dicha respuesta sólo es válida para
n ≥ 0"*. Tanto `y_zi(t) = C·e^{−at}, t ≥ 0` como `C·e^{−at}u(t)` son correctas.

**Antitransformadas a reconocer de memoria:**

| `Y(s)` | `y(t)` |
|---|---|
| `1/s` | `u(t)` |
| `1/(s−a)` | `e^{at}u(t)` |
| `1/s²` | `t·u(t)` |
| `(s+a)/((s+a)²+ω²)` | `e^{−at}cos(ωt)` |
| `ω/((s+a)²+ω²)` | `e^{−at}sin(ωt)` |

**Estabilidad:** estable BIBO ⟺ `Re(polos) < 0`. Factor `(s−a)` con a>0 → inestable;
`(s+a)` con a>0 → estable.

**`y_zs` por convolución — el profesor lo pide así** (es más corto para 1er orden). Para
`y' + a·y = x` la respuesta al impulso es siempre `h(t) = e^{−at}u(t)` (el δ deja `y(0⁺)=1`
y después el sistema evoluciona libre con su modo natural). Entonces:

    y_zs(t) = ∫₀ᵗ x(τ)·e^{−a(t−τ)} dτ = e^{−at} ∫₀ᵗ x(τ)e^{aτ} dτ

El truco es separar `e^{−a(t−τ)} = e^{−at}·e^{aτ}`: el primero sale de la integral, el
segundo se suma al exponente de cada término de la entrada y queda una sola exponencial por
término. Los límites `0 ≤ τ ≤ t` salen de intersectar `u(τ)` con `u(t−τ)`; de ahí sale el
`u(t)` del resultado (justificarlo, no agregarlo al final). No olvidar evaluar el límite
inferior: ese término es el que hace `y_zs(0) = 0`.

**Cuándo cada método:** 1er orden + entrada exponencial/escalón → convolución (~6 renglones
vs ~12, sin fracciones parciales). 2º orden, polos complejos, o entrada con retardos
(`u(t−2)`, `δ(t−1)`) → Laplace.

**Convolución causal con escalón** (caso fácil, sigue valiendo):

    h(t) = K·e^{−at}u(t), x(t) = u(t)  ⟹  y(t) = (K/a)(1 − e^{−at})u(t)

**Convolución gráfica con soporte finito** (caso del parcial 2026): partir en regiones.
Con pulso de ancho `T` y `h` causal salen tres: sin solapamiento (`t<0`), parcial
(`0≤τ≤t`), total (`0≤τ≤T`). Verificar continuidad en cada frontera.

## Errores típicos en Señales

- Olvidar el `u(t)` en el resultado final.
- Confundir el factor `s+2` con un polo en `+2`; el polo está en `−2`.
- No completar cuadrado antes de antitransformar (`s²+4s+5 = (s+2)²+1`).
- Al igualar polinomios, escribir siempre `0s² + 0s + 1 = ...` para no perder los ceros.
- **Ir directo a `Y=HX` cuando hay condición inicial no nula** — hay que separar entrada
  cero y estado cero.
- En convolución gráfica con pulso, olvidar la tercera región (`t ≥ T`) o no verificar
  continuidad en la frontera.

## Discrepancias conocidas en el material de Señales

- **`Parcial/ejercicio4-rec2.jpg` está mal.** Resuelve `y[n] = x[n+2]*h[n]` con la
  sumatoria desde `m=0` y descarta los índices negativos. Da `−2δ[n] − 2δ[n−2]`; lo
  correcto es `2δ[n+3] + 4δ[n+2] + 2δ[n+1] + 2δ[n] − 2δ[n−2]`. Tenerlo presente si se
  vuelve sobre esa hoja. **Está rehecho paso a paso en `parciales-2026/parcial-2/teoria/02-convolucion-discreta.md`.**
- En `Parcial/Parciales-resueltos.docx` el ej. 3 del Parcial 1 viejo aparece transcripto
  como `x(t)=e^(j3t)`; el original dice `e^(j√3 t)`. El resultado `|H|=2, ∠=−π/3` sale
  con √3. `Guia_Analisis_Numerico_Parciales.md` ya lo tiene corregido.
  **Dato útil (verificado 24/11):** ese ejercicio es el **mismo sistema del Ejemplo 7.5
  del libro**. Cualquier `H(s) = K/(s²+2s+5)` evaluada en `s = j√3` da `∠H = −π/3` y
  `|H| = K/4`; con `K = 8` sale `|H| = 2`. O sea que la cátedra ya tomó el ejercicio de
  función propia, con el denominador del 7.5 y otro numerador.
- **Errata en el Ejemplo 7.6 (p. 272), serie de Fourier de la señal cuadrada.** El
  renglón intermedio de la integral imprime

      a_k = (1/T) ∫ e^{−jkω₀t} dt = −(1/T) · e^{−jkω₀t}/(kω₀T) |

  con **dos errores en ese denominador**: le falta la `j` y le sobra una `T` (el `T` ya
  está en el `1/T` de afuera). Lo correcto es `jkω₀` solo, porque la primitiva de
  `e^{−jkω₀t}` es `e^{−jkω₀t}/(−jkω₀)`. El renglón siguiente **sí** escribe `jkω₀` bien,
  así que es un error de un solo renglón, no del razonamiento. Parece que se copió el
  denominador `kω₀T` del resultado final hacia el paso intermedio.

  **El resultado final `a_k = 2/(kω₀T)·sin(kω₀T₁)` es correcto.** El `2` que aparece sin
  justificar sale de la identidad de Euler `e^{jθ} − e^{−jθ} = 2j·sin θ`, paso que el
  libro se saltea. La `T` del denominador final viene del `1/T` de afuera, no de la
  integración. Se verifica con el inciso b: con `T=4`, `T₁=1`, `ω₀=π/2` queda
  `a_k = sin(kπ/2)/(kπ)`, que es lo que el libro usa después.

  Vale la pena saberlo porque **el Ejemplo 7.6 es el ejemplo donde el libro aplica la Ec.
  (7.11)**, una de las dos que el profe marcó para el Parcial 2. El ejemplo está resuelto
  y explicado entero en `parciales-2026/parcial-2/teoria/ejemplo-7-6-explicado.md`.
- **Problema de signo en la Ec. (7.16) y alrededores (p. 269).** El libro imprime
  `Im{a_k} = (1/T)∫x·sin(kω₀t)dt` **sin el signo menos** que sale del `e^{−jkω₀t}`. Por eso
  quedan dos definiciones incompatibles de `c_k` en la misma página: vía la fase
  (Ecs. 7.12–7.13) `c_k = 2·Im{a_k}` y la serie **resta** el término de seno; vía las
  integrales (Ec. 7.14) `c_k = (2/T)∫x·sin` y la Ec. (7.16) lo **suma**. Las dos son
  correctas por separado, pero los `c_k` difieren en signo y **no se pueden mezclar**.
  **Lo que hay que usar: la Ec. (7.16) con el `+` junto con la Ec. (7.14)** — esa pareja es
  la serie trigonométrica clásica. Verificado con `x(t)=sin(ω₀t)`, que esa combinación
  reconstruye bien y la otra invierte. Desarrollado en
  `parciales-2026/parcial-2/teoria/05-serie-de-fourier.md`.
- **Dos convenciones de coeficientes `a_m` en el cap. 5, numeradas al revés.** No es
  errata, pero confunde: la Ec. (5.25) escribe `Σ a_m y[n+m]` (adelantos) y la Ec. (5.44)
  escribe `Σ a_k y[n−k]` (atrasos). Para el mismo sistema `y[n+2]+3y[n+1]+2y[n]`, el
  Ejemplo 5.11 da `a₀=2, a₁=3, a₂=1` y el Ejemplo 5.7 da `a₀=1, a₁=3, a₂=2`. **Importa
  porque la Ec. (5.35) usa el `a_N` de la 5.25**, o sea el del adelanto más alto: con la
  otra convención, `h_f[n]` sale mal escalada. Documentado en
  `parciales-2026/parcial-2/teoria/03-respuestas-tiempo-discreto.md`.

---

# MITAD 2 — Métodos numéricos (Chapra)

**Estado actual de la materia desde el 22/10/2026.** Libro:
`Chapra-metodos-numericos-para-ingenieros.pdf` (Chapra & Canale, *Métodos numéricos para
ingenieros*, 5ª ed., McGraw-Hill 2007, en español).

El mapa completo y comentado está en **`chapra-parte3/00-contexto-parte3.md`**: fórmulas,
diagrama de decisión para elegir método, qué practicar a mano, errores típicos y
vocabulario. Lo de acá es el resumen operativo.

## Qué parte de Chapra entra en el Parcial 2

**Solo el capítulo 9, y solo las secciones 1, 2, 3, 4, 6 y 7 — como teoría.** No entran
los caps. 10, 11 ni 12. Eso deja fuera del Parcial 2 los puntos 6 a 11 del
`chapra-parte3/PLAN.md` (LU, inversa, normas y condición, Thomas, Cholesky, Gauss-Seidel,
casos de ingeniería): siguen siendo material de la materia, pero **no son prioridad hasta
después del 25/11**.

Lo que falta cubrir del alcance del parcial: **9.3** entera, **9.4** completa
(escalamiento, pivoteo completo) y **9.6** (sistemas no lineales, Newton-Raphson
multidimensional con el Jacobiano), que no figuraba en ningún punto del plan viejo.
La sección 9.5 (sistemas complejos) **no entra**.

## El plan de estudio: leer `chapra-parte3/PLAN.md` PRIMERO

**`chapra-parte3/PLAN.md` es el índice vivo de esta mitad.** Divide la Parte 3 en **12
puntos, uno por sesión**, en orden de dependencia, y lleva marcado cuáles están hechos y
qué archivo dejó cada uno. Para lo que entra en el Parcial 2, el índice que manda es
`parciales-2026/parcial-2/PLAN-parcial-2.md`.

Al empezar cualquier sesión sobre Chapra:

1. **Leer `PLAN.md`** antes que nada, para saber qué se cubrió y qué sigue.
2. Si el alumno dice *"seguimos con el plan, punto N"* o pregunta *"¿en qué punto
   quedamos?"*, la respuesta sale de ahí.
3. Al terminar un punto: **marcar su casilla** en `PLAN.md`, anotar el archivo que dejó,
   y agregar una línea a la **bitácora** del final si pasó algo que convenga recordar
   (fecha de parcial, cambio de alcance, aclaración del profe).

Cada punto deja un `.md` numerado en `chapra-parte3/`. La numeración de los archivos va
corrida respecto de la de los puntos, porque el punto 1 dejó el `00-`; el propio `PLAN.md`
dice qué archivo corresponde a cada punto.

## Dónde está cada cosa en el PDF de Chapra

**Offset del PDF: página impresa + 24 = página del PDF.** La p. 233 del libro es la 257
del PDF. Útil para `pdftotext -f N -l M`.

La **Parte 3 — Ecuaciones algebraicas lineales** va de la p. 233 a la 351 (caps. 9 a 12):

| Cap. | Título | Págs. libro | Contenido |
|---|---|---|---|
| **9** | Eliminación de Gauss | 247–281 | 9.1 sistemas chicos (gráfico, Cramer, eliminación de incógnitas) · 9.2 Gauss simple · 9.3 dificultades · 9.4 pivoteo y escalamiento · 9.7 Gauss-Jordan |
| **10** | Descomposición LU e inversión | 282–304 | 10.1 LU · 10.2 matriz inversa · 10.3 normas y número de condición |
| **11** | Matrices especiales y Gauss-Seidel | 305–326 | 11.1 bandeadas, Thomas, Cholesky · 11.2 Gauss-Seidel, convergencia, relajación |
| **12** | Estudio de casos | 327–348 | reactores · armaduras · **circuitos con resistores** · masa-resorte |

Secciones del libro que conviene usar como guía:

- **PT3.2** (p. 236) — repaso de álgebra matricial.
- **Tabla PT3.1** (p. 246) — los **14 objetivos de estudio** de la parte. Es el temario
  explícito; usarla como lista de control.
- **Epílogo PT3.4–PT3.6** (p. 349) — **tabla PT3.2** (comparación de métodos) y **tabla
  PT3.3** (todos los algoritmos resumidos). El libro dice textual que sirve *"antes de los
  exámenes"*.

## Notación de Chapra

| Símbolo | Qué es |
|---|---|
| `[A]{x} = {b}` | el sistema: matriz de coeficientes, incógnitas, términos independientes |
| `a_ij` | elemento en el **renglón `i`, columna `j`** (el primer subíndice siempre es la fila) |
| `[A|b]` | matriz aumentada: el formato de trabajo del cap. 9 |
| `[L]`, `[U]` | triangular inferior y superior de la descomposición LU |
| `{d}` | vector intermedio: `[L]{d}={b}` hacia adelante, `[U]{x}={d}` hacia atrás |
| `[A]⁻¹` | inversa; `a⁻¹_ij` = respuesta del componente `i` a un estímulo unitario en `j` |
| `Cond[A]` | número de condición, `‖A‖·‖A⁻¹‖` |
| `HBW`, `BW` | ancho de media banda y ancho de banda; `BW = 2·HBW + 1` |
| `ε_a`, `ε_s` | error relativo porcentual aproximado y tolerancia (criterio de paro) |
| `λ` | factor de relajación en Gauss-Seidel |

Interpretación física que usa el libro en toda la parte: las `a` son las **propiedades del
sistema**, las `b` las **funciones forzadas**, las `x` la **respuesta**. Es el único puente
conceptual con la mitad de Señales.

## Formulario de la Parte 3

**Eliminación de Gauss** — dos fases:

    Eliminación hacia adelante:  f = a_ik / a_kk ;  fila_i ← fila_i − f · fila_k
    Sustitución hacia atrás:     x_n = b_n / a_nn
                                 x_i = (b_i − Σ_{j>i} a_ij·x_j) / a_ii

**Determinante** desde la triangular, con un cambio de signo por cada intercambio de
renglones del pivoteo:

    D = (−1)^p · a_11 · a'_22 · a''_33 · …

**Pivoteo parcial:** antes de eliminar con la fila `k`, buscar en la columna `k` el
elemento de **mayor valor absoluto** de ahí para abajo e intercambiar renglones. Es la
técnica central del cap. 9.

**Descomposición LU** — se descompone una vez y se reusa con cada `{b}`:

    [A] = [L][U]
    [L]{d} = {b}    (sustitución hacia adelante)
    [U]{x} = {d}    (sustitución hacia atrás)

Los factores `f` de la eliminación de Gauss **son** los elementos de `[L]`.

**Matriz inversa:** resolver `[A]{x} = {e_j}` para cada columna `j` de la identidad.

**Número de condición:**

    Cond[A] = ‖A‖ · ‖A⁻¹‖  ≥ 1

Regla práctica del libro: si `Cond[A] ≈ 10^c` y los coeficientes tienen `t` cifras
significativas, la solución es confiable hasta `t − c` cifras.

**Cholesky** (simétricas), `[A] = [L][L]ᵀ`, para el renglón `k`:

    l_ki = (a_ki − Σ_{j=1}^{i−1} l_ij·l_kj) / l_ii
    l_kk = √(a_kk − Σ_{j=1}^{k−1} l_kj²)

**Gauss-Seidel** — el único método **iterativo**:

    x_i = (b_i − Σ_{j≠i} a_ij·x_j) / a_ii

Cada valor recién calculado se usa **inmediatamente** en la ecuación siguiente, dentro de
la misma iteración. (Si se guardan todos los nuevos para la iteración siguiente, eso es
**Jacobi**, no Gauss-Seidel.)

    Criterio de paro:   ε_a,i = |(x_i^j − x_i^{j−1}) / x_i^j| · 100 % < ε_s
    Convergencia:       |a_ii| > Σ_{j≠i} |a_ij|   (dominancia diagonal, estricta, por fila)
    Relajación:         x_i ← λ·x_i^nuevo + (1−λ)·x_i^viejo

`0<λ<1` bajorrelajación (frena, sirve para hacer converger lo que divergía); `1<λ<2`
sobrerrelajación o SOR (acelera lo que ya converge); `λ=1` es Gauss-Seidel común.

**Qué método usar:** un solo `{b}` → Gauss con pivoteo parcial. Varios `{b}` o hace falta
la inversa → LU. Tridiagonal → Thomas. Simétrica definida positiva → Cholesky (no requiere
pivoteo). Grande, dispersa y diagonalmente dominante → Gauss-Seidel.

## Errores típicos en Chapra

- Olvidar que **el pivoteo cambia el signo del determinante**.
- Usar los valores **viejos** dentro de la misma iteración de Gauss-Seidel: eso es Jacobi.
- Confundir **dominancia diagonal** (`|a_ii| > Σ|a_ij|`, estricta y por fila) con "el
  mayor de la fila".
- Aplicar Gauss-Seidel sin chequear dominancia y dar por buena una divergencia.
- En LU, mezclar cuál sistema va hacia adelante (`[L]{d}={b}`) y cuál hacia atrás
  (`[U]{x}={d}`).
- No arrastrar suficientes cifras en la eliminación y después culpar al método.
- En Cholesky, olvidar la **raíz cuadrada** en la diagonal.

## Discrepancias conocidas en el material de Chapra

- **El conteo de FLOP de la eliminación de Gauss es `2n³/3`, no `n³/3`.** El libro
  (Tabla 9.1, p. 261) cuenta **por separado** las multiplicaciones/divisiones (`≈ n³/3`)
  y las sumas/restas (`≈ n³/3`), y **suma las dos**. La sustitución hacia atrás agrega
  `n²`, despreciable. Total: `2n³/3 + O(n²)`. **Cayó textual en el Parcial 2 de 2026.**
  `chapra-parte3/02-metodos-de-eliminacion.md` ya lo tenía bien;
  `parciales-2026/parcial-2/simulacros/simulacro-3-resuelto.md` decía `n³/3` y quedó corregido el
  29/11/2026.
- **Errata en el Ejemplo 9.5 (p. 258), eliminación de Gauss simple.** La edición en
  español imprime el sistema triangular final como `10.0200 x3 = 70.0843` y repite
  `10.0200` en la división. **El coeficiente correcto es `10.0120`**: es el valor que
  tenía `a_33` *antes* del tercer paso de eliminación y quedó sin actualizar. Se verifica
  de dos formas: rehaciendo el paso (`10.0200 − (−0.0271302)(−0.293333) = 10.0120`) y
  dividiendo, porque el propio libro da `x3 = 7.00003` y `70.0843/10.0200 = 6.99444`,
  mientras que `70.0843/10.0120 = 7.00003`. Queda documentado en
  `chapra-parte3/01-eliminacion-de-gauss.md`.
- **Erratas del cap. 25 (EDO).** Ej. 25.5 (p. 735): el predictor `y = 5` contra el
  verdadero `6.194631` da un error de **19.3 %**, no del 25.3 % que imprime el libro (el
  19.3 % es lo que cuadra con el "factor 2.4" que el mismo libro da para Heun). Ej. 25.7b
  (p. 748), RK4: el paso 4 imprime `2 + 3.071785(0.5)` donde va `k3 = 3.446785`, y el
  resultado final, con el propio `φ = 3.503399`, es `3.751700`, no `3.751669`. Documentado
  en `parciales-2026/parcial-2/teoria/07-edo-numericas.md`.

## Incógnitas pendientes de la Mitad 2

- No se sabe si ya vieron las **Partes 1 y 2 de Chapra** (errores de redondeo y cifras
  significativas; raíces de ecuaciones). **Ahora importa más que antes**, porque la
  sección 9.6 (que sí entra en el Parcial 2) se apoya en el **método de Newton-Raphson de
  una variable**, que es el cap. 6, de la Parte 2. **Preguntar antes de dar por supuesto
  ese fondo.**
- ~~No está claro qué significa "teoría" para el cap. 9.~~ **Resuelto por el parcial del
  25/11/2026:** son **preguntas cortas a desarrollar**, tres por parcial, de media
  carilla cada una. No cayó ninguna cuenta numérica de Chapra.
- ~~No hay molde de ejercicios de Chapra.~~ **Ahora sí lo hay:**
  `parciales-2026/parcial-2/parcial-tomado/parcial-2-2026.jpeg`, ejercicio 4.
- **Las EDO entran aunque no estén en el alcance escrito.** El parcial preguntó por los
  métodos numéricos para resolver EDO, que son la **Parte 7 de Chapra**: cap. 25 (Euler,
  Heun, punto medio, Runge-Kutta) y cap. 26 (rigidez y pasos múltiples). Están
  desarrollados en los `-resuelto` de los simulacros 4, 5 y 6 y, desde el 4/12, en su
  propio archivo de estudio: `parciales-2026/parcial-2/teoria/07-edo-numericas.md`
  (resumido en la sección 5 de `teoria/RESUMEN-parcial-2.md`).

---

## Inventario de material

### Cómo está organizada `parciales-2026/parcial-2/`

Cuatro subcarpetas, una por tipo de material, más el índice y la foto del alcance sueltos
en la raíz porque hablan de todas:

- **`parcial-tomado/`** — el enunciado real, su resolución y el PDF para imprimir. Es el
  molde verdadero.
- **`teoria/`** — los resúmenes `01-` a `07-`, el `RESUMEN-parcial-2.md`, el Ejemplo 7.6
  explicado y el PDF para imprimir.
- **`simulacros/`** — los simulacros con sus `-resuelto.md` y el PDF para imprimir.
- **`resumenes-hablados/`** — un `.md` por cada archivo de `teoria/`, con el **mismo
  nombre**, reescrito para **escuchar** con el TTS de mdreader (voz de profesor,
  analogías, sin mermaid ni código). Las reglas de escritura para esa voz están abajo,
  en "Escribir para que lo lea el TTS de mdreader". **Excepción: `08-eliminacion-de-gauss.md`
  no tiene par en `teoria/`** — cubre el cap. 9 de Chapra entero y su fuente son los
  apuntes de `chapra-parte3/`.

**Parcial 2 (tema activo, 25/11/2026):**

| Archivo | Qué es | Utilidad |
|---|---|---|
| `parciales-2026/parcial-2/parcial-tomado/parcial-2-2026.jpeg` | **El enunciado real del Parcial 2 rendido el 25/11/2026.** Es el único molde verdadero que hay | Máxima |
| `parciales-2026/parcial-2/parcial-tomado/parcial-2-2026-resuelto.md` | **El parcial resuelto paso a paso**, más la comparación con lo que se había preparado, los dos huecos (espectros y EDO) y las lecciones para el recuperatorio. **Leerlo primero** | Máxima |
| `parciales-2026/parcial-2/simulacros/simulacro-4.md` a `simulacro-6.md` + sus `-resuelto.md` | **Simulacros con el molde real**: cuatro ejercicios, incluidos espectros de Fourier y teoría de EDO. Entre los tres cubren FIR, `h[n]` no causal, promedio móvil, raíces reales distintas, dobles y complejas; cuadrada, pulso par y triangular; Euler, Heun y RK4 | Máxima |
| `parciales-2026/parcial-2/PLAN-parcial-2.md` | El índice del Parcial 2: alcance anunciado, 10 puntos, calendario y bitácora. Histórico ya, pero la bitácora sirve | Alta |
| `parciales-2026/parcial-2/temas-parcial-2.jpeg` | La foto del pizarrón con el alcance **anunciado**. Ojo: no agotó lo que entró | Alta |
| `parciales-2026/parcial-2/teoria/ejemplo-7-6-explicado.md` | El Ejemplo 7.6 (serie de Fourier de la señal cuadrada) resuelto paso a paso, con la errata del libro y el origen del factor 2 | Máxima |
| `parciales-2026/parcial-2/teoria/01-ecuaciones-en-diferencias.md` | **Punto 1**: notación TD, orden, método recursivo, `δ[n]`/`u[n]`/`r[n]` y la propiedad de muestreo (Ec. 5.12). Con autoevaluación | Máxima |
| `parciales-2026/parcial-2/teoria/02-convolucion-discreta.md` | **Punto 2**: `h[n]`, la suma de convolución (Ecs. 5.17 a 5.23), de dónde salen los límites de la sumatoria, los tres métodos, el atajo de las deltas y **`ejercicio4-rec2.jpg` rehecho bien**. Con autoevaluación | Máxima |
| `parciales-2026/parcial-2/teoria/03-respuestas-tiempo-discreto.md` | **Punto 3**: ecuación característica en `z`, `y_zi`/`y_zs`/total en TD, el método del libro para `h_f[n]` y `h[n]` (Ecs. 5.34, 5.35, 5.41), estabilidad `\|z\|<1` por cuatro caminos y la **tabla comparativa TC ↔ TD**. Con autoevaluación | Máxima |
| `parciales-2026/parcial-2/teoria/04-funcion-propia.md` | **Punto 4**: función propia y valor propio (Ecs. 7.1–7.3), las dos formas de sacar `H(s)`, la receta "magnitud multiplica / fase suma", los Ejemplos 7.1 a 7.5 y el **puente con el Parcial 1**. Con autoevaluación | Máxima |
| `parciales-2026/parcial-2/simulacros/simulacro-1.md` a `simulacro-3.md` + sus `-resuelto.md` | **Punto 10**: tres simulacros completos de 5 ejercicios (ecuación en diferencias · convolución discreta · serie de Fourier · valor propio · teoría de Chapra), con resolución paso a paso y verificación. Entre los tres cubren raíz simple, doble y compleja; convolución por deltas, por tabla y con `h[n]` no causal; diente de sierra, pulso par y señal impar; y entrada coseno, multiarmónica y seno. **Los `-resuelto` traen además la teoría de Chapra 9.3, 9.4, 9.6 y 9.7 desarrollada**, que no tiene archivo propio | Máxima |
| `parciales-2026/parcial-2/teoria/05-serie-de-fourier.md` | **Punto 5**: las tres formas de la serie (exponencial, 7.11 y 7.16), los puentes entre ellas, simetrías, Dirichlet y la onda cuadrada impar resuelta. **Resuelve el problema de signo de la Ec. (7.16)** | Máxima |
| `parciales-2026/parcial-2/teoria/07-edo-numericas.md` | **EDO numéricas (Chapra caps. 25–26)**, que cayeron fuera del alcance escrito: Euler, Heun, punto medio, RK2/RK4, orden y error, estabilidad (puente $z = 1 - ah$ con el cap. 5), rigidez, un paso vs pasos múltiples, sistemas, respuestas modelo para las preguntas del P2 y los simulacros 4–6, y autoevaluación | Máxima |
| `parciales-2026/parcial-2/resumenes-hablados/08-eliminacion-de-gauss.md` | **El cap. 9 de Chapra entero, hablado**: las dos fases, el Ejemplo 9.5 contado, el determinante, el costo `2n³/3`, 9.3 y 9.4 (división entre cero, redondeo, mal condicionamiento, singular, pivoteo, escalamiento), Gauss-Jordan, 9.6 con el Jacobiano, respuestas modelo y autoevaluación. **Sin par en `teoria/`**: su fuente es `chapra-parte3/` | Máxima |
| `parciales-2026/parcial-2/teoria/RESUMEN-parcial-2.md` | **Resumen único para la víspera**: TD, Fourier, definiciones de Chapra 9, EDO, errores típicos, diagrama de decisión y checklist de la mañana | Máxima |

**Mitad 2 — Chapra:**

| Archivo | Qué es | Utilidad |
|---|---|---|
| `chapra-parte3/PLAN.md` | Índice de la Parte 3 completa: 12 puntos. Para el Parcial 2 solo aplican los puntos 4 y 5 | Alta |
| `Chapra-metodos-numericos-para-ingenieros.pdf` | **Libro base actual** (5ª ed. en español). Parte 3 = pp. 233–351 | Máxima |
| `chapra-parte3/00-contexto-parte3.md` | Mapa comentado de la Parte 3: fórmulas, diagrama de decisión, qué practicar | Máxima |
| `chapra-parte3/01-eliminacion-de-gauss.md` | Método + Ejemplo 9.5 resuelto paso a paso, pivoteo (Ej. 9.9), errores típicos y un ejercicio de práctica con respuesta | Máxima |
| `chapra-parte3/02-metodos-de-eliminacion.md` | La familia completa de métodos exactos (gráfico, Cramer, Gauss, pivoteo, Gauss-Jordan, LU, Thomas, Cholesky): qué los diferencia, el mismo sistema por Gauss y Gauss-Jordan, conteo de FLOP | Máxima |

**Mitad 1 — Señales (el cap. 5 y el 7 son tema activo del Parcial 2):**

| Archivo | Qué es | Utilidad |
|---|---|---|
| `Analisis-de-sistemas-y-señales.pdf` | Libro de la primera mitad (Mata Hernández, UNAM 2017) | Alta para Señales |
| `parciales-2026/parcial-1/parcial-1.jpeg` + `parcial-1-2026-resuelto.md` | Parcial 1 de 2026 y su resolución paso a paso | Alta para Señales |
| `parciales-2026/parcial-1/Recuperatorio-parcial-1.jpg` + `recuperatorio-1-2026-resuelto.md` | Recuperatorio y su resolución | Alta para Señales |
| `parciales-2026/parcial-1/simulacro-*.md` | Simulacros con resolución | Práctica |
| `Guia_Analisis_Numerico_Parciales.md` | Guía extensa del alumno. Muy buena en Laplace/complejos | Alta para Señales |
| `Parcial/Parciales-resueltos.docx` | 3 parciales de 2025 resueltos + estrategias | Consulta |
| `Parcial/*.jpg`, `*.jpeg` | Enunciados originales de los parciales de 2025 | Consulta |
| `Parcial/Parciales_.pdf` | Redundante con la segunda mitad del docx | Baja |
| `Parcial/laplace.pdf` | Tabla de Laplace escaneada (solo imagen) | Consulta |
| `Oppenheim ... Signals & Systems` + `[SOLUTION]` | Bibliografía complementaria, en inglés | Ejercicios extra |
| `Clase_1.docx`, `Clase_29-5-25.docx` | Apuntes de clase mínimos. El de 29/5 cubre convolución gráfica | Baja |
| `Parcial/*.m4a` | Grabaciones de clase (~200 MB) | **No transcribibles acá** |

## Herramientas disponibles en este entorno

- **No hay Python, Node, MATLAB ni Octave.** No proponer scripts para verificar cuentas.
  Esto pesa más en la mitad de Chapra, donde la tentación de "lo verifico con código" es
  constante: **las cuentas van a mano, igual que en el parcial.**
- `pdftotext` (mingw64) sirve para el **libro de Chapra** (offset: página impresa + 24 =
  página del PDF), para el libro UNAM y para `Parciales_.pdf`. **No sirve** para
  `laplace.pdf` ni para los jpg/jpeg (escaneos sin capa de texto): esos se leen con la
  herramienta Read, que los interpreta como imagen.
- Los `.docx` se leen con `unzip` + limpieza de `word/document.xml`. Las fórmulas OMML
  quedan como texto concatenado y a veces pierden símbolos — contrastar siempre contra el
  enunciado original en imagen.
- Las grabaciones `.m4a` no se pueden transcribir acá.
- **Cuidado con heredocs en Bash** para escribir estos `.md`: el contenido matemático los
  rompe. Usar la herramienta Write.

## Cómo ayudar en esta carpeta

- **Primero, ubicar el ejercicio en una de las dos mitades** y decirlo. Si tiene `h(t)`,
  `H(s)`, `u(t)` o `δ(t)` es Señales; si tiene matrices, pivotes o iteraciones es Chapra.
  No mezclar notaciones ni libros.
- **Resolver siempre paso a paso numerado** ("Paso 1... Paso 2..."), mostrando el álgebra
  intermedia. Es el formato que la cátedra espera en la hoja y el que el alumno ya usa.
  En Chapra eso significa mostrar **la matriz aumentada después de cada eliminación**, o
  **cada iteración completa** con su `ε_a`, no solo el resultado.
- Cerrar cada resolución con un **chequeo**:
  - *Señales:* evaluar en `t=0` contra la condición inicial, verificar continuidad en las
    fronteras de tramos, o `lim_{t→∞} y(t) = lim_{s→0} s·Y(s)` si el sistema es estable.
  - *Chapra:* **sustituir la solución en las ecuaciones originales**. Para LU, verificar
    que `[L][U] = [A]`; para la inversa, que `[A][A]⁻¹ = [I]`; para Gauss-Seidel, mirar si
    `ε_a` está bajando de verdad.
- Material nuevo va en la carpeta que corresponde: lo del **Parcial 2 de Señales**
  (caps. 5 y 7) → `parciales-2026/parcial-2/`; lo de **Chapra** → `chapra-parte3/`; lo
  del Parcial 1 → `parciales-2026/parcial-1/`.
- Los `.md` que lee el alumno van escritos para **mdreader** (ver el CLAUDE.md global):
  `[TOC]`, KaTeX, bloques `mermaid` y `grafico`, sin HTML ni notas al pie.

## Escribir para que lo lea el TTS de mdreader (`resumenes-hablados/`)

El lector **lee en voz alta** encabezados, párrafos, listas, citas, tablas, fórmulas
KaTeX (en línea y en bloque) y bloques `grafico` (los describe enteros: tipo, título,
series, máximo, mínimo y tendencia). **No lee** `mermaid` ni bloques de código (solo
anuncia "Diagrama." / "Código.") ni el texto `~~tachado~~`.

Reglas verificadas contra el motor de voz del sitio desplegado:

- **Tablas:** más de **15 filas** de cuerpo y la saltea entera. Si **todos** los
  encabezados terminan en `…`, cada fila se lee como una sola oración corrida
  ("El método Euler, cuesta por paso una evaluación, …"); si falta uno, se lee
  "Encabezado: celda" y queda cortado. Poner `…` en todos o en ninguno.
- **Decimales con punto** (`0.5`), nunca `0{,}5`: con la coma de KaTeX dice dos números.
- **Nada de rutas ni barras en la prosa:** una `/` suelta se lee "barra". Los nombres de
  archivo van descritos en palabras.
- **`\lvert…\rvert` y `|…|`** se leen "valor absoluto de X, fin del valor absoluto", y
  **dos pares en la misma fórmula se rompen** (el segundo se come la apertura). Un par
  por fórmula como máximo, y en la prosa decir "la magnitud de".
- **`\longleftrightarrow` no está soportado** (lo deletrea). Usar `\leftrightarrow`
  ("equivale a"), `\Longleftrightarrow` ("si y solo si") o `\Longrightarrow` ("implica").
- **Máximo 4 series por gráfico:** de la quinta en adelante dice "Y 1 serie más" sin
  describirla.
- Sí se leen bien: `\begin{cases}`, `\sum` con límites, `\frac`, `\angle`,
  `\operatorname{Re}`, `\tfrac`, `\text{}`, `\cdots`.
- `y` se pronuncia **"i griega"** a propósito, y hay un diccionario de apellidos
  (Laplace → "Laplás", Fourier → "Furié", Euler → "Óiler", Gauss → "Gáus", Runge →
  "Rungue"). No se puede cambiar desde el documento.
- Guardar en **UTF-8 sin BOM**. Ojo: `Set-Content -Encoding utf8` de PowerShell 5.1
  **agrega BOM** y rompe el primer encabezado.

**Cómo verificar antes de dar por buena una tanda:** abrir el lector en el navegador y
correr `vozDecirFormula(tex, 'es')` sobre todas las fórmulas del archivo, y
`render(md).html` + `vozRecolectar(div, dest)` + `vozFinalizar(e, T)` sobre las tablas.
Para los gráficos, `leerGrafico(src)` y después `vozDecirGrafico(g, 'es')`.
