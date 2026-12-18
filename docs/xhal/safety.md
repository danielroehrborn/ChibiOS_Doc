# XHAL-Modul: Safety (`hal_safety`)

## Quellen
- `os/xhal/include/hal_safety.h`
- `os/xhal/src/hal_safety.c`

## Zweck
Sicherheits-/Polling-Helfer für Registerzustände und kontrollierte Fehlereskalation.

## Kern-APIs
- `halSftFail`
- `halRegWaitMatch*X`
- `halRegWaitAllSet*X` / `halRegWaitAnySet*X`
- `halRegWaitAllClear*X` / `halRegWaitAnyClear*X`

## Konfigurationsschalter
- `HAL_USE_SAFETY`

## Verhalten
- Einheitliche Register-Wartefamilien für 8/16/32-bit.
- Gleiches Konzept wie im klassischen HAL, im XHAL-Baum gespiegelt.

