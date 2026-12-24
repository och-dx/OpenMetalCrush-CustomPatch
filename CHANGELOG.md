# Changelog

## v3.12 Wheelie Test for OpenMetalCrush 0.8.2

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


## v3.30 - for OpenMetalCrush v0.8.2

### Wheelies are here

Turn on **Options → Crazy Shit → Wheelie control** before starting a race. From a stop, floor it in first gear. Ease off to bring the front wheels down. Works with automatic or manual shifting, even without NOS or the supercharger.

The six switches apply to your truck in offline MTM2 and CP4 races. EVO vehicles are excluded. Only NOS starts enabled.

- **NOS** — Hold **E** while accelerating in a forward gear. Release it or brake to cut boost. You can rebind it under Driving.
- **Supercharger** — Adds power as revs build. The blower whine climbs with RPM and drops when you shift.
- **Five-speed transmission** — Keeps the original first three gears and adds fourth and fifth for higher speeds.
- **Wheelie control** — Sends more torque to the rear wheels on a hard launch.
- **Rolling coal** — Black exhaust smoke under heavy throttle.
- **Exhaust flames** — Flames during NOS and short bursts on gear changes. Exhaust position can vary on custom trucks.

### Advanced hill camera

Select **Options → Advanced → Cameras → Hill Following → Advanced**. The chase camera looks ahead and tilts as you approach a hill or crest. It checks bridge decks to keep the view on the road when the ground drops away underneath. Off, Classic and Advanced share one selector. Classic remains the default.

### Also included

This release moves the patch to JP's OpenMetalCrush 0.8.2 and keeps the optional MTM handbrake and drivetrain settings under **Options → Game**.

### Install on Windows

Extract the Windows x64 ZIP into a working OpenMetalCrush 0.8.2 installation and launch `openmetalcrush3.30.exe`. You can keep your original EXE alongside it. Both sound effects are embedded. No game data is included.

Thanks to JP and everyone on Discord who suggested features and tested the patch!


## v3.20 - for OpenMetalCrush v0.8.1

- Added headlights-on backlighting for the seven auxiliary gauges in the updated default 3D cockpit.
- Fixed flickering around switches, windows, wires and instruments, and subtle cockpit vibration while driving.
- Corrected overly glossy PBR materials on the steering wheel, headliner and protective padding. External material packs can still override them.
- Supports both stock and updated default 3D cockpit PODs without modifying them. All public 3.10 features are retained; the personal POD-folder filter and retail game data are not included.

