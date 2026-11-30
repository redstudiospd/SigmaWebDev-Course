# CSS Selectors Masterclass: Tutorial 17 Revision Notes

**Legend:** 🎥 = said in the video | ➕ = gap filled by me

---

## 1. What is a Selector?
- 🎥 A selector picks **which element(s)** a style applies to.
- 🎥 You can target by ID, class, element name, or by nesting (e.g. a `p` only inside a `div`).
- 🎥 Structure: `selector { property: value; }`
- 🎥 Said to cover ~95–99% of real websites: the selectors below.
- 🎥 Setup used: internal CSS in a `<style>` tag.
- 🎥 CSS comment: `/* comment */`

## 2. Element Selector
```css
div { background-color: red; }
```
- 🎥 Targets **every** element of that tag name.
- 🎥 **Drawback:** a second `<div>` also turns red, even if you didn't want that.

## 3. Class Selector (`.`)
```css
.red { background-color: red; }
```
```html
<div class="red">Only I am red</div>
```
- 🎥 Only elements with `class="red"` are styled.
- ➕ Reusable: many elements can share a class, and one element can have many classes.

## 4. ID Selector (`#`)
```css
#green { background-color: green; }
```
```html
<div id="green">I am green</div>
```
- 🎥 Only the element with `id="green"` is styled.
- ➕ An ID must be **unique** per page. Use classes for repeated styling.

## 5. Child Selector (`>`)
```css
div > p { color: blue; background-color: brown; }
```
- 🎥 Applies only if `p` is a **direct child** of `div`.
- 🎥 Wrap the `p` in an `<article>` inside the div and it **stops working** (no longer a direct child).
- ➕ The video says "child selector" but shows no symbol. The symbol is `>`.

## 6. Descendant Selector (space)
```css
div p { color: blue; background-color: brown; }
```
- 🎥 Applies if `p` is **anywhere inside** `div`: child, grandchild, deeper.
- 🎥 Works even with `div > article > main > footer > p`.

| | Syntax | Matches |
|---|---|---|
| Child | `div > p` | Direct children only |
| Descendant | `div p` | Any depth inside |

## 7. Universal Selector (`*`)
```css
* { margin: 0; padding: 0; }
```
- 🎥 Targets **all** elements.
- 🎥 Common use: reset the browser's default margin and padding.
- 🎥 Emmet shortcuts: `m0` → `margin: 0`, `p0` → `padding: 0`.

## 8. Pseudo Selectors (`:`)
- 🎥 Style an element based on its **state or position**.
- 🎥 VS Code's Emmet suggests them as you type.

### Link states (on `<a>`)
| Selector | When it applies | Video example |
|---|---|---|
| `a:visited` | Link already visited | colour → yellow |
| `a:link` | Link **not** yet visited | colour → green |
| `a:active` | While being **clicked** | background → red |
| `a:hover` | Mouse is over it | background → yellow |

- 🎥 Tip: a link you have visited before shows as visited, so use a new URL to test `:link`.
- ➕ **Order matters when you write them:** `:link` → `:visited` → `:hover` → `:active` (remember **LoVe HAte**), otherwise later rules can override earlier ones.
- ➕ `:hover` works on any element, not only links.

### Position: `:first-child`
```css
p:first-child { background-color: aqua; }
```
- 🎥 Styles a `p` **only if it is the first child of its parent**.
- 🎥 Rarely used in daily web dev. The creator will share links to read more.
- ➕ If the first child of the parent is *not* a `p`, nothing matches. Position and tag must both fit.

## 9. Quick Revision Table
| Name | Symbol | Example | Targets |
|---|---|---|---|
| Element | none | `div` | All divs |
| Class | `.` | `.red` | `class="red"` |
| ID | `#` | `#green` | `id="green"` |
| Child | `>` | `div > p` | Direct child p |
| Descendant | space | `div p` | Any nested p |
| Universal | `*` | `*` | Everything |
| Pseudo | `:` | `a:hover` | Element in a state/position |

## 10. Checklist
- [ ] Element selector hits all tags of that name
- [ ] `.class` is reusable, `#id` is unique
- [ ] `>` = direct child, space = any depth
- [ ] `*` is used for resets
- [ ] Pseudo selectors: `:hover`, `:active`, `:visited`, `:link`, `:first-child`
- [ ] Write link states in LoVe HAte order
- [ ] Specificity (not covered in the video): ID beats class, class beats element