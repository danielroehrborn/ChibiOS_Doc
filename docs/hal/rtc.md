# HAL-Modul: RTC (`hal_rtc`)

## Quellen

- `os/hal/include/hal_rtc.h`
- `os/hal/src/hal_rtc.c`

## Zweck

`hal_rtc` kapselt:

- Basis-RTC-Init/Objektinit,
- Zeit setzen/lesen,
- optionale Alarm- und Callback-Funktionen,
- Zeitkonvertierungen (`RTCDateTime` <-> `struct tm`, FAT-Zeitformat).

## Datenstrukturen und Typen

`RTCDateTime` (Bitfelder, `hal_rtc.h`):

- `year` (Jahre seit `RTC_BASE_YEAR`, default 1980),
- `month`, `day`, `dayofweek`,
- `dstflag`,
- `millisecond` seit Mitternacht.

`RTCDriver` enthält optionale VMT-Anteile (`RTC_HAS_STORAGE`) plus LLD-Felder (`rtc_lld_driver_fields`).

## Kern-APIs

- `rtcInit()` (`hal_rtc.c:71`) -> `rtc_lld_init`.
- `rtcObjectInit()` (`hal_rtc.c:85`) setzt optional VMT.
- `rtcSetTime`/`rtcGetTime` (`hal_rtc.c:108`, `hal_rtc.c:129`) delegieren in LLD.
- Alarme (`RTC_ALARMS > 0`):
  - `rtcSetAlarm` (`hal_rtc.c:152`)
  - `rtcGetAlarm` (`hal_rtc.c:178`)
- Callbacks (`RTC_SUPPORTS_CALLBACKS`):
  - `rtcSetCallback` (`hal_rtc.c:207`)

## Zeitkonvertierungsfunktionen

- `rtcConvertDateTimeToStructTm` (`hal_rtc.c:224`)
  - berechnet `tm_yday` inkl. Schaltjahrbehandlung.
- `rtcConvertStructTmToDateTime` (`hal_rtc.c:265`)
  - schreibt Bitfelder zurück.
- `rtcConvertDateTimeToFAT` (`hal_rtc.c:299`)
  - erzeugt FAT-kompatiblen Timestamp (Sekundenauflösung halbiert, DST-Korrekturpfad enthalten).

## Konfigurations-/LLD-Verträge

`hal_rtc.h` erzwingt nach `hal_rtc_lld.h`:

- `RTC_SUPPORTS_CALLBACKS`
- `RTC_ALARMS`
- `RTC_HAS_STORAGE`

Fehlende Definitionen sind Compile-Errors, d. h. LLD muss die Vertragsmakros liefern.

## Kontext-/Reentranzhinweis

Mehrere RTC-APIs sind laut Modulkommentar „any context“ vorgesehen, die tatsächlichen Reentranzgrenzen sind jedoch LLD-abhängig.

## Dokumentationslücken

- Port-/MCU-spezifische Genauigkeit, Epochengrenzen und Persistenzpfade sind LLD-spezifisch und hier nicht vertieft.
