# HAL-Modul: CAN (`hal_can`)

## Quellen

- `os/hal/include/hal_can.h`
- `os/hal/src/hal_can.c`

## Zweck

CAN-Treiberrahmen für:

- Start/Stop,
- nicht-blockierendes Try-Transmit/Try-Receive,
- timeoutbasierte Transmit/Receive-APIs,
- optional Sleep/Wakeup des CAN-Controllers.

## Kern-APIs

- `canInit`, `canObjectInit`, `canStart`, `canStop`
- `canTryTransmitI`, `canTryReceiveI` (I-Klasse, non-blocking)
- `canTryAbortX`
- `canTransmitTimeout`, `canReceiveTimeout`
- optional (`CAN_USE_SLEEP_MODE`):
  - `canSleep`, `canWakeup`

## Konfigurationsschalter

- `CAN_USE_SLEEP_MODE` (Default `TRUE` in Header)

## Verhalten

- Try-APIs geben `bool` zurück und blockieren nicht.
- Timeout-APIs kapseln Wartelogik und liefern `msg_t`-Status.
- Sleep/Wakeup sind optional und hardwareabhängig sinnvoll.

## Dokumentationslücken

- Mailbox-/Filter-Details und Bus-Off-Recovery sind LLD-spezifisch.
