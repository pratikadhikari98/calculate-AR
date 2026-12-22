# calculate-AR

An interactive single-file HTML, CSS, and JavaScript calculator inspired by the **iOS 27 Liquid Glass** design language — with zero external dependencies.

**Live Demo:** https://pratikadhikari98.github.io/calculate-AR/

## Features

- **iOS 27 Liquid Glass material**: Layered `backdrop-filter` blur/saturation, darkened rim edges for depth, bright specular highlights, pointer-tracked caustic sheen on hover, and tactile spring press animations.
- **Clear ↔ Tinted slider**: Adjust the glass transparency live from **Ultra-clear** to **Tinted**, inspired by iOS 27's `Settings > Appearance > Liquid Glass`.
- **Dark & Light modes + Accent swatches**: Switch between **Amber** (classic iOS), **Calc 27** (blue operators + lime `=`), and **Titanium** monochrome.
- **Basic & Scientific modes**: Toggle via the bottom-left calculator button for `2nd` functions, `Deg`/`Rad`, trig/hyperbolic functions, logarithms, factorials, powers, parentheses, and memory (`mc`, `m+`, `m−`, `mr`).
- **Floating History Sheet**: Recall or clear past calculations (persisted in `localStorage`).
- **Smart & Safe Math**: Smart `AC` / backspace toggle, smart `%` (`200 + 10%` → `220`), repeated `=`, floating-point precision cleanup, and a custom shunting-yard parser (no `eval`).
- **Keyboard & Accessibility**: Full keyboard shortcuts (`0–9`, `+ − * / ^ %`, `( )`, `Enter`/`=`, `Backspace`, `Esc`/`C`), tap-to-copy result, focus-visible rings, and `prefers-reduced-transparency` / `prefers-reduced-motion` support.

## Usage

Open `index.html` directly in any modern browser, or deploy the repository root with **GitHub Pages**.
