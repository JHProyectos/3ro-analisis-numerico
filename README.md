# Análisis Numérico — UTN FRVT, 3er año

Carpeta de estudio de **Análisis Numérico** (Ingeniería en Sistemas de Información).
No es un repositorio de código: son apuntes, parciales resueltos y bibliografía.

La materia tiene **dos mitades con libros distintos**:

| | Mitad 1 — Señales y Sistemas | Mitad 2 — Métodos numéricos |
|---|---|---|
| Cuándo | hasta septiembre de 2026 | desde el 22/10/2026 |
| Libro | Mata Hernández, *Análisis de sistemas y señales* | Chapra & Canale, *Métodos numéricos para ingenieros*, 5ª ed. |
| Temas | entrada cero / estado cero, convolución, Laplace, polos, tiempo discreto, serie de Fourier | Gauss, pivoteo, LU, inversa, Gauss-Seidel, métodos para EDO |
| Evaluada en | Parcial 1 (+ recuperatorio) y Parcial 2 | Parcial 2 |

El detalle completo —notación de cada libro, temario, formulario, errores típicos y
erratas detectadas— está en [CLAUDE.md](CLAUDE.md).

## Estado

**Tema activo: el recuperatorio del Parcial 2.** El punto de partida es
[parcial-2-2026-resuelto.md](parciales-2026/parcial-2/parcial-tomado/parcial-2-2026-resuelto.md),
que tiene el enunciado real del 25/11 resuelto, la comparación con lo que se había
preparado y los dos temas que entraron sin estar en el alcance anunciado: los espectros de
magnitud y fase de la sección 7.4, y los métodos numéricos para EDO de la Parte 7 de
Chapra.

| Parcial | Fecha | Qué tomó |
|---|---|---|
| Parcial 1 + recuperatorio | sept. 2026 | Señales caps. 3 y 4: entrada cero / estado cero, convolución continua, Laplace |
| Parcial 2 | 25/11/2026 | Señales cap. 5 y 7.1–7.4 como práctica · Chapra como teoría |

## El material de estudio son los resúmenes hablados

Desde el **8/12/2026**, los apuntes de estudio son **únicamente** los de
[`parciales-2026/parcial-2/resumenes-hablados/`](parciales-2026/parcial-2/resumenes-hablados).
Están escritos para **escucharlos** con el TTS de mdreader: voz de profesor, analogías,
fórmulas numeradas y explicaciones largas, sin diagramas ni bloques de código, que el
lector no pronuncia.

Son nueve apuntes y un resumen:

| Apunte | Tema |
|---|---|
| `01-ecuaciones-en-diferencias.md` | notación en tiempo discreto, orden, método recursivo, deltas y escalones |
| `02-convolucion-discreta.md` | la suma de convolución, de dónde salen sus límites, el atajo de las deltas |
| `03-respuestas-tiempo-discreto.md` | ecuación característica en `z`, entrada cero, estado cero y estabilidad |
| `04-funcion-propia.md` | función propia y valor propio, magnitud multiplica y fase suma |
| `05-serie-de-fourier.md` | las tres formas de la serie y los puentes entre ellas |
| `06-propiedades-serie-fourier.md` | propiedades, Parseval y los espectros de magnitud y fase |
| `07-edo-numericas.md` | Euler, Heun, punto medio y Runge-Kutta |
| `08-eliminacion-de-gauss.md` | el capítulo 9 de Chapra entero, con un ejercicio resuelto |
| `ejemplo-7-6-explicado.md` | la serie de Fourier de la señal cuadrada, paso a paso |
| `RESUMEN-parcial-2.md` | el repaso de la víspera, con todo lo anterior comprimido |

Las fórmulas llevan **numeración propia**: "fórmula 5.3" es la tercera del apunte cinco.
Los apuntes no mandan al libro.

## Qué hay en cada carpeta

| Ruta | Contenido |
|---|---|
| `parciales-2026/parcial-2/resumenes-hablados/` | **el material de estudio** |
| `parciales-2026/parcial-2/simulacros/` | siete simulacros con resolución: los 1 a 3 de cinco ejercicios, los 4 en adelante con el molde real de cuatro |
| `parciales-2026/parcial-2/parcial-tomado/` | el enunciado real del 25/11, su resolución y el PDF para imprimir |
| `parciales-2026/parcial-1/` | Parcial 1 y recuperatorio de 2026 con sus resoluciones, más tres simulacros |
| `Parcial/` | parciales de 2025 y previos, cuando el Parcial 1 abarcaba todo el programa |
| `obsoletos/` | material archivado que ya no se usa; ver [LEEME.md](obsoletos/LEEME.md) |
| raíz | los PDFs de los libros, la guía del alumno y los apuntes de clase |

## Cómo leer los `.md`

Están escritos para **mdreader-pwa** (https://mdreader.jhproyectos.com.ar): usan fórmulas
KaTeX y, en algunos archivos, `[TOC]` y bloques `grafico`. En GitHub algunas de esas
funciones se ven como texto crudo.

## Lo que no está acá

Las grabaciones de clase (`.m4a`, unos 200 MB) quedaron fuera del repo: una sola pesa
168 MB y GitHub no acepta archivos de más de 100 MB. Siguen en la carpeta de OneDrive.
