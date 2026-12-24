# OpenMetalCrush 0.8.2 · Custom Patch 3.30

Unofficial patch for [OpenMetalCrush](https://github.com/juanputrerasm/OpenMetalCrush).

[Download the latest release](https://github.com/och-dx/OpenMetalCrush-CustomPatch/releases/latest) · [Changelog](CHANGELOG.md)

## Wheelies are here

Turn on **Options → Crazy Shit → Wheelie control** before starting a race. From a stop, floor it in first gear. Ease off to bring the front wheels down. Works with automatic or manual shifting, even without NOS or the supercharger.

The six switches apply to your truck in offline MTM2 and CP4 races. EVO vehicles are excluded. Only NOS starts enabled.

- **NOS** — Hold **E** while accelerating in a forward gear. Release it or brake to cut boost. You can rebind it under Driving.
- **Supercharger** — Adds power as revs build. The blower whine climbs with RPM and drops when you shift.
- **Five-speed transmission** — Keeps the original first three gears and adds fourth and fifth for higher speeds.
- **Wheelie control** — Sends more torque to the rear wheels on a hard launch.
- **Rolling coal** — Black exhaust smoke under heavy throttle.
- **Exhaust flames** — Flames during NOS and short bursts on gear changes. Exhaust position can vary on custom trucks.

## Advanced hill camera

Select **Options → Advanced → Cameras → Hill Following → Advanced**. The chase camera looks ahead and tilts as you approach a hill or crest. It checks bridge decks to keep the view on the road when the ground drops away underneath. Off, Classic and Advanced share one selector. Classic remains the default.

## Also included

This release moves the patch to JP's OpenMetalCrush 0.8.2 and keeps the optional MTM handbrake and drivetrain settings under **Options → Game**.

## Install on Windows

Extract the Windows x64 ZIP into a working OpenMetalCrush 0.8.2 installation and launch `openmetalcrush3.30.exe`. You can keep your original EXE alongside it. Both sound effects are embedded. No game data is included.

Thanks to JP and everyone on Discord who suggested features and tested the patch!

## Build from source

Download [Custom Patch 3.30](OpenMetalCrush-0.8.2-CustomPatch-v3.30.patch) and apply it to the **exact** [upstream 0.8.2 revision 7a99229c71a7973dcf48c5ccb7a1e88095c9c35a](https://github.com/juanputrerasm/OpenMetalCrush/commit/7a99229c71a7973dcf48c5ccb7a1e88095c9c35a):

```cmd
git checkout 7a99229c71a7973dcf48c5ccb7a1e88095c9c35a
git apply --check OpenMetalCrush-0.8.2-CustomPatch-v3.30.patch
git apply OpenMetalCrush-0.8.2-CustomPatch-v3.30.patch
BUILD-WINDOWS.bat
```

Rust 1.95 or later and Visual Studio 2022 x64 native build tools are required for the Windows build script. The patch is cumulative; do not stack it on v2.81 or other releases. Prior patches remain available for older upstream revisions.

## Credits

All credit for the original project goes to [Juan and the OpenMetalCrush contributors](https://github.com/juanputrerasm/OpenMetalCrush). The Custom Patch version is separate from the original engine version.
