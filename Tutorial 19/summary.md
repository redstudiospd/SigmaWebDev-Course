# CSS Fonts, Text & Color Properties — Tutorial 19

> Quick revision notes based on the supplied video transcript. These notes follow the topics and explanations covered by the instructor.

## 1. Font properties

### `font-family`
- Changes the typeface used for an element's text.
- You can list multiple fonts, separated by commas. The browser tries the first; if it is unavailable, it tries the next.
- These backup choices are called **fallback fonts**.
- The instructor recommends ending the list with a generic font family such as `serif` or `sans-serif`.

```css
p {
  font-family: "Lucida Sans", Tahoma, Geneva, Verdana, sans-serif;
}
```

### Generic font families shown
| Family | General appearance |
|---|---|
| `serif` | Letters have small finishing strokes |
| `sans-serif` | Letters do not have those finishing strokes |
| `monospace` | Characters use equal-width spacing |
| `cursive` | A handwriting-like style |

### `font-style`
Controls the style of the font:
- `normal` — normal text.
- `italic` — italic text.
- `oblique` — slanted text.

```css
p { font-style: italic; }
```

### `font-weight`
Controls how thick or bold the text appears. Values shown include `normal`, `bold`, `bolder`, `lighter`, and numbers such as `600`, `700`, or `900`.

```css
h1 { font-weight: 600; }
```

**Remember:** Use `font-weight` for boldness, not `font-style`.

### External fonts with Google Fonts
The instructor demonstrates getting fonts such as *Baloo Bhai 2* and *Poppins* from Google Fonts.

Two ways to include an external font are shown:
1. Add Google's HTML `<link>` element inside the document's `<head>`.
2. Use CSS `@import` inside a style sheet or `<style>` block.

After including the font, use its family name in `font-family`.

```html
<head>
  <!-- Add the Google Fonts link supplied by Google Fonts here. -->
</head>
```

```css
h1 {
  font-family: "Poppins", sans-serif;
}
```

The instructor recommends selecting the fonts and weights you need together rather than repeatedly adding separate font requests. The video demonstrates including multiple font families through one import statement.

## 2. Font sizing and spacing

### `font-size`
Controls the size of text. The video demonstrates named sizes such as `small`, `medium`, `large`, and `larger`, as well as pixel values.

```css
p { font-size: 20px; }
```

The browser's default styling gives headings and paragraphs different sizes. The instructor checks these defaults in developer tools:
- Default `h1`: **32px**
- Default paragraph: **16px**

These are the defaults shown in the video.

### `line-height`
Controls the vertical space between lines of text.

```css
p { line-height: 1.6; }
```

Increasing the value gives lines more vertical space; decreasing it brings lines closer together. The instructor describes the default as approximately **110%–120%**.

### `letter-spacing`
Controls the spacing between individual letters.

```css
h1 { letter-spacing: 2px; }
```

Increase it to spread letters out; decrease it to bring them closer together.

## 3. Text properties

### `text-transform`
Changes the capitalization of text.

| Value | What it does |
|---|---|
| `capitalize` | Makes the first letter of each word uppercase |
| `lowercase` | Converts all letters to lowercase |
| `uppercase` | Converts all letters to uppercase |

```css
h2 { text-transform: uppercase; }
```

### `text-decoration`
Adds a line decoration to text. Values demonstrated:
- `underline` — line below the text.
- `overline` — line above the text.

```css
a { text-decoration: underline; }
```

### `text-decoration-color`
Changes the color of the decoration line.

```css
a {
  text-decoration: underline;
  text-decoration-color: aqua;
}
```

### `text-decoration-style`
Changes the appearance of the decoration line. Styles demonstrated include `solid`, `double`, `dotted`, `dashed`, `wavy`, and `inherit` (takes the value from the parent).

```css
a {
  text-decoration-line: underline;
  text-decoration-style: wavy;
}
```

### `text-decoration-thickness`
Controls the thickness of the decoration line.

```css
a {
  text-decoration-line: underline;
  text-decoration-thickness: 3px;
}
```

### `text-indent`
Adds indentation before the first line of text in a block.

```css
p { text-indent: 30px; }
```

