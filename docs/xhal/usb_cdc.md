# XHAL-Modul: USB CDC Service (`hal_usb_cdc`)

## Quellen

- `os/xhal/include/hal_usb_cdc.h`
- `os/xhal/src/hal_usb_cdc.c`

## Zweck

CDC-ACM-Servicebaustein auf XHAL-USB-Binderbasis:

- Endpoint- und Interface-Metadaten für Binder-Registrierung,
- CDC-Class-Request-Handling (`GET/SET_LINE_CODING`, `SET_CONTROL_LINE_STATE`),
- Event-Dispatch an abgeleitete Services.

## Klassenintegration

- `hal_usb_cdc_service_c` erweitert `hal_usb_service_c`.
- Objektinit: `__cdcsvc_objinit_impl` (Endpoint-Kontexte, Defaults, Line-Coding).
- Service-Lifecycle-Overrides:
  - `__cdcsvc_bind_impl`, `__cdcsvc_unbind_impl`
  - `__cdcsvc_reset_impl`, `__cdcsvc_configure_impl`, `__cdcsvc_unconfigure_impl`
  - `__cdcsvc_suspend_impl`, `__cdcsvc_wakeup_impl`, `__cdcsvc_sof_impl`
  - `__cdcsvc_in_impl`, `__cdcsvc_out_impl`, `__cdcsvc_setup_impl`

## Kern-APIs

- `usbCdcServiceStart`, `usbCdcServiceStop`
- Statusabfragen:
  - `usbCdcServiceGetLineCodingX`
  - `usbCdcServiceGetControlLineStateX`
  - `usbCdcServiceGetConfigX`
  - `usbCdcServiceIsConnectedX`

## Wichtige Konstanten

- CDC-Request-Codes (`CDC_GET_LINE_CODING`, `CDC_SET_LINE_CODING`, …)
- Default-Linecoding (`CDC_DEFAULT_DTE_RATE`, `CDC_DEFAULT_PARITY`, …)

## Verhalten

- Beim Start werden Endpoint-Parameter (`in_params`/`out_params`) auf Serviceinstanz gebunden.
- `__cdcsvc_setup_impl` verarbeitet Class-Requests nur für das konfigurierte Control-Interface.
- Configure/Unconfigure/Suspend/Wakeup pflegen `connected`-Status und rufen abgeleitete Hookmethoden auf.

## Dokumentationslücken

- Konkrete Datenpfadlogik liegt in abgeleiteten Services (z. B. Serial-USB-Wrappern).
