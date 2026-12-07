# Dynamics Beamer

**Live Slide Gallery:** https://louilinz.github.io/dynamics-beamer/  
**Compiled PDF Showcase:** https://louilinz.github.io/dynamics-beamer/showcase.pdf  
**Web Design System:** https://louilinz.github.io/dynamics-ui/

A sharp, high-contrast **LaTeX Beamer** theme for academic and engineering presentations — mirroring the visual language and color tokens of [Dynamics UI](https://github.com/louilinz/dynamics-ui) (black-on-white aesthetic, `0px` sharp geometry, crisp `1px` borders, dark top bar, and a configurable accent color).

Built for teams who want to separate **visual design** from **slide content**, with native bilingual support (`en` / `pt`) and out-of-the-box styling for **Mathematics**, **Physics**, and **Electrical & Electronics Engineering** (`siunitx`, `circuitikz`, and `pgfplots`).

## Visual Preview

| Cover | Blocks & Cards |
| :---: | :---: |
| ![Cover](https://louilinz.github.io/dynamics-beamer/slides/slide-01.png) | ![Blocks & Cards](https://louilinz.github.io/dynamics-beamer/slides/slide-05.png) |

| Mathematics (Taylor Series & Fourier) | Physics (Maxwell & Damped Wave) |
| :---: | :---: |
| ![Mathematics](https://louilinz.github.io/dynamics-beamer/slides/slide-08.png) | ![Physics](https://louilinz.github.io/dynamics-beamer/slides/slide-10.png) |

| Electrical Engineering (RC Filter) | Electronics (Inverting Op-Amp) |
| :---: | :---: |
| ![Electrical Engineering](https://louilinz.github.io/dynamics-beamer/slides/slide-12.png) | ![Electronics Engineering](https://louilinz.github.io/dynamics-beamer/slides/slide-13.png) |

## Structure

```text
dynamics-beamer/
├── beamerthemedynamics.sty          # Complete Beamer theme (tokens, layout, plots, macros)
├── showcase.tex                     # Full English styleguide (Math, Physics, EE & Electronics)
├── template.tex                     # Clean Portuguese starter template (ready for UFPR / group work)
├── site/index.html                  # Dynamics UI-styled live slide gallery for GitHub Pages
├── .github/workflows/               # Auto-compiles showcase.tex to PDF + PNG previews on push
├── .gitignore                       # Standard LaTeX build exclusions
└── README.md                        # Documentation and AI prompt reference
```

## Quick Start (Overleaf or Local)

1. Click **"Use this template"** on GitHub or import this repository into **Overleaf** (or copy `beamerthemedynamics.sty` and `template.tex` into your project).
2. Compile with **pdfLaTeX** (Overleaf default), **XeLaTeX**, or **LuaLaTeX**:
   * **XeLaTeX / LuaLaTeX:** automatically uses `Segoe UI` if available (falling back to `Carlito` / `Liberation Sans`).
   * **pdfLaTeX:** automatically uses `Carlito` with zero extra configuration.

```latex
\documentclass[aspectratio=169,11pt]{beamer}
\usetheme[preset=blue,lang=pt]{dynamics} % or default: \usetheme{dynamics}
```

## Theme Options

| Option | Values | Description |
| :--- | :--- | :--- |
| `preset` | `crimson` (default), `blue`, `green`, `purple`, `orange` | Applies a Dynamics UI accent preset |
| `accent` | Any 6-digit hex without `#` (e.g. `accent=0078D4`) | Custom accent color |
| `lang` | `en` (default), `pt` | Switches section labels (`SECTION` / `SEÇÃO`), figure sources (`Source:` / `Fonte:`), and `siunitx` decimal marker (`.` / `,`) |
| `nosectionpage` | boolean flag | Disables automatic section divider slides |
| `nofooter` | boolean flag | Hides the bottom footer bar |

### Accent Presets

* `crimson`: `#CE1522`
* `blue`: `#0078D4`
* `green`: `#107C10`
* `purple`: `#5C2D91`
* `orange`: `#D83B01`

## Components & Macros

| Macro / Environment | Web Equivalent | Usage |
| :--- | :--- | :--- |
| `\begin{block}{Title}...\end{block}` | `.dashboard-box` | High-contrast panel with black header |
| `\begin{alertblock}{Title}...\end{alertblock}` | Highlight | Accent-colored panel for alerts or key hypotheses |
| `\begin{exampleblock}{Title}...\end{exampleblock}` | Success (`#107C10`) | Green panel for validated results |
| `\begin{dynamicscard}...\end{dynamicscard}` | `.product-card` | Subtle card with a left accent stripe |
| `\begin{dynamicsnote}...\end{dynamicsnote}` | `.coupon-box` | Dashed callout box for notes and assumptions |
| `\begin{dynamicseq}...\end{dynamicseq}` | — | Highlighted container for key equations |
| `\begin{dynamicsrefs}...\end{dynamicsrefs}` | — | Compact numbered reference list (IEEE / ABNT) |
| `\dynamicssection{Title}` | `.section-title` | Uppercase section label inside a slide |
| `\dynamicsbadge[color]{Text}` | Badge / Tag | Sharp `0px` inline badge (default: `dynamicsHighlight`) |
| `\dynamicskpi{Value}{Label}` | Metric card | Equal-height KPI card with top accent stripe |
| `\dynamicsfigure[width]{path}{caption}` | Framed image | Bordered figure with crisp caption |
| `\dynamicsfiguresource[width]{path}{caption}{source}` | Framed image | Bordered figure with caption + localized `Source:` / `Fonte:` |
| `\dynamicsheader{Column}` | `.dynamics-table th` | Black uppercase header cell for `tabular` |
| `\dynamicslogo[height]{path}` | — | Optional institutional logo displayed on the cover slide |
| `\dynamicsaccent{HEX}` | `--color-highlight` | Override accent color dynamically |

### Engineering Ready

* **SI Units (`siunitx`):** use `\qty{220}{\volt}`, `\qty{60}{\hertz}`, `\qty{4.7}{\kilo\ohm}` — decimal separator adapts automatically to `lang=en` or `lang=pt`.
* **Circuits (`circuitikz`):** pre-loaded with crisp `0.7pt` lines and American symbols (switch anytime with `\ctikzset{european}`).
* **Plots (`pgfplots`):** pass `dynamicsplot` to `\begin{axis}[dynamicsplot, ...]` for black axes, subtle `#D4D4D4` grid, and accent-first curve colors.

## AI Prompt Snippet

Paste this prompt alongside your content when asking an AI to draft slides in your visual standard:

> Generate LaTeX Beamer slides using `\usetheme[preset=blue,lang=pt]{dynamics}`.
> Do not override colors, fonts, or manual spacing — focus strictly on content using the theme's environments and macros:
> - `block`, `alertblock`, `exampleblock`, `dynamicscard`, `dynamicsnote`, `dynamicseq`, `dynamicsrefs`
> - `\dynamicssection{...}`, `\dynamicsbadge{...}`, `\dynamicskpi{value}{label}`, `\dynamicsheader{...}`, `\dynamicsfiguresource[width]{file}{caption}{source}`
> - Use `siunitx` (`\qty{...}{...}`), `circuitikz`, and `pgfplots` with `dynamicsplot` for Math, Physics, and Engineering content.
> - Use `columns` (`[T,onlytextwidth]`) for side-by-side comparisons and keep each slide concise.
