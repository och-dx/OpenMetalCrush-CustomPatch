# OpenMetalCrush v0.8.1 — Custom Patch 3.10

Unofficial cumulative custom patch built on Juan's OpenMetalCrush 0.8.1. All original game data remains separate.

## What's new in 3.10

- Fixed settings loading when both legacy and current RT AO keys are present. Regular AO and RT AO are saved independently; RT AO takes priority when ray tracing is active.
- Individually assign analog right-stick camera directions, with separate distance and field-of-view zoom (Shift + mouse wheel or Shift + plus/minus).
- Multiple bindings per action; conflicting inputs are automatically moved to the new action.
- Zoom feedback on single presses and holds; Recenter Camera resets both zoom types. Momentary Look Back restores the prior orbit.
- Correct Ctrl input handling, and a smaller optimized Windows executable.
- Retains all public 3.00 physics, lighting, vehicle fixes and resizable Options features. No personal POD-folder filter or retail game data.

## Features introduced in 3.00

- Customizable headlights and roof lights with Default and Modern presets; independently adjust the distance lit, width, visible rays and softness. Roof light intensity and beacon intensity are adjustable.
- Restored individual lamp shadows, corrected roof light illumination on surfaces and blocked direct roof-light leakage into the 3D cockpit.
- Press L to cycle all lights, headlights only, and off on trucks with roof lamps or beacons. Fixed MTM1 reverse lights, Monster Patrol beacon illumination and Freepack Iron Verdict roof-lamp classification.
- Optional combined roof-light rendering for performance.
- Restored optional MTM handbrake and seven individual drivetrain improvements, with a separate N/R speed-guard option.
- Fixed momentary Look Back retaining the camera orbit, Ctrl bindings and cockpit/G gauge switching.
- Vertically resizable shared Options window, with the preferred height saved.
- The upstream 0.8.1 rendering and control improvements are retained. The personal POD-folder filter is not part of 3.00.

See [CHANGELOG.md](CHANGELOG.md) and the [Releases page](https://github.com/och-dx/OpenMetalCrush-CustomPatch/releases).

## Install on Windows

Use a working OpenMetalCrush 0.8.1 installation. Back up and replace only `openmetalcrush.exe`; keep your existing settings, runtime DLLs and game resources. This patch includes no retail game data. Lighting changes apply when starting the next race.

## Build from source

Download [Custom Patch 3.10](OpenMetalCrush-0.8.1-CustomPatch-v3.10.patch) and apply it to the **exact** [upstream 0.8.1 revision 15deb3b558bbb08408b617aa8038e13d10037d1d](https://github.com/juanputrerasm/OpenMetalCrush/commit/15deb3b558bbb08408b617aa8038e13d10037d1d):

```cmd
git checkout 15deb3b558bbb08408b617aa8038e13d10037d1d
git apply --check OpenMetalCrush-0.8.1-CustomPatch-v3.10.patch
git apply OpenMetalCrush-0.8.1-CustomPatch-v3.10.patch
BUILD-WINDOWS.bat
```

Rust 1.95 or later and Visual Studio 2022 x64 native build tools are required for the Windows build script. The patch is cumulative; do not stack it on v2.81 or other releases. Prior patches remain available for older upstream revisions.

## Credits

All credit for the original project goes to [Juan and the OpenMetalCrush contributors](https://github.com/juanputrerasm/OpenMetalCrush). The Custom Patch version is separate from the original engine version.
