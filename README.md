# Old Photo Restoration

**Bring your memories back to life** — restore faded family photos entirely
in your browser. Upload a washed-out, yellowed, scratched, or black-and-white
print and get a cleaner, sharper, colourised version in seconds.

No uploads, no account, no server: every pixel is processed on your device
with the Canvas API, so family photos never leave your phone or computer.

**Live demo:** https://darkdevill1.github.io/old-photo-restoration/

## Features

- **One-tap auto restoration** — a full preset that fixes fade, reduces
  scratches and noise, and colourises in a single pass.
- **Fade and yellowing fix** — restores contrast, brightness, and colour
  balance to washed-out prints and removes the aged-paper yellow/sepia cast.
- **Black-and-white colourisation** — an on-device colour estimate that turns
  B&W and sepia photos into warm, natural-looking colour, with a dedicated
  colourise-only mode and a pure black-and-white mode.
- **Scratch and noise reduction** — smoothing that reduces dust, specks, and
  grain while keeping faces readable.
- **Face sharpening** — a sharpening filter that brings back detail lost to
  time and old printing.
- **Four presets** — Full restoration, Colourise, Face sharpening, and Fade
  fix, as starting points you can then fine-tune.
- **Manual sliders** — colourisation strength, scratch/noise reduction,
  sharpness, contrast, brightness, and saturation, with apply and reset.
- **Before/after comparison** — drag the divider across the photo to compare
  the original and restored versions side by side.
- **PNG download** — save the restored photo at the full processed quality.
- **Drag and drop** — drop a JPG, PNG, or WEBP file onto the studio, pick one
  from your device, or try the built-in demo photo first.
- **Arabic-first interface** — a right-to-left UI written for family albums:
  grandparents' portraits, old wedding photos, and everything in between.

## How It Works

1. **Upload** a photo from your phone or computer (or load the demo photo).
2. **Restoration runs automatically** on your device — fade, scratches,
   sharpness, and colour are corrected in one pass. Very large photos are
   scaled to a 1,600-pixel working size so processing stays fast.
3. **Compare and download** — drag the before/after slider, adjust the
   sliders if you want more or less of any effect, then download the result
   as a PNG.

## Tech Stack

| Layer | Choice |
|---|---|
| Markup / styles | Vanilla HTML5 + CSS, Arabic RTL layout |
| Logic | Vanilla JavaScript — no framework, no build step |
| Image processing | Canvas API, pixel-level filters written by hand |
| Storage | None — photos are processed in memory and never saved |

A single self-contained HTML file plus a demo image. There are **zero
dependencies** and nothing to compile.

## How to Run

Open `index.html` in any modern browser — no build step and no server needed.
To share it as a link, publish the folder on any static host (GitHub Pages,
Cloudflare Pages, Netlify, etc.):

```bash
# or serve it locally
python3 -m http.server 8000
# then open http://localhost:8000
```

## Project Structure

```
index.html                  The full app (studio, presets, sliders, FAQ)
screenshots/                README screenshots
```

## Data & Privacy

- Photos are processed entirely in your browser with local image processing.
- Nothing is uploaded, stored, or tracked — there is no backend and no
  analytics. Disconnect from the internet after the page loads and it keeps
  working.

## Screenshots

| Home | Before / after | Controls |
|---|---|---|
| ![Home](screenshots/home.png) | ![Before and after](screenshots/before-after.png) | ![Controls](screenshots/controls.png) |

## Known Limitations

- Colourisation is an informed estimate based on brightness and the character
  of old prints — skin tones come out natural and warm, but a specific dress
  colour, for example, may differ from the original.
- Large tears and missing pieces need generative reconstruction, which this
  on-device version does not do; it fixes fade, yellowing, scratches, noise,
  sharpness, and colour.
- Photos larger than 1,600 pixels are processed at a reduced working size for
  speed, and the download is the best quality from that processing.
