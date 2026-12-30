# Machine Learning in R for Clinical Research · Machine learning en R para investigación clínica

**[English](#english) · [Español](#español)**

---

## English

A beginner-friendly, step-by-step course on machine learning in R for
clinical research. It uses real public data, and every line of code is
explained in Quarto (the newer R Markdown). It covers logistic regression, LASSO, random forest,
XGBoost and LightGBM, plus calibration, decision curves, TRIPOD+AI reporting
and a reusable study template. No coding experience needed.

➡️ **[Start the course in English](en/README.md)**: open
`en/ML_in_R_course.Rproj` in RStudio.

## Español

Un curso paso a paso de machine learning en R para investigación clínica,
pensado para principiantes. Usa datos públicos reales y explica cada línea de
código en Quarto (la versión nueva de R Markdown). Incluye regresión logística, LASSO, random forest,
XGBoost y LightGBM, además de calibración, curvas de decisión, reporte con
TRIPOD+AI y una plantilla reutilizable para estudios. No hace falta
experiencia en programación.

➡️ **[Empieza el curso en español](es/README.md)**: abre
`es/curso_ML_en_R.Rproj` en RStudio.

---

## Repository structure · Estructura del repositorio

```text
├── en/   English course (8 lessons + README)
├── es/   Curso en español (8 lecciones + README)
├── LICENSE
└── README.md
```

Both versions contain identical R code. Only the explanations, comments and
plot labels are translated. Variable and function names stay in English in
both.

Las dos versiones tienen el mismo código R. Solo se traducen las
explicaciones, los comentarios y las etiquetas de los gráficos. Los nombres
de variables y funciones se mantienen en inglés en ambas.

## License · Licencia

Code / código: [MIT](LICENSE). Text / texto:
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The datasets are
downloaded from the UCI Machine Learning Repository and are not included /
Los conjuntos de datos se descargan del UCI Machine Learning Repository y no
se incluyen.

Developed with the assistance of an AI model (Claude, by Anthropic) and
tested end to end. / Desarrollado con la ayuda de un modelo de IA (Claude, de
Anthropic) y probado de principio a fin.

## Quarto version (branch `quarto`)

This branch converts the lessons from R Markdown (`.Rmd`) to Quarto (`.qmd`)
so the course can be tested in Quarto before it replaces the R Markdown
version on `main`. It also adds three things that show what Quarto offers:

- **Chunk options as `#|` lines** in every lesson, and shared options in the
  header (`execute:`).
- **Lesson 2 as slides** from the same file: `quarto render
  en/02_logistic_regression.qmd --to revealjs`.
- **A course website** from `_quarto.yml`: run `quarto render` in this folder
  and open `_site/index.html`. The site is not published anywhere.

See [quarto-vs-rmarkdown.qmd](quarto-vs-rmarkdown.qmd) for a side-by-side
comparison. Requires RStudio 2022.07 or later, which includes Quarto.
