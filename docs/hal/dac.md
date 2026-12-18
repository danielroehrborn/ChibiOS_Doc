# HAL-Modul: DAC (`hal_dac`)

## Quellen
- `os/hal/include/hal_dac.h`
- `os/hal/src/hal_dac.c`

## Zweck
Digital-Analog-Ausgabe mit Einzelkanal-Write und optionaler Konversionssequenz.

## Kern-APIs
- `dacInit`, `dacObjectInit`, `dacStart`, `dacStop`
- `dacPutChannelX`
- `dacStartConversion[I]`, `dacStopConversion[I]`
- Synchronisation: `dacConvert`, `dacSynchronize[S]`
- optional: `dacAcquireBus`, `dacReleaseBus`

## Verhalten
- Unterstützt asynchrone und (konfigurationsabhängig) synchrone Konvertierungspfade.
- Zustandswechsel und Thread-Wakeup werden über generische Helfer koordiniert.

