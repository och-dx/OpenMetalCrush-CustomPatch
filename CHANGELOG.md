# Changelog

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
