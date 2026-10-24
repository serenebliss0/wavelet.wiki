# Development Notes

## Keep model boundaries visible

Mini is the current actively integrated target. Regular and Max share historical folders and conditional branches; avoid implying that they inherit Mini behavior automatically. A future cleanup should move model-owned code into model directories and define explicit shared interfaces for controls, status, settings, and capabilities.

## Generated UI workflow

Edit screen layout and visual properties in `src/mini/wavelet-mini-screens/wavelet-mini-screens.eez-project` with EEZ Studio, then regenerate its LVGL files. Keep handwritten logic in separate modules and connect it through stable UI events/variables. Direct edits to generated `src/ui` sources may be overwritten.

## Preferences vs SD settings

The Mini uses Arduino Preferences/NVS for setup state and Wi-Fi onboarding. A separate JSON settings layer uses SD storage. These stores have different failure modes and initialization paths; explain exactly which caller loads/saves each value before treating a setting as persistent.

## Secrets

The root `.gitignore` excludes local secret material such as `Secrets.h`. Spotify tokens and client secrets belong in local configuration or secure provisioning, never in source examples, commits, wiki text, screenshots, or logs. Firebase platform config should also be reviewed before publication.

## Release/build docs

`platformio.ini` is the authoritative list of environment names. The audited workflow currently triggers on `v*` tags and packages Mini; compare it against the project’s model-specific release scheme before documenting automated releases as complete. A build passing for Mini says nothing about Regular or Max.

## Documenting maturity

Use explicit labels: implemented in source, partial/legacy, or scaffolded/planned. Distinguish source presence from verified build and hardware behavior. When app and firmware disagree, document both sides and link the discrepancy rather than silently choosing one.
