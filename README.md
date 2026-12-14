# OpenMetalCrush v0.7.5 — Custom Patch v2.0

Unofficial cumulative custom patch for OpenMetalCrush. Custom Patch 2.0 corresponds to the tested internal build 14.14-clean and includes all changes from Custom Patch 1.0.

## Features

- Optional MTM handbrake and physics enhancements, with independent settings; improved drivetrain and keyboard throttle behaviour.
- Independent camera rotation, forward/backward views and recentering. Cockpit look automatically returns to centre; exterior orbit retains its angle.
- Independent rear-view mirror control.
- Improved vehicle lights, illuminated cockpit gauges and needles.
- Clear, colour-coded gear indicators: reverse red, neutral green, other gears white. The stock 3D selector recolours the original printed symbol and circle instead of drawing a blurred lamp.
- Rendering and visibility-processing improvements, input and menu fixes, Free Roam fixes, fullscreen toggle and Windows build script.

See [CHANGELOG.md](CHANGELOG.md).

## Windows builds

Check [Releases](https://github.com/och-dx/OpenMetalCrush-CustomPatch/releases) for published Windows builds. You need your own original MTM2 game resources.

## Build from source

The cumulative patch targets the exact upstream v0.7.5 b10 revision [ccc7dbf1aecf461456ad8043137d1065ed9d7a72](https://github.com/juanputrerasm/OpenMetalCrush/commit/ccc7dbf1aecf461456ad8043137d1065ed9d7a72).

Download [Custom Patch v2.0](OpenMetalCrush-0.7.5-CustomPatch-v2.0.patch), place it in the root of a clean checkout of the revision above, and run:

```cmd
git apply --check OpenMetalCrush-0.7.5-CustomPatch-v2.0.patch
git apply --whitespace=nowarn OpenMetalCrush-0.7.5-CustomPatch-v2.0.patch
```

On Windows, run `BUILD-WINDOWS.bat` from an x64 Native Tools Command Prompt for Visual Studio 2022 with Rust installed. The executable is generated under `target\x86_64-pc-windows-msvc\release\`.

## Maintaining the patch

The v2.0 patch is cumulative, not incremental. The v1.0 patch remains in this repository for reference. To port v2.0 to a future upstream revision, start with the exact base commit above, apply and commit the patch, then rebase or merge onto the desired upstream revision and resolve any conflicts. Do not apply v1.0 and v2.0 on top of one another.

This repository distributes custom source changes, not original game assets. The patch version is independent of the upstream game version.

## Credits

Original project: [OpenMetalCrush](https://github.com/juanputrerasm/OpenMetalCrush). All credit for the original project goes to its developers and contributors.
