# RT-Modul: Statistics (`chstats`)

## Quellen
- `os/rt/src/chstats.c`

## Zweck
Kernelstatistiken für IRQ-Anzahl, Context-Switches und kritische Abschnitte.

## Kern-APIs
- `__stats_increase_irq`
- `__stats_ctxswc`
- `__stats_start_measure_crit_thd` / `__stats_stop_measure_crit_thd`
- `__stats_start_measure_crit_isr` / `__stats_stop_measure_crit_isr`

## Verhalten
- Nur aktiv bei `CH_DBG_STATISTICS == TRUE`.
- Verknüpft mit Time-Measurement (`chTM*`) zur Laufzeitmessung.

