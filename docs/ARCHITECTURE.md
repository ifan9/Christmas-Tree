# Architecture Overview — Lumina Noël

Lumina Noël is a zero-build, single-file static web application ([index.html](../index.html), 1,313 lines, ~96.7 KB). All markup, responsive CSS, GLSL shaders, procedural asset generators, Three.js scene assembly, audio playback, and MediaPipe hand tracking live inside one HTML file using native ES module imports resolved by an inline `<script type="importmap">`.

---

## High-Level Code Layout (`index.html`)

| Section | Lines | Responsibility |
| :--- | :--- | :--- |
| CSS & Responsive UI Shell | 11–277 | Glassmorphic overlays, top bar, mode dock, gesture guide, photo drawer, fullscreen Memory Gallery portal, webcam preview card, drag-and-drop overlay |
| 1. Local MP3 Playlist | 317–394 | `PLAYLIST` config, audio playback state, skip-on-error loop, device MP3 loader via `URL.createObjectURL` |
| 2. Scene, Sky & Aurora | 396–499 | WebGL renderer, `EffectComposer` bloom pipeline, `OrbitControls`, lighting rig, procedural sky dome (`createSkyTex`), animated GLSL aurora (`auroraMat`) |
| 3. Snowy Village | 501–639 | Procedural terrain height function (`getTerrainHeight`), village square texture (`createSnowGroundTex`), 3D townhomes, church (`i === 5`), lamps, benches, outer pines |
| 4. Hero Christmas Tree | 641–802 | Procedural candy/peppermint textures, trunk & skirt, lobed pine tiers (`createPineGeo`), fronds, ornaments, gifts, spiral garland, fairy dust, star topper, falling snow |
| 5. Rainbow Burst Transition | 804–843 | 3D particle burst (`burstGroup`), 40 radiating light rays, `#rainbow-flash` transition into `#gallery-portal` |
| 6. Photo & Polaroid System | 845–1024 | Theme swatches, image resize (`resizeImg`), fallback/wish card generator (`makeCardUrl`), card creation/layout/disposal, drawer & portal rendering |
| 7. Portal & Input Controls | 1026–1142 | Over-zoom portal charging, touch pinch/swipe, mode switching, keyboard shortcuts, drag-and-drop, 3D raycasting for card clicks |
| 8. Hand Gestures (MediaPipe) | 1144–1210 | `FilesetResolver` + `HandLandmarker` initialization, video frame loop, skeleton overlay, gesture classification & 4-frame debounce |
| 9. Main Animation Loop | 1212–1310 | Frame-rate-independent exponential smoothing, morphing between Tree/Galaxy/Focus, aurora & snow updates, camera floor clamping, resize handlers |

---

## Interaction State Machine

The app coordinates its core view states via `state.mode` (`TREE`, `SCATTER`, `FOCUS`, `GALLERY`) alongside a transient transition flag (`state.burstActive`).

```mermaid
stateDiagram-v2
    [*] --> TREE
    TREE --> SCATTER : Galaxy button / Open Palm
    SCATTER --> TREE : Tree button / Fist / Reset
    TREE --> FOCUS : Click card / View / Prev-Next / Pinch
    SCATTER --> FOCUS : Click card / View / Prev-Next / Pinch
    FOCUS --> TREE : Escape / Unfocus (when prevMode=TREE)
    FOCUS --> SCATTER : Escape / Unfocus (when prevMode=SCATTER)

    TREE --> BURST : Gallery button / Over-zoom >= 1
    SCATTER --> BURST : Gallery button / Over-zoom >= 1
    FOCUS --> BURST : Gallery button / Over-zoom >= 1

    state "burstActive = true" as BURST
    BURST --> GALLERY : 0.95s explosion completes
    GALLERY --> TREE : Back / Scroll out / Pinch in / Hand Pinch / Escape
```

- `state.prevMode` preserves whether the user entered `FOCUS` from `TREE` or `SCATTER` so exiting returns them to their prior context.
- During `BURST` (`state.burstTime / 0.95`), `OrbitControls` are disabled. At `p > 0.45`, the `#rainbow-flash` overlay triggers, `treeGroup` and `townWorld` hide, and `#gallery-portal` scales open.
- In `GALLERY`, an optional slideshow cycles photos every `3.6 s` (`state.slideTimer > 3.6`).

