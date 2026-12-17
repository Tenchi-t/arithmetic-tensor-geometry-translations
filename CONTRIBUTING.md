# Guía de contribución / Contributing Guide

¡Gracias por tu interés en ampliar estas traducciones! / Thank you for your interest in expanding these translations!

---

## Español: Cómo añadir o mejorar una traducción

### 1. Estructura de carpetas
Cada idioma vive en su propia carpeta usando el código ISO 639-1 en minúsculas:
- `ja/` — Japonés (original de [Zeta-walker/math-notes](https://github.com/Zeta-walker/math-notes))
- `es/` — Español (traducción y revisión conceptual por Frederic Álvez, [x.com/Tenchi](https://x.com/Tenchi), con ayuda de Gemini 4 Neon)
- `<iso>/` — Tu idioma (por ejemplo `en/`, `fr/`, `de/`, `pt/`, `zh/`, `it/`, etc.)

Dentro de cada carpeta debe haber:
- `arithmetic-tensor-geometry-intro.tex`
- `arithmetic-tensor-geometry-intro.pdf` (compilado sin errores y sin desbordamientos)

### 2. Créditos y transparencia
- Conserva siempre el crédito exigido por el autor original: **Kentaro Okamoto (Zeta-walker)**, *«数論的テンソル幾何入門（学習用）»*, `https://zeta-walker.github.io/math-notes/arithmetic-tensor-geometry-intro.pdf` (`https://github.com/Zeta-walker/math-notes`), e indica explícitamente cualquier modificación realizada.
- Añade tu nombre (y, si usaste herramientas de apoyo o IA, indícalo con transparencia) tanto en la portada/créditos del `.tex`/`.pdf` como en la tabla de idiomas del `README.md`.
- Ante cualquier duda matemática o discrepancia terminológica, prioriza el artículo original *Arithmetic tensor geometry* (`paper.pdf`, OpenAI, 9 de diciembre de 2026) frente a notas secundarias (`book.pdf`).
- Mantén explícita la distinción entre resultados elementales demostrados de forma autocontenida, teoremas citados y afirmaciones de prepublicaciones aún sin revisión por pares.

### 3. Recomendaciones técnicas de LaTeX
- **Motores**: para alfabetos latinos suele bastar `pdflatex` con `\usepackage[utf8]{inputenc}`, `\usepackage[T1]{fontenc}`, `lmodern` y `babel` (por ejemplo `[spanish,es-noshorthands,es-nodecimaldot]` + `\usetikzlibrary{babel}`). Para CJK u otros sistemas de escritura, usa `xelatex` o `lualatex`.
- **Figuras TikZ**: el archivo usa `\diagstart ... \diagend` para ajustar diagramas al ancho de página, pero si tu idioma alarga el texto dentro de nodos, amplía `minimum width` o añade saltos `\\` y revisa que no haya `Overfull \hbox`.
- **Compilación**: ejecuta al menos 3 pasadas para estabilizar el índice y las referencias cruzadas. Verifica que no haya `Undefined references` ni errores en el `.log`.

### 4. Flujo de Pull Request
1. Haz un *fork* del repositorio y crea una rama (`git checkout -b lang/fr` o `fix/es-typo`).
2. Añade o actualiza los archivos `.tex` y `.pdf` de tu idioma y actualiza la tabla en `README.md`.
3. Abre una Pull Request indicando: idioma, motor LaTeX utilizado y qué comprobaciones de compilación realizaste.

---

## English: How to Add or Improve a Translation

### 1. Folder Structure
Each language lives in its own ISO 639-1 folder:
- `ja/` — Japanese (original by [Zeta-walker/math-notes](https://github.com/Zeta-walker/math-notes))
- `es/` — Spanish (translated and conceptually reviewed by Frederic Álvez, [x.com/Tenchi](https://x.com/Tenchi), with Gemini 4 Neon)
- `<iso>/` — Your language (e.g. `en/`, `fr/`, `de/`, `pt/`, `zh/`, `it/`, etc.)

Each language folder should contain:
- `arithmetic-tensor-geometry-intro.tex`
- `arithmetic-tensor-geometry-intro.pdf` (compiled cleanly with no errors or overflows)

### 2. Credits & Transparency
- Always include the credit required by the original author: **Kentaro Okamoto (Zeta-walker)**, *“数論的テンソル幾何入門（学習用）”*, `https://zeta-walker.github.io/math-notes/arithmetic-tensor-geometry-intro.pdf` (`https://github.com/Zeta-walker/math-notes`), and explicitly state any modifications made.
- List yourself as translator (and transparently disclose any AI/assistant tools used) in the PDF front matter and in the `README.md` language table.
- Use the primary preprint *Arithmetic tensor geometry* (OpenAI, December 9, 2026) as the ground truth in case of any discrepancy with secondary notes.
- Preserve clear distinctions between self-contained proved results, cited theorems, and unreviewed preprint claims.

### 3. Technical Checklist
- Run `pdflatex` or `xelatex` at least 3 times until TOC and cross-references stabilize.
- Confirm `0` LaTeX errors, `0` undefined references, and check for `Overfull \hbox` in TikZ boxes.
- Update `README.md` and submit a Pull Request!
