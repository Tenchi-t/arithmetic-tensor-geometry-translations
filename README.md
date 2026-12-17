# Introduction to Arithmetic Tensor Geometry — Open Translations

Collaborative multilingual repository of the study notes **“Introduction to Arithmetic Tensor Geometry”**, featuring self-contained `.tex` sources (TikZ diagrams, no external images required) and compiled `.pdf` documents.

> **Original Author Credit & Terms of Use:**  
> This material is based on the original Japanese work by **Kentaro Okamoto (岡本健太郎 / Zeta-walker)**:  
> 🔗 **https://zeta-walker.github.io/math-notes/arithmetic-tensor-geometry-intro.pdf** ([GitHub: Zeta-walker/math-notes](https://github.com/Zeta-walker/math-notes))  
> Per the author's terms of use, the PDF and TeX sources may be freely used, shared, modified, and translated into any language for learning and educational purposes, provided the credit above is included and any modifications are explicitly noted. *(The Spanish edition is translated and conceptually revised from the December 16, 2026 release.)*

---

## Available Languages

| Code | Language | `.tex` Source | `.pdf` Document | Maintainers & Notes |
| :--- | :--- | :--- | :--- | :--- |
| `ja` | Japanese (Original) | [`ja/arithmetic-tensor-geometry-intro.tex`](ja/arithmetic-tensor-geometry-intro.tex) | *(see [Zeta-walker/math-notes](https://github.com/Zeta-walker/math-notes) or compile with up-to-date `xelatex`)* | **Original author:** Kentaro Okamoto / Zeta-walker ([Zeta-walker/math-notes](https://github.com/Zeta-walker/math-notes)) |
| `es` | Spanish | [`es/arithmetic-tensor-geometry-intro.tex`](es/arithmetic-tensor-geometry-intro.tex) | [`es/arithmetic-tensor-geometry-intro.pdf`](es/arithmetic-tensor-geometry-intro.pdf) | **Translation & conceptual review:** Frederic Álvez ([x.com/Tenchi](https://x.com/Tenchi)), assisted by **Gemini 4 Neon** |
| `en` | English | *Coming soon* | *Coming soon* | Planned — contributors welcome! |

> **English version coming soon!** If you would like to help accelerate the English translation or add your own language, please check [CONTRIBUTING.md](CONTRIBUTING.md) or open an Issue / Pull Request.

---

## Transparency on Sources, Rigor, and Process

To uphold maximum scientific and editorial clarity:

1. **Primary mathematical source**: The Spanish translation and conceptual review use the original preprint *Arithmetic tensor geometry* (OpenAI, dated December 9, 2026; December 11–12 release) as the primary reference whenever there is any discrepancy with secondary notes (such as *Arithmetic Tensor Geometry Done Right*).
2. **Peer-review status**: Throughout the notes, we explicitly distinguish between:
   - **Self-contained classical results** (proved step by step in the text).
   - **Cited deep theorems** from prior literature (e.g., Strassen).
   - **Claims from 2026 preprints not yet peer-reviewed** (which should be read with appropriate scientific caution).
3. **AI assistance and audit**: The Spanish translation and conceptual cross-check against the original paper were carried out by **Frederic Álvez** ([x.com/Tenchi](https://x.com/Tenchi)) with assistance from **Gemini 4 Neon**, fixing several typos and conceptual ambiguities found in the original draft (error notation in Ch. 9, dyadic rounding after taking the field trace in Ch. 11, the proof of $\langle 2 \rangle \not\le W$ in Ch. 4, missing hypotheses in exercises, etc.).

---

## How to Compile from Source

Each language lives in a single self-contained `.tex` file (no external images needed).

### Spanish (`es/`) — with `pdflatex` (recommended) or `xelatex`
```bash
cd es
pdflatex arithmetic-tensor-geometry-intro.tex
pdflatex arithmetic-tensor-geometry-intro.tex
pdflatex arithmetic-tensor-geometry-intro.tex
```

### Japanese (`ja/`) — with `xelatex` (requires `xeCJK` and Yu Mincho or Harano Aji fonts)
```bash
cd ja
xelatex arithmetic-tensor-geometry-intro.tex
xelatex arithmetic-tensor-geometry-intro.tex
xelatex arithmetic-tensor-geometry-intro.tex
```

---

## How to Contribute

We aim to gather complete, careful translations into as many languages as possible (**English, Portuguese, French, German, Italian, Chinese, Korean, Russian, etc.**). You can contribute in several ways:

- 🌍 **Translate into a new language**: copy `es/` or `ja/` to `<your-iso-code>/`, translate the `.tex`, compile the `.pdf`, and open a Pull Request.
- 🔍 **Review math or wording**: open an *Issue* if you spot a typo, unclear step, or terminology improvement.
- 🎨 **Refine TikZ diagrams**: if a translation overflows a box, share the layout fix.
- ⭐ **Spread the word**: share the repository with students or math communities in your language.

See [CONTRIBUTING.md](CONTRIBUTING.md) for technical details and the PR checklist.

---
---

# Introducción a la geometría tensorial aritmética — Traducciones abiertas

Repositorio colaborativo y multilingüe de las notas de estudio **«Introducción a la geometría tensorial aritmética»** (*Arithmetic Tensor Geometry Intro*), con fuentes `.tex` autocontenidas (diagramas en TikZ, sin imágenes externas) y sus correspondientes `.pdf` compilados.

> **Crédito al autor original y condiciones de uso:**  
> Este material está basado en la obra original en japonés de **Kentaro Okamoto (岡本健太郎 / Zeta-walker)**:  
> 🔗 **https://zeta-walker.github.io/math-notes/arithmetic-tensor-geometry-intro.pdf** ([GitHub: Zeta-walker/math-notes](https://github.com/Zeta-walker/math-notes))  
> Según las condiciones de uso del autor, el PDF y las fuentes TeX pueden utilizarse, compartirse, modificarse y traducirse libremente a cualquier idioma para fines de aprendizaje y enseñanza, siempre que se incluya este crédito y se indique explícitamente si se han realizado modificaciones. *(La edición en español parte de la versión del 16 de diciembre de 2026 e incluye revisión conceptual frente a `paper.pdf`.)*

---

## Idiomas disponibles

| Código | Idioma | Fuente `.tex` | Documento `.pdf` | Responsables y notas |
| :--- | :--- | :--- | :--- | :--- |
| `ja` | Japonés (Original) | [`ja/arithmetic-tensor-geometry-intro.tex`](ja/arithmetic-tensor-geometry-intro.tex) | *(ver [Zeta-walker/math-notes](https://github.com/Zeta-walker/math-notes) o compilar con `xelatex` actualizado)* | **Autor original:** Kentaro Okamoto / Zeta-walker ([Zeta-walker/math-notes](https://github.com/Zeta-walker/math-notes)) |
| `es` | Español | [`es/arithmetic-tensor-geometry-intro.tex`](es/arithmetic-tensor-geometry-intro.tex) | [`es/arithmetic-tensor-geometry-intro.pdf`](es/arithmetic-tensor-geometry-intro.pdf) | **Traducción y revisión conceptual:** Frederic Álvez ([x.com/Tenchi](https://x.com/Tenchi)), con ayuda de **Gemini 4 Neon** |
| `en` | Inglés | *Próximamente* | *Próximamente* | Planificado — ¡se buscan colaboradores! |

> ¿Tu idioma aún no está en la tabla? **¡Únete y ayúdanos a traducirlo!** Lee [CONTRIBUTING.md](CONTRIBUTING.md) o abre un *Issue* / *Pull Request*.

---

## Transparencia sobre fuentes, rigor y proceso

Para fomentar la máxima claridad científica y editorial:

1. **Fuente primaria matemática**: La traducción al español y la revisión conceptual toman como base principal el manuscrito *Arithmetic tensor geometry* (OpenAI, fechado el 9 de diciembre de 2026; entrega del 11–12 de diciembre), priorizándolo ante cualquier discrepancia con exposiciones secundarias (como *Arithmetic Tensor Geometry Done Right*).
2. **Estado de revisión por pares**: El texto distingue explícitamente en todo momento entre:
   - **Resultados clásicos autocontenidos** (demostrados paso a paso en estas notas).
   - **Teoremas profundos citados** de la literatura previa (p. ej. Strassen).
   - **Afirmaciones de prepublicaciones de 2026 aún sin revisión por pares** (que deben leerse con cautela científica).
3. **Uso de IA y auditoría**: La traducción al español y el cotejo conceptual frente al artículo original fueron realizados por **Frederic Álvez** ([x.com/Tenchi](https://x.com/Tenchi)) con ayuda de **Gemini 4 Neon**, corrigiendo además erratas y ambigüedades detectadas en el borrador original (notación de errores en el capítulo 9, aproximación diádica tras la traza en el capítulo 11, demostración de $\langle 2 \rangle \not\le W$ en el capítulo 4, hipótesis faltantes en ejercicios, etc.).

---

## Cómo compilar desde el código fuente

Todo el libro está contenido en un único archivo `.tex` por idioma (no requiere imágenes externas).

### Español (`es/`) — con `pdflatex` (recomendado) o `xelatex`
```bash
cd es
pdflatex arithmetic-tensor-geometry-intro.tex
pdflatex arithmetic-tensor-geometry-intro.tex
pdflatex arithmetic-tensor-geometry-intro.tex
```

### Japonés (`ja/`) — con `xelatex` (requiere `xeCJK` y fuentes Yu Mincho o Harano Aji)
```bash
cd ja
xelatex arithmetic-tensor-geometry-intro.tex
xelatex arithmetic-tensor-geometry-intro.tex
xelatex arithmetic-tensor-geometry-intro.tex
```

---

## Cómo participar

Queremos reunir traducciones completas y cuidadas a la mayor cantidad de idiomas posible (**inglés, portugués, francés, alemán, italiano, chino, coreano, ruso, etc.**). Puedes colaborar de muchas formas:

- 🌍 **Traducir a un nuevo idioma**: copia la carpeta `es/` o `ja/` a `<tu-codigo-iso>/`, traduce el `.tex`, compila el `.pdf` y envía un Pull Request.
- 🔍 **Revisar matemáticas o redacción**: abre un *Issue* si encuentras una errata, un paso poco claro o una mejora terminológica.
- 🎨 **Ajustar diagramas TikZ**: si una traducción desborda algún recuadro, comparte el ajuste.
- ⭐ **Difundir el proyecto**: comparte el repositorio con estudiantes o comunidades matemáticas en tu idioma.

Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para ver los detalles técnicos y la lista de verificación.
