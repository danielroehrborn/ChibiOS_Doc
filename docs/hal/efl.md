# HAL-Modul: EFL (`hal_efl`)

## Quellen
- `os/hal/include/hal_efl.h`
- `os/hal/src/hal_efl.c`

## Zweck
Embedded-Flash-Lifecycle-Wrapper (Start/Stop/Objektinit) für Flash-Operationen.

## Kern-APIs
- `eflInit`, `eflObjectInit`, `eflStart`, `eflStop`

## Konfigurationsschalter
- `EFL_USE_MUTUAL_EXCLUSION` (Default `TRUE`)

## Verhalten
- Stellt den generischen Zustand/Mutual-Exclusion-Rahmen bereit.
- Die eigentlichen Read/Program/Erase-Funktionen liegen in LLD-/abgeleiteten Schichten.

