# Wavelet Regular

## Overview

Regular is the ESP32-WROOM portable speaker path and is being migrated into a model-specific module. In the published firmware, its implementation lives under `src/regular/`, and `[env:regular]` selects `src/regular/**` plus `main.cpp`.

Regular is intentionally a smaller target than Mini: Bluetooth Classic/A2DP playback, physical controls, and a BLE companion-control service. It does not inherit Mini’s display, Spotify, Wi-Fi provisioning, or touch navigation.

## Modules

- `regular-setup-assistant.*` — initializes GPIO/I²S/A2DP, loads setup state, starts first-boot BLE pairing, and starts BLE after setup.
- `regular/audio/AudioManager.*` and `Sounds.h` — A2DP/I²S-related audio and local sound feedback.
- `regular/input/Buttons.*` — physical button handling for playback/navigation and power-related actions.
- `regular/ble/BLEManager.*` — BLE service, device name/status, playback/volume commands, status response, and confirmed factory reset.
- `regular/core/Speaker.*` — speaker mode/control abstractions.
- `regular/storage/PreferencesManager.*` — legacy remembered-volume persistence.

The exact active path is determined by `regular-setup-assistant.cpp` and `main.cpp`; source files can exist without being called. Check the current pin map in `src/Config.h` before wiring.

## BLE controls

Regular advertises with the shared service UUID and model-specific device name. Its current handler supports `PLAY_PAUSE`, `SET_VOLUME:<0..100>`, `GET_STATUS`, and confirmed factory reset. It reports capabilities for basic playback and volume. It does not expose the Mini Wi-Fi/Spotify command set. Full UUIDs and command details are in [[BLE-Protocol]].

## Limitations

README describes the Regular rewrite as in progress, and the app’s Regular onboarding flow is not yet a complete match for the device command interface. Build and test this environment on the target hardware before treating the migration as complete.
