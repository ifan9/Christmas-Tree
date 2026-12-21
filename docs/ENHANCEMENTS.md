# Code Review & Enhancement Roadmap — Lumina Noël

This document captures a review of the current single-file implementation ([index.html](../index.html), commit `2e90d98`) and proposes prioritized improvements for correctness, performance, visual polish, and maintainability.

---

## What Works Well Today

- **Cohesive visual direction**: The aurora borealis, cool moonlight, warm village windows, amber street lamps, and gold/crimson tree accents balance nicely under `ACESFilmicToneMapping` + selective `UnrealBloomPass`.
- **Clever procedural assets**: Zero external 3D models or texture images are required for the sky dome, cobblestone square, lobed snow-tipped pines, candy canes, peppermints, or fallback wish cards.
- **Zero-build portability**: An import-map single `index.html` makes local testing and static hosting effortless.
- **Thoughtful mobile & UX details**: Mobile-scaled particle counts and DPR caps, `safe-area-inset` handling, exponential frame-rate-independent smoothing (`1 - Math.exp(-k * dt)`), graceful canvas fallback cards when starter photos fail to load, and a 4-frame gesture debounce.

---

## Target Architecture & Approved Spec

The following decisions are confirmed for upgrading **Lumina Noël** toward a more lifelike look across PC/Mac, iPad, iPhone, and Android:

- **Hybrid 3D Realism Architecture**: Combine modular Draco-compressed `.glb` assets (alpine cottages, church, street lamps, benches, pine sprigs, ornaments) with custom GLSL shaders (multi-curtain FBM aurora borealis, layered wind-blown snow, ground snow sparkle), `PMREMGenerator` night-sky reflections, and soft directional shadows (`PCFSoftShadowMap`).
- **2K Resolution & 10 MB Photo Policy**:
  - Starter `photos/` folder kept **≤ 10 MB total** at **2K (`2048px` max edge)** with EXIF orientation baked into pixels.
  - Per-file upload cap of **10 MB** (`MAX_PHOTO_FILE_BYTES = 10 * 1024 * 1024`) with user toast feedback.
  - **Split resolution pipeline**: Keep **2K (`2048px`)** images for the fullscreen Memory Gallery `<img>` display, while generating device-adaptive WebGL 3D card textures (`1024px` on desktop/iPad, `512px` on mobile phones) so hanging up to 36 Polaroids stays within iOS Safari VRAM limits.
  - **Environment maps & textures**: 2K (`2048×2048`) village ground texture with procedural bump/roughness maps, `4096×2048` (desktop) / `2048×1024` (mobile) sky panorama, and 2K KTX2 PBR atlases for Stage 2 `.glb` models.
- **Slower, Natural Motion**: Reduce idle `treeGroup.rotation.y` from `0.22` → `0.055 rad/s` in `TREE` mode and `0.13` → `0.045 rad/s` in `SCATTER` mode so the scene feels serene and grounded.

### Staged Delivery Roadmap

- **Stage 1 (`feat/realism-stage-1`)**: 2K starter photo compression (≤ 10 MB total) with EXIF rotation baked in, 10 MB per-photo upload limit + dual-resolution 2K/WebGL pipeline, slower tree rotation, `PMREMGenerator` night-sky reflections + `PCFSoftShadowMap` shadows, 2K/4K sky panorama & 2K PBR snowy ground with snow sparkle, multi-curtain 2D FBM GLSL aurora, layered wind-blown alpha snow, organic pine/needle shading & alpha-tested bough sprigs, mullioned cottage windows + gable roofs + chimney smoke, and Priority 1 bug fixes (`PLAYLIST` sync, hoisted animation vectors, safe DOM rendering, audio blob URL cleanup, WebGL context-loss guard, accessibility).
- **Stage 2 (`feat/realism-stage-2`)**: Modular `.glb` assets (`GLTFLoader` + `DRACOLoader` + `KTX2Loader`) for alpine cottages, church, street lamps, benches, pine boughs, and hero ornaments with progressive fade-in.
- **Stage 3**: Audio-reactive lighting (`AnalyserNode`), lighting/weather presets, `IndexedDB` persistence, postcard export, and ES module split.

---

## Priority 1 — Bugs, Performance & Asset Fixes

These address concrete issues found in the current code and assets.

### 1. Align `PLAYLIST` with actual audio files
- **Location**: `index.html` lines 318–326 (`PLAYLIST`) and `music/`
- **Issue**: `PLAYLIST` references 7 tracks (`song1.mp3`–`song7.mp3`), and the tooltip/toast text also mentions `song1.mp3–song7.mp3`, but `music/` only contains `song1.mp3`–`song5.mp3`. Cycling past song 5 triggers two failed audio requests before wrapping back.
- **Fix**: Either add `song6.mp3` and `song7.mp3`, remove those two entries from `PLAYLIST` (and update UI strings), or drive the playlist from a lightweight `music/manifest.json`.

