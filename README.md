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

Los dos parciales ya se rindieron:

| Parcial | Fecha | Qué tomó |
|---|---|---|
| Parcial 1 + recuperatorio | sept. 2026 | Señales caps. 3 y 4: entrada cero / estado cero, convolución continua, Laplace |
| Parcial 2 | 25/11/2026 | Señales cap. 5 y 7.1–7.4 como práctica · Chapra como teoría |

**Tema activo: el recuperatorio del Parcial 2.** El punto de partida es
[parcial-2-2026-resuelto.md](parciales-2026/parcial-2/parcial-tomado/parcial-2-2026-resuelto.md),
que tiene el enunciado real resuelto, la comparación con lo que se había preparado y los
dos temas que entraron sin estar en el alcance anunciado (los espectros de magnitud y fase
de la sección 7.4, y los métodos numéricos para EDO de la Parte 7 de Chapra).

## Qué hay en cada carpeta

| Ruta | Contenido |
|---|---|
| `parciales-2026/parcial-1/` | Parcial 1 y recuperatorio de 2026 con sus resoluciones paso a paso, más tres simulacros |
| `parciales-2026/parcial-2/parcial-tomado/` | El enunciado real del 25/11, su resolución y el PDF para imprimir |
| `parciales-2026/parcial-2/teoria/` | Cinco resúmenes numerados (ecuaciones en diferencias, convolución discreta, respuestas en TD, función propia, serie de Fourier) y el Ejemplo 7.6 explicado |
| `parciales-2026/parcial-2/simulacros/` | Seis simulacros con resolución: los 1 a 3 de cinco ejercicios, los 4 a 6 con el molde real de cuatro |
| `chapra-parte3/` | Mitad 2. Mapa de la Parte 3 de Chapra, eliminación de Gauss y la familia de métodos de eliminación |
| `Parcial/` | Parciales de 2025 y previos, cuando el Parcial 1 abarcaba todo el programa |
| raíz | Los PDFs de los libros, las guías del alumno y los apuntes de clase |

Los planes de estudio son los índices vivos de cada mitad:
[PLAN-parcial-2.md](parciales-2026/parcial-2/PLAN-parcial-2.md) para Señales y
[chapra-parte3/PLAN.md](chapra-parte3/PLAN.md) para Chapra.

Cada subcarpeta del Parcial 2 trae además un PDF con todos sus `.md` juntos, para imprimir.

## Cómo leer los `.md`

Están escritos para **mdreader-pwa** (https://mdreader.jhproyectos.com.ar): usan `[TOC]`,
fórmulas KaTeX, diagramas `mermaid` y bloques `grafico`. En GitHub algunas de esas
funciones se ven como texto crudo.

## Lo que no está acá

Las grabaciones de clase (`.m4a`, unos 200 MB) quedaron fuera del repo: una sola pesa
168 MB y GitHub no acepta archivos de más de 100 MB. Siguen en la carpeta de OneDrive.
