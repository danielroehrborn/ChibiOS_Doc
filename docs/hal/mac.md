# HAL-Modul: MAC (`hal_mac`)

## Quellen

- `os/hal/include/hal_mac.h`
- `os/hal/src/hal_mac.c`

## Zweck

Ethernet-MAC-Treiberrahmen für:

- Start/Stop des MAC-Peripherietreibers,
- TX/RX-Descriptor-Wartepfade,
- Linkstatus-Polling,
- optionales Event-Source-Broadcasting.

## Kern-APIs

- `macInit`, `macObjectInit`, `macStart`, `macStop`
- `macWaitTransmitDescriptor`
- `macWaitReceiveDescriptor`
- `macPollLinkStatus`
- `macGetAndClearEventsI`

## Wichtige Konfigurationsschalter

- `MAC_USE_ZERO_COPY` (Default `FALSE`)
- `MAC_USE_EVENTS` (Default `TRUE`)

## Verhalten

- TX/RX-Wartepfade queue-en Threads, solange kein Descriptor verfügbar ist.
- Wakeup-Makros (`__mac_tx_wakeup`, `__mac_rx_wakeup`) de-queue-en Wartende und setzen Eventflags.
- `MAC_USE_EVENTS` steuert zusätzliches Broadcasting über `event_source_t`.

## Dokumentationslücken

- Descriptorlayout, DMA-Ringe und PHY-Anbindung sind LLD-/Board-spezifisch.