### 2. Optimize starter photos (20.7 MB → ~1.5 MB)
- **Location**: `photos/base1.jpg`–`photos/base6.jpg`
- **Current sizes**: `base1.jpg` (1.05 MB), `base2.jpg` (1.23 MB), `base3.jpg` (3.61 MB), `base4.jpg` (6.56 MB), `base5.jpg` (6.42 MB), `base6.jpg` (1.84 MB) — **~20.7 MB total**.
- **Issue**: User-uploaded photos are resized client-side to `1024px` max JPEG (`0.88`), but starter photos load straight from disk at full camera resolution, slowing initial load, inflating GPU texture memory, and causing hitches while uploading textures.
- **Fix**: Batch-compress starter photos to ~1024–1280px WebP/JPEG (~150–300 KB each) for ~10× faster load and lower VRAM usage. Optionally generate small thumbnails for the drawer/strip and lazy-load higher-res images only in Gallery mode.

### 3. Eliminate per-frame allocations in `animate()`
- **Location**: `index.html` lines 1228 and 1240
- **Issue**: Both the `burstActive` and `GALLERY` branches allocate `new THREE.Vector3(...)` on every animation frame, creating avoidable GC pressure.
- **Fix**: Hoist reusable scratch vectors (e.g., `const burstCamTgt = new THREE.Vector3(0, DEFAULT_TGT.y, 14)` and `const galleryCamTgt = new THREE.Vector3(0, DEFAULT_TGT.y, 15.5)`) outside `animate()`.

### 4. Cache Polaroid frame textures/materials, share card geometry & fix `renderPhotoUIs()`
- **Location**: `index.html` lines 880–885 (`makeFrameTex`), 913–933 (`addPhoto`), and 973–1008 (`renderPhotoUIs`)
- **Issues**:
  - Each `addPhoto()` creates a new 64×64 canvas texture, material, `BoxGeometry` (×2), `TorusGeometry`, and `PlaneGeometry` even when themes repeat.
  - `renderPhotoUIs()` clears and rebuilds all drawer and portal strip DOM nodes via `innerHTML` every time `focusedIndex` changes (even just pressing `ArrowRight`).
  - `innerHTML` interpolates `c.userData.thumbUrl` directly (lines 995, 1003); while `textContent` is already used for the label, setting `img.src` via DOM APIs avoids any attribute-escaping edge cases.
- **Fix**: Cache frame materials by `${colA}|${colB}` key, share reusable unit/rim/ring geometries (scaling only the inner photo plane/backing as needed), update `.active` classes in place when only `focusedIndex` changes, and build thumbnail nodes with `createElement` + `.src`.

### 5. Reduce draw calls with `THREE.InstancedMesh`
- **Location**: `index.html` lines 629–639 (outer pines), 702–708 (fronds), 731–736 (pinecones), 738–750 (baubles)
- **Issue**: Each frond, pinecone, bauble, gift, and outer pine is added as its own mesh/group, leading to hundreds of draw calls—noticeable on mid-range phones alongside `UnrealBloomPass`.
- **Fix**: Batch identical static meshes (outer pines, village windows) and identical morphing pieces (fronds, pinecones, baubles per material) into `InstancedMesh` instances updated via a single reusable `Object3D` matrix helper.

### 6. Resource cleanup, resilience & loading feedback
- **Audio object URL leak** (line 391): Track created blob URLs from `URL.createObjectURL(f)` and revoke them on reset or `beforeunload`.
- **WebGL context loss**: Listen for `webglcontextlost` / `webglcontextrestored` on `renderer.domElement` and show a friendly fallback toast/overlay.
- **Loading state**: Add a subtle loading fade-out overlay while the scene initializes and starter photos decode (especially important when photos are several MB).

### 7. Accessibility improvements
- **Location**: `index.html` lines 5, 178–206, 253
- **Issues**:
  - Viewport meta sets `maximum-scale=1.0, user-scalable=no`, blocking browser pinch-zoom for accessibility (touch gestures already isolate canvas via `touch-action: none`).
  - Icon-only buttons (`#btn-next-song`, `#btn-upload-audio`, `#btn-toggle-ui`, `#btn-prev-photo`, `#btn-next-photo`, `#portal-prev`, `#portal-next`, `#btn-close-drawer`, delete `✕` buttons) rely on `title` rather than explicit `aria-label`s.
  - Missing visible `:focus-visible` outlines for keyboard navigation.
