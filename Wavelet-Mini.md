# Wavelet Mini

## Overview

Mini is the active ESP32-S3 target: a 320×240 touch display, LVGL/EEZ interface, BLE provisioning and controls, Wi-Fi, software clock, onboard audio, ADC battery estimate, NeoPixel status, and Spotify integration.

Firmware is concentrated in `src/mini/`; Spotify is in `src/spotify_controller/`. Build configuration is `[env:mini]` in `platformio.ini`.

## Hardware and memory

`src/mini/MiniConfig.h` is the source pin map for display/touch, SD_MMC, codec I²C/I²S, buttons, battery ADC, buzzer, power, and LED. The touch controller and ES8311 codec share I²C pins. Verify against the exact hardware revision before wiring.

The Mini environment selects ESP32-S3, 16 MB flash, OPI PSRAM, and `partitions/mini.csv`. A project-local LVGL config uses PSRAM for LVGL allocations to leave internal RAM available for network/TLS work. PSRAM does not replace DMA/internal memory required by some drivers.

## Display and gestures

The display uses TFT_eSPI and LVGL. EEZ Studio defines screens and visual assets; hand-written modules provide device behavior. The editable project is `src/mini/wavelet-mini-screens/wavelet-mini-screens.eez-project` and generated UI is under `src/ui/`.

`gesture_navigation.cpp` attaches LVGL gesture callbacks to Default Clock, Volume, Music, Quick Settings, and Always On Clock. It allows gestures to bubble from child controls and changes screens with 180 ms slide animations:

- Left/right swipes navigate Volume → Clock → Music and back; the ends stop rather than wrap.
- Swipe down opens Quick Settings from any screen and records where it came from.
- Swipe up closes Quick Settings to that remembered screen.
- Swipe up from Default Clock opens Always On Clock.

The module also updates clock labels from ESP system time. Keep these hand-written handlers outside generated EEZ output so regeneration does not erase them.

## Setup and BLE

An unprovisioned Mini advertises as `WVL-mini`, displays a setup QR payload, and receives Wi-Fi credentials over BLE. After Wi-Fi connects, `SETUP_COMPLETE` marks setup done and restarts into normal mode. Provisioning state and Wi-Fi credentials use NVS.

The BLE service also supports Mini controls for playback, onboard volume, theme, Spotify repeat/shuffle, phone time sync, status, confirmed factory reset, and Spotify refresh-token provisioning. The Flutter app has the shared base BLE client but does not yet expose every newer command/characteristic. See [[BLE-Protocol]].

## Audio, volume, and Spotify

`mini-audio-manager.*` initializes ES8311/I²S and plays local WAV feedback such as the boot chime. It is separate from Spotify network playback.

`volume_control.*` owns the user-facing volume percentage (default 67%), persists it in Preferences, binds the EEZ slider/label, and maps 0–100% into codec levels 70–80. This is onboard speaker volume, not Spotify remote-device volume.

`spotify_controller/` handles authentication, playback/control, current-track metadata, and album-art retrieval. It requires Wi-Fi and locally configured Spotify credentials. Album art uses SD cache paths; an SD failure can prevent artwork caching without necessarily preventing metadata requests. Never publish tokens or private config.

## Clock, storage, and battery

The clock is ESP system time, not a physical RTC chip. Wi-Fi can set it through NTP; the BLE `SYNC_TIME` command can set it from the phone. Timezone helpers support `Africa/Lagos` and UTC.

SD_MMC backs cache/media/config/log paths; mount failure disables those operations while other features may continue. Battery percentage is a rough ADC voltage estimate; live charge-state sensing is not wired in the current code.

See [[Mini-Subsystems]] for module-by-module behavior.
