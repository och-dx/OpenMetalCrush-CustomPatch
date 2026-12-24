# OpenMetalCrush Custom Patch 3.12 Wheelie Test

[Download the playtest](https://github.com/och-dx/OpenMetalCrush-CustomPatch/releases/tag/v3.12) · [Stable release](https://github.com/och-dx/OpenMetalCrush-CustomPatch/releases/latest)

## Try tap-and-hold wheelies

This is an optional playtest for OpenMetalCrush 0.8.2. It uses the public 3.30 code with new wheelie controls. The 3.12 number identifies this test branch. You can keep your current EXE.

1. Download **OpenMetalCrush-3.12-Windows-x64.zip** below. Extract it into your working game folder and run **openmetalcrush3.12.exe**.
2. Open **Options → Crazy Shit**, check **Wheelie control**, choose a mode and save before the race.
3. Try a flat stretch in an offline MTM2 or CP4 race. No NOS, supercharger or mod loader required.

**Automatic** keeps the original hard launch. Floor it in first gear to lift the front.

**Manual** lets you accelerate normally until you ask for a wheelie. From a stop or at low speed in first gear, tap the gas briefly (under 0.3 seconds), let go, then press again within half a second and hold. Keep holding through gear changes. Release the gas or brake to bring the truck down. The mode works with either transmission.

Start at **32°**. You can adjust the target from **15° to 60°**. The angle is a target, and steep settings can vary more with the truck and terrain. EVO vehicles and online races are excluded.

**Feedback wanted** — Did it trigger when you intended? Did the truck hold steady through shifts and land naturally? Please include your truck, track, angle, transmission and input device. Thanks to everyone testing and to the Discord player who suggested the double tap!

The source ZIP contains the full patched project. The standalone patch applies to the upstream revision listed in the README. No retail game data is included.

## Build from source

Download [Custom Patch 3.12](OpenMetalCrush-0.8.2-CustomPatch-v3.12.patch) and apply it to the **exact** [upstream 0.8.2 revision 7a99229c71a7973dcf48c5ccb7a1e88095c9c35a](https://github.com/juanputrerasm/OpenMetalCrush/commit/7a99229c71a7973dcf48c5ccb7a1e88095c9c35a):

```cmd
git checkout 7a99229c71a7973dcf48c5ccb7a1e88095c9c35a
git apply --check OpenMetalCrush-0.8.2-CustomPatch-v3.12.patch
git apply OpenMetalCrush-0.8.2-CustomPatch-v3.12.patch
BUILD-WINDOWS.bat
```

Rust 1.95 or later and Visual Studio 2022 x64 native build tools are required for the Windows build script. The patch is cumulative; do not stack it on v2.81 or other releases. Prior patches remain available for older upstream revisions.

## Credits

All credit for the original project goes to [Juan and the OpenMetalCrush contributors](https://github.com/juanputrerasm/OpenMetalCrush). The Custom Patch version is separate from the original engine version.
