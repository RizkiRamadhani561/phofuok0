# Fish Tank Stocking Calculator

A single-page aquarium stocking tool that helps hobbyists figure out how many fish can safely live in their tank. No backend, no auth, no persistence -- everything lives in page state.

## How to Run

**No build step needed.** Open `index.html` in any modern browser:

```bash
# Clone the repo
git clone https://github.com/RizkiRamadhani561/phofuok0.git
cd phofuok0

# Open directly
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

> Requires an internet connection on first load to fetch React, Framer Motion, and Google Fonts from CDN.

## Features

| Feature | Detail |
|---|---|
| **Tank size input** | Enter your tank volume in gallons |
| **Fish presets** | 8 common species as clickable cards -- Goldfish, Guppy, Betta, Neon Tetra, Angelfish, Corydoras, Platy, Molly |
| **Add fish** | Pick a species, set quantity, click Add Fish |
| **Stocking list** | Running list with per-row remove button and gallon breakdown |
| **Capacity bar** | Animated progress bar: green <=80% / yellow 80-100% / red overstocked |
| **Live summary** | e.g. "Your 20-gallon tank can fit 3 more Neon Tetras" or "Overstocked by 5 gallons!" |
| **Stats panel** | Tank / Used / Remaining gallon counters |
| **Framer Motion** | Staggered card entrance, spring list add/remove, animated capacity bar |
| **Accessible** | ARIA labels, semantic HTML, visible focus rings, prefers-reduced-motion respected |
| **Dark theme** | Slate palette with color-scheme: dark |

## Tech Stack

- React 18 (CDN UMD build, no bundler needed)
- Framer Motion 10 (CDN)
- Babel Standalone (in-browser JSX transform)
- Plain CSS custom properties
- Zero npm dependencies

## Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/my-feature`
3. Edit `index.html` (all-in-one) and `app.js` (logic reference copy)
4. Keep total repo size <= 25 KB
5. Open a Pull Request against `main` with a description of what you changed and why

### Ideas for Contribution

- Add more fish species with accurate bioload values
- Saltwater vs freshwater toggle
- Export stocking list as text
- LocalStorage persistence (opt-in)
- Tank shape presets with adjusted water volume calculations