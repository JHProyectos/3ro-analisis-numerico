# Plan de estudio — Parte 3 de Chapra

[TOC]

## Aviso: para el Parcial 2 este plan no manda

El **5/11/2026** se confirmó el alcance del Parcial 2 (25/11, 17:00): de Chapra entra
**solo el capítulo 9**, secciones **1, 2, 3, 4, 6 y 7**, y **como teoría**. No entran los
capítulos 10, 11 ni 12.

Qué significa para este plan:

| Punto | ¿Entra en el Parcial 2? |
|---|---|
| 1, 2, 3 (hechos) | ✅ cubren 9.1, 9.2 y 9.7 |
| **4** Dificultades (9.3, 9.4) | ✅ **falta hacerlo** |
| **5** Gauss-Jordan e inversa (9.7) | ⚠️ solo la parte de Gauss-Jordan |
| 6 LU · 7 Inversa · 8 Condición | ❌ |
| 9 Thomas y Cholesky · 10 Gauss-Seidel | ❌ |
| 11 Casos · 12 Repaso | ❌ |

**Falta además la sección 9.6 (sistemas de ecuaciones no lineales), que no tiene punto en
este plan.** Se cubre en el punto 8 del plan del parcial.

> Mientras falte para el 25/11, el índice vivo es
> **`parciales-2026/parcial-2/PLAN-parcial-2.md`**. Este plan vuelve a mandar después.

## Cómo funciona este plan

Un **punto por sesión**. Cada punto cubre un tema completo, se puede hacer de una sentada,
y deja un `.md` numerado en esta misma carpeta.

- Los puntos están **en orden de dependencia**: cada uno se apoya en los anteriores.
- Al terminar uno, marcar su casilla acá y anotar el archivo que dejó.
- No hace falta hacerlos todos para rendir. Al final hay un **camino mínimo** por si el
  tiempo aprieta.

### Para retomar en otra sesión

Abrir una sesión nueva en esta carpeta y escribir:

> **"Seguimos con el plan de Chapra, punto N."**

El `CLAUDE.md` de la carpeta apunta a este archivo, así que la sesión nueva va a leerlo
sola y a saber qué se hizo y qué sigue. Si no te acordás en qué punto quedaste, alcanza
con:

> **"¿En qué punto del plan de Chapra quedamos?"**

## Estado

- [x] **1.** Contexto general de la Parte 3 → `00-contexto-parte3.md`
- [x] **2.** Eliminación de Gauss → `01-eliminacion-de-gauss.md`
- [x] **3.** La familia de métodos exactos → `02-metodos-de-eliminacion.md`
- [x] **4.** Dificultades: singular, mal condicionado, escalamiento → `03-dificultades-y-condicion.md`
- [ ] **5.** Gauss-Jordan y la inversa a mano
- [ ] **6.** Descomposición LU
- [ ] **7.** La matriz inversa por LU y qué significa
- [ ] **8.** Normas y número de condición
- [ ] **9.** Matrices especiales: Thomas y Cholesky
- [ ] **10.** Gauss-Seidel, Jacobi, convergencia y relajación
- [ ] **11.** Casos de ingeniería (cap. 12)
- [ ] **12.** Repaso integrador y simulacro

## Antes de seguir: una decisión pendiente

**No sabemos si la cátedra ya dio las Partes 1 y 2 de Chapra** (errores de redondeo y
cifras significativas; raíces de ecuaciones). La Parte 3 las usa de refilón:

- El criterio de paro de Gauss-Seidel (punto 10) **es** el error relativo porcentual de la
  Parte 1.
- Toda la discusión de redondeo y cifras significativas (punto 4) se apoya en el cap. 3.

Si no las dieron, conviene intercalar media sesión de repaso de **cifras significativas y
error relativo** antes del punto 4. Preguntale al profe o fijate en el programa, y anotalo
acá cuando lo sepas.

## Los puntos, uno por uno

### 1. Contexto general de la Parte 3 ✅

**Deja:** `00-contexto-parte3.md`
**Cubre:** qué problema resuelve toda la parte, el mapa de los caps. 9 a 12, el álgebra
matricial que se da por sabida (PT3.2), los 14 objetivos de la tabla PT3.1, y un diagrama
de decisión para elegir método.

### 2. Eliminación de Gauss ✅

**Deja:** `01-eliminacion-de-gauss.md`
**Cubre:** las dos fases, el Ejemplo 9.5 resuelto paso a paso con matriz aumentada, el
determinante desde la triangular, por qué el pivoteo importa (Ejemplo 9.9), errores
típicos y un ejercicio de práctica con respuesta.

### 3. La familia de métodos exactos ✅

