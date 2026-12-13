# OpenMetalCrush v0.7.5 — Custom Patch v1.0

Unofficial custom patch for OpenMetalCrush v0.7.5 featuring optional physics enhancements, drivetrain bug fixes, improved controls, and quality-of-life improvements while preserving the original Monster Truck Madness gameplay.

## Features

- Optional MTM handbrake and physics enhancements, with independent settings.
- Improved low-speed torque, wheelspin and throttle-induced power slides.
- Drivetrain fixes when changing between forward and reverse, and keyboard throttle fixes.
- Right-stick camera rotation and camera recentering.
- Improved keyboard binding conflict handling and POD source path display.
- Fullscreen/windowed mode toggle.
- Free Roam no longer ends automatically after counting laps.
- Windows build script and executable icon.

## Installation

Download [Custom Patch v1.0](https://raw.githubusercontent.com/och-dx/OpenMetalCrush-CustomPatch/main/OpenMetalCrush-0.7.5-CustomPatch-v1.0.patch). Use a clean copy of the original v0.7.5 source code, not a newer revision. Place the patch in its root directory and run:

```cmd
git apply --check OpenMetalCrush-0.7.5-CustomPatch-v1.0.patch
git apply --whitespace=nowarn OpenMetalCrush-0.7.5-CustomPatch-v1.0.patch
```

On Windows, use `BUILD-WINDOWS.bat` from an x64 Native Tools Command Prompt for Visual Studio 2022 with Rust installed.

This is a source patch, not a standalone game or executable. The patch version is independent of the upstream game version.

## Credits

Original project: [OpenMetalCrush](https://github.com/juanputrerasm/OpenMetalCrush). All credit for the original project goes to its developers and contributors.
