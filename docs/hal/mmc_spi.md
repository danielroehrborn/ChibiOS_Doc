# HAL-Modul: MMC over SPI (`hal_mmc_spi`)

## Quellen
- `os/hal/include/hal_mmc_spi.h`
- `os/hal/src/hal_mmc_spi.c`

## Zweck
MMC/SD-Kartenzugriff über SPI-Transport als Blockdevice-ähnlicher Treiber.

## Kern-APIs
- `mmcInit`, `mmcObjectInit`, `mmcStart`, `mmcStop`
- `mmcConnect`, `mmcDisconnect`
- Sequentieller I/O: `mmcStartSequentialRead/Write`, `mmcSequentialRead/Write`, `mmcStopSequentialRead/Write`
- `mmcSync`, `mmcGetInfo`, `mmcErase`

## Konfigurationsschalter
- Retry-/Buffer-Parameter wie `MMC_CMD*_RETRY`, `MMC_BUFFER_SIZE`
- `MMC_USE_MUTUAL_EXCLUSION`

## Verhalten
- Implementiert expliziten Connect/Lifecycle-Pfad plus sequentielles Transfermodell.

