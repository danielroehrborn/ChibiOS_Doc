# HAL-Modul: WSPI (`hal_wspi`)

## Quellen

- `os/hal/include/hal_wspi.h`
- `os/hal/src/hal_wspi.c`

## Zweck

Wide-SPI-Treiberrahmen für:

- Kommando-/Adress-/Datenphasen mit `wspi_command_t`,
- asynchrone Command/Send/Receive-Transfers,
- optionale Wait-APIs,
- optional Memory-Mapped-Flash-Modus,
- optionale Mutual Exclusion.

## Kern-APIs

- `wspiInit`, `wspiObjectInit`, `wspiStart`, `wspiStop`
- `wspiStartCommand`, `wspiStartSend`, `wspiStartReceive`
- optional (`WSPI_USE_WAIT`): `wspiCommand`, `wspiSend`, `wspiReceive`
- optional (`WSPI_SUPPORTS_MEMMAP`): `wspiMapFlash`, `wspiUnmapFlash`
- optional (`WSPI_USE_MUTUAL_EXCLUSION`): `wspiAcquireBus`, `wspiReleaseBus`

## Konfigurationsschalter

- `WSPI_USE_WAIT` (Default `TRUE`)
- `WSPI_USE_MUTUAL_EXCLUSION` (Default `TRUE`)
- `WSPI_SUPPORTS_MEMMAP`/`WSPI_DEFAULT_CFG_MASKS` kommen vom LLD.

## Verhalten

- Start-APIs setzen den Treiberzustand (`WSPI_SEND`/`WSPI_RECEIVE`) vor LLD-Aufruf.
- Wait-APIs setzen voraus, dass kein `end_cb` konfiguriert ist (Suspend/Wakeup-Pfad).
- ISR-Helfer (`_wspi_isr_code`, `_wspi_error_code`) vereinheitlichen Callback-, Wakeup- und State-Handling.

## Dokumentationslücken

- Octo-/Quad-Line-Signalpfade und DTR/DQS-Unterstützung sind stark LLD-/Controller-abhängig.
