# Wavelet Max

## Current status

Max is planned/scaffolded in the published firmware source. There is a `[env:max]` configuration and `WAVELET_MAX` branches in `main.cpp`, but there is no dedicated `src/max/` module or complete, model-specific implementation to document as a finished product.

## What the current source attempts

The Max branch calls older song-metadata, Wi-Fi, and web-server functions and attempts to start an A2DP sink. The shared web server and Wi-Fi modules live under `src/web/` and `src/wifi/`. The A2DP sink declaration seen in `main.cpp` is under the Regular compile guard, so the Max startup reference appears inconsistent and needs a real build check.

The Max environment defines flags for Wi-Fi, display, assistant, DLNA, and battery, but flags alone do not implement those features. The published source snapshot does not justify describing these as working Max capabilities.

## App flow

The Flutter app has a Max setup path that asks for a speaker code and Wi-Fi connection. Document it as a UI flow, not as proof of an interoperable Max firmware protocol.

## Before calling Max supported

A maintained Max module, compiling build environment, hardware pin map, tested provisioning/control protocol, and explicit feature list are needed. See [[Architecture]] and [[Companion-App]].

