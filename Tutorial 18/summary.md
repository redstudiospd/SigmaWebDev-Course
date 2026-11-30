# CSS Box Model: Tutorial 18 Revision Notes

**Legend:** 🎥 = said in the video | ➕ = gap filled by me

---

## 1. What is the Box Model?
- 🎥 Every HTML element (div, span, container) is a **box**.
- 🎥 Layers, from inside out: **Content → Padding → Border → Margin**
- 🎥 Total space an element takes = content + padding + border + margin.

```
+------------------------------+
|           MARGIN             |
|  +------------------------+  |
|  |        BORDER          |  |
|  |  +------------------+  |  |
|  |  |     PADDING      |  |  |
|  |  |  +------------+  |  |  |
|  |  |  |  CONTENT   |  |  |  |
|  |  |  +------------+  |  |  |
|  |  +------------------+  |  |
|  +------------------------+  |
+------------------------------+
```

## 2. The Four Parts
| Part | Where | Background colour? |
|---|---|---|
| Content | The text/image itself | Yes |
| Padding | Space **inside**, around content | **Yes** (background fills it) |
| Border | Line around padding | n/a |
| Margin | Space **outside** the element | **No** (always transparent) |

- 🎥 Gulal example: colour applied *on* you (padding) stays; colour thrown *around* you (margin) doesn't stick.

## 3. Browser Default Styles & CSS Reset
- 🎥 Browsers add default margin/padding to some elements, which is why a reset is sometimes needed.
- 🎥 Reset with the universal selector:
```css
* {
  margin: 0;
  padding: 0;
}
```

## 4. Multiple Classes on One Element
- 🎥 Separate classes with a **space**: `<div class="box box1">`
- 🎥 Put shared styles in `.box`, individual styles in `.box1` / `.box2`.
- ➕ An element can have many classes but only **one `id`**. (The video asks viewers this question without giving the answer.)

## 5. Setting the Properties
```css
.box1 {
  padding: 10px;              /* all 4 sides */
  margin: 5px;
  border: 2px solid blue;     /* width style colour */
  height: 200px;
}
```
- 🎥 Right-click → **Inspect** → **Computed** tab shows a live box diagram with content size, padding, border and margin. Hover over each part to highlight it.
- 🎥 Changes in DevTools are **temporary** (lost on reload). Changes in the code are permanent.

## 6. Total Width / Height Formula
- 🎥 By default, `width`/`height` = **content only**.
- Total space taken:
```
Total width  = width  + left/right padding + left/right border + left/right margin
Total height = height + top/bottom padding + top/bottom border + top/bottom margin
```
- 🎥 Example: height 200 + padding 10 top + 10 bottom = 220, then borders and margin on top of that.

## 7. `box-sizing: border-box`
```css
* { box-sizing: border-box; }
```
| | `content-box` (default) | `border-box` |
|---|---|---|
| `height: 200px` means | Content only is 200 | Content + padding + border = 200 |
| Margin included? | No | **No** (margin is never included) |
| Padding/border | Added on top, element grows | Eat into the 200, content shrinks |

- 🎥 It basically changes the *definition* of width/height.
- 🎥 Example: height 200, padding 10+10, border 2+2 → content shrinks to ~176.
- ➕ Maths: 200 − 20 − 4 = **176**. (The video shows 176.8 because of screen DPI scaling; ignore the decimal.)
- 🎥 Very useful when converting **Figma designs to HTML/CSS**, since Figma sizes include borders.
- ➕ Standard practice: put `box-sizing: border-box` in your reset on every project.

## 8. Margin Collapse
- 🎥 Setup: two stacked boxes, each with `margin: 25px`. Gap between them is **25px, not 50px**.
- 🎥 Rule: when two margins touch, only the **larger** applies, **once**.
  - 25 & 25 → gap = 25
  - 25 & 35 → gap = 35
  - A: 30px, B: 20px → gap = 30
- 🎥 This confuses many developers ("my margin looks wrong").
- ➕ **Only vertical** (top/bottom) margins collapse. Horizontal (left/right) margins **never** collapse.
- ➕ It happens between **adjacent siblings** (and sometimes parent and first/last child). It does **not** happen in flex or grid layouts.
- ➕ Collapse uses max, not sum. It does not add them.

## 9. Quick Revision Checklist
- [ ] Order: content → padding → border → margin
- [ ] Padding is coloured by background, margin is not
- [ ] Default width/height = content only
- [ ] `box-sizing: border-box` makes width/height include padding + border
- [ ] Margin is never included in width/height
- [ ] Vertical sibling margins collapse to the larger one
- [ ] Use DevTools → Computed to debug spacing
- [ ] An element can have many classes, one id