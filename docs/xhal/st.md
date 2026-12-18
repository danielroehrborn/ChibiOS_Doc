# XHAL-Modul: ST (System Timer, `hal_st`)

## Quellen
- `os/xhal/include/hal_st.h`
- `os/xhal/src/hal_st.c`

## Zweck
Gemeinsame System-Timer-/Alarm-Abstraktion im XHAL-Bereich.

## Kern-APIs
- `stInit`, `stBind`, `stGetCounter`
- Alarm: `stStartAlarm`, `stStopAlarm`, `stSetAlarm`, `stGetAlarm`, `stIsAlarmActive`, `stSetCallback`
- Multi-Alarm: `stBindAlarmN`, `stStartAlarmN`, `stStopAlarmN`, `stSetAlarmN`, `stGetAlarmN`, `stIsAlarmActiveN`

## Verhalten
- Stellt dieselbe ST-Kernfunktionalität wie im klassischen HAL bereit und wird in XHAL mitgenutzt.

