# HAL-Modul: Serial (`hal_serial`)

## Quellen

- `os/hal/include/hal_serial.h`
- `os/hal/src/hal_serial.c`

## Zweck

Klassischer byteorientierter UART-Channel auf Queue-Basis:

- RX/TX über Input-/Output-Queues,
- Channel-VMT-Integration (`read/write/put/get` inkl. Timeoutvarianten),
- ISR-Helfer zum Einspeisen/Auslesen von Bytes.

## Kern-APIs

- `sdInit`, `sdObjectInit`, `sdStart`, `sdStop`
- ISR-seitig: `sdIncomingDataI`, `sdRequestDataI`
- Status/Flow: `sdPutWouldBlock`, `sdGetWouldBlock`
- Kontrolle: `sdControl`

## Wichtige Konfigurationsschalter

- `SERIAL_DEFAULT_BITRATE` (Default `38400`)
- `SERIAL_BUFFERS_SIZE` (Default `16`)
- optionaler LLD-`CTL`-Pfad über `SD_LLD_IMPLEMENTS_CTL`

## Verhalten

- `sdStop` setzt beide Queues zurück und weckt wartende Threads mit `MSG_RESET`.
- `sdIncomingDataI` setzt bei erstem RX-Byte `CHN_INPUT_AVAILABLE`, bei Overflow `SD_QUEUE_FULL_ERROR`.
- VMT-Methoden delegieren direkt auf Queue-APIs (`iq*`/`oq*`).

## Dokumentationslücken

- UART-Frameformat, DMA und konkrete IRQ-Strategien sind LLD-/MCU-spezifisch.
