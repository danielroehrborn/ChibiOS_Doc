# HAL-Modul: WDG (`hal_wdg`)

## Quellen

- `os/hal/include/hal_wdg.h`
- `os/hal/src/hal_wdg.c`

## Zweck

Watchdog-Treiberrahmen für:

- Aktivieren/Deaktivieren des Watchdogs,
- periodisches Zurücksetzen des WDG-Zählers (Feed/Kick).

## Kern-APIs

- `wdgInit`, `wdgStart`, `wdgStop`
- `wdgReset`, `wdgResetI`

## Verhalten

- `wdgReset` ist nur im Zustand `WDG_READY` zulässig.
- Start/Stop folgen dem üblichen HAL-Zustandsmuster (`STOP` ↔ `READY`) und delegieren in `wdg_lld_*`.

## Dokumentationslücken

- Stopbarkeit, Timeoutgranularität und Reset-Quelle sind MCU-/LLD-spezifisch.
