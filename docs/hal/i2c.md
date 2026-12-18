# HAL-Modul: I2C (`hal_i2c`)

## Quellen

- `os/hal/include/hal_i2c.h`
- `os/hal/src/hal_i2c.c`

## Zweck

Klassischer I2C-Treiberrahmen für:

- Start/Stop,
- Master-Transmit/-Receive mit Timeout,
- optionale Slave-Operationen,
- Fehlerstatusabfrage,
- optionale Bus-Arbitration via Mutual Exclusion.

## Kern-APIs

- `i2cInit`, `i2cObjectInit`, `i2cStart`, `i2cStop`
- `i2cGetErrors`
- `i2cMasterTransmitTimeout`, `i2cMasterReceiveTimeout`
- optional:
  - `i2cAcquireBus` / `i2cReleaseBus` (`I2C_USE_MUTUAL_EXCLUSION`)
  - `i2cSlaveMatchAddress`, `i2cSlaveReceiveTimeout`, `i2cSlaveTransmitTimeout`

## Konfigurationsschalter

- `I2C_USE_MUTUAL_EXCLUSION` (Default `TRUE` in Header)
- optionale Slave-Unterstützung ist LLD-/Konfigurationsabhängig.

## Verhalten

- `i2cStart`/`i2cStop` verwalten Treiberzustand und delegieren in `i2c_lld_*`.
- Timeout-APIs liefern `msg_t`-Statuscodes (`MSG_OK`/`MSG_TIMEOUT`/Resetpfade je LLD).
- `i2cGetErrors` liefert latched Fehlerbits des Treibers.

## Dokumentationslücken

- Fehlerbit-Semantik und Recovery-Details sind LLD-/MCU-spezifisch.
