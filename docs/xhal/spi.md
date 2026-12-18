# XHAL-Modul: SPI (`hal_spi`)

## Quellen

- `os/xhal/include/hal_spi.h`
- `os/xhal/src/hal_spi.c`

## Zweck

XHAL-SPI basiert auf `hal_cb_driver` und bietet:

- asynchrone Transfer-Starts (ignore/exchange/send/receive),
- optionale Synchronisations-Wrapper (blocking über interne Wait/Sync),
- explizite Slave-Select-Steuerung (`spiSelectX`/`spiUnselectX`).

## Treiberklassenintegration

- Objektinit: `__spi_objinit_impl` (setzt optional Sync-Felder).
- VMT-Overrides:
  - `__spi_start_impl`
  - `__spi_stop_impl`
  - `__spi_setcfg_impl`
  - `__spi_selcfg_impl`

Start/Stop/Config delegieren in `spi_lld_*`.

## Kern-APIs

- asynchron:
  - `spiStartIgnore[I]`
  - `spiStartExchange[I]`
  - `spiStartSend[I]`
  - `spiStartReceive[I]`
  - `spiStopTransfer[I]`
- Synchronisationspfad (wenn aktiviert):
  - `spiSynchronizeState[S]`
  - `spiIgnore`, `spiExchange`, `spiSend`, `spiReceive`

## Konfigurationsschalter

- `SPI_USE_SYNCHRONIZATION` (Default `TRUE`)
- `SPI_USE_ASSERT_ON_ERROR` (Default `FALSE`)

## Verhalten

- Asynchrone Starts setzen Zustand auf `HAL_DRV_STATE_ACTIVE`.
- Bei Fehlern kann Zustand zurück auf `READY` gesetzt werden (je API).
- Optionaler Assert-on-error-Pfad verschärft Fehlerbehandlung im Debugfall.

## Dokumentationslücken

- Exakte DMA/IRQ-Transferdetails sind LLD-spezifisch.