**Deja:** `02-metodos-de-eliminacion.md`
**Cubre:** gráfico, Cramer, eliminación de incógnitas, Gauss simple, Gauss con pivoteo,
Gauss-Jordan y LU; el mismo sistema resuelto por Gauss y por Gauss-Jordan en paralelo; el
conteo de FLOP y por qué la eliminación se lleva el 99 % del trabajo.

---

### 4. Dificultades: singular, mal condicionado, escalamiento

**Libro:** 9.3 (p. 261) y 9.4 (p. 267) · **Dejó:** `03-dificultades-y-condicion.md` (4/12/2026, como punto 7 del plan del Parcial 2)

**Qué cubre:**

- División entre cero y cómo el pivoteo la evita.
- **Singular vs mal condicionado**: la diferencia exacta, la imagen gráfica de cada uno y
  su relación con el determinante.
- Cómo el determinante detecta la singularidad durante la eliminación.
- **Escalamiento**: para qué sirve, y por qué conviene usarlo solo como criterio de
  pivoteo y no para las cuentas.
- Pivoteo completo vs parcial (objetivo 5 de la tabla PT3.1).

**Por qué va acá:** es el "por qué" de todo lo que hiciste en los puntos 2 y 3. Sin esto,
el pivoteo es una receta sin razón.

**Pedilo así:** *"Punto 4 del plan: las dificultades de los métodos de eliminación."*

### 5. Gauss-Jordan y la inversa a mano

**Libro:** 9.7 (p. 277) · **Dejaría:** `04-gauss-jordan-e-inversa.md`

**Qué cubre:**

- Gauss-Jordan completo con un ejemplo propio (no el ya resuelto en el punto 3).
- El barrido $[A\,|\,I] \rightarrow [I\,|\,A^{-1}]$ para sacar la inversa a mano.
- La respuesta armada a la pregunta de examen "Gauss vs Gauss-Jordan, cuál es más
  eficiente".

**Pedilo así:** *"Punto 5 del plan: Gauss-Jordan y la matriz inversa a mano."*

### 6. Descomposición LU

**Libro:** 10.1 (p. 282) · **Dejaría:** `05-descomposicion-lu.md`

**Qué cubre:**

- Por qué existe LU: separar lo que depende de $[A]$ de lo que depende de $\{b\}$.
- **Doolittle** (unos en la diagonal de $[L]$, sale de Gauss) y **Crout** (unos en $[U]$).
- Un ejemplo $3\times3$ resuelto con **dos lados derechos distintos**, que es donde se ve
  la ganancia.
- Verificación $[L][U] = [A]$.
- Cómo se incorpora el pivoteo a LU.

**Por qué va acá:** es el centro del cap. 10 y de ahí cuelgan los puntos 7, 8 y 9.

**Pedilo así:** *"Punto 6 del plan: descomposición LU."*

### 7. La matriz inversa por LU y qué significa

**Libro:** 10.2 (p. 292) · **Dejaría:** `06-matriz-inversa.md`

**Qué cubre:**

- Calcular $[A]^{-1}$ resolviendo $[A]\{x\} = \{e_j\}$ para cada columna de la identidad.
- Por qué LU es el método natural para esto.
- **La interpretación física** (objetivo 9): $a^{-1}_{ij}$ es la respuesta del componente
  $i$ a un estímulo unitario en $j$. Esto es lo que la cátedra puede preguntar como
  concepto.
- Verificación $[A][A]^{-1} = [I]$.

**Pedilo así:** *"Punto 7 del plan: la matriz inversa."*

### 8. Normas y número de condición

**Libro:** 10.3 (p. 297) · **Dejaría:** `07-normas-y-condicion.md`

**Qué cubre:**

- Qué es una **norma** y las que usa el libro (de renglón, de columna, de Frobenius).
- $\text{Cond}[A] = \|A\|\cdot\|A^{-1}\| \geq 1$.
- La regla práctica: con $\text{Cond}[A] \approx 10^c$ y $t$ cifras significativas, la
  solución vale hasta $t-c$ cifras.
- Cómo se conecta con el mal condicionamiento del punto 4.

**Pedilo así:** *"Punto 8 del plan: normas y número de condición."*

### 9. Matrices especiales: Thomas y Cholesky

**Libro:** 11.1 (p. 305) · **Dejaría:** `08-matrices-especiales.md`

**Qué cubre:**

- Sistemas **bandeados**, $BW$ y $HBW$.
- **Algoritmo de Thomas** para tridiagonales, con un ejemplo resuelto (Ejemplo 11.1).
- **Cholesky** para simétricas, $[A]=[L][L]^T$, con las fórmulas de recurrencia y el
  Ejemplo 11.2.
