# AquaStock — Fish Tank Stocking Calculator

A single-page aquarium stocking tool with a hand-crafted aquatic aesthetic (no generic AI-template look). Helps hobbyists figure out how many fish can safely live in their tank. No backend, no auth, no persistence — everything lives in page state.

## How to Run

**No build step.** Open `index.html` in any modern browser:

```bash
git clone https://github.com/RizkiRamadhani561/phofuok0.git
cd phofuok0
open index.html      # macOS
start index.html     # Windows
xdg-open index.html  # Linux
```

> Needs internet on first load for React, Framer Motion, and Google Fonts (DM Serif Display + DM Sans) from CDN.

## Features

- **Tank size input** (gallons) with focus ring
- **Fish presets** — 8 species as cards with per-fish gallon cost (Goldfish, Guppy, Betta, Neon Tetra, Angelfish, Corydoras, Platy, Molly)
- **Add fish** — pick species, set quantity, click Add
- **Stocking list** — running list with per-row remove; spring + slide-out exit animation
- **Water tank visual** — not a generic progress bar; an animated fill that shimmers like real water, green → amber (>80%) → red (overstocked)
- **Stats panel** — Tank / Used / Free gallons in tabular numerals
- **Live summary** — e.g. "Room for 5 more Guppies. Looking good!" or "Overstocked by 5 gal — remove some fish."
- **Framer Motion** — staggered entrance, spring list add/remove, animated tank fill
- **Atmosphere** — floating CSS bubbles + film-grain overlay + bioluminescent glow
- **Accessible** — ARIA roles/labels, visible focus rings, `prefers-reduced-motion` honored (animations disabled)

## Design Notes (why it does not look like AI slop)

- **Saturated aquatic palette** — neutrals are shifted toward deep ocean teal, not flat grey-slate
- **Type pairing** — DM Serif Display headings + DM Sans body for personality
- **Color-matched shadows** — shadows tinted with the same hue as the surface, not grey boxes
- **Nested corner radius** — outer cards 20px, inner elements 12px (outer minus 8px gap)
- **Texture** — SVG film grain + radial glow add depth without images
- **Action-driven animation** — remove button slides up & fades (communicates "leaving"), not just a fade

## Tech Stack

- React 18 (CDN UMD)
- Framer Motion 10 (CDN)
- Babel Standalone (in-browser JSX)
- Pure CSS custom properties + `@keyframes`
- Zero npm dependencies

## Contributing

1. Fork the repo
2. Branch: `git checkout -b feat/my-feature`
3. Edit `index.html` (everything is inline)
4. Keep total repo size <= 25 KB
5. Open a PR against `main` describing the change

### Ideas

- More species / bioload accuracy
- Saltwater vs freshwater toggle
- LocalStorage persistence (opt-in)
- Export stocking list as text