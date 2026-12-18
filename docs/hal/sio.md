# HAL-Modul: SIO (`hal_sio`)

## Quellen
- `os/hal/include/hal_sio.h`
- `os/hal/src/hal_sio.c`

## Zweck
Serial-I/O-Framework mit Eventmasken, asynchronem FIFO-I/O und optionalen Synchronisationsaufrufen.

## Kern-APIs
- `sioInit`, `sioObjectInit`, `sioStart`, `sioStop`
- Eventmasken: `sioWriteEnableFlags`, `sioSetEnableFlags`, `sioClearEnableFlags`
- Event/Errors: `sioGetAndClearErrors`, `sioGetAndClearEvents`, `sioGetEvents`
- Async I/O: `sioAsyncRead`, `sioAsyncWrite`
- Sync-Waits: `sioSynchronizeRX`, `sioSynchronizeRXIdle`, `sioSynchronizeTX`, `sioSynchronizeTXEnd`

## Konfigurationsschalter
- `SIO_USE_SYNCHRONIZATION`
- `SIO_USE_STREAMS_INTERFACE`
- `SIO_DEFAULT_BITRATE`

## Verhalten
- Trennt Daten-, Status- und Error-Eventgruppen (`SIO_EV_*`).
- Unterstützt direkten FIFO-Zugriff plus wartende Thread-Synchronisation.