---

## Scene Graph & Rendering Pipeline

### Renderer & Post-Processing
- `THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' })`
- Tone mapping: `THREE.ACESFilmicToneMapping` at exposure `1.06`
- Pixel ratio capped at `1.5` on mobile, `2` on desktop (`isMobile` checks UA regex or `innerWidth < 768`)
- Atmospheric fog: `THREE.FogExp2(0x0a1528, 0.01)`
- Post-processing via `EffectComposer` (with `try/catch` fallback to direct `renderer.render`):
  1. `RenderPass(scene, camera)`
  2. `UnrealBloomPass` (strength `0.38` mobile / `0.5` desktop, radius `0.42`, threshold `0.84`)
  3. `OutputPass()`

### Scene Hierarchy
```text
scene
├── HemisphereLight (0x9bc4ff / 0x1a2c44, intensity 0.82)
├── DirectionalLight moonLight (0xdcebff, 1.35)
├── DirectionalLight warmBounce (0xffe4b8, 0.85)
├── PointLight treeLight (0xffb854, 3.0, dist 22, decay 1.4)
├── townWorld (THREE.Group)
│   ├── townBackdrop (SphereGeometry 88, sky dome texture)
│   ├── au1, au2 (open CylinderGeometry curtains with auroraMat shader)
│   ├── Terrain mesh (136×136 PlaneGeometry displaced by getTerrainHeight)
│   ├── 3D townhomes + church steeple (i === 5) with emissive windows & glow sprites
│   ├── 6 iron street lamps (first 2 have PointLight)
│   ├── 3 snow-capped wooden benches
│   ├── Outer low-poly pine ring
│   └── Falling snow Points (500 mobile / 840 desktop)
├── treeGroup (THREE.Group)
│   ├── morphPieces[] (registered with treePos/treeQuat & scatterPos/scatterQuat)
│   │   ├── Trunk, red tree skirt & gold trim
│   │   ├── 7 lobed pine tiers (vertex-colored)
│   │   ├── Pine fronds (46 mobile / 70 desktop)
│   │   ├── 16 candy canes (TubeGeometry)
│   │   ├── 14 wrapped peppermints
│   │   ├── 16 pinecones
│   │   ├── Baubles (46 mobile / 64 desktop, 5 materials)
│   │   └── 10 base gifts + 12 hanging mini-gifts
│   ├── photoCards[] (Polaroid groups, hit meshes registered in photoHits[])
│   ├── garland Points (200 mobile / 280 desktop)
│   ├── fairy dust Points (850 mobile / 1300 desktop)
│   └── starTop (extruded beveled 5-point star + halo sprite)
└── burstGroup (THREE.Group, visible during BURST & GALLERY)
    ├── Rainbow burst Points (650 mobile / 1100 desktop)
    └── 40 radiating CylinderGeometry light rays
```

### Quality Tiers (`isMobile`)
| Parameter | Mobile | Desktop |
| :--- | :---: | :---: |
| Max device pixel ratio | `1.5` | `2` |
| Bloom strength | `0.38` | `0.5` |
| Default camera Z | `25.5` | `21.5` |
| Pine fronds | `46` | `70` |
| Baubles | `46` | `64` |
| Garland lights | `200` | `280` |
| Fairy dust particles | `850` | `1,300` |
| Snow particles | `500` | `840` |
| Rainbow burst particles | `650` | `1,100` |

---

## Procedural Assets & Shaders

