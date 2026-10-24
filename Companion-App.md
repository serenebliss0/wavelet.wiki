# Companion App

## Overview

`wavelet_app/` is a Flutter app and a Git submodule. It initializes Firebase, selects light/dark app themes, and routes signed-in state through `AuthGate`. The package includes Firebase Core/Auth/Firestore, `flutter_blue_plus`, camera QR scanning, Wi-Fi scanning helpers, and permission handling.

## Main app modules

- `lib/main.dart` — Flutter/Firebase startup and root `MaterialApp`.
- `lib/auth/` and login/signup pages — authentication gate and account entry.
- `lib/services/user_service.dart` — user profile operations.
- `lib/services/device_service.dart` and `lib/models/wavelet_device.dart` — user-scoped device records and model representation.
- `lib/util/function/ble_scanner.dart` — scans for names with `WVL-` prefix and extracts the advertised model suffix.
- `lib/util/function/ble_manager.dart` — connects, discovers the Mini GATT service, writes setup credentials/commands/name, and listens to status notifications.
- `lib/pages/initalpair/` — discovery, permissions, device selection, naming, and model-specific onboarding screens. The directory spelling `initalpair` is present in source and imports.
- `lib/theme/` — shared colors and light/dark theme definitions.

## Firebase and platform setup

Firebase initializes before the app launches. In the audited source, default platform options support Android while other platforms may throw `UnsupportedError` until their Firebase options are configured. Keep API/config values out of wiki examples and screenshots. Firebase account/device records are app-side features; they do not mean the device receives its commands from Firebase.

## Pairing flows and limitations

The Mini flow scans a QR payload for setup/network data and uses BLE to send Wi-Fi credentials, then sends setup commands. The firmware BLE service currently audited does not expose every control shown in earlier app or product plans. Regular’s naming screen sends `SETUP_COMPLETE`, while the current Regular firmware does not provide the Mini-equivalent service. Max’s speaker-code/Wi-Fi flow is likewise not evidence of an implemented Max firmware protocol.

Some screens and utilities are present as UI scaffolding. Before describing a button as functional, trace its callback into a BLE/API/Firebase operation and confirm a matching firmware handler exists. See [[BLE-Protocol]] for the exact current Mini contract and discrepancy.

## App development

From the repository root, initialize the submodule if needed, then `cd wavelet_app`, run `flutter pub get`, and use `flutter run`. Android permissions for BLE, camera, Wi-Fi, and location vary by OS version; check the platform manifests and permission flow when a feature fails. Do not infer iOS readiness from Flutter source alone.
