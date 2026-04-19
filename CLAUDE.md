# Signal

Ludum Dare jam game. Single HTML file: `index.html`. Vanilla JS + Canvas. No dependencies, no build step.

## Rules

- **Never add libraries or dependencies.** Web Audio API and Canvas API only.
- **Never split into multiple files.** Everything stays in `index.html`. PNG sprites in same directory are fine.
- **Color palette:** warm neutrals — `COLOR_BRIGHTEST` (#f5e6c8 cream), `COLOR_BRIGHT` (#c9a87c tan), `COLOR_DARK` (#7a5230 brown), `COLOR_DARKEST` (#1a0d05 near-black). Eyelid is pure black.
- **Internal resolution is 160×144.** Do not change canvas dimensions. CSS handles scaling.
- **Sprites:** `Bottle.png`, `Diaper.png`, `Face happy.png`, `Face idle.png`, `Face thinking.png`, `Hug.png` — loaded at startup, drawn with `ctx.drawImage`.
