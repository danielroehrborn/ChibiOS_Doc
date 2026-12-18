# XHAL-Modul: RTC (`hal_rtc`)

## Quellen

- `os/xhal/include/hal_rtc.h`
- `os/xhal/src/hal_rtc.c`

## Zweck

XHAL-RTC kombiniert:

- klassischen RTC-Zugriff (Set/Get DateTime, Alarme),
- 64-bit Zeitdarstellung (`rtc_time64_t`),
- robuste Konvertierungen zwischen civil date/time und UTC-Sekunden/Nanosekunden.

## Lokale Kernalgorithmen

`hal_rtc.c` enthält eigene Hilfsfunktionen:

- Leap-Year-/Month-Length-Berechnung,
- `rtc_days_from_civil` / `rtc_civil_from_days`,
- DOW-Encoding (`rtc_encode_day_of_week`),
- Eingabevalidierung (`rtc_datetime_is_valid`).

Diese bilden die Basis für:

- `rtcConvertDateTimeToTime64`
- `rtcConvertTime64ToDateTime`

## Treiberklassenintegration

- Objektinit: `__rtc_objinit_impl` (Eventflags initialisieren).
- Start/Stop/Config/Alarmpfade delegieren in `rtc_lld_*` (über die Driver-Methoden).

## Kern-APIs

- `rtcSetDateTime` / `rtcGetDateTime[X]`
- `rtcSetTime64` / `rtcGetTime64[X]`
- `rtcSetAlarm` / `rtcGetAlarm`
- `rtcConvertDateTimeToTime64`
- `rtcConvertTime64ToDateTime`

## Besondere Validierung

- Konvertierungen liefern `HAL_RET_CONFIG_ERROR` bei ungültigen Werten.
- Untergrenzen (z. B. Basisjahr) werden explizit geprüft.

## Dokumentationslücken

- Genauigkeit, Kalibrierung und Alarmauflösung sind LLD-/MCU-spezifisch.
