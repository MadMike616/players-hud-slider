# Players HUD Slider

Current release: **1.1.20**. Windows x64; **D2RLoader 1.4.1-beta / Plugin ABI 5**. Built with PluginSDK 0.5.0, pinned to `8d6bf3633554800f0f870d9ae84fc1935ce223a3`. Existing native byte/layout validation remains enabled.

Players HUD Slider is a standalone D2RLoader plugin for changing the Offline
`/players` setting from the HUD. Click its diamond button to open the slider,
drag to a player count, then release to apply the value and close the slider.
The slider ranges from 1 to `maxPlayers` in `d2rloader/data/state.json`.

The plugin reports `MadMike` as its author in D2RLoader. The source artwork
and generated native `.sprite` resources are included. Lower-resolution
`.lowend.sprite` variants are embedded for D2R's low-end graphics mode, so no
sprite sidecar files are needed at runtime.

The CMake configure step regenerates the standard native sprites from the PNG
artwork. The lowend variants are included as source resources. Prebuilt
DLLs and checksums are available from [GitHub Releases](https://github.com/MadMike616/players-hud-slider/releases).
The maintained loader config template is in [`config`](config/).

## Install

Download `d2rl-players-hud-slider.dll` from GitHub Releases and copy it to your D2RLoader mod's plugin folder:

```text
mods/<mod>/d2rloader/plugins/d2rl-players-hud-slider.dll
```

On first launch, D2RLoader creates
`d2rloader/config/players-hud-slider.toml`. All HUD element positions and
sizes can be adjusted there. If `state.json` has no usable `maxPlayers`, the
plugin uses `state-max-fallback` from the TOML file.

Download the DLL and `SHA256SUMS.txt` from the same release to verify the binary. Keep your existing TOML when updating to preserve HUD positions and settings.

Do not enable this plugin alongside PlayerX Scaling Tweaks. Both plugins use
the same native Offline Difficulty setting; a shared owner mutex prevents
them from competing.

## Build

Build on Windows x64 with CMake 3.29+, Visual Studio 2022 or later, the Windows
SDK, and PowerShell. The first CMake configure downloads toml++ v3.4.0. The
D2RLoader PluginSDK 0.5.0 headers and CMake helpers are included under
`third_party/PluginSDK`, with the upstream license and provenance.

```powershell
cmake -S . -B build -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build --target players_hud_slider
```

Run those commands from an x64 Visual Studio Developer Command Prompt. The
Release DLL is `build/d2rl-players-hud-slider.dll`.

## Compatibility

The plugin targets D2RLoader Plugin ABI 5 and requires a loader with ABI 5
support. It uses native addresses from the D2R 3.3.93847 reference layout.
Version 1.1.17 removed the exact-byte startup signature check. Version 1.1.18
adds lowend sprite resources while keeping the existing fixed addresses, so
other game layouts are not automatically supported.

The DLL SHA-256 is recorded in `SHA256SUMS.txt` on its matching GitHub Release.

## Assets

`assets/artwork/` contains the custom PNG source sprites. The approved button
state sheet is ordered normal, hover, pressed, disabled. The build script
aligns those states and generates `assets/native/*.sprite`, which are also
included in the repository.

YupGoolg discovered D2R's low-end sprite lookup behavior and provided the
lowend sprite solution used by this plugin.

See [third-party notices](THIRD_PARTY_NOTICES.md) for SDK and dependency
licenses.

Release downloads contain the DLL and its checksum. The default TOML is created automatically; keep an existing TOML to preserve settings.


## Testing update 1.1.19

Runs the fast drag timer only while the slider is open and stops it on every close path. Built with the documented SDK 0.5.0 / Plugin ABI 5 interface. Native hook targets and expected-byte witnesses are unchanged. In-game verification is pending.

## Optional redistribution credit

If you redistribute this plugin or a modified version, credit to **MadMike** in your README or release description is appreciated. This credit is optional under the MIT License and is not an additional license condition. MIT's copyright and license notice requirements still apply.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.
