<h1 align="center">Toonboom Harmony 25 - 2D Animation and Compositing Suite for Windows 10/11</h1>

<p align="center"><i>Toonboom Harmony 25 is a 2D animation and compositing program built around vector and bitmap drawing, cut-out rigging, and node-based compositing. It is used by studios making series, commercials, and broadcast work, and by independent animators who want the same toolchain at home.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-44cc11?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Toonboom Harmony 25 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://zainabnavarro.github.io/toonboom-harmony-25/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Toonboom Harmony 25

Toonboom Harmony 25 is a 2D animation and compositing application from Toon Boom Animation, the company behind the Harmony line used across television and feature production. What separates it from general drawing apps like Clip Studio Paint or rough animation tools like TVPaint is that it carries the whole pipeline: it rigs cut-out characters so they can be animated without redrawing every frame, and it composites those characters back into a scene through a node graph rather than a flat layer stack.

The program was built for production schedules where a single episode has to pass through many hands. On Windows it opens Harmony scene files and drawing exports, imports vector artwork from Illustrator and bitmap layers from Photoshop, and reads image sequences from render folders. It sits next to a storyboard tool and an editing suite, handling the animation and compositing stages between them, and it exports finished frames or video for review or delivery.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 (64-bit, version 1809 or later) | Windows 11 (64-bit, current release) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 / Ryzen 7 or better |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable card, 2 GB VRAM | Dedicated card with 4 GB VRAM or more |
| Storage | 10 GB free space | SSD with 20 GB or more for project and cache files |
| Harmony project | Single monitor, 1920x1080 | Dual monitors, 2560x1440 or higher |

## What It Does

* Draws vector and bitmap artwork with pressure-sensitive brushes in the same scene.
* Rigs cut-out characters with bone hierarchies, deformers, and inverse kinematics.
* Composites layers through a node graph with effects, mattes, and color correction.
* Displays onion skinning so animators can see previous and next drawings while timing.
* Exposes a timeline and Xsheet view for frame-by-frame and exposed animation work.
* Renders scenes to image sequences or video through its own render engine.
* Exports to common formats including PNG, TIFF, PSD, QuickTime, and AVI.

## Why It's Useful

If you have ever tried to animate a character that needs to turn, bend, or change expression across hundreds of frames, you know the cost of redrawing every pose. Cut-out rigging lets you build the character once and then move it like a puppet, which makes a six-second shot take hours rather than days. That is the core reason studios keep Harmony around.

Compositing in Harmony means you are not sending finished drawings to another program just to add a shadow, a glow, or a background plate. The node graph sits on top of the same scene, so a change to a drawing propagates through the effect without a round trip. Files also stay in one place, which removes the version confusion that comes with juggling three different apps for one shot.

The onion skin and Xsheet tools solve a smaller but daily problem: keeping timing readable. When you are working on a fast action or a hold, seeing the frames around the current one is the difference between an animation that reads and one that flickers. Harmony puts those views a keystroke away, so timing adjustments become a fast edit rather than a guess.

## Getting Started

1. Run the installer from the download page, accept the license, and choose the default install location on your system drive.
2. Launch Harmony 25 from the Start menu and enter your license or dongle information when the activation dialog appears.
3. Open Edit > Preferences > General and set the autosave interval and a project folder on a fast SSD.
4. Create a new scene with File > New, choose a resolution preset, and set the frame rate to match your intended output.
5. Pick the Draw tool, make a rough line on frame one, then press the onion skin button in the timeline toolbar to confirm the view updates.
6. Save with Ctrl+S, then choose File > Export > Movie to render a short test clip and verify the pipeline works end to end.

## Common Tasks

**Rig a cut-out character.** Import the character parts as separate layers, open Window > Rigging, and add a bone chain from the hip upward. Parent each drawing layer to the matching bone, then drag the bone in the Camera view to check the deformation holds.

**Set up a node composite.** Switch to the Node view, drop the character group into the graph, and connect a Blur node to the shadow layer. Route the result into the main composite node and press the render preview button to check the result.

**Expose drawings on the Xsheet.** Open the Xsheet view and drag a drawing from the library onto the timeline cell where it should start. Drag the cell edge to extend the hold, then scrub the playhead to confirm the exposure reads correctly.

**Render a scene for review.** Open File > Export > Movie, pick QuickTime or PNG sequence, set the frame range to the scene length, and choose an output folder outside the project directory. Press Render and watch the progress bar until it finishes.

## FAQ

### Can Harmony 25 open scenes made in older Harmony versions?

Yes, scenes from recent prior versions open directly, and Harmony upgrades the file on save. Very old files may need a one-time conversion step from the File menu, and it is worth keeping a backup of the original before you save.

### Does Harmony 25 support bitmap and vector drawing in the same scene?

Both layer types can coexist in one scene, which is common when a project mixes painted backgrounds with vector characters. The tools are separate but the timeline and compositing treat them the same way.

### What file formats can Harmony 25 import for character artwork?

It reads PSD, AI, PNG, TIFF, and JPEG files as layer sources. Importing a layered PSD or AI file brings the layers in as separate drawings so you can rig them individually.

### Can Harmony 25 output to video directly, or do I need another program?

The built-in render engine writes QuickTime, AVI, and image sequences without a second program. For final delivery you may still pass the result through an editing or encoding tool, but the composited frames come straight out of Harmony.

## Notes

Toon Boom and Harmony are trademarks of Toon Boom Animation Inc. This page describes Harmony 25 for Windows and is not affiliated with or endorsed by the vendor. Feature availability and system behavior can differ between editions and point releases.