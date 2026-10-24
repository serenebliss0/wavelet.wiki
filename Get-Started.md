# Get Started

## What you need

- Git and PlatformIO Core (or VS Code with the PlatformIO IDE extension)
- The repository and its initialized `wavelet_app` submodule if you also want to work on the Flutter app
- A USB data cable and the correct USB serial driver for your ESP32 board
- The firmware secrets/configuration required by the Mini Spotify integration, kept local and never committed

Use a terminal opened at the firmware repository root. PlatformIO environments select model-specific compiler flags and dependencies.

## Build

```sh
pio run -e mini
pio run -e regular
pio run -e max
```

These are the configured environment names, not a promise that all three currently compile. Mini has the most complete dedicated source selection. Regular and Max should be treated as legacy/scaffold targets until their builds and hardware paths are maintained again.

## Flash and view logs

```sh
pio run -e mini -t upload --upload-port COM4
pio device monitor --port COM4 --baud 115200
```

Replace `COM4` with the port shown by your system. You can also run upload and monitor via the PlatformIO toolbar. Mini logs use 115200 baud. If the port is busy, close other serial monitors first.

## Mini flash configuration

The Mini environment selects an ESP32-S3 DevKit C-1 profile, 16 MB flash, OPI PSRAM, QIO/OPI memory settings, and `partitions/mini.csv`. Keep the board flash header and partition table consistent. The project-local LVGL configuration routes LVGL allocations to PSRAM to preserve scarce internal RAM needed by Wi-Fi/TLS; the display draw buffer remains suitable for the display transfer path.

## Build outputs

PlatformIO writes environment outputs under `.pio/build/<environment>/`. The Mini firmware image is `.pio/build/mini/firmware.bin`. Do not flash an image from a different environment onto a board.

## Companion app

The app is a separate Flutter project in the `wavelet_app` Git submodule. Initialize it with:

```sh
git submodule update --init --recursive
cd wavelet_app
flutter pub get
flutter run
```

Firebase platform configuration is present for Android in the audited source. Other targets may need their own Firebase options and platform permissions.

## Release workflow caveat

The checked-in build workflow currently listens for generic `v*` tags and packages the Mini image. The repository’s model-specific release scheme (for example `mini-v…`) may not trigger that workflow. Verify `.github/workflows/` before relying on automated release packaging.
