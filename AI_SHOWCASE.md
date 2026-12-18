# AI Workflow Showcase — Sky Strike Arena

_For the Best AI-Powered Workflow Story bonus. Written honestly: what the AI did, what the human decided, and where the workflow is still pending._

## The setup

One human, one AI agent, one hard rule: **free tools only**. The human set the constraints and made every irreversible call (which hackathon, which category, what gets published). The agent did the legwork: research, prototyping, packaging, and verification.

## How the game was built

1. **Choosing the fight.** The agent surveyed the open hackathons and compared prize pools, expected submission counts, and eligibility. Cloud9 x JetBrains Category 3 (Event Mini Game) won: a playable product plus a clear write-up beats a leaderboard grind.
2. **Designing for a booth.** The brief was translated into constraints before any code: 90-second rounds (queue-friendly), one-verb gameplay (learnable in seconds), local leaderboard (no accounts, no network), single offline file (no venue Wi-Fi risk).
3. **Prototyping in one pass.** The agent wrote the complete game as a single self-contained `index.html` — Canvas rendering, WebAudio-synthesized sound, four target types, combo multiplier up to ×5, ramping difficulty, pause, and a `localStorage` leaderboard. All artwork is drawn in code; no third-party or trademarked assets.
4. **Verification, not vibes.** The JavaScript was syntax-checked and the game logic exercised headlessly before the prototype was handed over for a human playtest. Numbers in this package (round length, scoring, combo rules) are read from the shipped code, not from memory.
5. **Packaging.** README, MIT license, methodology, demo script with English subtitles, and a missing-items checklist were prepared as one submission package, with every claim cross-checked against the actual files.

## Human in the loop

- Category and concept approved by the human before building.
- Playtest feedback (difficulty, feel) comes from the human; tuning changes only what the feedback identifies.
- Nothing public without explicit approval: the GitHub repository, the YouTube demo, and the Devpost submission each wait for a human "go".

## JetBrains tooling — what actually happened

The hackathon trial codes arrived by email and were redeemed on the team's JetBrains account on 2026-12-18 (All Products Pack + AI Ultimate, no card attached). The project was then opened in **WebStorm 2026.3.2** and checked with the IDE's own tooling:

- The command-line inspector (`webstorm.sh inspect`, Project Default profile) analyzed every file in the repo. The `.idea/` folder committed here is the evidence.
- It caught a genuine accessibility bug the agent's own checks had missed: the leaderboard name input had no associated label. Fixed with an `aria-label`; a second inspection run confirmed the warning cleared.
- The other warnings were triaged, not blindly "fixed": runtime-toggled CSS classes (`.low`, `.empty`), the `webkitAudioContext` Safari fallback, and duplicated-selector notes against a hand-rolled `$()` helper are all intentional.
- A formatter dry-run (`webstorm.sh format -dry`) was evaluated and deliberately not applied — reformatting would churn the whole single-file game for no functional gain.

Stated plainly: Junie / JetBrains AI was not used for a coding task in this pass — activating it requires signing in to the JetBrains account inside the IDE, which is a human step. The AI workflow story above is the agent workflow that built the game; the JetBrains evidence is the WebStorm inspection pass described here.

## What the AI workflow bought

- **Speed**: concept → playable prototype → submission package in about a day of elapsed time.
- **Coverage**: eligibility checks, deadline tracking, and packaging details that are easy to forget under time pressure.
- **Honesty guardrails**: the agent is instructed to report blockers as blockers — e.g. the trial code was reported as missing until it actually arrived and was redeemed, and the unused Junie step is stated above instead of being claimed.
