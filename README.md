# Amer Rawashdeh: website and open math notes

Website: **https://ameryr2026.github.io/First-Project/** (English) and
**https://ameryr2026.github.io/First-Project/ar/** (Arabic, العربية)

This repository holds two websites that link to each other: the English site (`index.html`) and the
Arabic site (`ar/index.html`), which has the LaTeX → Arabic converter on its homepage. Their content
has three parts:

1. **Arabic mathematics** (`notes/`, listed on the Arabic site): math pages written fully in Arabic, with a switch between
   Arabic symbols (equations right to left, س، ص، جا، نهــا, mirrored ∫ ∑) and the Latin symbols used in
   schools today. Includes an online editor that writes Arabic math with LaTeX-style commands
   (`\كسر{س}{٢}`), a converter from English LaTeX to Arabic, an interactive Riemann sum, and a
   terminology system that adapts the pages to each country's mathematical vocabulary.
2. **The analysis of nonlinear PDEs** (`notes/pde/`): an English wiki of the tools behind existence
   and uniqueness proofs, with exercises, hints and solutions, built around a real case study.
3. **The same PDE notes as a LaTeX book** (`latex/pde-notes/`): the source of both the PDF and the web pages.

مستودع موقع عامر رواشدة: صفحات رياضيات بالعربية كاملة (برموز عربية أو لاتينية)، ومحرر للرياضيات
العربية، ومحوّل من LaTeX الإنجليزي، ونظام مصطلحات يمكن تكييفه لأي بلد عربي. كل شيء مفتوح المصدر
ويمكن نسخه وتعديله.

## Guides

- **[docs/editing-guide.md](docs/editing-guide.md)**: how to edit and extend everything. Start here.
- **[docs/geogebra-widgets.md](docs/geogebra-widgets.md)**: the interactive GeoGebra pages, and how to
  build your own.
- **[docs/how-it-works.md](docs/how-it-works.md)**: how the site was built and why it works the way it
  does, for anyone who wants to maintain it or build something similar.

## Folders

```
index.html              the English homepage
ar/index.html           the Arabic homepage (with the converter on it)
notes/                  Arabic pages and the shared Arabic-math system
  arabic-math.js          Arabic math on top of MathJax (letters, commands, mirroring, the switch)
  terms.js                the terminology dictionary ({{function}} → اقتران / دالة …)
  ar-template.html        copy this to start a new Arabic page
  editor.html             the online Arabic math editor
  converter.html          English LaTeX → Arabic converter
  commands.html           table of all Arabic commands
  terms.html              glossary page
  ggb-riemann.js, ggb-volume.js  interactive GeoGebra widgets (inputs on our page, GeoGebra draws)
  ggb-template.js         the smallest widget, to copy when building a new one
  pde/                    the English PDE wiki (made from latex/pde-notes/; do not edit the .html files)
latex/pde-notes/        the PDE notes in LaTeX: the one source for the PDF and the web pages
tools/                  tex-to-web.py: the PDE notes' LaTeX → the web pages
docs/                   the guides
```

## Using this work

The PDE notes are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): share and
adapt them with credit. You are welcome to reuse the Arabic math system (`arabic-math.js`, `terms.js`, the
editor) for your own pages; please credit this site.

## How it was made

Amer Rawashdeh designed and directed the site, chose its content, and reviewed it. The code and much of
the text were written with Claude (Anthropic) as an AI assistant, in conversation; the commits show it as
co-author. [docs/how-it-works.md](docs/how-it-works.md) describes the process.
