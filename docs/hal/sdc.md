# HAL-Modul: SDC (`hal_sdc`)

## Quellen

- `os/hal/include/hal_sdc.h`
- `os/hal/src/hal_sdc.c`

## Zweck

SD/MMC-Blocktreiber für:

- Karteninitialisierung und -anbindung,
- Block-Read/Write/Erase,
- Sync/Statusabfrage,
- Exposition als `BaseBlockDevice` über VMT.

## Kern-APIs

- `sdcInit`, `sdcObjectInit`, `sdcStart`, `sdcStop`
- `sdcConnect`, `sdcDisconnect`
- `sdcRead`, `sdcWrite`, `sdcErase`
- `sdcSync`, `sdcGetInfo`
- `sdcGetAndClearErrors`

## Wichtige Konfigurationsschalter

- `SDC_INIT_RETRY`, `SDC_NICE_WAITING`
- `SDC_MMC_SUPPORT` (laut Header weiterhin `FALSE`)
- `SDC_INIT_OCR`, `SDC_INIT_OCR_V20`

## Verhalten

- `sdcConnect` umfasst Mode-Detect (SDv1/SDv2/MMC), OCR-Negotiation und CSD/CID-Auswertung.
- Fehlerbits werden im Treiber gesammelt und via `sdcGetAndClearErrors` atomar gelesen/gelöscht.
- Warten auf Transferzustände ist über interne Helfer (`_sdc_wait_for_transfer_state*`) gekapselt.

## Dokumentationslücken

- Signal-Timing, Busbreite-/Clock-Umschaltung und DMA-Pfade sind LLD-spezifisch.
