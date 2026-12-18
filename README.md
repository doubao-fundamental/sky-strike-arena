# Sky Strike Arena

A 90-second aim & reaction booth mini-game built for the **Cloud9 x JetBrains: Sky's The Limit Hackathon 2026 — Category 3: Event Mini Game**.

Esports-arena themed, but fully original: every visual (cloud/crosshair logo, arena, targets, particles) is drawn in code with Canvas/SVG, and every sound is synthesized with WebAudio. No third-party or trademarked assets, no external requests.

## How to play

- One round = **90 seconds**. Targets pop up in the arena; click or tap them before their lifetime ring runs out.
- **Orb (cyan, 100 pts)** — standard target.
- **Dart (purple, 200 pts)** — smaller and moving.
- **Star (gold, 500 pts)** — rare, fast, short-lived.
- **Bomb (red ✕, −300 pts)** — do not hit; resets your combo and shakes the screen.
- Chain hits without missing to build a combo: every 8 chained hits raises the score multiplier, up to **×5**. Missing a shot or letting a target expire breaks the chain.
- Difficulty ramps over the round: targets spawn faster, live shorter, and move quicker.
- HUD shows time, score, combo multiplier, hits/shots and accuracy. Pause with the button, `P`, or `Esc`.
- After the round, enter a name to save your score to the **local leaderboard** (top 10 shown, stored in `localStorage` on the booth device — no account or network needed, ideal for a queue of event visitors taking turns).

## How to run

Open `index.html` in any modern browser. That's it:

- Single self-contained HTML file — no build step, no dependencies, no network requests.
- Works fully offline (double-click the file, or serve the folder with any static host, e.g. GitHub Pages).
- Mouse and touch supported; layout adapts to booth displays, laptops and phones.

## Why it fits the Event Mini Game brief

- **Instant to learn**: one verb — tap the targets, avoid the bombs. A visitor understands it in under five seconds, no tutorial needed.
- **Booth-friendly loop**: fixed 90-second rounds keep a queue moving; the local leaderboard gives the next person a score to beat.
- **Zero setup**: one file, offline, any screen with a browser. No installs, no accounts, no venue Wi-Fi dependency.
- **Replayable**: combo multiplier and ramping difficulty reward a second try without punishing first-timers.

## Tech

- Vanilla HTML/CSS/JavaScript, Canvas 2D rendering with `requestAnimationFrame`, devicePixelRatio-aware scaling.
- WebAudio oscillator sound effects (mutable), synthesized at runtime.
- `localStorage` leaderboard with HTML-escaped names.

## JetBrains tools used

The hackathon trial (All Products Pack + AI Ultimate) was redeemed on the team's JetBrains account on 2026-12-18. The project was then processed with a real JetBrains IDE:

- **WebStorm 2026.3.2** (build WS-263.9005.87) — opened the project and ran its command-line code inspector over the whole repository (`webstorm.sh inspect`, Project Default profile, JSON output). The `.idea/` folder in this repo (inspection profile + IDE-generated `.gitignore`) is the evidence.
- The inspection found a real accessibility issue — the leaderboard name input had no associated label (`HtmlFormInputWithoutLabel`). It was fixed by adding an `aria-label`, and a re-run confirmed the warning is gone.
- Remaining warnings were reviewed and kept deliberately: the `.low` / `.empty` CSS selectors are toggled from JavaScript at runtime, `webkitAudioContext` is a deliberate Safari fallback, and the duplicated-selector notes point at a tiny `$()` helper, not jQuery.
- A `webstorm.sh format -dry` check was also run; the single-file game keeps its hand-compact style, so no mass reformat was applied.
- See [`AI_SHOWCASE.md`](AI_SHOWCASE.md) for the AI workflow story.

## License

[MIT](LICENSE)
