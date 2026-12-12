# Medical Tetris: Clinical Edition

A medical-themed Tetris game in pure HTML, CSS, and JavaScript, with a hospital look, synthesized audio, and mobile touch controls. The seven pieces are color-coded and named after hospital supplies, the falling piece carries a small medical-cross marker, and the scoreboard uses clinical terms. There is no build step and there are no dependencies.

**[Play in your browser](https://kevinmsong.github.io/MedTetris/)**

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## Features

- **Classic Tetris play:** ghost piece preview, wall-kick rotation, soft and hard drop, combo bonus for consecutive line clears
- **Medical theme:** seven color-coded pieces named in the code after hospital supplies (Syringe, Pill Bottle, Stethoscope, Bandage, Medical Tape, IV Drip, Thermometer). They are drawn as glossy colored blocks, not as pictures of the supplies, and the names are not shown on screen. The falling piece has a small white cross on each cell, and line clears throw off medical-symbol, cross, and heart particles. Scores are shown as "Treatment Points", levels as "Emergency Level", and lines as "Cases Resolved". The HUD also has an ECG-style speed monitor and a storage-capacity (board fill) gauge.
- **Sound:** beeps, chimes, level-up and game-over (flatline) tones generated with the Web Audio API (no audio files), with a Sound on/off button
- **Achievements:** First Responder (clear 10 lines), Resident (reach level 5), Attending (score 10,000)
- **High score** saved in the browser's `localStorage`
- **Mobile:** touch controls and a responsive layout

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move left / right | ← / → | Swipe left / right |
| Rotate | ↑, Z, or X | Tap |
| Soft drop | ↓ | Swipe down |
| Hard drop | Space | Swipe up |
| Pause | P or Esc | |
| Restart (after game over) | R | |

## Scoring and levels

| Event | Points |
|---|---|
| Soft drop | 1 per cell |
| Hard drop | 2 per cell |
| 1 / 2 / 3 / 4 lines | 100 / 300 / 500 / 800 × level |
| Combo | +50 × number of line-clearing pieces placed in a row before this one |

You level up every 10 lines. Each level shortens the drop interval by 50 ms, from 1,000 ms at level 1 down to a 100 ms floor (level 19).

## Run locally

```bash
git clone https://github.com/kevinmsong/MedTetris.git
cd MedTetris
python -m http.server 8000      # or: npm start
```

Then open `http://localhost:8000` in your browser. Opening `index.html` directly also works. You need a modern browser with Canvas and Web Audio support.

## Project structure

```
MedTetris/
├── index.html                    # Page layout, HUD, achievements panel
├── css/styles.css                # Medical-themed styles and animations
├── js/
│   ├── game.js                   # Game loop, scoring, levels, achievements, high score
│   ├── tetromino.js              # Piece shapes and rotation
│   ├── board.js                  # Board state and line clears
│   ├── renderer.js               # Canvas rendering and effects
│   ├── controls.js               # Keyboard and touch input
│   └── audio.js                  # Web Audio sound synthesis
├── .github/workflows/deploy.yml  # GitHub Pages deployment
└── package.json                  # Convenience scripts only (no dependencies)
```

## Deployment

Every push to `main` deploys the site to GitHub Pages through `.github/workflows/deploy.yml`. In a fork, set **Settings → Pages → Source** to **GitHub Actions**. The site is static, so any static host (Netlify, Vercel, and so on) also works.

## Known issues

- Achievements are checked only when you level up, so Attending (10,000 points) unlocks at the next level-up after you pass 10,000, not the moment you reach it.
- Unlocked achievements are not cleared when you start a new game; they stay lit until the page is reloaded. They are not saved between visits.
- The deploy workflow is also triggered by pull requests to `main` (`deploy.yml` lists `pull_request` alongside `push`), so it starts the deploy job for pull requests as well as for pushes.

## License

MIT. See [LICENSE](LICENSE).

Inspired by Tetris (1984) by Alexey Pajitnov. Fonts: Orbitron, Roboto, and Roboto Mono (Google Fonts).
