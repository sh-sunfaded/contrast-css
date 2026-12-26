# contrast-css

English | [日本語](README.ja.md)

A CSS library for building pages in black and white only. No rounded corners, shadows or gradients: emphasis comes from thick rules and inverted blocks. It is a single CSS file with no dependencies.

For React, see [contrast-css-react](https://github.com/sh-sunfaded/contrast-css-react).

## Install

```sh
npm install contrast-css
```

```html
<link rel="stylesheet" href="node_modules/contrast-css/contrast.css">
```

Or load it from a CDN.

```html
<link rel="stylesheet" href="https://unpkg.com/contrast-css@0.1.1/contrast.css">
```

## Usage

Divide the page into `ct-paper-white` and `ct-paper-black` sections. Text and rules inside switch color to match the background.

```html
<section class="ct-paper-white">
  <div class="ct-container">
    <p class="ct-label">LABEL</p>
    <h2 class="ct-h2">Major heading<span class="ct-em">inverted emphasis</span></h2>
    <p class="ct-sub">Gradations via black/white opacity only.</p>
  </div>
</section>

<section class="ct-paper-black">
  <div class="ct-container">
    <div class="ct-rule"></div>
    <ul class="ct-rows">
      <li>One-line list with thick top/bottom rules</li>
    </ul>
  </div>
</section>
```

## Classes

| Class | Role |
| --- | --- |
| `.ct-paper-white` / `.ct-paper-black` | Paper tokens (bulk-defines background, text, rules, inversion) |
| `.ct-container` | Centered container |
| `.ct-section` | Vertical section spacing |
| `.ct-grid-2` / `.ct-grid-4` | 2-column / 4-column grid |
| `.ct-h1` / `.ct-h2` / `.ct-h3` | Headings (extra-bold serif, tight tracking) |
| `.ct-label` | Label (mono, wide letter-spacing) |
| `.ct-mono` | Monospace |
| `.ct-ruby` | Ruby annotation |
| `.ct-sub` | Sub-text (opacity 0.6) |
| `.ct-rule` | Thick rule (4px) |
| `.ct-frame` | Frame (4px) |
| `.ct-outline` | Small outline (2px) |
| `.ct-rows` | One-line list with thick top/bottom rules |
| `.ct-pitch` | Thick left rule pitch |
| `.ct-lined` | Continuous thin-ruled list |
| `.ct-em` | Inversion emphasis span |
| `.ct-band` | Tagline band |
| `.ct-chip` / `.ct-badge` | Chip / badge (inverted) |
| `.ct-pairs` | List of opposing pairs |
| `.ct-facts` | FACTS definition list |
| `.ct-table` | Bordered table |
| `.ct-input` / `.ct-select` / `.ct-textarea` | Form components |
| `.ct-btn` / `.ct-btn-solid` | Button (outline / inverted) |
| `.ct-error` | Error (the only exception color) |
| `.ct-reveal` | Appearance animation (shown with `.is-shown`) |

The only other color is the red used for errors (`#DC2626`).

## Reveal on scroll

With the script below, elements marked `.ct-reveal` fade in once when they enter the viewport. Without the script they stay hidden.

```js
const io = new IntersectionObserver(function (entries) {
  for (const e of entries) {
    if (e.isIntersecting) {
      e.target.classList.add("is-shown");
      io.unobserve(e.target);
    }
  }
}, { threshold: 0.15 });
document.querySelectorAll(".ct-reveal").forEach(function (el) {
  io.observe(el);
});
```

## License

[MIT](LICENSE)
