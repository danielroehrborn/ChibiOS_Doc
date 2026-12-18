# XHAL-Modul: TRNG (`hal_trng`)

## Quellen

- `os/xhal/include/hal_trng.h`
- `os/xhal/src/hal_trng.c`

## Zweck

True-RNG-Treiber auf Basis von `hal_base_driver` für:

- Start/Stop der Zufallshardware,
- blockweises Generieren echter Zufallsdaten in Ausgabepuffer.

## Treiberklassenintegration

- `hal_trng_driver_c` erweitert `hal_base_driver_c` (ohne Callbacklayer).
- VMT-Overrides:
  - `__trng_start_impl`, `__trng_stop_impl`
  - `__trng_setcfg_impl`, `__trng_selcfg_impl`

## Kern-APIs

- `trngInit`
- `trngGenerate`

## Verhalten

- `trngGenerate` verlangt Zustand `HAL_DRV_STATE_READY`.
- Während der Generierung wechselt der Treiber in `HAL_DRV_STATE_ACTIVE` und danach zurück auf `READY`.
- Die eigentliche Entropiegewinnung und Fehlererkennung liegt in `trng_lld_generate`.

## Dokumentationslücken

- Entropiequelle, Health-Tests und Durchsatzlimits sind LLD-/MCU-spezifisch.
