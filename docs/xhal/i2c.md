# XHAL-Modul: I2C (`hal_i2c`)

## Quellen

- `os/xhal/include/hal_i2c.h`
- `os/xhal/src/hal_i2c.c`

## Zweck

XHAL-I2C erweitert den Basistreiber um:

- Master-Transmit/-Receive-Starts,
- Transfer-Stop,
- optionale Synchronisations-APIs,
- Fehlerlatch (`errors`) und Callback-Anbindung an LLD.

## Treiberklassenintegration

- Objektinit: `__i2c_objinit_impl` (setzt `errors = I2C_NO_ERROR`).
- VMT-Overrides:
  - `__i2c_start_impl` (inkl. Config-Validierungspfad)
  - `__i2c_stop_impl`
  - `__i2c_setcfg_impl`
  - `__i2c_selcfg_impl`
  - `__i2c_oncbset_impl` (delegiert in `i2c_lld_set_callback`)

## Kern-APIs

- `i2cStartMasterTransmitI`
- `i2cStartMasterReceiveI`
- `i2cStopTransfer[I]`
- Synchronisationspfad (optional):
  - `i2cSynchronize[S]`
  - `i2cMasterTransmitTimeout`
  - `i2cMasterReceiveTimeout`

## Konfigurationsschalter

- `I2C_USE_SYNCHRONIZATION` (Default `TRUE`)

## Verhalten

- Start-APIs verlangen Zustand `READY` und setzen auf `ACTIVE`.
- Fehler werden in `self->errors` gesammelt; `i2cGetErrorsX` liefert/löscht je API-Pfad.
- Stop pflegt auch Synchronisationswarter (`MSG_RESET`), falls aktiviert.

## Dokumentationslücken

- Bus-Recovery/Clock-stretching/Arbitration-loss-Details sind LLD-spezifisch.