### `text-overflow`
Controls how text that overflows its box is indicated.
- `ellipsis` — indicates clipped/overflowing text with an ellipsis (`...`).
- `clip` — cuts off the overflowing text.

The video also uses `overflow: hidden`.

```css
p {
  width: 150px;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

### `word-break`
Controls how words break when they reach the edge of a line. The video demonstrates `break-all`, which allows a word to break at the available line boundary.

```css
p { word-break: break-all; }
```

### Text alignment — `text-align`
The instructor demonstrates centering a heading. The CSS property is `text-align` (the transcript's automatic transcription renders it as “text line”).

```css
h2 { text-align: center; }
```

Common values include `left`, `right`, and `center`.

## 4. Color properties

The video explains several ways to specify CSS colors.

### Color keywords
Use a supported color name directly.

```css
h1 { color: red; }
```

Examples mentioned include `red`, `orange`, `darkred`, `darkgray`, and `darkgreen`. Not every imaginable color name is a valid CSS keyword. The instructor recommends looking up the CSS color keyword list rather than memorizing it.

### Hex color codes
A hex color code represents a color using hexadecimal values and begins with `#`.

```css
h1 { color: #ff0000; }
```

The video shows copying a hex code from a color picker and using it to reproduce that color.

### RGB
RGB stands for:
- **R** — Red
- **G** — Green
- **B** — Blue

Each channel has a value from **0 to 255**.

```css
h1 { color: rgb(255, 0, 0); }
```

Examples from the video:
- `rgb(255, 255, 255)` — white.
- `rgb(0, 0, 0)` — black.

Different combinations of red, green, and blue create different colors.

### RGBA
RGBA uses the same red, green, and blue channels as RGB, plus an **alpha** value.
- Alpha controls opacity/transparency.
- Its value ranges from `0` to `1`.
- `0` means fully transparent; `1` means fully opaque.

```css
h1 { color: rgba(255, 0, 0, 0.5); }
```

### HSL
HSL stands for:
- **H — Hue:** the type of color.
- **S — Saturation:** the intensity or purity of the color.
- **L — Lightness:** how light or dark the color is.

```css
h1 { color: hsl(0, 100%, 50%); }
```

The instructor also mentions **HSLA**, which adds an alpha value for transparency.

## 5. Where can color values be used?

The video explains that the same color formats can be used in different CSS properties, including:
- `color` — text color.
- `background-color` — background color.
- `border-color` — border color.
- `text-decoration-color` — decoration-line color.

You can use supported color keywords, hex codes, RGB, RGBA, HSL, or HSLA values wherever CSS accepts a color.

## 6. Quick revision table

| Property | Purpose |
|---|---|
| `font-family` | Changes the typeface |
| `font-style` | Sets normal, italic, or oblique style |
| `font-weight` | Controls text thickness/boldness |
| `font-size` | Changes text size |
| `line-height` | Controls vertical spacing between lines |
| `letter-spacing` | Controls spacing between letters |
| `text-transform` | Changes text capitalization |
| `text-decoration` | Adds text decoration lines |
| `text-decoration-color` | Changes decoration-line color |
| `text-decoration-style` | Changes decoration-line style |
| `text-decoration-thickness` | Changes decoration-line thickness |
| `text-indent` | Indents the first line of a block |
| `text-overflow` | Controls how overflowing text is indicated |
| `word-break` | Controls where words can break |
| `text-align` | Aligns text horizontally |
| `color` | Sets the foreground/text color |
| `background-color` | Sets the background color |

## 7. One-minute revision

- **Font family:** chooses the typeface; later fonts in the list are fallbacks.
- **Font style:** `normal`, `italic`, or `oblique`.
- **Font weight:** controls boldness; can use names or numeric values.
- **External fonts:** add them with a Google Fonts `<link>` or CSS `@import`, then use `font-family`.
- **Font size:** controls how large text appears.
- **Line height:** controls vertical space between lines.
- **Letter spacing:** controls the gap between letters.
- **Text transform:** changes capitalization.
- **Text decoration:** controls lines such as underline and overline.
- **Text overflow:** can show an ellipsis or clip overflowing text.
- **Word break:** controls how words break at line boundaries.
- **Text align:** aligns text, for example, to the center.
- **Colors:** CSS supports keywords, hex, RGB, RGBA, HSL, and HSLA.
