# Piuma

![Piuma](images/specimen.png)

Piuma is a light, geometric sans serif made for reading, on paper and on screen.
It started from [Outfit](https://github.com/Outfitio/Outfit-Fonts) and grew into its own font, with new spacing and kerning, true italics, small capitals, hand-drawn punctuation, Greek, and a full set of maths symbols with its own maths font, **Piuma Math**.

- 11 weights, from Thin to Black, each with an italic
- Piuma Math for LuaLaTeX and XeLaTeX (`unicode-math`)
- a LaTeX package, `piuma`
- web fonts (WOFF2) with a ready CSS file
- no ligatures: text copied from a PDF is always the text you wrote

## Download

Get **[piuma.zip](https://github.com/Crisis82/piuma/releases/latest/download/piuma.zip)** from the latest release, or take the files you need from this repository: `otf/`, `woff2/`, `math/`, `css/`, `tex/`.

## Install

- **Computer**: install the files in `otf/` like any other font (on Linux, copy them to `~/.local/share/fonts/` and run `fc-cache -f`).
- **LaTeX**: Piuma is on [CTAN](https://ctan.org/pkg/piuma), so it comes with TeX Live and MiKTeX.
  To install it by hand, copy `otf/*.otf` and `math/*.otf` to `~/texmf/fonts/opentype/piuma/` and `tex/piuma.sty` to `~/texmf/tex/latex/piuma/`, then run `luaotfload-tool --update`.

## Use

### LaTeX

Compile with LuaLaTeX or XeLaTeX:

```latex
\usepackage{piuma}                  % text in Piuma ExtraLight, bold in Medium, maths in Piuma Math
\usepackage[math=false]{piuma}      % text only
\usepackage[path=fonts/]{piuma}     % fonts from a folder instead of installed ones
\usepackage[math-style=ISO]{piuma}  % any other option goes to unicode-math
```

Small caps with `\textsc`, fractions with `\addfontfeatures{Fractions=On}`.
In maths: `\mathbf`, `\mathit`, `\mathsf`, `\mathbb`, `\mathcal` (`\mathscr` gives the same letters) and `\boldmath`.
The [manual](doc/piuma.pdf) has the details.

### Web

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Crisis82/piuma@main/css/piuma.css">
```

```css
body { font-family: 'Piuma', sans-serif; font-weight: 300; }
```

Every weight is a `font-weight` from 100 to 900 (150 = SemiThin, 350 = Book), and italics are `font-style: italic`.
To host the fonts yourself, copy `css/` and `woff2/` side by side.

## Weights

| Weight | Upright | Italic |
|---|---|---|
| 100 | Piuma Thin | Piuma Thin Italic |
| 150 | Piuma SemiThin | Piuma SemiThin Italic |
| 200 | Piuma ExtraLight | Piuma ExtraLight Italic |
| 300 | Piuma Light | Piuma Light Italic |
| 350 | Piuma Book | Piuma Book Italic |
| 400 | Piuma Regular | Piuma Italic |
| 500 | Piuma Medium | Piuma Medium Italic |
| 600 | Piuma SemiBold | Piuma SemiBold Italic |
| 700 | Piuma Bold | Piuma Bold Italic |
| 800 | Piuma ExtraBold | Piuma ExtraBold Italic |
| 900 | Piuma Black | Piuma Black Italic |

Piuma Math comes in ExtraLight (maths) and Medium (`\boldmath`).

## License

The fonts are released under the [SIL Open Font License 1.1](OFL.txt), so you can use, share and modify them freely, also in commercial work, as long as modified versions keep the same license.
The LaTeX package is released under the LaTeX Project Public License 1.3c.

Piuma is a modified version of Outfit by Rodrigo Fuenzalida (The Outfit Project Authors).
Made by [Filippo Merlo](https://github.com/Crisis82).
