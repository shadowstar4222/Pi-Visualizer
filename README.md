# Pi Visualizer — Infinite Walk

Current version: **V4.4**.

A standalone HTML visualizer that calculates pi locally and turns each digit into a line. Zero points up; successive digits rotate clockwise by 36 degrees.

## Run

Download `Pi_Visualizer_v4.html` and open it in a modern desktop browser. No installation, server, account, or external libraries are required.

## Features

- Live, certified pi digit calculation in a background worker.
- Adaptive, Maximum, and Manual performance modes, with calculation reserves to prevent stop-and-go drawing.
- Follow Point and Show Everything camera modes.
- A trail that fades completely within 30 seconds, including while paused. Show Everything retains the full drawing.
- Sharp paused close-ups rebuilt from the original line geometry.
- Full-line retrace colors: cyan for one pass, red for two, orange for three, then yellow, green, blue, purple, and pink. The palette repeats with additional passes.
- PNG export, fullscreen, and configurable calculation limits.

Retrace counts belong to the same complete segment in either direction. For example, `1 → 6` or `2 → 7` retraces the same line and changes its full color. Lines that merely cross or share a vertex do not increase each other's count.

## Controls

| Input | Action |
| --- | --- |
| Space | Pause or resume |
| V | Switch camera modes |
| H | Hide or show controls |
| R | Restart |
| Left drag while paused | Pan |
| Mouse wheel while paused | Zoom around the cursor |
| Double-click while paused | Zoom in at that point |
| Follow Point / Show Everything | Reset the camera to the chosen view |

Resume returns the camera to automatic movement.

## Performance

The selected speed is a ceiling, not a guaranteed rate. Larger pi calculations take longer, so drawing adjusts to the available reserve. The default calculation limit is five million digits. Higher limits, including Unlimited, require more time and memory.

Older overview graphics are compressed to limit rendering cost. Original geometry and segment counts are retained for detailed paused inspection, so their memory use increases with the number of drawn digits.

## Validation

Tested locally in Chrome:

- The first 1,000,000 calculated and drawn digits, including the leading 3, matched an independent reference.
- All five opposite-direction pairs were recognized as complete retraces; ordinary crossings remained uncounted.
- Full-line color coverage, later returns to an old segment, and floating-point tolerance passed.
- Paused pan, cursor zoom, double-click zoom, sharp older geometry, restart, PNG export, and 30-second fade checks passed.
- The V4.4 playback test drew about 1.4 million digits in 34 seconds near 60 FPS, with no empty-reserve events or JavaScript errors. Results depend on hardware and browser load.
