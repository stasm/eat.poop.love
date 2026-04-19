# Signal / Eat. Poop. Love.

Ludum Dare 59 jam game (theme: "Signal"). Two files: `index.html` (main game) and `flappy.html` (mini-game unlocked after win/lose). Vanilla JS + Canvas. No dependencies, no build step.

## Rules

- **Never add libraries or dependencies.** Web Audio API and Canvas API only.
- **Never split into multiple files.** Everything stays in `index.html` or `flappy.html`. PNG sprites in same directory are fine.
- **Color palette:** warm neutrals — `COLOR_BRIGHTEST` (#f5e6c8 cream), `COLOR_BRIGHT` (#c9a87c tan), `COLOR_DARK` (#7a5230 brown), `COLOR_DARKEST` (#1a0d05 near-black). Eyelid is pure black.
- **Internal resolution is 160×144.** Do not change canvas dimensions. CSS handles scaling.
- **Sprites:** `Bottle.png`, `Diaper.png`, `Face happy.png`, `Face idle.png`, `Face thinking.png`, `Hug.png` — loaded at startup, drawn with `ctx.drawImage` at 1.5× scale.

## Game Concept

Player is a newborn baby communicating through crying. Tap/click/spacebar to cry; silence (0.6s without input) signals contentment. The parent AI reads these signals and offers tools (bottle, diaper, hug). Win by accumulating 60 seconds of nap time.

## Architecture: index.html

### Game States
`TITLE` → `PLAYING` → `GAMEOVER` or `WIN`. Win/Gameover screens are input-locked for 2500ms (`SCREEN_LOCK_MS`); after 10000ms (`FLAPPY_OFFER_MS`) they offer the Flappy Baby mini-game.

### Needs System
Three needs drain over time; any reaching 0 triggers GAMEOVER:
- `hunger` — drained at 2.8/sec, filled by bottle
- `clean` — drained at 1.6/sec, filled by diaper
- `sleep` — drained at 0.9/sec, filled only while baby sleeps with hug shown; must be ≥ 90 (`SLEEP_THRESHOLD`) to fall asleep

Fill rate formula: `35 * (1 - need/110)^0.75` (diminishing returns; uses 110 not 100 for asymptotic near-full behavior).

### Cry System
`cry` variable (0–100). Decays at `16 + cry*0.35` per second. High cry drains sleep faster (+4.0/sec per 100 cry). Screen shake magnitude scales with cry. Silence threshold: `0.6 * (1 + cry/100)` seconds — stretches at high intensity.

### Parent AI
State machine: `IDLE` → `THINKING` (1.8s) → `SHOWING` → `DEPARTING` → `IDLE`. At high cry, parent runs on/off faster (320 + cry/100*280 px/s). Tool selection is probabilistic with weights biased toward last successful tool (×2.5 boost, decays over time). If tool doesn't work, parent swaps (`LEAVING` → `ENTERING` with new tool). Baby sleeping triggers WIN-path nap accumulation.

### Eye Viewport
The entire game is viewed through an eye-shaped mask (football shape, quadratic bezier). `eyeOpen` (0–1+) controls aperture. States: 1.0 normal, 0.75 bottle shown, 1.2 diaper shown, 0 sleeping. Breathing animation via dual sine waves. Blink every 2–7s for 250ms.

### Audio
- **Cry sound**: 2 detuned sawtooth oscillators, pitch glide, vibrato LFO, swept bandpass filter. Frequency scales with cry intensity.
- **Music loop**: Procedural, BPM 148, C major pentatonic. Kick on beats 0/8, open hihat on steps 6/14, stochastic melody (55% density) and bass (75% density). Melody/bass regenerate every 4 phrases (~11s). Ahead-of-time scheduling with 250ms lookahead.
- **Lifecycle**: AudioContext lazy-init on first tap; suspended on page hide, resumed on focus.

### Key Variables
| Variable | Description |
|---|---|
| `state` | TITLE / PLAYING / GAMEOVER / WIN |
| `cry` | 0–100 cry intensity |
| `needs` | `{hunger, clean, sleep}` each 0–100 |
| `sleeping` | boolean |
| `napTime` | accumulated sleep seconds (goal: 60) |
| `eyeOpen` | 0–1.2 eye aperture |
| `shake` | camera shake magnitude |
| `parent` | AI entity object (see below) |

### Parent Object Shape
```js
parent = {
  state: 'IDLE'|'THINKING'|'SHOWING'|'DEPARTING'|'LEAVING'|'ENTERING',
  tool: null|'bottle'|'diaper'|'hug',
  pendingTool: null,
  xOff: 0,           // animation offset from right edge
  thinkTimer, thinkDur: 1.8,
  showTimer, baseCycleTime: 3.5,
  memory: null,       // last successful tool
  weights: {bottle:1, diaper:1, hug:1},
  silentTimer: 0,
  bubbleText: null,
  bubbleRelaxed: false,
}
```

### HUD
- Need bars on left (y: 49/69/89, 30×6px), flash bright when need < 25
- Sleep bar notch at 90 (SLEEP_THRESHOLD)
- Nap progress bar at bottom (148px wide)
- Speech bubble at top with parent's thought/offer
- Sleeping: animated "z"s cycling every ~0.83s

## Architecture: flappy.html

Flappy Bird–style mini-game. Baby flaps to stay within horizontal bands whose heights change based on 3 needs (feed, hug, diaper). Bottles and diapers scroll in as powerups. Gravity increases over 2 minutes. Lose if any need hits 0 or baby exits the band. Uses Game Boy green palette (not warm neutrals).
