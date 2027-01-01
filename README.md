# RyeBlox

**FPS Unlocker + Visual Graphics Optimization for Roblox Android**  
Package: `com.roblox.client` · Developer: **ryetechnologia**

RyeBlox is a flashable Android root module with a lightweight WebUI. It focuses on Roblox-side settings and display compatibility rather than broad system “boost” tweaks.

## Latest release: v4.5.2
- Android 10–17 target, ARM64.
- Magisk, KernelSU, KernelSU-Next and APatch (compatibility is not device-certified).
- FPS/display checks, graphics options, diagnostics, repair and conflict detection.
- Roblox Special Flags are OFF by default and are not claimed to work unless verified.

**Download:** See the [Releases](../../releases) page for the flashable ZIP and release notes.

## Verification status
The v4.5.2 package passed ZIP integrity inspection, all 10 entries in `manifest.sha256` matched, and seven shell scripts passed `bash -n` and `sh -n` syntax checks. It has **not** been tested on a physical device or across Magisk / KernelSU / APatch. Do not interpret syntax checks as proof of runtime compatibility or FPS gains.

## Important limitations
- Roblox may ignore flags written by the module; a successful write is not proof of in-game effect.
- FPS measurement and refresh detection depend on Android diagnostic interfaces exposed by the ROM.
- Resolution Optimizer changes the system display, not Roblox alone.
- The module archive currently contains a nested `Ryefire-v3_2_0.zip`; it is retained unchanged pending maintainer review.

## Repository contents
- `RyeBlox-v4.5.2.zip` — flashable module package.
- `CHANGELOG.md` — version history.
- `RELEASE_NOTES_v4.5.2.md` — release-specific scope and validation.

## License
No license has been declared in this repository yet. Until a license is added by the maintainer, reuse and redistribution permissions are not granted by default.
