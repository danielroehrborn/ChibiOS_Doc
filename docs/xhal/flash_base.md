# XHAL-Modul: Flash Base (`hal_flash_base`)

## Quellen
- `os/xhal/include/hal_flash_base.h`
- `os/xhal/src/hal_flash_base.c`

## Zweck
Gemeinsame Flash-Basishelfer für sektor-/adressbezogene Abbildung und Erase-Waits.

## Kern-APIs
- `flashWaitErase`
- `flashGetSectorOffset`, `flashGetSectorSize`
- `flashGetOffsetSector`, `flashGetAddressOffset`

## Verhalten
- Stellt shared Helperlogik für EFL-/Flash-abgeleitete Treiber im XHAL-Bereich bereit.

