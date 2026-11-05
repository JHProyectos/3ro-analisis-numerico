# Análisis Numérico — UTN FRVT, 3er año

Carpeta de estudio de **Análisis Numérico** (Ingeniería en Sistemas de Información).
No es un repositorio de código: son apuntes, parciales resueltos y bibliografía.

La materia tiene **dos mitades con libros distintos**:

| | Mitad 1 — Señales y Sistemas | Mitad 2 — Métodos numéricos |
|---|---|---|
| Cuándo | hasta septiembre de 2026 | desde el 22/10/2026 |
| Libro | Mata Hernández, *Análisis de sistemas y señales* | Chapra & Canale, *Métodos numéricos para ingenieros*, 5ª ed. |
| Temas | entrada cero / estado cero, convolución, Laplace, polos | Gauss, pivoteo, LU, inversa, Gauss-Seidel |
| Estado | ya evaluada (Parcial 1 + recuperatorio) | tema activo |

El detalle completo —notación de cada libro, temario, formulario, errores típicos y
erratas detectadas— está en [CLAUDE.md](CLAUDE.md).

## Qué hay en cada carpeta

| Ruta | Contenido |
|---|---|
| `chapra-parte3/` | Mitad 2. Mapa de la Parte 3 de Chapra, eliminación de Gauss y la familia de métodos de eliminación |
| `parciales-2026/` | Mitad 1. Parcial 1 y recuperatorio de 2026 con sus resoluciones paso a paso, más tres simulacros |
| `Parcial/` | Parciales de 2025 y previos, cuando el Parcial 1 abarcaba todo el programa |
| raíz | Los PDFs de los libros, las guías del alumno y los apuntes de clase |

## Cómo leer los `.md`

Están escritos para **mdreader-pwa** (https://mdreader.jhproyectos.com.ar): usan `[TOC]`,
fórmulas KaTeX, diagramas `mermaid` y bloques `grafico`. En GitHub algunas de esas
funciones se ven como texto crudo. También hay una copia del lector en `lector-md.html`.

## Lo que no está acá

Las grabaciones de clase (`.m4a`, unos 200 MB) quedaron fuera del repo: una sola pesa
168 MB y GitHub no acepta archivos de más de 100 MB. Siguen en la carpeta de OneDrive.
