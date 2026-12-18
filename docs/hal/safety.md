# HAL-Modul: Safety (`hal_safety`)

## Quellen
- `os/hal/include/hal_safety.h`
- `os/hal/src/hal_safety.c`

## Zweck
Sicherheits-/Diagnose-Helfer für Registerpolling und Fehlereskalation.

## Kern-APIs
- `halSftFail`
- Register-Wait-Familien:
  - `halRegWaitMatch*X`
  - `halRegWaitAllSet*X` / `halRegWaitAnySet*X`
  - `halRegWaitAllClear*X` / `halRegWaitAnyClear*X`

## Konfigurationsschalter
- `HAL_USE_SAFETY`

## Verhalten
- Bietet typbreite-spezifische Pollingvarianten für 8/16/32-bit Register.
- Nutzt einheitliche Fail-/Timeout-Semantik als Sicherheitsnetz für Treiberpfade.

