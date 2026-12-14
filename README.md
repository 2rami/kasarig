<p align="center">
  <img src="docs/readme/icon.webp" width="112" alt="">
</p>

<h1 align="center">KasaRig</h1>

<p align="center">Inspect, correct and animate exported Live2D rigs.</p>

<p align="center">
  <a href="https://github.com/2rami/kasarig/releases/latest"><img src="https://img.shields.io/github/v/release/2rami/kasarig?style=flat-square&label=release&color=19B7F2&labelColor=141414" alt="release"></a>
  <img src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows-DCF26A?style=flat-square&labelColor=141414" alt="macOS · Windows">
</p>

<p align="center">
  <a href="https://kasa.page">Website</a> ·
  <a href="https://kasa.page/#launcher">Download</a> ·
  <a href="README.ko.md">한국어</a>
</p>

KasaRig opens a Live2D model exported from Cubism (`.model3.json`) and shows how it is built, down to each deformer, ArtMesh and parameter. You can fix warp deformer lattices pose by pose, then edit motions, expressions, scenes and physics in the same window. This repository hosts the release packages. The source code is not public.

The interface is in Korean.

## Install

The easiest way is [KasaLauncher](https://kasa.page/#launcher). It installs KasaRig and keeps it updated.

To install by hand, download from [Releases](https://github.com/2rami/kasarig/releases/latest):

| Platform | File |
|---|---|
| macOS (Apple Silicon) | `KasaRig-<version>-macos-arm64.dmg` |
| Windows (x64) | `KasaRig-<version>-windows-x86_64.msi`, installs per user without admin rights |

A Java runtime is bundled. The macOS build is ad-hoc signed and not notarized. If macOS blocks the first launch, allow it in System Settings under Privacy & Security.

## Workspaces

### View (보기)

The model on the stage follows the pointer, plays a short tour or holds the angles you set. Gaze, blinking and body follow have their own controls.

### Edit (손보기)

A searchable tree lists deformers and ArtMeshes, with visibility and isolation toggles and an ArtMesh wireframe. Change a parameter value to look at an in-between pose. Pick a warp deformer and a keyed pose to drag its lattice points, and Shift-click to move several at once. The inspector can undo, redo, copy a correction to another key of the same deformer, smooth the inside of a lattice and clear a key. Each drag is saved to `rig_edit.json` next to the model.

### Animation (애니메이션)

Open the model's motions and expressions, or files from disk. Motions get a dope sheet with draggable keys and Bézier handles, scrubbing and playback, and linear, Bézier, stepped and inverse stepped curves. You can also layer several clips into one, bake physics outputs into keys, turn a WAV into mouth keys, and build expressions with Add, Multiply or Overwrite blending.

### Scene (장면)

Stack models, images and audio on timed tracks in one scene document. Key the position, scale, rotation and opacity of a model or image, and drag ArtMesh vertices inside a scene. Save the scene or a CAN3 file, or render it to MP4 or WebM with the audio mixed in. Video export needs ffmpeg installed.

### Physics (물리)

Preview pendulum groups by moving the pointer or with an automatic sweep. Add and remove groups, inputs, outputs and particles, edit their settings in a table and export `.physics3.json`.

## Shortcuts

`Cmd O` on macOS or `Ctrl O` on Windows opens another model in its own window. `Cmd S` or `Ctrl S` saves the current workspace. Undo works in every editing workspace, and Shift with the undo shortcut redoes. Drag an empty part of the stage to pan and scroll to zoom. **도움말 → 키보드 단축키** (Help, Keyboard Shortcuts) lists the rest.

## Live2D Cubism Core

KasaRig uses Live2D Cubism Core by Live2D Inc. The library ships inside the app as a redistributable file under the [Live2D Proprietary Software License Agreement](https://www.live2d.com/eula/live2d-proprietary-software-license-agreement_en.html). Cubism Core is not part of KasaRig.

<p align="center"><sub>
  <a href="https://kasa.page">kasa.page</a> ·
  <a href="https://kasa.page/terms/">Terms</a> ·
  <a href="https://kasa.page/privacy/">Privacy</a> ·
  <a href="mailto:support@kasa.page">support@kasa.page</a>
</sub></p>
