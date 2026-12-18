# HAL-Modul: Serial USB (`hal_serial_usb`)

## Quellen

- `os/hal/include/hal_serial_usb.h`
- `os/hal/src/hal_serial_usb.c`

## Zweck

CDC-ACM-ähnlicher Serial-Channel über USB-Endpunkte mit Buffer-Queues:

- Bulk-IN/Bulk-OUT-Transport,
- Queue-basierte Lese-/Schreib-APIs als Channel,
- USB-Hooks für Suspend/Wakeup/Configure/SOF und Endpoint-Callbacks.

## Kern-APIs

- `sduInit`, `sduObjectInit`, `sduStart`, `sduStop`
- USB-Hooks:
  - `sduSuspendHookI`, `sduWakeupHookI`, `sduConfigureHookI`
  - `sduSOFHookI`
  - `sduDataTransmitted`, `sduDataReceived`, `sduInterruptTransmitted`
- Setup-Hook: `sduRequestsHook`
- Kontrolle: `sduControl`

## Wichtige Konfigurationsschalter

- `SERIAL_USB_BUFFERS_SIZE` (Default `256`)
- `SERIAL_USB_BUFFERS_NUMBER` (Default `2`)
- `SERIAL_USB_SEND_ZLP` (Default `TRUE`)
- `SERIAL_USB_RX_PACKET_MODE` (Default `FALSE`)

## Verhalten

- Bei Suspend werden Queues suspendiert und `CHN_DISCONNECTED` signalisiert.
- Bei Configure/Wakeup werden Queues reaktiviert und RX-Transfers erneut ge-armed.
- SOF-Hook kann teilgefüllte TX-Buffer flushen; optional werden ZLPs zur Transferterminierung gesendet.

## Dokumentationslücken

- Host-seitiges CDC-Verhalten und Latenzeffekte hängen von USB-Host-Stack und Endpoint-Parametern ab.
