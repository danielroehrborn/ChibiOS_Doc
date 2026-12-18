# HAL-Modul: MMCSD-Helpers (`hal_mmcsd`)

## Quellen
- `os/hal/include/hal_mmcsd.h`
- `os/hal/src/hal_mmcsd.c`

## Zweck
Gemeinsame MMC/SD-CSD/CID-Helferalgorithmen für Kartenmetadaten und Kapazitätsableitung.

## Kern-APIs
- `_mmcsd_get_slice`
- `_mmcsd_get_capacity`, `_mmcsd_get_capacity_ext`
- `_mmcsd_unpack_sdc_cid`, `_mmcsd_unpack_mmc_cid`
- `_mmcsd_unpack_csd_mmc`, `_mmcsd_unpack_csd_v10`, `_mmcsd_unpack_csd_v20`

## Verhalten
- Stellt Parsing-/Unpack-Logik bereit, die von SDC/MMC-SPI genutzt wird.

