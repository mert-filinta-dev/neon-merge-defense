# Neon Merge Defense

Browser-based merge and tower-defense game written in plain HTML5 Canvas and JavaScript (`index.html`), built to test the CrazyGames HTML5 SDK v3 publishing pipeline and frame-rate independent 2D game loops.

Live build: https://mert-filinta-dev.github.io/neon-merge-defense/

## Technical Notes & Tradeoffs

- **Frame-rate independence (60Hz vs. 144Hz/240Hz):** All enemy movement along the polyline path, weapon cooldowns, status timers, and particle decay run on clamped elapsed time (`dt = Math.min(0.05, (now - lastNow) / 1000)`). Without clamping, tab-switching causes large `dt` jumps that teleport enemies past turret ranges.
- **Sandboxed storage:** Progress (`nmd_save_v2`) writes to `localStorage` inside `try/catch` blocks and mirrors to `CrazyGames.SDK.data` when available, so third-party cookie restrictions inside portal `<iframe>` embeds do not crash initialization.
- **Web Audio constraints:** Both sound effects and the background synth loop are synthesized via `OscillatorNode` and `BiquadFilterNode`. Because browsers block audio before a user gesture, `AudioContext` creation is deferred until the first pointer or keyboard interaction, and listens to `CrazyGames.SDK.game.addSettingsChangeListener` for portal-level mute events.
- **Portal asset constraints:** CrazyGames rejects cover PNGs containing an alpha channel (even fully opaque RGBA) and requires H.264 `yuv420p` silent MP4 preview clips in both 16:9 (`1920x1080`) and 2:3 (`1080x1620`). Cover assets in `covers/` are flattened to 24-bit RGB.

## AI Usage Disclosure

Built iteratively using AI coding assistants (Gemini / Claude via Antigravity) to prototype the single-file Canvas rendering loop, Web Audio synthesizer, and CrazyGames SDK v3 wrapper, then tested and debugged manually in Chrome DevTools against the CrazyGames QA tool.

## Controls

- **Mouse / Touch:** Drag matching turrets onto each other to merge (or click two matching slots); drag to `SELL` to free a slot.
- **Keyboard:** `Space` buy turret · `P` or `Esc` pause · `M` mute audio.
