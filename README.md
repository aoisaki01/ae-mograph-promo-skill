# AE Full-Mograph Promo & Logo Reveal — Agent Skill

An open **Agent Skill** for building **100% native, editable Adobe After Effects 2024** full-mograph product promos, app launch reels, and kinetic logo reveals via the **live AE MCP CEP Bridge** (`127.0.0.1:49152`) or headless `aerender`.

Designed to replace flat slide/opacity animations with real **3D camera zoom-in/out choreography**, **speed-linked optical blur**, **physical mograph match-cuts**, and **native vector Trim-Paths logo animations**.

## Live Rendered Proof (100% Native After Effects 2024)

Built live via CEP Bridge (`127.0.0.1:49152`) for [kexlyu24/wisp](https://github.com/kexlyu24/wisp) — **1080×1080, 60fps, 15.20s**, 0 expression errors, zero flat slide/opacity transitions:

<p align="center">
  <a href="./assets/wisp_promo_1080sq60.mp4">
    <img src="./assets/wisp_promo_preview.gif" alt="Live 60fps native AE 2024 Wisp promo animated preview (click for full MP4 with audio)" width="520" />
  </a>
</p>

<p align="center">
  <a href="./assets/wisp_promo_1080sq60.mp4"><strong>▶ Watch Full 1080×1080 60fps MP4 (with 124 BPM Audio + Synced SFX, 5.56 MB)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/aoisaki01/ae-mograph-promo-skill/raw/main/assets/wisp_promo_1080sq60.mp4">⬇ Direct Download MP4</a>
</p>

<details>
<summary><strong>View 16-Frame Full-Motion Proof Sheet</strong></summary>
<p align="center">
  <img src="./assets/wisp_promo_proof_sheet.png" alt="16-frame 1080x1080 60fps native AE 2024 mograph promo proof sheet" width="760" />
</p>
</details>

---

## What's Inside

- **Always-Alive 3D Cinema Camera Rig (`references/camera-optics-rig.md`)**
  - Real 3D `Cinema_Cam` (`45mm / 1350px`) parented to a centered `Cam_Rig` Null with `shutterAngle: 220°` and true Z-depth parallax (`Z = -220` foreground bokeh → `Z = +520` far backdrop).
  - Top-of-stack `Cam_Optics_FX` adjustment layer driving `ADBE Optics Compensation` (Reverse Lens Distortion), `ADBE Radial Blur` (Zoom), `ADBE Motion Blur` (Directional Blur), and `ADBE Gaussian Blur 2` (Macro Focus Pull & Shallow-DOF Rack Focus).
  - Pure C² analytical easing & damped spring expression library (`spring`, `easeOutExpo`, `easeInQuart`, `bell`).
- **Zero-Slop Full-Mograph Transitions (`references/mograph-transitions.md`)**
  - **Spiral Inward Match-Cut** + Whip-Zoom IN → **3D Card Flip Fan-Out** (`RotateY: ±84° → 0°`).
  - **Element Swallow Whip-Zoom** + **Liquid Shockwave Ring** + `Optics Compensation` warp.
  - **Dynamic Island Stretch-Morph** (compact pill expanding physically into full UI panel).
  - **Physical 3D Card Flip (`±90°` edge-on handoff)** synced with camera Y-whip.
  - **Circle Iris Wipe + Shockwave Ring** and **Black Orb Implosion Match-Cut**.
  - **Track-Matte Baseline Clip Reveals**, **Expanding Rounded-Rect Pill Mattes**, and **Trim-Paths Accent Sparks**.
- **Real-Logo Native Vector Mograph Reveal (`references/logo-mograph-reveal.md`)**
  - Auto-slices any transparent PNG brand logo (`scripts/slice_logo_parts.py`) into aligned emblem/ribbon + per-letter RGBA layers + `logo_layout.json`.
  - Stretches geometric bars/pills natively, unfurls glossy 3D ribbons along their exact Bezier spline via **Trim-Paths Alpha Track Mattes** (with end-of-stroke width bloom for zero inner cutout notches), bounces per-letter wordmarks with baseline squash-and-stretch, and unfolds the closing CTA pill like a Dynamic Island.
- **Frame-Synced Audio Synthesizer (`scripts/synth_promo_audio.py`)**
  - Synthesizes an upbeat 124 BPM electro-pop groove + tactile pops, whooshes, ascending pentatonic catch tones, and logo chimes (`48kHz` stereo WAV).

---

## Install as an Agent Skill

### Option 1: Via `skills` CLI (Antigravity, Claude Code, Codex, Cursor, etc.)
```bash
npx skills add aoisaki01/ae-mograph-promo-skill
```

### Option 2: Manual Install
Clone this repo and copy `skills/ae-mograph-promo` into your agent skills folder:
```bash
git clone https://github.com/aoisaki01/ae-mograph-promo-skill.git
# Example for Antigravity on Windows:
# Copy skills/ae-mograph-promo -> %USERPROFILE%\.gemini\config\skills\ae-mograph-promo
```

---

## Prerequisites

- **Adobe After Effects 2024** with [**ae-mcp**](https://github.com/aoisaki01/ae-mcp) CEP Bridge open (`Window > Extensions > AE MCP Bridge`, listening on `127.0.0.1:49152`)
- **Node.js 20+** and **Google Chrome / Chromium** (for Retina HTML/CSS/SVG UI plate rendering)
- **Python 3.10+** with `pillow` and `numpy` (for `slice_logo_parts.py` & `synth_promo_audio.py`)
- **FFmpeg & FFprobe** on `PATH` (for final H.264 + AAC encoding and proof sheets)

---

## Quick Usage

Once installed, prompt your AI agent:

> *"Bikinin video promosi mograph 15 detik untuk project GitHub aku secara live di After Effects (127.0.0.1:49152), mainin kamera zoom in/out, blur, transisi full mograph, dan animasiin logonya pakai mograph."*

---

## License

MIT © [Carlos Susanto (aoisaki01)](https://github.com/aoisaki01)
