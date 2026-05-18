# AGENTS.md

This repository is the user-owned Prospector Scanner firmware config fork for Meteorite40.

## Repository Role

- `main` is the canonical branch for scanner firmware configuration.
- `origin` should point to `iwk7273/zmk-config-prospector`.
- `upstream` should point to `t-ogura/zmk-config-prospector` and is used only for upstream tracking.
- `config/west.yml` must use the user-owned module fork: `iwk7273/prospector-zmk-module#main`.

## Editing Rules

- Scanner firmware settings live in `config/prospector_scanner.conf`.
- Touch-mode overrides live in `config/prospector_scanner_touch.conf`.
- Meteorite shield (`prospector_meteorite`) carries its own shield-level conf inside `prospector-zmk-module/boards/shields/prospector_meteorite/`; this repo only references it via `build.yaml`.
- Build artifacts are controlled by `build.yaml`; keep the default artifacts unless intentionally changing scanner outputs:
  - `prospector_scanner`
  - `prospector_scanner_touch`
  - `prospector_meteorite`
  - `settings_reset`
- Do not mix this scanner west workspace with `zmk-config-meteorite40`; keyboard and scanner builds use separate manifests.

## Meteorite40 Defaults

- `CONFIG_PROSPECTOR_MAX_LAYERS=5`
- `CONFIG_PROSPECTOR_SCANNER_CHANNEL=0`
- `CONFIG_PROSPECTOR_BATTERY_SUPPORT=n`
- `CONFIG_PROSPECTOR_USE_AMBIENT_LIGHT_SENSOR=n`
