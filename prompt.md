# ASCII Santa — Prompt Specification

Create a **single-file HTML5 + WebGL 2 experience** (`Santa Claus.html`) with zero external dependencies, rendering a 3D interactive halftone ASCII animation of Santa's sleigh inside a minimalist `#ffffff` gallery frame.

## Strict Agent Rules
- Implement **only** what is specified here; do not add unrequested pages, frameworks, external CDN assets, or extra UI panels.
- Every numerical value, timeline timestamp, shortcut, and feature below must match verbatim.
- Verify the final HTML in a real browser with zero console/runtime errors and visually confirm the WebGL 2 canvas renders cleanly.

## 1. WebGL 2 Halftone & Dual-Bloom Pipeline
- **Grid & Canvas**: `176 × 86` cell grid (`7 × 12` px logical cells, `1232 × 1032` logical resolution) rendered at `1.5×` (`1848 × 1548`) in WebGL 2 (`preserveDrawingBuffer: true`); show a clear toast if WebGL 2 is unavailable.
- **Halftone + Bloom**: Depth-buffered 3D point cloud shaded with edge detection and `12` dot sizes (`DOT0 = 95`), converted into per-cell analytic elliptical halftone dots (`FS_DOTS`), then composited over the active sky background with tight (`0.65`) and wide (`0.45`) Gaussian blur bloom passes (`FS_DOWN`, `FS_BLUR`, `FS_COMP`), CRT scanline overlay, bottom banner strip (`uStrip`), and crisp post-bloom `@anuragdotdev` signature (`uSig`).

## 2. 3D Scene & 21.0s Looping Choreography
- **0.1–1.1s**: Upper-left crescent moon draws its rim and illuminates with crater shading.
- **0.45–1.35s**: Comet streaks down to ignite the sleigh's front bow lantern.
- **1.3–2.3s**: Ornate red/gold sleigh (twin scrolls, runners, bow lantern) draws front-to-back.
- **1.85s & 2.45s**: Santa pops in piece-by-piece (turns head toward camera, fluttering scarf) with sack and `5` wrapped gifts.
- **2.85–3.60s**: `4` galloping reindeer (`2×2` wheel and lead pairs) draw nose-to-tail with jingle bells; at `4.35–4.90s` golden reins extend from Santa's gloves; at `4.55s` stardust streams from runners and hooves; at `4.70s` the front-near lead reindeer's nose lights red.
- **5.9–9.9s**: Santa tosses `5` presents (`1.0s` apart) tumbling to the scrolling alpine ridge with sparkle bursts.
- **10.4–14.1s**: Santa waves (`10.4–13.0s`), `4` fireworks launch and burst (`11.4, 12.3, 13.2, 14.1s`), and at `12.6s` the typewriter banner `*   M E R R Y   C H R I S T M A S   *` (or personalized with recipient name) reveals in the bottom strip.
- **15.6–20.5s**: Team accelerates up-left toward the crescent moon, leaving a trailing stardust wake before looping at `21.0s`.
- **Backdrop**: Aurora ribbons, twinkling stars, constellations, shooting stars, pointer-wind-reactive snowfall, dual-layer alpine mountains, pine silhouettes, and lit cabin windows.

## 3. Gallery UI, Audio & Controls
- **Layout**: `#ffffff` mat, top-left wordmark (`ASCII Santa · Merry Christmas · @anuragdotdev`), top-right telemetry (`Alt`, `Team`, `Gifts`), `21.00s` timeline scrubber with `6` chapter ticks/menu (`01 Aurora & Moon` through `06 Starlight Exit`), and floating dark frosted pill toolbar (`ui-idle` auto-hide after `2.8s`).
- **Sky Themes**: `Aurora` (`#040711`), `Solstice` (`#09040d`), and `Frost` (`#030812`) cycled with `T` or the Card popover.
- **Interactions & Shortcuts**:
  - Click sky / `F`: launch firework with click ripple; `Shift+Click` / `G`: 3-burst salvo.
  - Move pointer: smooth 3D camera tilt + snow wind.
  - `Space`: Play/Pause; `R`: Restart; `←`/`→`: scrub `±1s`; `T`: cycle sky theme; `E`: personalize holiday card recipient & copy `#to=...&sky=...` share URL; `M`: procedural Web Audio synth (gallop sleigh bells, `"We Wish You a Merry Christmas"` celesta motif, gift chimes, firework pops); `C`: CRT scanlines; `H`: Theater mode; `S`: Save PNG; Copy PNG button; `?`: Shortcuts popover.
