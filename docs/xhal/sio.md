# XHAL-Modul: SIO (`hal_sio`)

## Quellen

- `os/xhal/include/hal_sio.h`
- `os/xhal/src/hal_sio.c`

## Zweck

Serial-I/O-Baustein für:

- FIFO-nahe RX/TX-Operationen mit Eventmasken,
- Synchronisations-Waits (`RX`, `RX idle`, `TX`, `TX end`),
- optionales Streams-Interface,
- optionalen Buffered-Wrapper (`hal_buffered_sio_c`).

## Treiberklassenintegration

- `hal_sio_driver_c` erweitert `hal_base_driver_c` und bietet optionale Interfaces.
- Zusätzlich existiert `hal_buffered_sio_c` als Wrapperklasse mit Queue-Logik.
- Wichtige Overrides:
  - `__sio_start_impl`, `__sio_stop_impl`
  - `__bsio_start_impl`, `__bsio_stop_impl`

## Kern-APIs

- Event-/Enable-Verwaltung:
  - `sioWriteEnableFlags`, `sioSetEnableFlags`, `sioClearEnableFlags`
  - `sioGetAndClearErrors`, `sioGetAndClearEvents`, `sioGetEvents`
- Synchronisation (`SIO_USE_SYNCHRONIZATION`):
  - `sioSynchronizeRX`, `sioSynchronizeRXIdle`, `sioSynchronizeTX`, `sioSynchronizeTXEnd`
- Buffered SIO:
  - `bsIncomingDataI`, `bsRequestDataI`

## Konfigurationsschalter

- `SIO_USE_SYNCHRONIZATION` (Default `TRUE`)
- `SIO_USE_STREAMS_INTERFACE` (Default folgt `SIO_USE_SYNCHRONIZATION`)
- `SIO_USE_BUFFERING` (Default `TRUE`)
- `SIO_USE_CONFIGURATIONS` (Default `FALSE`)

## Verhalten

- Eventmodell trennt Fehler-, Daten- und Statusflags (`SIO_EV_*`).
- Buffered-Wrapper drain/fillt FIFOs im Callback und mappt Nicht-Daten-Events auf Channel-Flags.
- Synchronisationsaufrufe geben bei Fehlerereignissen `SIO_MSG_ERRORS` zurück.

## Dokumentationslücken

- UART-spezifische Bitraten-/Frameformatdetails und FIFO-Tiefen kommen aus dem LLD.
