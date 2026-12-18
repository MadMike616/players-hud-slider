# Changelog

## 1.1.20

- Update the offline player-count HUD slider to Plugin ABI 5.
- Retain saved settings, native artwork and input behavior.

Windows x64; D2RLoader 1.4.1-beta, Plugin ABI 5. Preserve existing configuration and user data when updating.

## 1.1.18

- Adds lower-resolution sprite resources for the HUD button, slider track, marker, and tooltip. D2R can load these `.lowend.sprite` variants when low-end graphics resources are selected. YupGoolg discovered this lookup behavior and provided the lowend sprite solution used here.
- Keeps the v1.1.17 startup behavior and fixed native addresses.
- Upgrades the vendored v3 SDK / Plugin ABI 3 to SDK 0.5.0 / Plugin ABI 4.
- Publishes this DLL from the Release configuration.

### Compatibility

- D2RLoader Plugin ABI 4 required
- Addresses remain based on the D2R 3.3.93847 reference layout.
- Install the DLL in `mods/<mod>/d2rloader/plugins/`.

## 1.1.17

- Removes the exact-byte native signature check that previously blocked plugin startup.
- Keeps the existing native addresses and player-count patch location.
- Does not add automatic support for other D2R layouts.

### Compatibility

- D2RLoader ABI 4
- Addresses remain based on the D2R 3.3.93847 reference layout
- Install the DLL in `mods/<mod>/d2rloader/plugins/`.

## 1.1.16

- Sets the D2RLoader plugin author metadata to `MadMike`.
- No slider behavior changes.

### Compatibility

- D2RLoader ABI 4
- D2R 3.3.93847 reference layout
- Install the DLL in `mods/<mod>/d2rloader/plugins/`.

## 1.1.15

- Includes the HUD button with normal, hover, pressed, and disabled sprite states.
- Aligns the state sprites so the icon stays steady during hover and click transitions.
- Includes custom PNG artwork, generated native sprites, and the TOML config template.

### Compatibility

- D2RLoader ABI 4
- D2R 3.3.93847 reference layout
- Install the DLL in `mods/<mod>/d2rloader/plugins/`.
