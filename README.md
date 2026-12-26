# Physics Lab

**Live:** [https://erikschiegg.github.io/physics-lab/](https://erikschiegg.github.io/physics-lab/)

Free, ad-free, offline-ready physics trainers built as single-file HTML apps — inspired by the Swiss secondary-school reference (*DMK/DPK Formeln und Tafeln*). Runs entirely in the browser with no trackers, cookies, or backend.

## Key Features

- **Multilingual (8 languages):** Built-in German and English plus downloadable JSON packs for French, Italian, Spanish, Ukrainian, Portuguese (Brazil), and Japanese. Language selection carries across modules via URL parameter (`?lang=`) and `localStorage`.
- **Interactive & beginner-friendly:** Inline SVG diagrams and live animations (e.g. water analogy, circuits, series/parallel comparison, motion graphs), quick-check quizzes, mini-games, a 3-stage hint system, offline Web Audio sound feedback, and adaptive leveling.
- **Teacher Mode (printable worksheets):** Generate clean black-on-white print/PDF worksheets with selectable levels, task counts, optional name/date lines, and a separate answer sheet on page 2.
- **Privacy first:** All progress, highscores, and settings stay strictly local in your browser (`localStorage`).

## Modules

1. **SI Units** — Base units, prefixes (`k`, `m`, `µ`, `n`), and conversions
2. **Kinematics** — Speed, distance, time, acceleration, and live motion diagrams
3. **Dynamics & Forces** — Forces, Newton's laws, momentum, work, energy, power, and 3-step word problems
4. **Electricity** — Voltage, current, resistance (Ohm's law), circuits, series/parallel connections, power, energy costs, and mini-games
5. **Thermodynamics** — *(coming next)* Temperature, heat capacity, expansion, and phase changes

## Usage

Open the live link above, or clone the repo and serve it locally (required so browsers can fetch the `./lang/*.json` files):

```bash
python3 -m http.server 8000