- Qué es una matriz **definida positiva** y por qué con ella no hace falta pivotear.

**Pedilo así:** *"Punto 9 del plan: Thomas y Cholesky."*

### 10. Gauss-Seidel, Jacobi, convergencia y relajación

**Libro:** 11.2 (p. 310) · **Dejaría:** `09-gauss-seidel.md`

**Qué cubre:**

- El cambio de filosofía: de exacto a iterativo.
- **Gauss-Seidel vs Jacobi**: la diferencia es cuándo se usa el valor nuevo.
- El criterio de paro con $\varepsilon_a$ y el Ejemplo 11.3 iterado a mano.
- **Dominancia diagonal** y qué hacer si no se cumple (reordenar filas).
- **Relajación**: bajorrelajación, sobrerrelajación (SOR) y cuándo cada una.

**Por qué es el punto más pesado:** es el único método de otra familia, y la cátedra suele
pedir "haga tres iteraciones y calcule el error". Vale por dos.

**Pedilo así:** *"Punto 10 del plan: Gauss-Seidel."*

### 11. Casos de ingeniería

**Libro:** cap. 12 (p. 327) · **Dejaría:** `10-casos-de-ingenieria.md`

**Qué cubre:** cómo se *arma* el sistema a partir de un problema físico, que es la mitad
del ejercicio que nadie practica. Prioridad: **12.3 circuitos con resistores** (leyes de
Kirchhoff → sistema lineal), que es el más cercano a Sistemas y el candidato más probable
a caer. Después 12.1 reactores y 12.4 masa-resorte.

**Pedilo así:** *"Punto 11 del plan: los casos de ingeniería, arrancando por circuitos."*

### 12. Repaso integrador y simulacro

**Libro:** Epílogo PT3.4–PT3.6 (p. 349) · **Dejaría:** `11-repaso-y-simulacro.md`

**Qué cubre:**

- Las tablas PT3.2 y PT3.3 del libro, que resumen todo.
- Un recorrido por los **14 objetivos** de la tabla PT3.1 como lista de control.
- Un **simulacro de parcial** con cuatro ejercicios y su resolución, al estilo de los
  simulacros de `parciales-2026/`.

**Pedilo así:** *"Punto 12 del plan: repaso y simulacro."*

## El orden y por qué

```mermaid
flowchart TD
    P1["1. Contexto"] --> P2["2. Gauss"]
    P2 --> P3["3. Familia de metodos"]
    P3 --> P4["4. Dificultades"]
    P4 --> P5["5. Gauss-Jordan e inversa"]
    P4 --> P6["6. LU"]
    P6 --> P7["7. Inversa por LU"]
    P7 --> P8["8. Normas y condicion"]
    P6 --> P9["9. Thomas y Cholesky"]
    P4 --> P10["10. Gauss-Seidel"]
    P8 --> P12["12. Repaso y simulacro"]
    P9 --> P12
    P10 --> P12
    P5 --> P12
    P11["11. Casos de ingenieria"] --> P12
```

Las tres ramas que salen del punto 4 son **independientes entre sí**: se pueden hacer en
cualquier orden. El punto 11 tampoco depende de nada y se puede intercalar donde sea.

## Camino mínimo si el tiempo aprieta

Si hay que rendir con poco margen, el orden de prioridad es:

1. **Punto 2** (Gauss con pivoteo) — hecho. Es lo que más probablemente caiga.
2. **Punto 6** (LU) — el centro del cap. 10.
3. **Punto 10** (Gauss-Seidel) — el único método iterativo, muy tomable.
4. **Punto 4** (dificultades) — da las respuestas conceptuales.
5. **Punto 12** (simulacro) — para medir dónde estás parado.

Lo que se puede saltear sin drama: punto 8 (condición) y punto 11 (casos), que son más de
comprensión que de cuenta.

## Bitácora

Anotá acá lo que vaya apareciendo: fechas de parcial, lo que diga el profe sobre el
alcance, temas que agregue o saque.

| Fecha | Qué pasó |
|---|---|
| 22/10/2026 | La cátedra arranca la Parte 3 de Chapra. Se hacen los puntos 1, 2 y 3. |
| 05/11/2026 | Se confirma el alcance del Parcial 2 (25/11, 17:00): de Chapra solo el cap. 9 (secciones 1, 2, 3, 4, 6 y 7) y como **teoría**. Los caps. 10 a 12 quedan afuera, así que los puntos 6 a 12 de este plan no son prioridad hasta después del parcial. Aparece un hueco: la sección 9.6 (no lineales) no tiene punto acá. El índice activo pasa a ser `parciales-2026/parcial-2/PLAN-parcial-2.md`. |
| | |
