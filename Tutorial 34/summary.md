# CSS Float & Clear (Tutorial 34): Quick Revision

## TL;DR
- `float` pushes an element left/right so other content wraps around it.
- `clear` tells an element: "no floating elements next to me."
- Both are old. Use **Flexbox / Grid** for modern layouts. Learn float/clear only to maintain old sites.

---

## From the video

### 1. Why learn it?
- Flexbox made float/clear rarely needed, but clients may show you old sites that use them. You must be able to read and maintain them.

### 2. `float`
- **Definition (video):** `float: left` floats the element to the left and lets content flow on its right side. `float: right` does the opposite.
- **Classic use:** newspaper/blog layouts, image on one side, article text wrapping on the other.
- **Demo setup:** `.cards` > three `.card` divs, an `<img width="230">`, a paragraph in card 1. Black border on `.cards` (parent), red border on `.card` (children) to see the space each takes.

```css
img { float: left; }   /* text flows on the right */
img { float: right; }  /* text flows on the left */
```

### 3. Overflow problem
- When an element is floated, it can **overflow its parent container** (parent doesn't wrap around it).
- **Fix shown:** `display: flow-root;` on the parent container.
- **Other fixes mentioned:** set a margin, or `overflow: auto` on the parent.

```css
.cards { display: flow-root; }
```

### 4. `clear`
- **Definition (video):** an element uses `clear` to say "don't allow floating elements on my side."
- **Values:**
  - `clear: right` → no floats allowed on my right.
  - `clear: left` → no floats allowed on my left.
  - `clear: both` → no floats on either side.
- **Effect:** the element moves **down** below the float to get its own space.
- **Demo:** `.card:nth-child(3) { clear: right; }` (note: the image counts as child 1, so the 2nd card is child 3, he corrected this mid-video).
- **Left-float example:** if the image floats left but the card has `clear: right`, the image is still allowed on the left. With `clear: both`, it is blocked on both sides.

```css
.card:nth-child(3) { clear: both; }
```

### 5. Instructor's opinion
- Avoid float/clear for layouts. It's confusing and not the right way to build layouts.
- Know them for maintenance. Build with **Flexbox / CSS Grid**.

---

## Gaps filled (not in the video)

- **Why the parent collapses:** floated elements are taken out of normal flow, so the parent ignores their height.
- **`flow-root`** creates a new block formatting context, so the parent contains its floats. It's the clean modern fix.
- **Old-school fix, "clearfix":**
  ```css
  .parent::after { content: ""; display: block; clear: both; }
  ```
  You'll see this a lot in old code.
- **Other values:** `float: none` (default), `clear: none` (default).
- **`clear` only affects the element it's set on**, relative to floats before it in the HTML.
- **Memory trick:** `float` = "move aside, let text wrap." `clear` = "get away from floats, give me my own row."

---

## Cheat sheet

| Property | Value | Meaning |
|---|---|---|
| `float` | `left` | Stick left, content wraps on the right |
| `float` | `right` | Stick right, content wraps on the left |
| `float` | `none` | Default, no float |
| `clear` | `left` | No floats on my left |
| `clear` | `right` | No floats on my right |
| `clear` | `both` | No floats on either side |
| `parent` | `display: flow-root` | Contain floated children |