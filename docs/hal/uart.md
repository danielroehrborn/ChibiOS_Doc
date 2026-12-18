# HAL-Modul: UART (`hal_uart`)

## Quellen

- `os/hal/include/hal_uart.h`
- `os/hal/src/hal_uart.c`

## Zweck

Asynchroner UART-Treiberrahmen für:

- Start/Stop,
- TX/RX-Transferstart und -abbruch,
- optionale blockierende Wait-APIs,
- optionale Bus-Arbitration.

## Kern-APIs

- Lifecycle: `uartInit`, `uartObjectInit`, `uartStart`, `uartStop`
- Asynchron:
  - `uartStartSend[I]`, `uartStopSend[I]`
  - `uartStartReceive[I]`, `uartStopReceive[I]`
- Optional synchron (`UART_USE_WAIT == TRUE`):
  - `uartSendTimeout`
  - `uartSendFullTimeout`
  - `uartReceiveTimeout`
- Optional Mutual Exclusion (`UART_USE_MUTUAL_EXCLUSION == TRUE`):
  - `uartAcquireBus`, `uartReleaseBus`

## Konfigurationsschalter

- `UART_USE_WAIT` (Default `FALSE`)
- `UART_USE_MUTUAL_EXCLUSION` (Default `FALSE`)

## Verhalten

- Nicht-blockierende Start-Funktionen triggern Transfer und verlassen sich auf Callback/ISR-Pfade.
- Stop-Funktionen liefern Restmengen (partial transfer reporting).
- Wait-APIs blockieren auf Transferende und liefern Status/Restdaten.

## Dokumentationslücken

- Genaues Timing und Fehlerpfade bei Overrun/Framing hängen von LLD/UART-Peripherie ab.