Based on the in-game-tested R26 cockpit fixes; submitted upstream in [PR #30](https://github.com/juanputrerasm/OpenMetalCrush/pull/30).

## v3.10 - for OpenMetalCrush v0.8.1

- Fixed settings loading when both legacy and current RT AO keys are present. Regular AO and RT AO are saved independently; RT AO takes priority when ray tracing is active.
- Individually assign analog right-stick camera directions, with separate distance and field-of-view zoom (Shift + mouse wheel or Shift + plus/minus).
- Multiple bindings per action; conflicting inputs are automatically moved to the new action.
- Zoom feedback on single presses and holds; Recenter Camera resets both zoom types. Momentary Look Back restores the prior orbit.
- Correct Ctrl input handling, and a smaller optimized Windows executable.
- Retains all public 3.00 physics, lighting, vehicle fixes and resizable Options features. No personal POD-folder filter or retail game data.

The combined AO and controller fixes were tested by Juan and submitted upstream in [PR #29](https://github.com/juanputrerasm/OpenMetalCrush/pull/29). This release is cumulative from public 3.00.

## v3.00 - for OpenMetalCrush v0.8.1

- Rebased the public custom patch onto the exact upstream 0.8.1 release.
- Added configurable lighting presets and independently tunable individual headlights and roof lamps, optional roof-lamp combining, beacon intensity, improved illumination and cockpit roof-light shielding.
- Fixed MTM1 reverse lights, beacon illumination and the Freepack roof bank; added independent auxiliary light cycling.
- Restored optional MTM drivetrain and handbrake controls; fixed Look Back orbit, Ctrl input and G cockpit/gauge cycling.
- Vertically resizable, shared Options window with persistent height and aligned lighting sliders.

Based on contributor-approved R14 gameplay; the public build removes the personal POD-folder filter. 807 logic and 76 UI tests passed, plus fourteen focused lighting checks and eleven shader validations on the shared renderer. Windows x64 cross-built and archive checked. No retail game data included.

## v2.81 R12 - for OpenMetalCrush v0.7.5 b10

Cumulative update based on public 2.7. New in this release:

- Individual switches and descriptions for the seven optional MTM drivetrain/wheelspin enhancements; the master switch remembers the selections. Handbrake is independent. Throttle-release and manual direction-shift fixes remain active.
- All Options tabs now share an adaptive dialog size.
- Separate momentary Look Back settings for cockpit and external cameras, with descriptions in keyboard and gamepad controls. Shift reserves the legacy zoom controls only in Z-mode.
- V-sync frame pacing follows the current monitor refresh rate, with actual FPS reporting and the manual limit still respected.
- Monster Patrol emergency beacon illumination, while retaining the previous ordinary roof-lamp behavior.
- Red and blue headlights use a 60% colored / 40% white linear-RGB filter for beams, surface lighting and replays.
- Headlights and rear running/brake lights for lightless MTM1 trucks, with approximate body-fitted positions. Existing lamp records are preserved.
- Fixed track-loading freezes caused by zero-frame WAV samples (backport of [CH-MM5's PR #24](https://github.com/juanputrerasm/OpenMetalCrush/pull/24)).

This edition retains the public 2.7 POD discovery behavior, without the personal-only scan changes. No original game data is included. The cumulative source patch was verified against the exact upstream base; a native Windows x64 executable was supplied and its archive integrity, architecture and public-edition markers were checked. Full in-game validation was not independently performed.


## v2.7 - for OpenMetalCrush v0.7.5 b10

Based on public Custom Patch 2.6 and tested revision 8.

- Reorganized keyboard and gamepad control groups and added a Mouse menu.
- Independent camera rotation toggles for mouse and gamepad right stick.
- Remappable zoom in/out, optional reversible mouse wheel zoom, per-camera zoom, and zoom reset on recenter.
- Clear camera system labels and direct number-key shortcuts for the selected short cycle.
- Fixed incorrect camera-system captions when switching views.
- Added read-only System, Replay, Free Camera, and GOLD / Z-mode shortcuts; kept the reserved VR binding.
- Larger Keys window with scroll fallback and bold category headings.

Previous physics, graphics, and POD handling are unchanged.

## v2.6 — for OpenMetalCrush v0.7.5 b10

Cumulative release based on v2.0 and the tested internal v2.6 RT bugfix build. Includes v1.0 and v2.0 changes.

- Added optional Ray-Traced Vehicle Lights (off by default), using deterministic visibility rays. Improved vehicle-light occlusion for supported opaque and alpha-tested geometry and corrected shader declarations when sun RT is disabled.
- Corrected two RT texture-layer index masks (8 bits rather than 16) to exclude material flags.
- Reduced projected rear running, brake and reverse light intensity by 30%, preserving lens and headlight brightness.
- Added subtle glow around the active 3D cockpit shifter marking.
- Added a POD source-folder filter for tracks and trucks, with the selected folder remembered and related selection screens filtered.
- Retained the stable v2.0 sun RT, AO, GI and reflection algorithms; no experimental sampling, extra ray counts or denoising from 2.1–2.3.

Some scenery (notably vegetation and thin objects) may still not cast vehicle-light shadows. The cumulative patch was applied to a clean copy of the exact upstream base and all 672 resulting files matched the tested v2.6 archive byte for byte.

## v2.0 — for OpenMetalCrush v0.7.5 b10

Cumulative release based on the tested internal build 14.14-clean. Includes all v1.0 changes.

### Cameras and controls

- Independent Camera Up/Down/Left/Right, View Forward/Backward and Recenter actions.
- Position-based cockpit look with automatic recentering; exterior orbit retains its angle until recentered.
- Hold View Backward to look behind in the cockpit; release to look forward.
- Independent rear-view mirror toggle, keyboard and gamepad binding improvements.

### Lighting and instruments

- Improved headlight and rear-light rendering, including brake and reverse lights.
- Illuminated 3D cockpit gauges and needles with the headlights on.
- Redesigned exterior gear strip with scalable spacing, a clearer font and active-gear underline.
- Consistent gear colours: reverse red, neutral green, Park and forward gears white.
- Stock 3D cockpit selector recolours the original printed symbol and circle; removes the blurred lamp overlay and leaves inactive markings unchanged.
- Updated legacy 2D selector colours.

### Rendering, physics and maintenance

- Visibility and occlusion-processing improvements, including parallel visibility classification.
- Independent optional MTM handbrake and physics enhancements; low-speed traction and manual reverse drivetrain fixes.
- Retains v1.0 Free Roam, fullscreen, POD path and Windows build improvements.
- Removed obsolete gear-lamp mask code; Unix-only libc dependency.

## v1.0 — for OpenMetalCrush v0.7.5

Initial public release.

- Added optional MTM handbrake and physics enhancements with separate settings.
- Improved drivetrain direction changes, keyboard throttle behavior, low-speed torque and wheelspin.
- Added right-stick camera rotation and recentering.
- Improved keyboard binding conflict handling and POD path display.
- Added fullscreen/windowed toggle.
- Fixed Free Roam session termination and removed race statistics from Free Roam.
- Added Windows build script and restored executable icon.
