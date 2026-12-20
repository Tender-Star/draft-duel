# Draft Duel — 90-Second Esports Draft Prediction

![Draft Duel banner](banner.svg)

**▶ [Play it in your browser](https://tender-star.github.io/draft-duel/)** — no install, no account, about 90 seconds a match.

A self-contained browser mini-game built for the **Cloud9 x JetBrains: Sky's The Limit Hackathon 2026, Category 3 (mini-game)**.

You draft a fictional esports roster in five timed picks, predict your MVP, then watch a best-of-nine simulation where **every point is explained** — stat matchups, style counters, player traits and dice rolls are all shown as readable math, never a black box.

All teams, players and stats are fictional and generated in the browser. No real teams, players or trademarks are used.

## How to play

1. **Choose your franchise** — Neon Vipers (+3 ATK), Iron Owls (+3 DEF) or Pixel Ronin (+3 SYN), and pick an opponent strength (Rookie / Pro / Legend).
2. **Draft — 5 picks, 10 seconds each.** Each round covers one role (Duelist, IGL, Sniper, Support, Flex) and offers two randomly generated candidates with deliberate trade-offs (glass cannon, brick wall, big brain, streaky star). The enemy roster is locked in but revealed only as you draft, so every pick is part counter-pick, part best-player-available. Leftover seconds are banked for rating points; running out of time auto-picks the higher-OVR candidate. Keyboard: press `1` or `2` to pick.
3. **Predict your MVP.** Call which of your players will contribute the most round wins. A correct call is worth +100 rating points.
4. **Watch the simulation.** Best of nine, first to five. Rounds rotate through roles. Each duel shows both players' full power breakdown:
   - Base 50
   - ATK vs opposing DEF (×0.6), Synergy diff (×0.3), Form diff (×0.2)
   - Style counter: **Aggro → Sustain → Control → Aggro** (±7)
   - Trait effects (Clutch, Anchor, Playmaker, Hot Streak, Ice Cold, Wildcard)
   - Dice roll (±6, plus Wildcard chaos)
   
   Pause, speed up (×1/×2/×4) or skip straight to the result.
5. **Result, share card & local leaderboard.** Final score, MVP, prediction verdict, grade (S–D) and rating points (result + margin + prediction + draft-speed bonus + difficulty bonus), key-round recap (closest duel, biggest blowout), full round-by-round breakdown, and a one-click **Copy share card text** button. Every result is saved to a **top-10 local leaderboard** in the browser (`localStorage`, no account, nothing leaves the device) with personal-best callouts — at a booth, the next player chases the scores already on the machine. Rematch with the same teams or start a fresh game instantly.

A full match takes about 90 seconds.

## How to run

No build step, no dependencies, no server required:

- **Simplest:** open `index.html` in any modern browser (double-click the file).
- **Or serve it:** `python3 -m http.server 8000` in this folder, then visit `http://localhost:8000`.
- Works on desktop and mobile; layout is responsive.

## Technical implementation

- **Single file:** everything (HTML, CSS, JavaScript) lives in `index.html` (~40 KB). Zero external dependencies, zero network requests, zero paid assets. Avatars and the logo are generated with CSS gradients and inline SVG.
- **Procedural generation:** player names, stats, styles, traits and avatar hues are generated per match with role flavour (e.g. IGLs trend high-SYN) and draft archetypes that force genuine trade-offs instead of one strictly-better card.
- **Explainable simulation:** the power model is a transparent weighted sum; the UI renders every factor with its signed contribution so players can learn *why* a round flipped and draft better next time.
- **Game feel:** animated stat bars, pick countdown bar, live scoreboard with match clock, winner highlighting, reverse-chronological round log, toast feedback, keyboard shortcuts.
- **Local leaderboard:** top-10 ratings persist in `localStorage` (score, grade, teams, difficulty, MVP, date), shown on both the start and result screens with the current run highlighted, a clear button, and graceful fallback when storage is unavailable.
- **Accessibility touches:** semantic buttons with labels, visible focus states, `aria-live` main region, colour-coded factors also carry signed numbers (not colour-only).

## AI-assisted development (honest disclosure)

This prototype was built with substantial AI assistance (Muse, an AI agent), directed by a human entrant:

- **Human:** chose the concept (draft + prediction + explainable simulation), set the constraints (fictional IP only, 90-second sessions, no paid assets, mobile-friendly), and reviewed the result.
- **AI:** wrote the game design details, all code in `index.html`, the visual styling, and this README; also self-checked the file (structure and JavaScript syntax) before delivery.
- **Not used:** no real player/team data, no scraped assets, no third-party code or libraries.

This section doubles as raw material for the hackathon's AI-powered workflow story: the workflow was *human sets goal and guardrails → AI drafts a complete playable build → human reviews and iterates*, compressing a playable, presentable mini-game into a single working session.

## Possible extensions

- Seeded daily draft (same candidates for everyone, leaderboard-friendly)
- Best-of series mode with between-game substitutions
- Sound effects via WebAudio (still zero assets)
- Exportable share-card image via Canvas

## License

MIT — see [LICENSE](LICENSE).
