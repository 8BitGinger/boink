<p align="center">
  <img src="apple-touch-icon.png" width="120" alt="BOINK! logo">
</p>

<h1 align="center">BOINK!</h1>

<p align="center"><b>Drop in a logo. Make it misbehave. Take home a GIF.</b></p>

BOINK! is a single-page web app that turns any logo into a looping animated GIF. Pick a few moves (bounce, spin, wobble and more), stack them, tune the timing, and download the result. Everything runs in your browser and your image is never uploaded.

## Features

- **8 stackable moves:** Bounce, Spin, Flip, Pulse, Wobble, Shake, Swing and Float. Combine as many as you like.
- **Live preview:** the main preview and every move button animate in real time, so what you see is what you export.
- **Auto-fit:** the logo is scaled so no corner ever gets clipped, whatever moves you stack.
- **Transparent or solid background:** export a see-through GIF or pick a backdrop color.
- **Three export sizes:** 240, 360 or 480 px.
- **Seamless loops:** every move ends where it starts.
- **Load your logo however you like:** file picker, drag-and-drop, or paste from the clipboard (PNG, WebP, SVG, JPEG).
- **Private:** nothing leaves your machine.
- **Accessible:** keyboard friendly, and it starts paused if your system asks for reduced motion.

## Quick start

There's no build step and nothing to install.

1. Open `index.html` in a modern browser.
2. Drop in your logo (or play with the demo one).
3. Pick moves, tweak **Loop time** and **Oomph**, then hit **MAKE MY GIF**.
4. Click **Download GIF**.

If your browser blocks ES module imports from `file://`, serve the folder locally instead:

```bash
npx serve .
# or
python -m http.server
```

Then visit the address it prints (for example `http://localhost:8000`).

> The GIF encoder ([gifenc](https://github.com/mattdesl/gifenc)) loads from the jsDelivr CDN when you first export, so exporting needs an internet connection. The preview works offline.

## Controls

| Control | What it does |
| --- | --- |
| **Moves** | Toggle animation effects. Active moves are combined: offsets and rotations add, scales multiply. |
| **Loop time** | Length of one loop, 0.6 to 3 seconds. |
| **Oomph** | Strength of every move, 0.2× to 1.5×. |
| **GIF size** | Output dimensions. Smaller means a smaller file. |
| **See-through** | Transparent background. Untick it to choose a backdrop color. |
| **Pause / Play** | Freezes the preview. |

## Adding your own move

Every effect is a single function in the `EFFECTS` object in `index.html`. It takes `t` (progress through the loop, 0 to 1) and `k` (the Oomph value) and returns any of:

| Key | Meaning | Default |
| --- | --- | --- |
| `x`, `y` | Offset as a fraction of the frame | `0` |
| `r` | Rotation in radians | `0` |
| `sx`, `sy` | Horizontal and vertical scale | `1` |

For example, a side-to-side waddle:

```js
Waddle: (t, k) => ({ r: Math.sin(TAU*t) * .2*k, y: -Math.abs(Math.sin(TAU*t)) * .05*k }),
```

Add the line and a new button with its own live preview appears automatically. Keep the values at `t = 0` and `t = 1` the same so the loop stays seamless.

## Re-theming

All colors are CSS variables at the top of the stylesheet:

```css
:root{
  --bg:#1b1440; --panel:#2a2060; --ink:#fff8e7; --muted:#b9b0e8;
  --pop:#ff5d8f; --zap:#ffd23f; --mint:#3ef2b5; --line:#0d0826;
}
```

## How export works

1. Every frame is rendered to an off-screen canvas at 25 fps.
2. One shared 255-color palette is built from up to 8 sample frames, which avoids color flicker and keeps files small.
3. Palette slot 255 is reserved for transparency (GIF alpha is on or off, so pixels under 50% opacity become transparent).
4. Frames are encoded one at a time, yielding between them so the page never freezes.

## Project files

```
index.html            The whole app: markup, styles and script
favicon.svg           Browser tab icon (modern browsers)
favicon.ico           Browser tab icon (fallback)
apple-touch-icon.png  Home-screen icon for iOS
README.md             You are here
```

## Credits

Built by **8BitGinger**. GIF encoding by [gifenc](https://github.com/mattdesl/gifenc) by Matt DesLauriers.
