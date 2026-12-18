# XHAL-Modul: CAN (`hal_can`)

## Quellen

- `os/xhal/include/hal_can.h`
- `os/xhal/src/hal_can.c`

## Zweck

XHAL-CAN auf Basis von `hal_cb_driver` mit:

- Try-APIs für RX/TX,
- timeoutbasierter Synchronisationsschicht,
- Event-/Mailbox-/Error-Mask-Latching,
- optionalem Sleep/Wakeup-Modus.

## Treiberklassenintegration

- Objektinit: `__can_objinit_impl` (Event-/Mailbox-/Error-Felder und ggf. Queues).
- VMT-Overrides:
  - `__can_start_impl`, `__can_stop_impl`
  - `__can_setcfg_impl`, `__can_selcfg_impl`
  - `__can_oncbset_impl`

## Kern-APIs

- `canTryTransmitI`, `canTryReceiveI`, `canTryAbortX`
- optional (`CAN_USE_SYNCHRONIZATION`):
  - `canTransmitTimeout`, `canReceiveTimeout`
- optional (`CAN_USE_SLEEP_MODE`):
  - `canSleep`, `canWakeup`

## Konfigurationsschalter

- `CAN_USE_SYNCHRONIZATION` (Default `TRUE`)
- `CAN_USE_SLEEP_MODE` (Default `TRUE`)
- `CAN_USE_CONFIGURATIONS` (Default `FALSE`)

## Verhalten

- Try-APIs arbeiten nicht-blockierend und prüfen Mailboxzustände im LLD.
- Stoppfad setzt den Controller zurück und de-queued wartende TX/RX-Threads mit `MSG_RESET`.
- Eventflags (`CAN_EVENT_RX/TX/ERROR/SLEEP/WAKEUP`) und Fehlerbits werden im Treiberobjekt gesammelt.

## Dokumentationslücken

- Filterarchitektur, Timingsegmente und Bus-Off-Recovery sind LLD-/MCU-spezifisch.
