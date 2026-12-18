# XHAL-Modul: WSPI (`hal_wspi`)

## Quellen

- `os/xhal/include/hal_wspi.h`
- `os/xhal/src/hal_wspi.c`

## Zweck

XHAL-WSPI auf Basis von `hal_cb_driver` für:

- Command-/Send-/Receive-Transfers,
- optionale blockierende Synchronisations-APIs,
- optionales Memory-Mapped-Flash-Mapping.

## Treiberklassenintegration

- Objektinit: `__wspi_objinit_impl` (u. a. Sync-Thread-Referenz).
- VMT-Overrides:
  - `__wspi_start_impl`, `__wspi_stop_impl`
  - `__wspi_setcfg_impl`, `__wspi_selcfg_impl`
  - Callbackbindung über `__cbdrv_oncbset_impl`.

## Kern-APIs

- `wspiStartCommand[I]`
- `wspiStartSend[I]`
- `wspiStartReceive[I]`
- optional (`WSPI_USE_SYNCHRONIZATION`): `wspiCommand`, `wspiSend`, `wspiReceive`
- optional (`WSPI_SUPPORTS_MEMMAP`): `wspiMapFlash[I]`, `wspiUnmapFlash[I]`

## Konfigurationsschalter

- `WSPI_USE_SYNCHRONIZATION` (Default `TRUE`)

## Verhalten

- Start-APIs setzen jeweils einen dedizierten Aktivzustand (`WSPI_STATE_*`) vor LLD-Aufruf.
- Blocking-APIs verlangen, dass kein Callback gesetzt ist.
- Stop beendet laufende Synchronisationswartepfade mit `MSG_RESET`.

## Dokumentationslücken

- Protokolldetails (DTR/DQS, MemMap-Window, Linienmodus) sind controller- und LLD-spezifisch.
