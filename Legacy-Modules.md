# Shared and Integration Modules

The published source at the audited commit has per-model Mini and Regular modules. A few top-level integration files remain. This page covers those shared entry points and the older Max-oriented network/web path.

## `src/main.cpp`

The firmware entry point opens global Preferences, dispatches model initialization using `WAVELET_*` build macros, and runs model-specific loop tasks. Mini and Regular call their respective setup assistants. Max still calls older metadata, A2DP, Wi-Fi, and web-server functions. Treat `main.cpp` as the integration layer; model-specific behavior belongs in its corresponding module.

## `src/Config.h`

Contains the shared/Regular hardware configuration used by the Regular target. Check it against the board revision and the `src/regular/` implementation before wiring or changing pin behavior.

## `src/wifi/WiFiManager.*`

Older shared Wi-Fi and time-sync routines referenced by the Max branch. Mini has its own network module under `src/mini/network/`. Do not assume this global manager describes Mini provisioning.

## `src/web/WebServer.*`

Async web-server/status/control code from the earlier Max-oriented architecture. The current repository does not include a complete `src/max/` module or a verified Max feature path. Treat the web server as legacy until Max integration is restored and tested.

## Build boundaries

- Mini selects `main.cpp`, `mini/**`, and `spotify_controller/**`.
- Regular selects `main.cpp` and `regular/**`.
- Max relies on the older shared integration paths and remains incomplete.

See [[Architecture]], [[Wavelet-Regular]], and [[Wavelet-Max]] for model-specific behavior.
