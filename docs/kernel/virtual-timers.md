# RT-Modul: Virtual Timers / Zeit (`chvt`)

## Quellen

- `os/rt/include/chvt.h`
- `os/rt/src/chvt.c`

## Zweck

`chvt` liefert:

- Systemzeitzugriff,
- Delta-Listen-basierte virtuelle Timer,
- Tick- und Tickless-Verarbeitung,
- optionale monotone Timestamps.

## Zentrale APIs

- `chVTObjectInit` (`os/rt/src/chvt.c:279`)
- `chVTDoSetI` (`os/rt/src/chvt.c:334`)
- `chVTDoSetContinuousI` (`os/rt/src/chvt.c:370`)
- `chVTDoResetI` (`os/rt/src/chvt.c:394`)
- `chVTGetRemainingIntervalI` (`os/rt/src/chvt.c:480`)
- `chVTDoTickI` (`os/rt/src/chvt.c:520`)
- `chVTGetTimeStampI` (`os/rt/src/chvt.c:682`)

## Konfigurationskopplung

`chvt.h` erzwingt u. a.:

- `CH_CFG_ST_TIMEDELTA == 0` (tick-basiert) oder `>1` (tickless),
- kein `CH_CFG_TIME_QUANTUM > 0` bei Tickless.

## Timerverwaltung

Die Timer liegen in einer Delta-Liste:

- Einfügen via `vt_enqueue`,
- Entfernen/Neuplanung via `chVTDoResetI`,
- Abarbeitung im Tickhandler `chVTDoTickI`.

Bei Tickless wird zusätzlich Alarm-Programmierung gegen Deadline-Skips abgesichert (`vt_set_alarm`, `vt_insert_first`).

## Callback-Kontext

Timer-Callbacks werden in `chVTDoTickI` außerhalb des ISR-Locks aufgerufen und danach wieder in den Lock zurückgekehrt, um Jitter zu reduzieren.

## Timestamp-Pfad

`chVTGetTimeStampI` erzeugt monotone Zeitstempel auf Basis der Systemzeit (mit Annahmen zur Aufruffrequenz vor Wraparound).

## Dokumentationslücken

- Noch kein separates Kapitel zu Upper-Bounds für Callback-Latenz in Tickless mit hoher Callback-Dichte.
