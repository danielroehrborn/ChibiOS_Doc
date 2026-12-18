# HAL-Modul: USB (`hal_usb`)

## Quellen

- `os/hal/include/hal_usb.h`
- `os/hal/src/hal_usb.c`

## Zweck

`hal_usb` implementiert den klassischen USB-Driver-Rahmen:

- Driver-State-Maschine (`USB_STOP`, `USB_READY`, `USB_ACTIVE`, ...),
- Endpoint-Management (IN/OUT, EP0-Control-Transfers),
- optionale synchrone Wait-APIs,
- Standard-Request-Verarbeitung auf EP0 (thread-basiert, wenn aktiviert).

## Wichtige Typen/Zustände

In `hal_usb.h`:

- `usbstate_t`: globaler Driverzustand.
- `usbep0state_t`: EP0-Control-Transferzustände (`USB_EP0_*`).
- Eventtyp `usbevent_t`.
- Konfigurationsschalter:
  - `USB_USE_WAIT`
  - `USB_USE_EP0_THREAD`

## Initialisierung und Lifecycle

- `usbInit()` (`hal_usb.c:423`) -> `usb_lld_init`.
- `usbObjectInit()` (`hal_usb.c:435`) initialisiert Zustand + Endpoint-Parameterarrays.
- `usbStart()` (`hal_usb.c:464`) setzt `config`, leert EP-Konfigpointer, startet LLD, setzt Zustand auf `USB_READY`.
- `usbStop()` (`hal_usb.c:509`) stoppt LLD, resetet EP-Zustand und weckt ggf. wartende Threads mit `MSG_RESET`.

## Endpoint-Operationen

- `usbInitEndpointI()` (`hal_usb.c:563`): logisches Aktivieren + State-Zeroing + LLD-Endpoint-Init.
- `usbDisableEndpointsI()` (`hal_usb.c:609`): deaktiviert alle außer EP0, resettet laufende Waiter.
- `usbStartReceiveI()` (`hal_usb.c:692`) / `usbStartTransmitI()` (`hal_usb.c:731`):
  - markieren Endpoint als aktiv,
  - setzen Transferzustand in EndpointState,
  - starten LLD-Transfer.

Mit `USB_USE_WAIT`:

- `usbReceive()` (`hal_usb.c:782`) blockiert auf OUT-Transferende.
- `usbTransmit()` (`hal_usb.c:815`) blockiert auf IN-Transferende.

## EP0-Threadmodus (`USB_USE_EP0_THREAD`)

- `usbEp0WaitSetup()` (`hal_usb.c:844`) wartet auf neues SETUP.
- `usbEp0Reply()` / `usbEp0Receive()` / `usbEp0Acknowledge()` (`hal_usb.c:880` ff.) kapseln Control-Transfer-Teilschritte.
- `usbEp0Stall()` (`hal_usb.c:901`) setzt EP0 in Error/Stall-Zustand.
- `usbEp0HandleStandardRequest()` (`hal_usb.c:917`) verarbeitet Standard-Requests (GET_STATUS, SET_ADDRESS, GET_DESCRIPTOR, ...).

## ISR-Hilfsmakros

`hal_usb.h` definiert `_usb_isr_invoke_*` Makros, die:

- Driver-Bitmasken (`transmitting`/`receiving`) pflegen,
- optionale Endpoint-Callbacks triggern,
- bei `USB_USE_WAIT` wartende Threads aus ISR-Pfaden resümieren.

## Konfigurationsabhängigkeit

Funktionalität und API-Oberfläche ändern sich stark mit:

- `USB_USE_WAIT` (blocking APIs verfügbar oder nicht),
- `USB_USE_EP0_THREAD` (EP0-Threadpfad statt rein callback-basiert).

## Dokumentationslücken

- LLD-spezifische Transferdetails (FIFO/DMA/Packetization) sind nicht Teil dieses generischen Core-Kapitels.
