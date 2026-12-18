# STARFALL 4.13.3 — QA report

- Custom register/login UI and Supabase client calls removed.
- First screen is the existing game menu.
- Local save keys preserved: `starfallHangar_v2`, `starfallBigRun_v1`, `starfallAutoSkip`, `starfallBest`.
- On CrazyGames domains, the HTML5 SDK v3 Data Module is initialized before game save reads.
- If the platform Data Module is unavailable/disabled, browser localStorage remains the fallback.
- Existing local saves are copied into the Data Module only when no STARFALL platform save exists.
- Gameplay start/stop events are wired to game state transitions.
- CrazyGames muteAudio setting is respected.
- JavaScript: `node --check` passed.
- HTML IDs: 136 unique IDs, no duplicates.
- CrazyGames ZIP: valid, one root `index.html`, exact byte match to standalone HTML.
- Browser playthrough and actual CrazyGames Preview/SDK cloud sync: not yet verified in a live CrazyGames preview.

SHA-256: `91142930034956cddcbcf90e932b85897a1cf510b745d09e3c8d644c4793c446`