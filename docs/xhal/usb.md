# XHAL-Modul: USB (`hal_usb`)

## Quellen

- `os/xhal/include/hal_usb.h`
- `os/xhal/src/hal_usb.c`

## Zweck

XHAL-USB erweitert den klassischen USB-Core um ein **Service/Binder-Modell**:

- mehrere USB-Services können an einen Binder registriert werden,
- Konflikte (Interface-/Endpoint-Masken) werden beim Registrieren geprüft,
- Events/EP0/Transferereignisse werden über Binder an Services verteilt.

## Zentrale Klassen/Interfaces

- `hal_usb_driver_c`
- `hal_usb_service_c`
- `hal_usb_binder_c`
- `hal_usb_service_info_t` (Interface-/Endpoint-Ressourcenbeschreibung)

Quelle: `hal_usb.h`.

## Service/Binder-Architektur

### Service-Seite

- `usbServiceBind` / `usbServiceUnbind`
- Event-Dispatch-Einstiege:
  - `usbServiceResetI`, `usbServiceConfigureI`, `usbServiceInI`, `usbServiceSetup`, ...

### Binder-Seite

- `usbBinderBind`, `usbBinderUnbind`
- `usbBinderRegisterService`, `usbBinderUnregisterService`
- Iteration über registrierte Services (`usbBinderGetFirstServiceX`, ...).

## Konfliktprüfung

Lokale Helfer (`usbbnd_if_conflict`, `usbbnd_service_conflict`) prüfen:

- überlappende Interface-Ranges,
- kollidierende IN-/OUT-Endpoint-Masken.

## Driver-Kern-APIs

Neben Binder/Service-Pfaden bietet XHAL-USB auch klassische Transfer-APIs:

- `usbBind` / `usbUnbind`
- `usbConnectBus` / `usbDisconnectBus`
- `usbInitEndpointI`, `usbDisableEndpointsI`
- `usbStartReceiveI`, `usbStartTransmitI`
- `usbReceive`, `usbTransmit`
- EP0-APIs: `usbEp0WaitSetup`, `usbEp0Reply`, `usbEp0Receive`, `usbEp0Acknowledge`, `usbEp0HandleStandardRequest`

## Eventflags

`USB_FLAGS_*` markieren zentrale Zustands-/Busereignisse:

- `RESET`, `ADDRESS`, `CONFIGURED`, `UNCONFIGURED`, `SUSPEND`, `WAKEUP`, `STALLED`.

## Dokumentationslücken

- Detaillierte Service-Implementierungen (z. B. CDC/Custom-Class) sind in den jeweiligen Service-Modulen zu dokumentieren.
