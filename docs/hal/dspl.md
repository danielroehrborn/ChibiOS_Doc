# HAL-Modul: DSPL (`hal_dspl`)

## Quellen
- `os/hal/include/hal_dspl.h`
- `os/hal/src/hal_dspl.c`

## Zweck
Display-Abstraktion für Write/Present-Operationen mit optionaler Synchronisation.

## Kern-APIs
- `dsplInit`, `dsplObjectInit`, `dsplStart`, `dsplStop`
- `dsplStartWrite`, `dsplStartPresent`
- `dsplWrite`, `dsplPresent`
- `dsplSynchronize[S]`, `dsplWaitVSync[S]`
- `dsplSetRotation`, `dsplConstrainArea`, `dsplControl`

## Konfigurationsschalter
- `DSPL_USE_WAIT`, `DSPL_USE_EVENTS`

## Verhalten
- Trennt Start von Transfers und Synchronisations-/Präsentationsphasen.
- Event- und VSync-Wartepfade sind zentraler Teil des Modells.

