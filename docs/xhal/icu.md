# XHAL-Modul: ICU (`hal_icu`)

## Quellen

- `os/xhal/include/hal_icu.h`
- `os/xhal/src/hal_icu.c`

## Zweck

XHAL-ICU auf Basis von `hal_cb_driver` für:

- Input-Capture-Start/Stop,
- Width-/Period-Erfassung,
- steuerbare Eventmasken und Callbacksignalisierung.

## Treiberklassenintegration

- Objektinit: `__icu_objinit_impl` (Width/Period/Eventfelder nullen).
- VMT-Overrides:
  - `__icu_start_impl`, `__icu_stop_impl`
  - `__icu_setcfg_impl`, `__icu_selcfg_impl`
  - `__icu_oncbset_impl`

## Kern-APIs

- `icuStartCapture[I]`, `icuStopCapture[I]`
- `icuWaitCapture`
- `icuEnableEvents[I]`, `icuDisableEvents[I]`
- Komfort: `icuEnableNotifications`, `icuDisableNotifications`

## Konfigurationsschalter

- `ICU_USE_CONFIGURATIONS` (Default `FALSE`)
- Eventflags: `ICU_EVENT_WIDTH`, `ICU_EVENT_PERIOD`, `ICU_EVENT_OVERFLOW`

## Verhalten

- Capture-Lifecycle nutzt `ICU_WAITING`/`ICU_ACTIVE`.
- `icuWaitCapture` arbeitet nur bei deaktivierten Notifications.
- Width/Period werden bei erfolgreicher Capture-Wait-Runde aus dem LLD aktualisiert.

## Dokumentationslücken

- Edge-/Filterkonfiguration und Overflow-Semantik kommen aus dem LLD.
