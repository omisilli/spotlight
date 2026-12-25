# spotlight

A large logo lit by the pointer — the wordmark across the bottom of a
footer, dim and grainy, bright in a soft circle around the cursor. Or dark
until the pointer finds it. For an SVG, an image or plain text, from HTML
attributes; light and dark, with or without Lenis; no dependencies.

```html
<div data-pg-spotlight data-pg-spotlight-grain>
    <svg viewBox="0 0 1920 400" role="img" aria-label="Your brand">…</svg>
</div>
```

```sh
npm install @plusguard/spotlight
```

```ts
import { initSpotlight } from "@plusguard/spotlight";
import "@plusguard/spotlight/index.css";

initSpotlight();
```

Or the CSS from CSS, which lets you pick the cascade layer:

```css
@import "@plusguard/spotlight/index.css" layer(components);
```

### Without a build step

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@plusguard/spotlight@1.2.2/index.css" />
<script type="module">
    import { initSpotlight } from "https://cdn.jsdelivr.net/npm/@plusguard/spotlight@1.2.2/dist/index.js";
    initSpotlight();
</script>
```

Pin the version (`@1.2.2`) on a live site. A pinned URL never changes;
`@1` follows the newest 1.x release.

## Attributes

| Attribute                  | On       | What                                                      |
| -------------------------- | -------- | --------------------------------------------------------- |
| `data-pg-spotlight`        | The box  | Lights its first element — the logo                       |
| `data-pg-spotlight-grain`  | The box  | A fine, filmic texture on the logo — see [Grain](#grain)  |
| `data-pg-spotlight-touch`  | The box  | Keeps the logo on touch screens, where it is hidden by default |

Everything else — how bright, how big — is CSS: see [CSS variables](#css-variables).

## How it works

You write the logo once. The script lays a copy over it — the **lit
layer** — and shows that copy only inside a circle around the pointer:

| Layer           | Shows                          | Strength                            |
| --------------- | ------------------------------ | ----------------------------------- |
| Your logo       | Everywhere, always             | `--pg-spotlight-base` — 0.4         |
| The lit copy    | Only around the pointer        | `--pg-spotlight-lit` — 0.6          |

The circle is fully lit to `--pg-spotlight-size` (160px) and fades out by
`--pg-spotlight-fade` (420px) — or is as wide as the logo, see [The
look](#the-look-how-much-shows-how-wide-the-light). It follows the pointer,
and stays on it while the page scrolls under a still mouse — native
scrolling or Lenis.

- **A mouse or a pen** lights it; a finger does not (see [Touch
  screens](#touch-screens)).
- **The light comes up** when the pointer first moves on the page, and
  **goes out**, fading, when it leaves the window.
- **Only logos on screen** follow the pointer, at most once a frame — a
  footer far below costs nothing while you read the top of the page.
- **Logos rendered later** — another route, a section loaded on demand —
  are lit as they arrive.

The copy has no ids — a gradient, a clip or a pattern it uses is found in
your logo — and is hidden from screen readers; an image's copy has an empty
`alt`. Name the logo once: `role="img"` and an `aria-label` on an SVG, an
`alt` on an image — or `aria-hidden="true"` if the name is already said
elsewhere.

## What can be lit

The logo is the box's first element — any of these:

| The logo                                   | Colour from the page                | Grain | Size                   |
| ------------------------------------------ | ----------------------------------- | ----- | ---------------------- |
| An SVG drawn as paths — **the best**       | Yes, where its shapes have no fill  | Yes   | The box's width        |
| An SVG with `<text>` in a web font         | Yes                                 | Yes   | The box's width        |
| An image — `<img src="logo.svg">`, a PNG   | No: the file's own colours          | Yes   | The box's width        |
| Plain text — `<span>PlusGuard</span>`      | Yes, the text colour                | Yes   | Its own font size      |

**Paths** need nothing to load and look the same everywhere: export the
logo from your design tool, or turn its letters into outlines. **A font**
is the quickest — type the name, pick the face — but until the font has
loaded a fallback stands in, and the `viewBox` has to fit the word: give
it the word's full width, side bearings and all, so a slightly different
build of the font is not cut at the end.
**An image** is one file for light and dark: it will not turn with the
page, so a dark logo is lost on a dark footer. **Plain text** sizes like
text (`font-size`, `clamp()`), not by the box's width.

```html
<!-- Set in a font: the viewBox fits the word; the font loads as any web font. -->
<div data-pg-spotlight data-pg-spotlight-grain>
    <svg viewBox="0 -150 898 152" role="img" aria-label="PlusGuard">
        <text font-family="Roboto" font-weight="900" font-size="200" letter-spacing="-5">PlusGuard</text>
    </svg>
