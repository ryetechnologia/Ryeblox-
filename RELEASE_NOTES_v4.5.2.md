# RyeBlox v4.5.2

**Release date:** 2027-01-01  
**Version code:** 452  
**Package:** `RyeBlox-v4.5.2.zip`

## Highlights
- WebUI text shortened and standardized.
- Flat surfaces and navigation layout refined to prevent content overlap.
- Existing accent styling retained.

## Compatibility
- Target: Android 10–17, ARM64.
- Intended root managers: Magisk, KernelSU, KernelSU-Next and APatch.
- Actual device/root-manager compatibility has not been certified.

## Known limitations
- No physical-device or root-manager installation test has been performed for this release.
- Roblox may ignore flag files; writing a flag does not prove that Roblox applies it.
- FPS measurement and refresh detection depend on ROM-exposed diagnostic data.
- Resolution Optimizer is system-wide.
- The module ZIP contains a nested `Ryefire-v3_2_0.zip`, retained unchanged pending maintainer review.

## Checks performed
- ZIP integrity: passed.
- `manifest.sha256`: 10/10 entries matched.
- Shell syntax: 7 scripts passed both `bash -n` and `sh -n`.
- Runtime, install/upgrade, disable, uninstall and rollback tests on physical devices: not performed.

## Installation / rollback
Flash through a compatible root manager only after ensuring you have a recovery path and a backup. To roll back, uninstall v4.5.2 using the root manager and flash a previously verified version. Do not assume settings restoration until confirmed on your device.
