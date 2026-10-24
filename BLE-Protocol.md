# BLE Protocol

## Shared identifiers

Mini and Regular use service UUID `4fafc201-1fb5-459e-8fcc-c5c9c331914b` and characteristic UUIDs in the `beb5483e-36e1-4688-b7f5-ea07361b26a` family. Both advertise as `WVL-<model>`.

| Characteristic | UUID suffix | Mini | Regular | Role |
| --- | --- | --- | --- | --- |
| Device info | `a8` | Read | Read | JSON model/color/version/capabilities (Mini includes protocolVersion) |
| Command | `a9` | Write | Write | UTF-8 command strings |
| Wi-Fi SSID | `aa` | Write | — | Mini provisioning |
| Wi-Fi password | `ab` | Write | — | Mini provisioning |
| Status | `ac` | Read, notify | Read, notify | Status text or JSON response |
| Device name | `ad` | Write | Write | Save user-facing name |
| Spotify refresh token | `ae` | Write | — | Mini token provisioning; saved to NVS |

## Setup commands

Mini setup sequence:

1. Connect to `WVL-mini`, discover the service, and subscribe to `ac` notifications.
2. Write the SSID to `aa` and password to `ab` as UTF-8.
3. Write `SET_WIFI` to `a9` and wait for `WIFI_CONNECTED` (or failure status).
4. Write `SETUP_COMPLETE` after Wi-Fi connects. Firmware saves setup completion and restarts.

Regular onboarding uses its model service and setup completion flow; it does not have Mini’s Wi-Fi credential characteristics.

## Mini commands

Commands are queued by the GATT callback and executed from the main-loop BLE processing function. The command callback emits the matching `OK:` or `ERROR:` status.

| Command | Effect |
| --- | --- |
| `PLAY_PAUSE` | Toggle current Spotify playback |
| `SET_VOLUME:<0..100>` | Set onboard speaker volume percentage; persisted through the shared volume control |
| `SET_THEME:DARK` / `SET_THEME:LIGHT` | Change the Mini UI theme |
| `SET_SHUFFLE:ON` / `SET_SHUFFLE:OFF` | Change Spotify shuffle |
| `SET_REPEAT:OFF` / `SET_REPEAT:TRACK` / `SET_REPEAT:CONTEXT` | Set Spotify repeat mode |
| `SYNC_TIME:<unix-seconds>` | Set system clock from phone time; firmware rejects epochs below its validity threshold |
| `GET_STATUS` | Return JSON with model, Wi-Fi state, RSSI, battery estimate, and playback state |
| `FACTORY_RESET` | Refuse reset until explicit confirmation |
| `FACTORY_RESET:CONFIRM` | Clear the Wavelet Preferences namespace and restart |

The onboard volume percentage is not Spotify’s remote device-volume setting. Its user-facing 0–100 range maps to codec levels 70–80. The default is 67% in the current volume module.

Mini has an additional writable characteristic ending in `ae`. It accepts a non-empty refresh token shorter than 300 bytes, saves it as `spotify_refresh`, and reports that reboot is required. The current Flutter BLE manager does not discover or write this characteristic.

## Regular commands

Mini factory reset clears its NVS Preferences namespace (including the Wi-Fi/setup/token/volume keys stored there) and restarts; SD contents are not formatted by that handler.

Regular currently handles `PLAY_PAUSE`, `SET_VOLUME:<0..100>`, `GET_STATUS`, `FACTORY_RESET`, and `FACTORY_RESET:CONFIRM`. Volume maps to the A2DP sink’s 0–127 range. Its reported capabilities are `play_pause` and `volume`. Unsupported commands return an unsupported/unknown status.

## Compatibility status

The app’s `lib/util/function/ble_manager.dart` defines and discovers the shared base UUIDs and can write generic commands, but it has no named convenience methods for the newer command set and does not know characteristic `ae`. Thus nRF Connect can exercise firmware commands that the companion app does not yet surface. The app is a BLE client library/UI, not a complete mirror of firmware capabilities.

## Security notes

BLE onboarding transports Wi-Fi credentials, and Mini accepts a Spotify refresh token over a writable GATT characteristic. The inspected code does not establish application-layer encryption or authenticated command authorization. Keep the device paired/controlled in a trusted setting; never put real credentials, tokens, setup payloads, or unredacted logs in documentation or screenshots.


