# XHAL-Modul: I2S (`hal_i2s`)

## Quellen
- `os/xhal/include/hal_i2s.h`
- `os/xhal/src/hal_i2s.c`

## Zweck
XHAL-I2S auf `hal_cb_driver`-Basis mit Exchange-Transfers und optionaler State-Synchronisation.

## Kern-APIs
- Lifecycle/VMT: `__i2s_start_impl`, `__i2s_stop_impl`
- Transfer: `i2sStartExchange[I]`, `i2sStopExchange[I]`
- Synchronisation: `i2sSynchronizeState[S]`

## Konfigurationsschalter
- `I2S_USE_SYNCHRONIZATION`
- Eventflags wie `I2S_EVENT_HALF`, `I2S_EVENT_FULL`

## Verhalten
- Transferpfade laufen zustandsgeführt über `HAL_DRV_STATE_*`.
- Synchronisationsaufrufe warten auf Zielzustände und Returncodes.

