# HAL-Modul: Flash-Utilities (`hal_flash`)

## Quellen
- `os/hal/include/hal_flash.h`
- `os/hal/src/hal_flash.c`

## Zweck
Gemeinsame Flash-Hilfsfunktionen für Sektor-/Adressabbildung und Erase-Waits.

## Kern-APIs
- `flashWaitErase`
- `flashGetSectorOffset`, `flashGetSectorSize`
- `flashGetOffsetSector`, `flashGetAddressOffset`

## Verhalten
- Stellt reusable Mapping-/Helperlogik bereit, die von Flash-/EFL-Treibern genutzt wird.

