# Wavelet Wiki

Wavelet is a family of ESP32 speaker projects. The firmware and companion app are evolving at different speeds, so these pages distinguish **implemented**, **partial/legacy**, and **planned/scaffolded** behavior. They describe the repository source audited on 24 October 2026; check the source and release notes before relying on a detail for a newer build.

## Start here

- [[Get-Started]] — build and flash firmware
- [[Architecture]] — repository layout and model boundaries
- [[Wavelet-Mini]] — Mini hardware and feature overview
- [[Wavelet-Regular]] — Regular status and legacy modules
- [[Wavelet-Max]] — Max status and scaffold
- [[Mini-Subsystems]] — Mini display, audio, storage, networking, clock, and Spotify
- [[Legacy-Modules]] — older shared firmware modules and where they still fit
- [[BLE-Protocol]] — current Mini BLE service and app compatibility
- [[Companion-App]] — Flutter app structure and setup flows
- [[Troubleshooting]] — known failures and where to investigate
- [[Development-Notes]] — generated UI, credentials, and documentation conventions

## Current project reality

Mini is the most actively developed firmware target. It combines a 320×240 display UI, touch, BLE setup/control, Wi-Fi, system time, onboard audio, and Spotify integration. Its screens are generated from an EEZ Studio project; firmware behavior around those screens lives in hand-written modules.

Regular is being migrated into `src/regular/`; current source contains Bluetooth Classic/A2DP and a BLE basic-control service, but README still marks the migration in progress. Max has compile-time flags and calls for Wi-Fi/web behavior but no complete `src/max` implementation in the published source. Do not infer feature parity from `platformio.ini` flags alone.

The Flutter app contains authentication, device-list and pairing flows, BLE discovery, and Firebase-backed user/device records. Its BLE manager currently shares the Mini service UUIDs, but several pairing screens describe model flows that firmware does not yet implement. See [[Companion-App]] and [[BLE-Protocol]].

## Status language

- **Implemented in source:** a code path exists and is wired into the relevant firmware startup/loop.
- **Partial/legacy:** code exists but is stale, disconnected, or only covers part of the behavior.
- **Scaffolded/planned:** flags, UI, or calls exist without a complete corresponding model implementation.

A source path is not proof of a successful hardware build or runtime test. Build status is recorded only when it has actually been verified.