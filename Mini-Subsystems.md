# Mini Subsystems

This page follows the Mini modules in the published firmware. The editable EEZ project supplies the screen design; hand-written modules supply device behavior.

## Setup assistant and display

`mini-setup-assistant.*` coordinates TFT_eSPI, LVGL, touch input, boot splash, onboarding, and feature startup. `display/touch.*` reads the touch controller and provides pointer input to LVGL. The EEZ project is under `wavelet-mini-screens/`; generated screen C/C++ is in `src/ui/`. Keep custom behavior in separate modules because regenerated output can overwrite edits.

## Gestures and clock

`wavelet-mini-screens/src/ui/gesture_navigation.*` registers LVGL gesture handlers on the clock, volume, media, Quick Settings, and Always On Clock screens. It enables gesture bubbling through child widgets, then loads destinations with short (180 ms) slide transitions.

- The horizontal pane order is Volume → Default Clock → Music, with reverse navigation back through the panes. Edges do not wrap.
- Swipe down opens Quick Settings from any screen and remembers the screen to return to.
- Swipe up closes Quick Settings to its remembered screen.
- Swipe up from Default Clock opens Always On Clock.

The same module updates clock labels from the ESP system time. `rtc_manager.*` provides timezone handling and validity helpers; the clock is software time rather than a dedicated RTC chip. NTP can set it through Wi-Fi, and BLE phone-time sync can set the Unix timestamp.

## Audio and volume

`audio/mini-audio-manager.*` initializes the ES8311 codec/I²S output and plays local WAV sounds such as the boot chime. `audio/drivers/Es8311Wire.*` performs low-level codec register operations over I²C. This is not the Spotify network audio client.

`audio/volume_control.*` owns a single user-facing volume percentage (default 67%), persists it in Preferences, binds it to the EEZ slider/label, and applies it to the codec. The percentage maps to codec levels 70–80. It is not Spotify remote-device volume.

## BLE and setup

`mini-ble/BLEManager.*` implements Mini GATT setup and control. It advertises as `WVL-mini`, accepts Wi-Fi credentials during provisioning, exposes status notifications, and queues controls for processing from the main loop. The complete service/command list is in [[BLE-Protocol]]. Mini also has a writable Spotify refresh-token characteristic that the current companion app does not yet expose.

## Network and clock source

`network/WiFiManager.*` reads saved credentials, joins Wi-Fi, and triggers NTP synchronization. Wi-Fi may be absent, so Mini can also receive time from the phone over BLE. TLS-backed Spotify requests need a valid clock.

`rtc_manager/rtc_manager.*` wraps the ESP system clock (`time()`/`settimeofday`), formats local time/date, and validates timestamps. It translates `Africa/Lagos` and UTC into POSIX timezone strings.

## Spotify

`src/spotify_controller/` handles Spotify authentication, playback/control requests, current-track metadata, and album-art retrieval. It needs Wi-Fi and locally configured credentials. Album art is cached under SD paths; SD failure can break artwork caching without necessarily preventing metadata requests. Tokens and client secrets must never be written into wiki examples or logs.

## Storage and settings

`storage/sd_manager.*` mounts SD_MMC and provides filesystem helpers for configuration, cache, media, logs, plugins, and update paths. Without a mounted card those file operations fail; other device features may continue.

`storage/settings.*` serializes settings such as volume, display preferences, timezone, shuffle, and repeat to JSON on the card. Wi-Fi/setup/token preferences live separately in NVS, so the two stores have different failure modes and persistence behavior.

`storage/logger.*` centralizes diagnostics. Serial output remains available when SD logging cannot mount.

## Battery and LED

`battery/` averages ADC readings and maps an estimated 2.5–4.2 V range to a percentage. It is a rough voltage gauge; charging/full detection is not currently connected to a live charge-pin measurement.

`neopixel/NeoPixel.*` maps states such as boot, ready, pairing, charging, low battery, and error to the status LED. It is separate from the display UI.

## QR setup token

`qr/qr_setup.*` creates/persists an onboarding token and formats a `wavelet://setup?...` payload for the Mini UI. Treat this as a local provisioning handoff, not account authentication. Debug output may reveal setup payload data, so redact logs before sharing.
