# OpenMetalCrush Custom Patch 3.13 R8

## Wheelies on keyboard and gamepad

This public playtest runs with **OpenMetalCrush 0.8.2**. You can keep your current EXE. No mod loader, NOS or supercharger required.

1. Download **[OpenMetalCrush-3.13-R8-Windows-x64.zip](https://github.com/och-dx/OpenMetalCrush-CustomPatch/releases/download/v3.13/OpenMetalCrush-3.13-R8-Windows-x64.zip)**. Extract it into your existing game folder and launch **openmetalcrush3.13r8.exe**.
2. Go to **Options → Crazy Shit**, enable **Wheelie control** and choose **Keyboard** or **Gamepad** under **Wheelie input**. Start with **32°** and save before starting a race.
3. Try a flat stretch in an offline MTM2 or CP4 race.

### Keyboard

**Tap ↑, release, then press ↑ again and hold.** Keep holding to ride on two wheels. Let go to lower the nose. A single press drives normally. Aim for a short tap and a short gap, each within 0.3 seconds. W or your remapped Accelerate key works too.

### Gamepad

Hold RT and pull the left stick back to lift. Ease it toward center to lower the nose. Push forward for a quicker landing. LT or the handbrake cancels the assist.

In the air, push up to dip the nose, pull back to raise it, or move left or right to roll. Diagonals combine both. R8 includes smoother air control and uses the maximum wheelie angle to limit how far the stick can tilt the truck. Impacts can still tip it farther.

### Feedback

How easy is it to start and hold a wheelie? Let us know your truck, track, angle and input device. Thanks to the Discord player who suggested the double tap!

No retail game data is included. For developers, use the **3.13-R8-source.zip** asset or the cumulative **v3.13.patch**. GitHub's automatic source archives contain the patch repository.

## Build from source

Download [Custom Patch 3.13](OpenMetalCrush-0.8.2-CustomPatch-v3.13.patch) and apply it to the **exact** [upstream 0.8.2 revision 7a99229c71a7973dcf48c5ccb7a1e88095c9c35a](https://github.com/juanputrerasm/OpenMetalCrush/commit/7a99229c71a7973dcf48c5ccb7a1e88095c9c35a):

```cmd
git checkout 7a99229c71a7973dcf48c5ccb7a1e88095c9c35a
git apply --check OpenMetalCrush-0.8.2-CustomPatch-v3.13.patch
git apply OpenMetalCrush-0.8.2-CustomPatch-v3.13.patch
BUILD-WINDOWS.bat
```

Rust 1.95 or later and Visual Studio 2022 x64 native build tools are required for the Windows build script. The patch is cumulative. Do not stack it on v2.81 or other releases. Prior patches remain available for older upstream revisions.

## Credits

All credit for the original project goes to [Juan and the OpenMetalCrush contributors](https://github.com/juanputrerasm/OpenMetalCrush). The Custom Patch version is separate from the original engine version.
