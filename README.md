# Lumina Noël — 3D Snowy Village Christmas Tree

**Lumina Noël** is an interactive, zero-build 3D holiday web experience built with [Three.js](https://threejs.org/) and [MediaPipe Hand Landmarker](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker). It renders a procedurally generated snowy village beneath dancing northern lights, centered around a customizable Christmas tree draped in Polaroid memory cards, wish cards, twinkling garlands, and falling snow.

Everything lives in a single static `index.html` file with ES module imports via CDN—no bundler or install step required.

---

## Key Features

- **3D Snowy Village & Aurora** — Procedural 2048×1024 night sky dome with stars, moon, and layered mountains; dual-curtain animated GLSL aurora borealis; cobblestone plaza and winding stone pathways; 3D cottages and a steepled church with glowing windows; snow-capped street lamps, benches, and pines.
- **Interactive Modes** — Smoothly morph between the assembled **Tree** view, an exploded floating **Galaxy** scatter mode, single-photo **View (Focus)** inspection, and a fullscreen **Memory Gallery** entered via a 3D Rainbow Lights Explosion.
- **Photo & Wish Card Polaroids** — Supports up to **36** hanging cards (6 starter memories included), client-side image resizing on upload, drag-and-drop onto the viewport, custom **Wish Card** generation (emoji + title + note), **8 festive Polaroid frame themes**, Classic Polaroid mode, Random mode, and a custom hex color picker.
- **Christmas Music Player** — Plays a local MP3 playlist from `music/` with automatic skip-on-error fallback and a button to load MP3 files directly from your device.
- **Webcam Hand Gestures** — Optional client-side hand tracking via MediaPipe lets you control modes, orbit the tree, cycle photos, and exit the gallery without touching the screen or mouse.
- **Mobile & Desktop Aware** — Automatically scales pixel ratio, particle counts, foliage density, and camera framing for mobile viewports.

---

## Quick Start

Because `index.html` uses ES modules (`<script type="module">`), loads local photos/audio, and optionally accesses the webcam, **serve the folder over HTTP** instead of opening `index.html` directly via `file://`.

### Option 1: Python
```bash
python -m http.server 8000
```
Open <http://localhost:8000> in your browser.

### Option 2: Node.js
```bash
npx serve .
```

### Option 3: VS Code Live Server
Open the project folder in VS Code, right-click `index.html`, and select **Open with Live Server**.

> **Note:** Browser webcam access for **Hand Gestures** requires a secure context (`http://localhost` or `https://`). Opening via `file://` will block ES module imports and local asset requests.

---

## Controls & Shortcuts

### Mouse & Touch
| Action | Effect |
| :--- | :--- |
| Drag / 1-finger drag | Orbit around the tree |
| Scroll / pinch | Zoom in and out |
| Click / tap a Polaroid | Focus (or unfocus) that memory card |
| Zoom past minimum distance (`8.8`) | Charge the over-zoom bar and trigger the **Rainbow Gallery** explosion |
| Swipe left / right in Gallery | Previous / next photo |
| Scroll out or pinch in inside Gallery | Exit back to the Tree |
| Drag & drop images onto the page | Hang up to 36 photos on the tree |

### Keyboard
| Key | Effect |
| :--- | :--- |
| `H` | Hide / show UI overlay |
| `R` | Recenter camera and reset tree |
| `ArrowLeft` / `ArrowRight` | Cycle to previous / next photo |
| `Escape` | Close photo drawer, exit Gallery, or exit Focus mode |

### Webcam Hand Gestures (MediaPipe)
Click **Gestures** in the top bar and allow camera access. Gestures use a 4-frame stability debounce to avoid accidental triggers.

| Gesture | Detection Rule | Action |
| :--- | :--- | :--- |
| ✊ **Fist** | 0 extended fingers | Assemble **Tree** mode |
| 🖐️ **Open Palm** | 4+ extended fingers | Enter **Galaxy** scatter mode & orbit with hand position |
| 👌 **Pinch** | Thumb-index distance ratio `< 0.32` | Inspect photo (**View**) or exit **Gallery** (after 1.4 s cooldown) |
| ✌️ **Peace Sign** | Index + middle extended only | Advance to next photo (1.1 s cooldown) |

---

## Customizing Photos, Music & Themes

### Starter Photos (`photos/`)
Place up to 6 starter images at `photos/base1.jpg` through `photos/base6.jpg`. To add, rename, or adjust starter cards and default captions, edit `loadStarters()` in [index.html](index.html). Missing starter images gracefully fall back to procedurally rendered emoji greeting cards.

### Music Playlist (`music/`)
The `PLAYLIST` array in [index.html](index.html) points to `./music/song1.mp3` through `./music/song7.mp3`:

```js
const PLAYLIST = [
  { title: 'All I Want for Christmas Is You', url: './music/song1.mp3' },
  { title: 'Last Christmas', url: './music/song2.mp3' },
  { title: 'Jingle Bell Rock', url: './music/song3.mp3' },
  { title: "Rockin' Around the Christmas Tree", url: './music/song4.mp3' },
  { title: 'Santa Tell Me', url: './music/song5.mp3' },
  { title: "It's the Most Wonderful Time of the Year", url: './music/song6.mp3' },
  { title: 'Jingle Bells', url: './music/song7.mp3' }
];
```

> **Current repository note:** Only `music/song1.mp3`–`music/song5.mp3` are present on disk; `song6.mp3` and `song7.mp3` are missing and are automatically skipped on error by the audio player. See [docs/ENHANCEMENTS.md](docs/ENHANCEMENTS.md) for details.
>
> **Copyright note:** If you publish this project publicly (e.g., on GitHub Pages), replace commercial holiday tracks with royalty-free music or let visitors load their own MP3s via the 🎵 button.

### Frame Color Themes & Capacity
- Adjust `MAX_PHOTOS` (default `36`) near the top of the `<script type="module">` block in `index.html`.
- Edit `FRAME_THEMES` to customize the 8 built-in Polaroid gradient palettes (`Aurora Teal`, `Royal Violet`, `Midnight Sky`, `Pine Green`, `Crimson Red`, `Deep Spruce`, `Warm Bronze`, `Holiday Plum`).

---

## Project Structure

```text
Christmas Tree/
├── index.html             # Complete application (HTML, CSS, Three.js scene, audio, gestures)
├── music/                 # Local MP3 playlist assets (~36.5 MB total)
│   ├── song1.mp3
│   ├── song2.mp3
│   ├── song3.mp3
│   ├── song4.mp3
│   └── song5.mp3
├── photos/                # Starter Polaroid images (~20.7 MB total)
│   ├── base1.jpg
│   ├── base2.jpg
│   ├── base3.jpg
│   ├── base4.jpg
│   ├── base5.jpg
│   └── base6.jpg
├── docs/
│   ├── ARCHITECTURE.md    # Technical overview, scene graph, shaders & state machine
│   └── ENHANCEMENTS.md    # Code review findings and prioritized improvement roadmap
└── README.md
```

---

## Tech Stack

- **Three.js `0.170.0`** (via jsDelivr import map) — WebGL rendering, `OrbitControls`, `EffectComposer`, `RenderPass`, `UnrealBloomPass`, `OutputPass`
- **MediaPipe Tasks Vision `0.10.14`** (via jsDelivr + Google Cloud Storage float16 model) — Real-time browser hand landmark detection (GPU delegate with CPU fallback)
- **Google Fonts** — `Cinzel` & `Inter`
- **HTML5 Canvas & Web Audio** — Procedural textures, Polaroid wish cards, image resizing, and MP3 playback

---

## Further Documentation

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Internal architecture, rendering pipeline, shaders, and lifecycle details.
- [docs/ENHANCEMENTS.md](docs/ENHANCEMENTS.md) — Code review, bugs/performance issues found, and enhancement ideas.
