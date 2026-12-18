# HAL-Modul: ST (System Timer, `hal_st`)

## Quellen
- `os/hal/include/hal_st.h`
- `os/hal/src/hal_st.c`

## Zweck
Abstraktion des Systemtimers inkl. Alarmverwaltung (auch Multi-Alarm-Varianten).

## Kern-APIs
- `stInit`, `stBind`, `stGetCounter`
- Alarm: `stStartAlarm`, `stStopAlarm`, `stSetAlarm`, `stGetAlarm`, `stIsAlarmActive`, `stSetCallback`
- Mehrkanal-Alarm: `stBindAlarmN`, `stStartAlarmN`, `stStopAlarmN`, `stSetAlarmN`, `stGetAlarmN`, `stIsAlarmActiveN`

## Verhalten
- Kapselt gemeinsame ST-Funktionen oberhalb der Port-/LLD-spezifischen Timerimplementierung.

