# XHAL-Modul: SDC (`hal_sdc`)

## Quellen

- `os/xhal/include/hal_sdc.h`
- `os/xhal/src/hal_sdc.c`

## Zweck

XHAL-SDC auf Basis von `hal_cb_driver` und `block_io_i` für:

- SD/MMC-Karteninitialisierung,
- asynchrone Read/Write-Starts plus Synchronisation,
- Blockdevice-Operationen (`read/write/sync/getInfo/erase`),
- Fehlerlatch und callbackbasierte Completion/Error-Signalisierung.

## Treiberklassenintegration

- Objektinit: `__sdc_objinit_impl` (inkl. `block_io_i`-Bindung).
- VMT-Overrides:
  - `__sdc_start_impl`, `__sdc_stop_impl`
  - `__sdc_setcfg_impl`, `__sdc_selcfg_impl`
  - `__sdc_oncbset_impl`

## Kern-APIs

- `sdcConnect`, `sdcDisconnect`
- `sdcStartRead`, `sdcStartWrite`, `sdcStopTransfer`
- optional (`SDC_USE_SYNCHRONIZATION`):
  - `sdcSynchronizeS`, `sdcSynchronize`
  - `sdcRead`, `sdcWrite`
- `sdcGetAndClearErrors`, `sdcSync`, `sdcGetInfo`, `sdcErase`

## Konfigurationsschalter

- `SDC_USE_SYNCHRONIZATION` (Default `TRUE`)
- `SDC_USE_CONFIGURATIONS` (Default `FALSE`)
- weitere Karteninit-Parameter wie `SDC_INIT_RETRY`, `SDC_NICE_WAITING`, `SDC_INIT_OCR*`

## Verhalten

- Connect-Pfad enthält Mode-Detect und Initialisierungssequenzen für SDv1/SDv2/MMC.
- Transfer-Completion/Error wird über `_sdc_isr_complete_code`/`_sdc_isr_error_code` vereinheitlicht.
- Fehlerbits werden im Driverobjekt gehalten und über `sdcGetAndClearErrors` atomar entnommen.

## Dokumentationslücken

- Performance und Bus-Tuning (Clock/Breite, DMA, IRQ-Tuning) sind LLD-spezifisch.
