# CSS Media Queries: Tutorial 31 Revision Notes

**Legend:** 🎥 = said in the video | ➕ = gap filled by me

---

## 1. What & Why
- 🎥 Media queries let you **change styles based on the device** (screen size, orientation, etc.).
- 🎥 Used to build **responsive** websites, so a desktop design adapts to mobile.
- 🎥 Today, responsive is the default expectation from every client.
- 🎥 History: CSS2 had the "media rule"; CSS3 renamed it **media query**.

## 2. Syntax
```css
@media only screen and (max-width: 455px) {
  body { background-color: blue; }
}
```
Parts:
| Part | Meaning |
|---|---|
| `@media` | Starts a media query |
| `not` / `only` | 🎥 `not` = don't apply on this media type; `only` = apply only on it |
| Media type | `screen`, `print`, `speech`, `all` |
| `and (condition)` | The expression that must be true |
| `{ ... }` | CSS applied only when everything matches |

🎥 This form covers ~90–95% of real use.

## 3. Media Types
| Type | Used for |
|---|---|
| `all` | Every device |
| `screen` | Phones, laptops, tablets (**most common**) |
| `print` | Printers / print preview |
| `speech` | Screen readers for people who can't see |

## 4. `max-width` vs `min-width`
| | Applies when | Meaning |
|---|---|---|
| `max-width: 455px` | width **≤ 455px** | Small screens (phones) |
| `min-width: 455px` | width **≥ 455px** | Bigger screens |

- 🎥 Demo: resize the browser (width shown in DevTools) and the colour flips at 455px.
- 🎥 Video slip: he first used `min-width` by mistake, then corrected to `max-width`. Always double-check which one you need.

## 5. Breakpoints
- 🎥 Break the site into ~2–3 ranges, each with its own styles. Numbers are **arbitrary**, so pick sensible approximations.
- 🎥 Example from the video:
| Range | Device |
|---|---|
| below 455px | Phone |
| 455px – 750px | Tablet |
| up to ~1080–1920px | Laptop / wide screen |
| above that | Ultra-wide monitors |

## 6. Example: Responsive Boxes
```css
.boxes { display: flex; }                 /* boxes side by side */

@media only screen and (max-width: 455px) {
  .boxes { flex-direction: column; }      /* stack on phones */
}
```
- 🎥 He notes this isn't the best way to do it, just a demo. Flexbox comes in later videos.

## 7. Orientation Query
```css
@media only screen and (orientation: landscape) {
  body { border: 2px solid purple; }
}
```
- 🎥 `landscape` → width > height. `portrait` → height > width.
- 🎥 Demo: the purple border shows only in landscape, and swapping to `portrait` flips it.
- 🎥 Popular, but the width queries above are what you'll use most.

## 8. Frameworks
- 🎥 **Raw CSS** → you write media queries yourself.
- 🎥 **Tailwind / Bootstrap** → they use media queries behind the scenes, so you use their classes instead.

## 9. Gaps Filled ➕
- **Viewport meta tag is required** for phones to apply media queries properly:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
- **Combine conditions:** `and` = both true: `(min-width: 455px) and (max-width: 750px)`. A comma `,` = OR.
- **Mobile-first approach:** write base styles for phones, then add `min-width` queries for bigger screens. (The video shows desktop-first with `max-width`; both are valid.)
- **Order matters:** later rules override earlier ones with equal specificity, so put media queries **after** the normal styles.
- **Testing:** DevTools → toggle device toolbar (Ctrl+Shift+M) to simulate phones.
- Typical breakpoints in the wild: ~480, 768, 1024, 1280px.

## 10. Quick Revision Table
| Goal | Code |
|---|---|
| Phones only | `@media (max-width: 455px)` |
| Bigger than phones | `@media (min-width: 456px)` |
| Landscape only | `@media (orientation: landscape)` |
| Print only | `@media print` |
| Screen only, small | `@media only screen and (max-width: 455px)` |

## 11. Checklist
- [ ] Media query = styles that apply only when a condition is true
- [ ] `max-width` = up to that width, `min-width` = from that width up
- [ ] `screen` is the most common media type
- [ ] Breakpoint numbers are flexible, so choose by your design
- [ ] Add the viewport meta tag
- [ ] Put media queries after base styles
- [ ] Orientation: landscape (wide) vs portrait (tall)
- [ ] Frameworks hide media queries, but they're still running