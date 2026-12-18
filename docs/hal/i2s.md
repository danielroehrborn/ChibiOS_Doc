# HAL-Modul: I2S (`hal_i2s`)

## Quellen
- `os/hal/include/hal_i2s.h`
- `os/hal/src/hal_i2s.c`

## Zweck
I2S-Transferrahmen für Audio-Datenaustausch.

## Kern-APIs
- `i2sInit`, `i2sObjectInit`, `i2sStart`, `i2sStop`
- `i2sStartExchange`
- `i2sStopExchange`

## Verhalten
- Fokus auf Start/Stop von Exchange-Transfers.
- Detaillierte Buffering-/DMA-Semantik liegt im LLD.

