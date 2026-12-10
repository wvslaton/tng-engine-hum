# TNG Engine Hum

A browser-based ambient sound generator inspired by the background engine hum of a starship engineering deck, from idle up to warp, in an LCARS-style interface.

All sound is synthesized live with the Web Audio API. No recordings are used.

**Use it:** open `index.html` in a modern browser (or the GitHub Pages link for this repo), press **START**, and put on earbuds or headphones. Most of the sound sits between 40 and 250 Hz, which small speakers barely reproduce.

## Controls

| Control | What it does |
|---|---|
| Engine Speed | Idle to warp: opens the core filter, lifts the hum's pitch, quickens the throb |
| Core Hum | Low tonal core (~57 Hz with overtones); detuned partials beat slowly |
| Plasma Flow | Filtered noise bed, decorrelated left/right |
| Throb Rate | Pulses per minute at idle (scaled up by Engine Speed) |
| Throb Depth | How strongly the engine pulses |
| Volume | Output level; a soft limiter keeps it clean at any setting |

**STOP** spins the engine down over about 5 seconds. **RESET** returns everything to defaults without reloading. **ABOUT** opens the help page in a new tab.

## Files

- `index.html`: the engine panel (audio engine, scope, UI)
- `about.html`: LCARS help page
- `classic.css`: LCARS Classic theme (see credits)

## Credits

The interface uses the LCARS Classic website template by Jim Robertus at [TheLCARS.com](https://www.thelcars.com/), under its [EULA](https://www.thelcars.com/license/). `classic.css` is included and served from this repository with his permission. Layout tweaks for this project live in `index.html`.

LCARS was designed by graphic artist Michael Okuda.

A non-commercial fan project. STAR TREK® and related marks are trademarks of CBS Studios Inc. This project is not affiliated with or endorsed by CBS Studios Inc. or Paramount.
