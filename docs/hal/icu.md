# HAL-Modul: ICU (`hal_icu`)

## Quellen

- `os/hal/include/hal_icu.h`
- `os/hal/src/hal_icu.c`

## Zweck

Input-Capture-Treiber für:

- Pulsbreiten- und Periodenerfassung,
- polled Wait-Capture-Pfad,
- optionales Overflow-Scaling,
- Notification-Callbacks.

## Kern-APIs

- `icuInit`, `icuObjectInit`, `icuStart`, `icuStop`
- `icuStartCapture`, `icuStartCaptureI`
- `icuWaitCapture`
- `icuStopCapture`, `icuStopCaptureI`
- `icuEnableNotifications`, `icuDisableNotifications`
- Messwerte: `icuGetWidthX`, `icuGetPeriodX`

## Konfigurationsschalter

- `ICU_USE_OVERFLOW_SCALING` (Default `FALSE`)

## Verhalten

- Capture-Lifecycle nutzt `ICU_WAITING`/`ICU_ACTIVE`.
- `icuWaitCapture` ist nur zulässig bei deaktivierten Notifications.
- ISR-Helfer (`_icu_isr_invoke_*`) steuern Callbackpfade und Zustandsübergänge.

## Dokumentationslücken

- Capture-Edge-Logik, Filter und Timerauflösung sind LLD-/MCU-spezifisch.
