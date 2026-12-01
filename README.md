# Krillion

A daily trivia dive where the obvious answer barely counts. Seven prompts a day, the same for everyone; rarer answers sink you deeper.

Play: https://sammypars.github.io/Krillion/

## How it plays
- **Daily dive**: 7 prompts, 25 s of air each, wrong guesses cost 3 s. Resets at midnight UTC. Daily leaderboard.
- **Tiers**: Plankton 10 · Too Clever 15 · Schooler 30 · Rare 60 · Deep Cut 85 · One in a Krillion 100. 1 point = 4 m.
- **Endless**: one 45 s tank, correct answers refill it (rarer = more air). Weekly and all-time leaderboard.
- **Sonar Sweep**: one prompt, 60 s, name as many answers as you can; fast finds chain up to ×3.
- **Blitz**: 60 s of prompt after prompt; streaks multiply.
- **The Abyss**: hardcore; only Rare or deeper counts, shallow answers crack your hull (3 cracks).
- **Pass & Play**: 2–6 players on one device, secret answers, identical answers wash out.
- **Challenge a friend**: the seven prompts travel inside the link (`#c=…`), so a friend dives the same set and compares.
- **Practice packs**: replay any topic.
- **Dive archive**: play any past daily you missed (from the archive card, or tap a dotted day in your history calendar). Archive dives fill your logbook and history but don't count toward streaks or the leaderboard.
- **Logbook & diver ranks**: every answer you find in any mode is logged once and earns XP by tier (10–100). Eleven ranks, Snorkeler → One in a Krillion, with a rank-up celebration.
- **Krill Tank**: a collection of every prompt's One in a Krillion answer, with per-prompt completion.
- **Answer vault**: tap any prompt (in a reveal, a summary, or the Krill Tank) to see what you've logged per tier, with an optional "reveal every answer".
- **Installable**: a web app manifest and offline service worker (`sw.js`), so it can go on a phone home screen and play without signal. Bump `CACHE` in `sw.js` when shipping changes if you want them to land on the first reload.
- History, streaks, calendar, dive profiles, 16 badges and mode bests live in the browser (localStorage).
- Leaderboards, live "how others answered" stats and missing-answer suggestions live in Supabase.

## Files
- `index.html`, `styles.css` — page and design
- `js/prompts-a.js` … `js/prompts-f.js` — the answer bank (115 prompts, ~20,000 answers; C is the niche pack, D everyday things, E the weird pack, F a bit of everything)
- `js/bank.js` — answer matching (accents, plurals, typos) and daily prompt selection
- `js/app.js` — daily/endless/practice flow, screens, history, badges, leaderboards, dive profile and share card
- `js/logbook.js` — logbook, ranks/XP, Krill Tank, answer vault, dive archive
- `sw.js`, `manifest.webmanifest`, `assets/icon-*.png` — install and offline
- `js/modes.js` — Sonar Sweep, Blitz, Abyss, Pass & Play, Challenge
- `js/fx.js` — ocean scene (krill, whale, manta, jellies, anglerfish, vents), particles, sounding line, synthesized sound
- `js/net.js`, `js/config.js` — Supabase client and settings
- `supabase/schema.sql` — notes on the backend

## Adding prompts
Add an object to any prompts file (and list a new file in `index.html` and `sw.js`):
```js
{ id: 'unique-id', q: 'Name a …', cat: 'Food & drink',
  p: 'obvious;answers', c: 'the famous clever one', s: '…', r: '…', d: '…', k: 'the single rarest' }
```
Answers are `;`-separated, aliases `/`-separated. Changing the number of prompts reshuffles future days. Days already played are pinned in `PINNED` in `js/bank.js`; add the day's ids there before adding prompts if you want to freeze it.
