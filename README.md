# Hekatan Web (MathCanvas)

**Editor de memorias de cálculo para el navegador: texto, unidades, matrices, ecuaciones y diagramas en una sola hoja (TypeScript + Vite + Eigen WASM).**


> **Proyecto en pausa · On hold.** Para usar hoy · To use today:
> - [Hekatan Math Studio](https://giorgioburbanelli89.github.io/hekatan-mathstudio-web/) — ecuaciones por nodos, simbólico, gráficas y CAD en el navegador.
> - [Hekatan Code](https://giorgioburbanelli89.github.io/hekatan-code/) — una hoja en 20+ lenguajes (incluye Calcpad, MATLAB, Python, C++).
> - [Hekatan LISP](https://giorgioburbanelli89.github.io/hekatan-lisp/) — hojas simbólicas con ES/EN/RU.

---

## Español

### La idea
Hekatan Calc empezó como fork de [Calcpad](https://codeberg.org/proektsoft/Calcpad) (PROEKTSOFT EOOD). Hekatan Web lo reescribe en TypeScript/Vite para el navegador:
- **Operador `&`** para anotar la unidad de un resultado sin cambiar el cálculo.
- **Bloques `@{…}`**: ecuaciones simbólicas `@{eq}`, diagramas CAD 2D/3D `@{draw}`, escenas three.js `@{three}`.
- **Motor**: math.js + solver Eigen C++/WASM (LU dispersa, Cholesky, SVD, valores propios).
- **5 temas visuales** (Classic, Hekatan, LaTeX, Gabriola, Mathcad).

Inspiración: *Matrix Structural Analysis* (Paz y Leigh), los libros de Edward L. Wilson y el marco FEM [awatif](https://github.com/madil4/awatif) (Mohamed Adil), base del solver Eigen WASM.

Los ejemplos completos (pórtico de rejilla por rigidez directa, integración de Gauss, análisis modal, matrices, estadística) están en [docs/EJEMPLOS.md](docs/EJEMPLOS.md); el detalle técnico, en [docs/TECNICO.md](docs/TECNICO.md).

---

## English

**Browser editor for engineering calculation reports — text, units, matrices, equations and diagrams in one sheet (TypeScript + Vite + Eigen WASM).**

- `&` unit-annotation operator; `@{eq}`, `@{draw}`, `@{three}` blocks; math.js + Eigen WASM solver; 5 visual themes.
- Started as a Calcpad fork (PROEKTSOFT EOOD); Eigen WASM solver based on awatif (Mohamed Adil).
- No public live demo at the moment — use Hekatan Math Studio, Hekatan Code or Hekatan LISP (links above).

---

## Familia Hekatan · Hekatan family
| Programa | Para qué · What for | Abrir |
|---|---|---|
| **Hekatan Struct** | Estructuras FEM · structural FEM | [web](https://giorgioburbanelli89.github.io/hekatan-struct-lineal/workspace/) |
| **Hekatan Geotechnic** | Taludes y muros (GeoFEM) · slopes & walls | [web](https://giorgioburbanelli89.github.io/hekatan-geotechnic/) |
| **Hekatan CAE (demos)** | Conexiones y piezas, resultados ya calculados · connections, precomputed results | [web](https://giorgioburbanelli89.github.io/hekatan-cae-demos/) |
| **Hekatan LISP** | Hojas de cálculo simbólicas · symbolic worksheets | [web](https://giorgioburbanelli89.github.io/hekatan-lisp/) |
| **Hekatan Math Studio** | Ecuaciones por nodos, simbólico, CAD · node-based equations | [web](https://giorgioburbanelli89.github.io/hekatan-mathstudio-web/) |
| **Hekatan Lab** | MATLAB `.m` → reporte · MATLAB `.m` → report | [web](https://giorgioburbanelli89.github.io/hekatan-lab/) · [Windows](https://github.com/GiorgioBurbanelli89/hekatan-lab/releases/latest) |
| **Hekatan Code** | Una hoja en 20+ lenguajes · one sheet, 20+ languages | [web](https://giorgioburbanelli89.github.io/hekatan-code/) |
| **Hekatan Modelos** | Formatos de archivo para escribir modelos (también con IA) · file formats | [repo](https://github.com/GiorgioBurbanelli89/hekatan-modelos) |

## Canales · Channels
[YouTube @hekatanengineers](https://www.youtube.com/@hekatanengineers) ·
[Telegram Hekatan Engineers](https://t.me/+q4ncaHE85t43Yjgx) ·
[LinkedIn — Jorge Burbano](https://www.linkedin.com/in/jorge-burbano-037444113/)

## Créditos y licencia · Credits & license
Calcpad (PROEKTSOFT EOOD), awatif (Mohamed Adil), Eigen, math.js, three.js, Vite, OpenSees (conceptos).
MIT, según el README actual.