</div>
```

Whatever it is, the logo is a picture: no text cursor over it, nothing to
select — inside a link, the link's pointer.

## The look: how much shows, how wide the light

Two choices, both CSS: how much of the logo shows without the light
(`--pg-spotlight-base`), and how the light falls off around the pointer
(`--pg-spotlight-size`, `--pg-spotlight-fade`).

| Look                              | `base` | `size` | `fade`  | `lit` | The logo                                                                   |
| --------------------------------- | ------ | ------ | ------- | ----- | -------------------------------------------------------------------------- |
| Dim, a circle of light — the default | `0.4`  | `160px` | `420px` | `0.6` | Always there; brighter around the pointer                                |
| Dark, a small circle              | `0`    | `160px` | `420px` | `0.6` | Not there at all, but in a circle around the pointer                      |
| Dark, a wide soft light — bugatti.com's | `0`    | `0%`   | `60%`   | `0.4` | Not there without the pointer — then the letters fade out the farther they are from it; never a hard circle |

```css
/* bugatti.com's: the light as wide as the logo, fading all the way. */
.footer-logo {
    --pg-spotlight-base: 0;
    --pg-spotlight-lit: 0.4;
    --pg-spotlight-size: 0%;
    --pg-spotlight-fade: 60%;
}
```

`size` and `fade` take a length or a percentage. A percentage is a share
of the way from the pointer to the logo's farthest corner — so the light
grows with the logo. `0%` means no fully lit middle at all: it starts to
fade right at the pointer. For a softer edge, move `fade` away from
`size`; for a hard one, bring them together.

Anything between works too: a `base` of `0.15` is a faint outline that
lights up.

### Edge to edge, on the bottom

As bugatti.com's footer has it: the logo runs from one side of the page to
the other and sits on its bottom edge, a little cut by it. Take the box out
of the footer's side padding, and cut it short:

```css
.footer-logo {
    margin-inline: calc(-1 * var(--footer-padding)); /* to the page's sides */
    overflow: hidden;
}
.footer-logo > * {
    margin-bottom: -1%; /* how much the bottom cuts: a share of the width */
}
```

Standing on the bottom edge without a cut: no negative margin, no
`overflow` — and a `viewBox` that ends where the letters do, so the drawing
has no empty strip below them.

## Grain

`data-pg-spotlight-grain` gives the logo a fine, filmic texture — dense,
small dots, as on bugatti.com: it is cut from noise. The noise is measured
in the page's pixels, not in the drawing's own units, so the grain is the
same on every logo, whatever its `viewBox` — and on an image or plain text
too. The filter is added to the page once, by the script.

Grain is texture, not light: at full strength the dots stand out; with a
softer `--pg-spotlight-lit` (0.4 or so) they read as a grey.

## Colour

Without a colour of its own, an SVG logo takes `--pg-spotlight-color` — the
text colour unless set — so it is dark on a light page and light on a dark
one. A logo with its own fills keeps them: a gradient, two colours. Plain
text takes the text colour (`color`); an image keeps the file's.

A gradient can turn with light and dark too, if its colours come from
the page:

```html
<linearGradient id="metal">
    <stop offset="0" />
    <stop offset="1" />
</linearGradient>
```

```css
#metal stop:nth-child(1) { stop-color: var(--metal-1); }
#metal stop:nth-child(2) { stop-color: var(--metal-2); }
```

## Recipes

All CSS — variables on the box, and the lit copy styled through
`[data-pg-spotlight-lit]`, which the script writes on it. The examples'
first footer has every one of these, with the CSS written out as you pick.

| Recipe | CSS |
| ------ | --- |
| **A brand colour** | `--pg-spotlight-color: #ff0033;` |
| **Another colour in the light** — grey, gold where the pointer is | `.logo > [data-pg-spotlight-lit] { fill: gold; }` |
| **An outline, filled by the light** | the logo `fill: none; stroke: currentColor; stroke-width: 1px; vector-effect: non-scaling-stroke` — and `filter: none` on it if it has grain: a thin line is lost in it |
| **A torch** — a hard edge | `--pg-spotlight-size: 200px; --pg-spotlight-fade: 210px;` |
| **A ghost** — barely there | `--pg-spotlight-base: 0.12;` |
| **The light blends** with the logo | `.logo > [data-pg-spotlight-lit] { mix-blend-mode: screen; }` — `multiply` on a light page |
| **No grain** | leave out `data-pg-spotlight-grain` |

```css
/* An outline, filled by the light. */
.logo > svg:not([data-pg-spotlight-lit]) {
    filter: none;
}
.logo > svg:not([data-pg-spotlight-lit]) path {
    fill: none;
    stroke: currentColor;
    stroke-width: 1px;
    vector-effect: non-scaling-stroke;
}
```

## Touch screens

A finger has no "over" — no light, and nothing to find. So on a touch
screen (`hover: none`) the logo is **hidden**, gone from the layout — as
the Gaga and Baibars sites hid it on phones.

To keep it there, without the light, at `--pg-spotlight-touch` (0.2):

```html
<div data-pg-spotlight data-pg-spotlight-touch>…</div>
```

A logo set to `0` stays visible on a phone this way too — at the touch
strength, not at nothing.

## Written by spotlight

