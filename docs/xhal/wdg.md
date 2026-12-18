# XHAL-Modul: WDG (`hal_wdg`)

## Quellen

- `os/xhal/include/hal_wdg.h`
- `os/xhal/src/hal_wdg.c`

## Zweck

XHAL-Watchdogtreiber auf Basis von `hal_base_driver`:

- Start/Stop via Basistreiberlebenszyklus,
- periodischer Counter-Reset (`wdgReset` / `wdgResetI`).

## Treiberklassenintegration

- Objektinit: `__wdg_objinit_impl`
- VMT-Overrides:
  - `__wdg_start_impl`, `__wdg_stop_impl`
  - `__wdg_setcfg_impl`, `__wdg_selcfg_impl`

## Kern-APIs

- `wdgInit`
- `wdgReset`

## Verhalten

- Start wählt Config explizit oder per `cfgnum=0`.
- `wdgReset` ist nur in `HAL_DRV_STATE_READY` erlaubt.
- Rücksetzpfad delegiert in `wdg_lld_reset`.

## Dokumentationslücken

- Hardwaretimeout, Stopbarkeit und Window-Mode sind LLD-/MCU-spezifisch.
