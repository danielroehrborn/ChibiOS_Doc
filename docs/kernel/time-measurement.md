# RT-Modul: Time Measurement (`chtm`)

## Quellen
- `os/rt/src/chtm.c`

## Zweck
Laufzeitmessung (best/worst/last/count/cumulative) für Threads/Kernabschnitte.

## Kern-APIs
- `chTMObjectInit`, `chTMObjectDispose`
- `chTMStartMeasurementX`, `chTMStopMeasurementX`
- `chTMChainMeasurementToX`

## Verhalten
- Nutzt Realtime-Counter und zentralen Offset (`ch_system.tmc.offset`).
- Chaining erlaubt stop/start mit identischem Zeitstempel bei Kontextwechseln.