| Where     | What                                                                       |
| --------- | -------------------------------------------------------------------------- |
| The copy  | `data-pg-spotlight-lit`, `aria-hidden="true"`                              |
| The box   | `data-pg-spotlight-active`: `"true"` while a mouse is on the page          |
| The box   | `--pg-spotlight-x`, `--pg-spotlight-y`: the pointer, from the box's top left |

## CSS variables

Set anywhere above the logo — media queries welcome.

| Variable                 | Default        | What                                                  |
| ------------------------ | -------------- | ----------------------------------------------------- |
| `--pg-spotlight-color`   | `currentColor` | The logo's colour, where its SVG has none             |
| `--pg-spotlight-base`    | `0.4`          | How much shows without the light; `0` for none        |
| `--pg-spotlight-lit`     | `0.6`          | How bright it is in the light                         |
| `--pg-spotlight-size`    | `160px`        | The circle's fully lit middle — a length, or a % of the way to the logo's farthest corner |
| `--pg-spotlight-fade`    | `420px`        | Where its soft edge ends — a length or a %           |
| `--pg-spotlight-touch`   | `0.2`          | How much shows on a touch screen, with `data-pg-spotlight-touch` |

With reduced motion asked for, the light comes and goes without fading.

## Lenis

Makes no difference — nothing to hand over. The light is placed from the
pointer and the logo's place on the screen, every frame something moves,
so it follows the page however it scrolls: natively, with Lenis, or with
anything else.

## From the old footer

| Old (Gaga, Baibars)                          | Now                                                |
| -------------------------------------------- | -------------------------------------------------- |
| Two copies of the SVG, `.logo-base` and `.logo-spot` | One; the script adds the copy                 |
| `<filter id="noiseFilter">` in each SVG — the same id twice on a page | `data-pg-spotlight-grain`; one filter for the page |
| The grain in the drawing's units: coarse on a small `viewBox`, fine on a large one | In the page's pixels: the same on every logo |
| `opacity: .4` on each copy                   | `--pg-spotlight-base`, `--pg-spotlight-lit`        |
| `--r1` / `--r2`                              | `--pg-spotlight-size` / `--pg-spotlight-fade` — px, or % for a light that grows with the logo |
| The light stayed behind when the page scrolled | It stays on the pointer                          |
| `.qua-footer` listened for the pointer       | The whole page: the light can reach the logo from above it |
| Hidden on phones by the theme (`display: none`) | Hidden on touch screens by default; `data-pg-spotlight-touch` keeps it |

## React

Call `initSpotlight` once, in an effect — it returns its own cleanup:

```tsx
useEffect(() => initSpotlight(), []);
```

The logos are markup; logos rendered later are lit too. The copy is added
after hydration, so the server's HTML and the browser's agree; the cleanup
takes the copies away again. If `initSpotlight` is called again before the
first cleanup runs (React remounting in development), only the newest call
answers.

See [`examples/react/Example.tsx`](examples/react/Example.tsx): the same page
as the static example, footer by footer, the choices as React state. The
plain HTML version is in [`examples/static/index.html`](examples/static/index.html), with
a light/dark switch and five footers, each saying whether it shows on
phones:

1. **PlusGuard — every option**: buttons for each choice — dim, a ghost or
   dark; a small circle or wide; a soft edge or a torch; the light's
   strength; the text colour, a brand colour, gold in the light, or an
   outline filled by the light; grain; blend — and the CSS for what you
   pick, written out.
2. **Gaga** — its own metal gradient, grain, 40% showing.
3. **Baibars** — the text colour, grain, 40% showing.
4. **Bugatti** — dark until found, edge to edge: wide, soft and dark, or a
   small circle, dark.
5. **Set in a font** — on the page's bottom: a small circle, wide and soft,
   or wide, soft and dark.

The React example has the same five.

## In practice, with our other packages

The same page once more, the way we would build it on a site — start from
this one: [`examples/in-practice/static`](examples/in-practice/static/index.html),
[`examples/in-practice/react`](examples/in-practice/react/Example.tsx), and
the look they share, [`example.css`](examples/in-practice/example.css).

| Package            | What it does there                                                    |
| ------------------ | --------------------------------------------------------------------- |
| `skeleton`         | Grey words in the footers' columns, as tall as the links they stand for |
| `loading-progress` | The line along the top, until nothing on the page is `aria-busy`      |
| `scrollbar`, Lenis | The page's scroll and its bar; the light stays on the pointer as they move the page |

- **The logo waits for nothing.** It is in the HTML, and lit once the script has
  run; only the links above it come from the server. The grey ones are as tall, so
  the logo does not move when they arrive.
- **An edge-to-edge logo runs under the bar**, as a banner would: no gutter.

Lenis with our own bar is what we recommend, and what the page opens with; two
switches at its top show it without either. It stands on the skeleton every site
of ours has — the page in `.pg-bodyUp`, the footer in `.pg-bodyDown`, both in
`.pg-body`. The last footer is the page's own; the others are samples.

The box at the top left is the example's, not the page's: how long the
made-up server takes, from 0 to 5 seconds. On a site, leave out its files —
`demo.css`, `static/demo.js` and `react/DemoWait.tsx`.