- **Sky Dome (`createSkyTex`)**: 2048×1024 offscreen canvas generating a gradient night sky, 680 deterministic stars, soft clouds, a moon with glow/craters, 3 parallax mountain silhouettes with snow ridges, and distant village light dots.
- **Aurora Shader (`auroraMat`)**: Additive, double-sided `ShaderMaterial` with `depthWrite: false`. The vertex shader ripples cylinder geometry using layered sine waves driven by `uTime`; the fragment shader blends three moving interference bands across mint green, cyan, and violet with smooth horizontal and vertical edge fades.
- **Terrain (`getTerrainHeight` & `createSnowGroundTex`)**: Keeps the central plaza flat within radius `9.5` at `GROUND_Y = -7.2`, flattens 4 sinusoidal stone pathways extending outward, and applies smooth drift waves outside the plaza. The animation loop clamps `camera.position.y >= getTerrainHeight(x, z) + 1.35` so users never clip beneath snowbanks.
- **Pine Geometry (`createPineGeo`)**: Modulates cone vertices radially by harmonic sine lobes to create tiered boughs, then bakes vertex colors transitioning from dark inner pine green to snow-tipped outer ridges.
- **Candy & Peppermint Textures**: `candyCaneTex` draws diagonal red/green stripes repeating around a `CatmullRomCurve3` tube; `peppermintTex` draws a 6-blade pinwheel swirl.
- **Phyllotaxis Placement (`layoutPhotos`, fronds, baubles)**: Uses the golden angle (`2.3999632 rad` ≈ `137.5°`) to distribute hanging ornaments and photo cards evenly around the cone without vertical striping.

---

## Photo Card Lifecycle

1. **Creation (`addPhoto`)**: Loads the URL via `THREE.TextureLoader`. On failure (e.g., missing starter image), falls back to `makeCardUrl()` which renders a 512×512 canvas card with emoji, title, and subtitle.
2. **Geometry & Materials**: Builds a `Group` with a Polaroid backing box (`frameBackMat` or gradient `makeFrameTex`), gold rim (`frameRimMat`), hanging torus ring, and photo plane (`MeshBasicMaterial` with `sRGB` color space).
3. **Upload Resizing (`resizeImg`)**: Uploaded images are read via `FileReader`, scaled to fit within `1024×1024`, and re-encoded as JPEG (`0.88`).
4. **Layout (`layoutPhotos`)**: Computes cone coordinates (`treePos`, `treeQuat`) facing outward, and automatically scales cards down as count increases (`0.92` → `0.82` at >14 → `0.72` at >22).
5. **Cleanup (`disposeCard`, `removePhoto`, `clearPhotos`)**: Removes meshes from `treeGroup` and `photoHits`, disposes geometries, and disposes non-shared materials and maps.

---

## Audio Playback & Fallback Logic

- Uses a single `<audio id="bg-audio" preload="metadata" playsinline webkit-playsinline>` element initialized to `PLAYLIST[0]` at volume `0.72`.
- `playTrack()` calls `bgAudio.play()` and catches `NotAllowedError` cleanly if browser autoplay policies block playback.
- On `error`, `failCount` increments and advances to the next track; if every track fails (`failCount >= PLAYLIST.length`), playback stops and a toast instructs the user to populate `/music/` or load local MP3s.
- Device-uploaded audio files are appended to `PLAYLIST` using `URL.createObjectURL(file)`.

---

## Hand Gesture Recognition Pipeline

1. On clicking **Gestures**, checks `navigator.mediaDevices.getUserMedia` (HTTPS / `localhost` required).
2. Loads WASM assets from `https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm` and the float16 `hand_landmarker.task` model, trying `delegate: 'GPU'` first and falling back to `'CPU'`.
3. Captures `320×240` user-facing video and runs `detectForVideo(videoEl, now)` whenever `videoEl.currentTime` advances.
4. Draws the 21-point hand skeleton onto the mirrored `#hand-canvas`.
5. Classifies gestures using wrist-to-tip vs. wrist-to-PIP distance ratios (`1.12×` threshold) and normalized thumb-to-index distance (`< 0.32` = `PINCH`).
6. Debounces state transitions until the same candidate gesture appears for 4 consecutive frames (`state.stableG === 4`), with cooldowns for `PEACE` (`1100 ms`) and `GALLERY` exit `PINCH` (`1400 ms`).
7. When not in `FOCUS` or `GALLERY`, maps palm center (`lm[9]`) to target tree rotation (`rotY`, clamped `rotX`).

---

## Known Constraints & Trade-offs

- **External CDN dependency**: Three.js, MediaPipe WASM/model files, and Google Fonts require internet access on first load.
- **No persistence**: Uploaded photos, wish cards, frame color choices, and uploaded audio live only in memory and reset on page refresh.
- **Single-file maintainability**: Fast to host and share with zero build tooling, but harder to unit-test or refactor as features grow.
- **Large static media**: Starter photos (~20.7 MB) and music (~36.5 MB) dominate repository size (~57 MB total media).
