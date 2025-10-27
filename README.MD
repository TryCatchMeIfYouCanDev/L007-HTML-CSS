# LESSON SEVEN - CSS Guide Summary

## 1. Colors

CSS supports multiple standards for defining colors:

| Method       | Description                              |
| ------------ | ---------------------------------------- |
| RGB          | Red, Green, Blue.                        |
| RGBA         | Includes alpha channel for transparency. |
| HEX          | Hexadecimal notation.                    |
| Named Colors | Predefined color names.                  |

**Web Safe Colors:**

- 216 colors ensuring compatibility with older browsers.
- HEX shorthand is allowed if pairs of digits are identical (#ff0000 → #f00).

**Transparency:**

- `opacity`: Controls the opacity of the entire element (0 = fully transparent, 1 = fully visible).
- `rgba()`: Controls only the color transparency of the element.
- Modern HEX can also include alpha but `rgba()` is easier to manage for decimal values.

**Examples:**

```css
background-color: rgb(128, 128, 128);
background-color: rgba(255, 0, 0, 0.1);
background-color: #f00;
```

**HSL:**

- Hue, Saturation, Lightness.

## 2. Font Management

**Font-Family:**

- Sets the font of an element.
- Accepts a comma-separated list; order matters (priority from first to last).
- Include `sans-serif` as fallback.

**Web Fonts:**

- Local or remote (e.g., Google Fonts).
- Import via `@import url();` or `<link>` in HTML.
- SASS reduces the need for `@import`.

**Font Styling Example:**

```css
.bold {
  font-weight: bold;
}
.italic {
  font-style: italic;
}
.color1 {
  background-color: black;
  color: white;
}
.color2 {
  background-color: orange;
  color: white;
}
```

**Specificity:**

- ID selectors (`#id`) > Class selectors (`.class`) > Tag selectors (`p`).
- `!important` overrides specificity but is discouraged.

**Inheritance:**

- Text properties (color, font-size, font-family) inherit from parent elements.
- Box properties (margin, padding, border) do not inherit.

## 3. Box Model and Measurements

**Components of Box Model:**

1. Content: Actual element content (text, images). `width` and `height` define this.
2. Padding: Transparent space around content.
3. Border: Surrounds padding and content.
4. Margin: Space outside the box.

**Width Calculation:**

- By default: `width` + `padding` + `border` + `margin`.
- `box-sizing: border-box` includes padding and border within width.

**Examples:**

```css
article {
  background-color: #888;
  width: 500px;
  border: 5px solid #666;
  padding: 10px;
  margin: 10px;
  box-sizing: border-box; /* total width remains 500px */
}
```

**Units:**

- `px`, `pt`, `em`, `rem`, `%` for precise sizing of dimensions and spacing.

**Centering Elements:**

```css
body {
  width: 1200px;
  margin: 0 auto;
}
```

**Universal Box-Sizing Reset:**

```css
* {
  box-sizing: border-box;
}
```

## 4. Float and Layout

**Floating Elements:**

- `float: left`, `float: right`, `float: none`.
- Causes elements to move left or right, breaking normal flow.

**Clear Floating:**

- `clear: left`, `clear: right`, `clear: both`.
- Ensures subsequent elements start below floated elements.

**Collapsing Parent Issue:**

- When all children are floated, the parent collapses.
- Solutions:
  1. `overflow: auto` or `hidden` on parent.
  2. Clearfix Hack (preferred for complex layouts):

```css
.clearfix::after {
  content: "";
  clear: both;
  display: table;
}
```

- Usage:

```html
<section class="clearfix">
  <aside>Sidebar</aside>
  <article>Main Content</article>
</section>
```

**Two-Column Layout Example:**

```css
aside {
  background-color: rgba(255, 0, 0, 0.5);
  width: 600px;
  float: left;
}
article {
  background-color: #888;
  width: 600px;
  float: right;
}
footer {
  clear: both;
}
section {
  overflow: auto; /* alternative to clearfix */
}
```

**Notes:**

- Total column widths must not exceed parent width.
- Box model and float concepts are essential for multi-column layouts.
- Clearfix is safer for complex or legacy layouts, while `overflow` is faster for simple cases.
- Do not use `overflow` and `clearfix` together; choose based on context.

**Useful Links**

1. https://en.wikipedia.org/wiki/Web_colors
2. https://www.screenresolution.org/
3. https://en.wikipedia.org/wiki/Responsive_web_design
4. https://www.w3schools.com/howto/howto_css_clearfix.asp
5. https://www.w3schools.com/cssref/css_fonts_fallbacks.php
6. https://fonts.google.com/
7. https://htmlcolorcodes.com/color-chart/web-safe-color-chart/
