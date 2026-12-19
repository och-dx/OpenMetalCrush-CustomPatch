# OpenMetalCrush v0.7.5 — Custom Patch v2.81

Unofficial cumulative custom patch for OpenMetalCrush. Custom Patch 2.81 R12 builds on public 2.7 with additional refinements to lighting, camera behavior, physics options, and frame pacing. It includes all previous Custom Patch improvements.

## What's new in 2.81 R12

- Individual switches and descriptions for the seven optional MTM drivetrain/wheelspin enhancements; the master switch remembers the selections. Handbrake is independent. Throttle-release and manual direction-shift fixes remain active.
- All Options tabs now share an adaptive dialog size.
- Separate momentary Look Back settings for cockpit and external cameras, with descriptions in keyboard and gamepad controls. Shift reserves the legacy zoom controls only in Z-mode.
- V-sync frame pacing follows the current monitor refresh rate, with actual FPS reporting and the manual limit still respected.
- Monster Patrol emergency beacon illumination, while retaining the previous ordinary roof-lamp behavior.
- Red and blue headlights use a 60% colored / 40% white linear-RGB filter for beams, surface lighting and replays.
- Headlights and rear running/brake lights for lightless MTM1 trucks, with approximate body-fitted positions. Existing lamp records are preserved.
- Fixed track-loading freezes caused by zero-frame WAV samples (backport of [CH-MM5's PR #24](https://github.com/juanputrerasm/OpenMetalCrush/pull/24)).


## Features inherited from earlier releases

- Reorganized keyboard and gamepad controls into clear groups, with a separate Mouse page.
- Independent mouse and right-stick camera rotation toggles; remappable camera zoom and optional, reversible mouse-wheel zoom.
- Camera system labels for all 20 views, corrected in-game camera captions, and number-key selection of the first ten checked Short Camera Cycle views.
- Larger, adaptive Keys window and contextual System, Replay, Free Camera, and GOLD / Z-mode shortcut reference pages.

- Optional Ray-Traced Vehicle Lights: deterministic visibility rays for projected headlight and rear-light illumination, including opaque and alpha-tested occluders supported by the engine. Off by default; requires a supported Vulkan ray-query device and Smooth textures.
- Fixed two RT texture-layer masks so material flags cannot corrupt the texture index.
- Reduced rear running, brake and reverse surface illumination by 30%, without changing lens or front-headlight brightness.
- Added a soft glow to the active stock 3D shifter marking and a POD source-folder filter for tracks and trucks, including relevant AI/tournament selection screens.

- Optional MTM handbrake and physics enhancements, with independent settings; improved drivetrain and keyboard throttle behaviour.
- Independent camera rotation, forward/backward views and recentering. Look Back behavior is configurable independently for cockpit and exterior views.
- Independent rear-view mirror control.
- Improved vehicle lights, illuminated cockpit gauges and needles.
- Clear, colour-coded gear indicators: reverse red, neutral green, other gears white. The stock 3D selector recolours the original printed symbol and circle, with a subtle surrounding glow.
- Rendering and visibility-processing improvements, input and menu fixes, Free Roam fixes, fullscreen toggle and Windows build script.

See [CHANGELOG.md](CHANGELOG.md).

## Windows builds

The 2.81 R12 Windows build is pending native compilation and smoke testing. Check [Releases](https://github.com/och-dx/OpenMetalCrush-CustomPatch/releases) for published Windows builds. You need your own original MTM2 game resources.

## Build from source

The cumulative patch targets the exact upstream v0.7.5 b10 revision [ccc7dbf1aecf461456ad8043137d1065ed9d7a72](https://github.com/juanputrerasm/OpenMetalCrush/commit/ccc7dbf1aecf461456ad8043137d1065ed9d7a72).

Download [Custom Patch v2.81](OpenMetalCrush-0.7.5-CustomPatch-v2.81.patch), place it in the root of a clean checkout of the revision above, and run:

```cmd
git apply --check OpenMetalCrush-0.7.5-CustomPatch-v2.81.patch
git apply --whitespace=nowarn OpenMetalCrush-0.7.5-CustomPatch-v2.81.patch
```

On Windows, run `BUILD-WINDOWS.bat` from an x64 Native Tools Command Prompt for Visual Studio 2022 with Rust installed. The executable is generated under `target\x86_64-pc-windows-msvc\release\`.

## Maintaining the patch

The v2.81 patch is cumulative, not incremental. The v1.0, v2.0, v2.6 and v2.7 patches remain in this repository for reference. To port v2.81 to a future upstream revision, start with the exact base commit above, apply and commit the patch, then rebase or merge onto the desired upstream revision and resolve any conflicts. Apply only one cumulative patch to the clean upstream base. Do not stack different cumulative patches.

This repository distributes custom source changes, not original game assets. The patch version is independent of the upstream game version.

## Known limitations

Some objects, including vegetation or thin scenery, may not cast vehicle-light ray-traced shadows because not all scenery is represented in the acceleration structures. This release retains the original sun RT, AO, GI and reflection algorithms; the experimental sampling and denoising changes from 2.1–2.3 are not included.

## Credits

Original project: [OpenMetalCrush](https://github.com/juanputrerasm/OpenMetalCrush). All credit for the original project goes to its developers and contributors.
