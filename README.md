# Aero Drift — Sneaker Colourway Selector

A full-screen e-commerce hero for a fictional running-sneaker line, styled with console-game UI cues (hexagon badges, X / Y / B key buttons, a chunky progress bar, a GOLD rank pill).

**12 colourways**, each with its own model name and colour theme. The whole page re-themes when the shoe changes.

## Features
- Mouse wheel / trackpad steps one shoe per gesture; arrows, ← / → keys and touch swipe too
- Animated theme colours (`@property`), letter-by-letter giant name swap, sliding product text
- Load intro timeline, idle float, hover parallax and shoe tilt
- **X** Size guide (UK / EU / cm), **Y** Wishlist per shoe, **B** Add to bag with a flying shoe and free-shipping progress
- Responsive single-column layout for phones and portrait screens
- Respects `prefers-reduced-motion`

## Run
No build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

Plain HTML + CSS + vanilla JS in one file. The Schibsted Grotesk font is embedded; shoe images live in `img/`.
