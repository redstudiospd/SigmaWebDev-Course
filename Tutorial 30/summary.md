# CSS Variables: Tutorial 30 Revision Notes

**Legend:** 🎥 = said in the video | ➕ = gap filled by me

---

## 1. What & Why
- 🎥 CSS variables hold a value you can reuse across your stylesheet.
- 🎥 **Main use: theming.** Change one variable and the whole site's theme changes (e.g. black → red or blue).
- 🎥 If a colour is used 50 times, you edit it **once** instead of 50 times.
- 🎥 CSS is not a programming language, so you can't write `a = 2` like in JS or C.
- 🎥 Tip: in real projects use external stylesheets, not internal `<style>` (the video uses internal only for demo).

## 2. Declaring a Global Variable
```css
:root {
  --color: blue;
  --sec-color: lightblue;
}
```
- 🎥 Declare in `:root`. Anything inside `:root` is **global**.
- 🎥 Names start with **two dashes** `--`.
- ➕ `:root` is the top of the document (same as `<html>`, but with higher specificity).
- ➕ Variable names are **case-sensitive** (`--Color` ≠ `--color`).

## 3. Using a Variable: `var()`
```css
nav { background-color: var(--color); }
.container { background-color: var(--sec-color); }
```
- 🎥 Use `var(--name)` wherever you'd write a value.
- 🎥 Change `--color` and `--sec-color` in `:root` and every usage updates.

## 4. Local Variables (Override)
```css
ul li:first-child {
  --color: orange;                  /* local override */
  background-color: var(--color);   /* orange here only */
}
```
- 🎥 Redeclare the variable inside a selector's block to make a **local** version.
- 🎥 Inside that block, `var(--color)` uses the local value. Everywhere else it uses the global one.
- ➕ Local variables also apply to **children** of that element (CSS variables inherit).

| | Global | Local |
|---|---|---|
| Declared in | `:root` | Any other selector |
| Scope | Whole page | That element and its children |

## 5. Fallback Value
```css
color: var(--color, blue);
```
- 🎥 Second argument is the **fallback**, used if the variable isn't found.
- 🎥 Demo: comment out `--color` and the fallback blue appears. Bring it back and the variable wins.

## 6. Variables Hold Any Value, Not Only Colours
- 🎥 Example with length: 
```css
:root { --def-pad: 23px; }
li { padding: var(--def-pad); }
```
- 🎥 Example with a number:
```css
:root { --def-op: 0.2; }
li { opacity: var(--def-op); }
```
- 🎥 **Interview question:** "Can CSS variables only hold colours?" → **No.** They can hold lengths (px), numbers, **URLs for backgrounds, strings**, and more.
- 🎥 Debug: right-click → Inspect → Computed. Click a value to see where it came from.
- ➕ Rule of thumb: if you repeat a value in many places, make it a variable.

## 7. Side Notes from the Video
- 🎥 `ul { display: flex; }` makes list items horizontal (covered in later videos).
- 🎥 `list-style: none;` removes bullets.
- 🎥 Border not visible? Border colour was the same as the background. Always check this first.
- 🎥 Reminder: `*{margin:0; padding:0}` reset.

## 8. Quick Revision Table
| Concept | Syntax |
|---|---|
| Declare global | `:root { --name: value; }` |
| Use | `var(--name)` |
| Fallback | `var(--name, fallback)` |
| Local override | redeclare `--name` inside a selector |
| Can hold | colours, lengths, numbers, URLs, strings |

## 9. Checklist
- [ ] Variable names start with `--`
- [ ] Global variables live in `:root`
- [ ] Use them with `var()`
- [ ] Redeclaring inside a selector overrides locally
- [ ] Fallback is the second argument of `var()`
- [ ] They hold any value, not only colours
- [ ] Gap: variables can be changed with JavaScript too (e.g. `element.style.setProperty('--color', 'red')`), which is how dark-mode toggles work