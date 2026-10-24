# Troubleshooting

## Build or upload fails

- Confirm the intended PlatformIO environment (`mini`, `regular`, or `max`) and use its matching image.
- Check the serial port, close other monitors, and use a data-capable USB cable.
- Mini relies on a 16 MB flash header, OPI PSRAM, and its custom partition table; check `platformio.ini` and `partitions/mini.csv` together.
- Regular/Max are not currently reliable supported targets merely because their environments exist. Capture the full compiler output and identify which source branch failed.

## Mini does not complete onboarding

Check that the device is advertising under `WVL-mini`, the app has Bluetooth permissions, the app discovers the Wavelet service UUID, credentials are written before `SET_WIFI`, and the status characteristic is subscribed. `SETUP_COMPLETE` is rejected until Wi-Fi is connected. The device restarts after successful completion.

## SD card errors

`sdmmc_init_ocr` / `Failed to initialize the card (0x107)` means SD_MMC did not initialize. Check the card, seating, wiring, pull-ups, and the configured 4-bit pin map. If the card is physically failed or absent, SD-backed logs, settings, local media, and album-art cache operations cannot work. This is separate from Wi-Fi/BLE and should not alone explain a missing network track response.

## Spotify/TLS failures

Spotify requires working Wi-Fi, valid credentials, correct system time for TLS, and enough internal heap for cryptographic operations. PSRAM does not replace every internal/DMA allocation. Repeated handshake failures or `esp-sha`/`esp-aes` allocation errors are useful evidence of TLS/internal-heap pressure; record internal free heap and largest free block before/after requests. Keep Wi-Fi connected between retryable Spotify API failures unless a real link failure is confirmed. Never paste refresh/access tokens into logs or issue reports.

An SD failure can prevent artwork caching but is not inherently a blocker for title metadata. If metadata does not update, inspect API status, Wi-Fi/DNS/TLS state, token validity, and polling loop separately.

## BLE control commands appear ignored

The checked-out firmware snapshot only handles `SET_WIFI` and `SETUP_COMPLETE` in the Mini BLE command callback. Commands from later development discussions may not be present in this revision. Confirm the flashed build’s source/commit and command handler before troubleshooting the phone UI.

## UI time or navigation is wrong

The clock is system time: NTP requires Wi-Fi; phone sync requires an implemented BLE command in the flashed firmware. Verify the time source and validity check. For screen behavior, inspect the EEZ project and hand-written UI event/navigation modules rather than editing generated UI output alone.

## Collect useful diagnostics

Capture the selected build environment, firmware commit/tag, board revision, full boot log, and the first relevant error with nearby heap/status lines. Redact Wi-Fi passwords, setup tokens, Firebase secrets, Spotify credentials, and private identifiers before sharing.