- **Fix**: Allow page zoom outside the canvas or remove `maximum-scale=1.0`, add `aria-label` attributes to icon-only controls, and add subtle gold `:focus-visible` rings.

---

## Priority 2 — Interactive & Visual Enhancements

High-impact ideas to make the experience feel more alive and memorable:

### 1. Audio-Reactive Lighting & Richer Mini-Player
- Connect `<audio>` to the Web Audio API (`AudioContext` + `AnalyserNode`) to measure bass/mid energy.
- Pulse the spiral **garland glow**, **star halo scale**, **tree PointLight intensity**, and **aurora brightness** gently in sync with the music.
- Expand the music pill into a compact collapsible player showing the **current track title**, **volume slider**, **track picker list**, and **play/pause/shuffle**.

### 2. Lighting, Tree & Weather Presets
- Add a quick theme switcher with curated color palettes:
  - **Warm Gold** (classic cozy gold & amber)
  - **Frosted Ice** (silver, ice blue & white lights)
  - **Candy Cane** (red, white & peppermint sparkle)
  - **Aurora Rainbow** (vivid multicolored ornaments & lights)
- Add controls for **snowfall intensity**, **gentle wind drift**, **aurora speed/intensity**, and a **Twilight / Midnight / Dawn** sky mood toggle.

### 3. Living Snowy Village Details
- Add soft **rising chimney smoke** particles drifting from the townhome chimneys.
- Animate a glowing **miniature holiday train** circling the outer cobblestone ring, or a **Santa sleigh silhouette** occasionally crossing the aurora sky.
- Give warm house windows subtle, randomized **candlelight flicker**.
- Make the **10 gift boxes under the tree** clickable so they pop open with a confetti burst and reveal a short holiday message or fortune.

### 4. Richer Polaroid & Gallery Experience
- Option to **apply the selected frame color** to the currently focused card or all cards at once (currently it only affects newly uploaded photos/wishes).
- **Inline caption editing** inside the photo drawer or Gallery portal.
- **Pinch-to-zoom & pan** on the hero photo inside the fullscreen Memory Gallery.
- Add a gesture shortcut to trigger the **Rainbow Gallery** (e.g., holding an open palm close to the camera or raising two hands).

### 5. Cinematic Camera Tour & Postcard Export
- Add an **Auto-Tour** cinematic orbit mode that slowly glides between hero angles (tree base gifts, mid-tree ornaments, aurora star topper, village wide shot).
- Add a **Save Postcard / Screenshot** button that captures the current 3D view (rendering a single frame right before `canvas.toDataURL('image/png')` so `preserveDrawingBuffer` stays `false`), optionally stamped with `"Lumina Noël"` and a custom greeting.

---

## Priority 3 — Persistence, Modularization & Deployment

### 1. Client-Side Persistence (`IndexedDB` + `localStorage`)
- Store uploaded photos and wish cards in **IndexedDB** (far larger quota than `localStorage`, ideal for base64/Blob images).
- Save UI preferences (`frameChoice`, `customHex`, selected music volume, lighting theme, snowfall level) in `localStorage`.
- Offer an **Export / Import Tree** JSON backup so users can share their decorated tree with family.

### 2. Modularize `index.html` into ES Modules
Keep the zero-build developer experience (native ES modules) while improving readability and maintainability:
```text
src/
├── main.js          # App state, UI wiring & animation loop
├── config.js        # Constants, FRAME_THEMES, PLAYLIST, quality tiers
├── scene.js         # Renderer, composer, sky dome & aurora shader
├── village.js       # Terrain, plaza, houses, lamps, benches & outer pines
├── tree.js          # Procedural pine tiers, ornaments, gifts, garland & snow
├── burst.js         # Rainbow Lights Explosion transition
├── photos.js        # Polaroid cards, layout, drawer/portal UI & persistence
├── audio.js         # Music player, error fallback & Web Audio analyser
└── gestures.js      # MediaPipe hand tracking & gesture classification
styles.css
index.html
```
Optionally add Vite later only if you want bundling, TypeScript, or automated tests.

### 3. Repository Hygiene & Public Hosting
- Add a `.gitignore` (e.g., `.DS_Store`, `Thumbs.db`, stray temp files).
- Note the pre-existing 0-byte untracked file `index` in the project root can be safely removed if unused.
- **Asset strategy**: Total repo media is currently ~57 MB (`photos/` ~20.7 MB + `music/` ~36.5 MB). Compressing photos and trimming/re-encoding audio (or using Git LFS / external CDN hosting) keeps clones fast and stays friendly to GitHub Pages limits.
- **Licensing for public sharing**: Replace copyrighted commercial tracks in `music/` with royalty-free holiday instrumentals (or ship an empty `music/` folder with a README guide and the local MP3 picker) before deploying publicly.
