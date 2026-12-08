# Hook Inventory — Players HUD Slider

## Plugin metadata

| Field | Value |
|---|---|
| Plugin name | Players HUD Slider |
| Plugin ID | players-hud-slider |
| Release version | 1.1.20 |
| Inventory updated | 2026-12-08 |
| Source revision | Release runtime/config SHA-256 b26a568a16cee32cf00269defa1125adcf50204d567416a2ac4eb42d34876306 |
| D2R build(s) audited | D2R 3.3.93847 reference layout per README; not revalidated in-game for this inventory |
| D2RLoader SDK / Plugin ABI | SDK 0.4.0, ABI 5 |
| Audit status | Partial |

## Scope and method

Inspected src/plugin.cpp, src/native_api.hpp, src/player_hud_slider.cpp, src/plugin.rc, README.md, CMakeLists.txt, and the vendored SDK ABI headers. The plugin patches one native byte sequence and subclasses its own timer-window procedure. It does not install a native inline detour.

## Hook sites

| Site ID | Type | Target | Address / identifier | Operation | Guard / validation | Source reference | Notes |
|---|---|---|---|---|---|---|---|
| H-01 | byte patch | Artificial player-count limit | RVA 0x425A69 | PatchBytes replaces the original three-byte limit with the configured extended limit | SDK PatchBytes checks the expected original bytes before writing | src/plugin.cpp — D2RLoaderLoadPlugin; src/native_api.hpp — ArtificialPlayerCountLimitOriginal | Applied only when the configured maximum exceeds 8. |
| H-02 | Win32 input-message | Plugin-owned timer window procedure | Dynamic: timerWindow_ | SetWindowLongPtrW replaces GWLP_WNDPROC with the slider timer procedure | The plugin creates and owns timerWindow_; the previous procedure is saved and restored on shutdown | src/player_hud_slider.cpp — Start / Stop | Private window subclass, not a D2R main-window hook. |

## Known collision overlaps

| Other plugin | Shared target | Relationship | Evidence / notes |
|---|---|---|---|
| RuffDood PlayerX Scaling Tweaks | ArtificialPlayerCountLimitRva, RVA 0x425A69 | Same patch site | The workspace aggregate lists this plugin patching the same player-count limit. Compare expected bytes before enabling both. |

## Audit notes

Version 1.1.18 upgrades to PluginSDK 0.4.0 / ABI 5 and has no hook-site changes from v1.1.17. The README notes that v1.1.17 removed the separate exact-byte startup signature check. The patch still uses the SDK expected-byte PatchBytes contract. Source-only review; no in-game validation was performed for this inventory.

2026-11-27 release packaging/documentation review: no hook-site changes; the published DLL is unchanged.

2026-12-06 optimization refresh: Runs the fast drag timer only while the slider is open and stops it on every close path. The interception-site table and native byte-contract sources were compared with the baseline and are unchanged. SDK 0.4.0 / ABI 5 retained by user decision. Live testing is pending.

ABI 5 migration (2026-12-06): source-owned hook sites and expected-byte witnesses are retained from this plugin's own baseline. Rebuilt for D2RLoader 1.4.0-beta. Existing audit limitations remain; in-game verification is pending.


Release preparation 2026-12-08: verified against the authoritative repaired source. Native profiles, assembly adapters, interception addresses and expected byte contracts are unchanged. Only the normal-probability Release build is distributed.
