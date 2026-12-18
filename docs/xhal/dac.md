# XHAL-Modul: DAC (`hal_dac`)

## Quellen
- `os/xhal/include/hal_dac.h`
- `os/xhal/src/hal_dac.c`

## Zweck
XHAL-DAC auf `hal_cb_driver`-Basis mit Event-/State-Synchronisation.

## Kern-APIs
- Lifecycle/VMT: `__dac_start_impl`, `__dac_stop_impl`, `__dac_oncbset_impl`
- Datenpfad: `dacPutChannelX`, `dacStartConversion[I]`, `dacStopConversion[I]`
- Synchronisation: `dacConvert`, `dacSynchronizeState[S]`

## Verhalten
- Nutzt Eventflags (z. B. Half/Full) und Callbackpfad für Transferabschluss.
- Synchronisationsaufrufe warten auf definierte Zielzustände.

