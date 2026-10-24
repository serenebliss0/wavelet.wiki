# Architecture

**Source snapshot:** `serenebliss0/wavelet` main at `7664c8a462d792289d82c4704779273df52f274e` (24 October 2026). The local checkout available during this audit is an older Mini release tag, so these pages follow the published repository where the two differ. The Flutter app repository is audited separately and currently trails some firmware protocol additions.

## Repository shape

The firmware uses Arduino/PlatformIO. `src/main.cpp` selects a model at compile time. `platformio.ini` defines `mini`, `regular`, and `max` environments.

| Area | Purpose | Current maturity |
| --- | --- | --- |
| `src/mini/` | Mini display, touch, setup, BLE, audio, networking, storage, battery, LEDs | Active target |
| `src/mini/wavelet-mini-screens/` | EEZ Studio project, generated LVGL UI, gesture and clock glue | Active Mini UI |
| `src/spotify_controller/` | Spotify API and album-art integration | Mini-specific; needs Wi-Fi and credentials |
| `src/regular/` | Regular setup assistant, BLE, audio, buttons, speaker/core, preferences | Migration underway; smaller feature set |
| `src/web/`, `src/wifi/` | Older web server and Wi-Fi path referenced by Max | Legacy/scaffold |
| `wavelet_app/` | Flutter companion app submodule | Pairing/auth UI; BLE command coverage lags firmware |

## Model selection and lifecycle

`WAVELET_MINI`, `WAVELET_REGULAR`, and `WAVELET_MAX` choose startup and loop paths. Mini initializes display, status LED, preferences, onboarding, and its feature modules; its loop services LVGL, LED state, BLE setup/commands, and Spotify. Regular uses `regular-setup-assistant.*` for GPIO, I²S, A2DP startup, onboarding, and BLE command processing. Max still calls older metadata, A2DP, Wi-Fi, and web-server paths and has no complete `src/max/` module.

The Regular environment explicitly selects `src/regular/**`. The remaining top-level integration files are described in [[Legacy-Modules]]. Max feature flags do not prove the flagged features work.

## Mini startup

1. Open the shared `wavelet` Preferences namespace.
2. Initialize TFT/LVGL/touch and generated EEZ screens.
3. Start the NeoPixel and read `setup_done`.
4. Show BLE/QR onboarding on first boot, otherwise load the clock screen.
5. Mount SD, initialize onboard audio, request the boot sound, connect saved Wi-Fi, and initialize Spotify when setup and Wi-Fi permit.
6. Run LVGL, UI tick, status LED, BLE processing, and Spotify polling from `loop()`.

## UI generation boundary

The editable UI is `src/mini/wavelet-mini-screens/wavelet-mini-screens.eez-project`. Generated C/C++ is under `src/ui/`. Gesture routing and clock updates are in `gesture_navigation.cpp`; volume behavior is in `mini/audio/volume_control.cpp`. Keep hand-written behavior in maintained modules instead of patching generated screen output, which EEZ Studio can replace.

## Memory configuration

Mini uses 16 MB flash and OPI PSRAM, with a dedicated partition table and project-local LVGL configuration. LVGL allocation is directed to PSRAM to preserve internal RAM for Wi-Fi/TLS and other constrained allocations. PSRAM does not substitute for all internal/DMA buffers.

## App boundary

The app handles sign-in, device records, pairing UI, QR/camera, and BLE client operations. The device handles local playback/control and BLE GATT. The app's current BLE client implements the base onboarding service but does not yet expose all newer control commands or the Spotify-token characteristic. See [[BLE-Protocol]] and [[Companion-App]].



