# contrast-css

English | [日本語](README.ja.md)

A dependency-free, framework-agnostic standalone CSS library built solely with pure-white ⇄ pure-black contrast. 33 `.ct-*` classes.

## Overview

- Colors are only `#FFFFFF` / `#000000` (gradations via black/white opacity only). The only exception color is error red `#DC2626`
- No rounded corners, no shadows, no gradients (explicit `border-radius: 0` / `box-shadow: none`)
- Decoration is limited to rules and inversion. Emphasis is done by **inversion**, not color
- No dependencies such as Tailwind. Works by loading a single file

## Installation

```sh
npm install contrast-css
```

CDN (after publication):

```html
<link rel="stylesheet" href="https://unpkg.com/contrast-css@latest/contrast.css">
```

## Usage

```html
<link rel="stylesheet" href="node_modules/contrast-css/contrast.css">
```

Alternately laying out the page with `<section class="ct-paper-white">` and `<section class="ct-paper-black">` inverts the tokens per paper. On the black paper, inversion blocks (`.ct-em` etc.) automatically become white background with black text.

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

## Class list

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

## Appearance animation (optional JS)

`.ct-reveal` does not work with CSS alone, so if needed, copy the following snippet into a `<script>`. Threshold 0.15, once only, and `prefers-reduced-motion` is already handled on the CSS side.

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

## Tailwind comparison (design source)

This library was extracted from a Tailwind CSS template; the original utilities for the major classes are as follows.

| contrast.css | Original Tailwind utility |
| --- | --- |
| `.ct-paper-white` / `.ct-paper-black` | `bg-white text-black` / `bg-black text-white` |
| `.ct-container` | `max-w-4xl mx-auto px-6` |
| `.ct-section` | `py-16 md:py-24` |
| `.ct-h1` | `font-serif font-black leading-none tracking-tight text-6xl md:text-9xl` |
| `.ct-h2` | Same as above `text-4xl md:text-6xl` |
| `.ct-h3` | Same as above `text-3xl md:text-5xl` |
| `.ct-label` | `font-mono text-xs tracking-widest` |
| `.ct-sub` | `text-black/60` / `text-white/60` |
| `.ct-em` | `bg-black text-white px-2` (white bg black text on black paper) |
| `.ct-band` | `bg-black text-white px-4 py-2 font-bold` |
| `.ct-frame` | `border-4` |
| `.ct-outline` | `border-2` |
| `.ct-rule` | `border-b-4` |
| `.ct-rows` | `border-y-4 divide-y-2` |
| `.ct-pitch` | `border-l-4 pl-4` |
| `.ct-input` etc. | `border-2 px-3 py-2` |
| `.ct-error` | `text-red-600 font-bold` |

## Conventions

- Papers alternate pure white ⇄ pure black. Colors are only `#FFF` / `#000`
- Gradations via black/white opacity only. The only exception color is error red `#DC2626`
- No rounded corners (`border-radius: 0`). No shadows. Thick rules 4px, thin rules 2px
- Major headings in extra-bold serif; labels and numbers in mono
- No infinite animations (appearances are a one-time fade via `.ct-reveal` only)

## License

MIT (see [LICENSE](LICENSE)).
