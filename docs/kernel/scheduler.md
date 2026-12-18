# RT-Modul: Scheduler (`chschd`)

## Quellen

- `os/rt/include/chschd.h`
- `os/rt/src/chschd.c`

## Zweck

`chschd` implementiert Ready-Queue-Management, Sleep/Wakeup und Präemption.

## Wichtige Zustände und Konstanten

Threadzustände (`CH_STATE_*`) und Prioritätskonstanten (`IDLEPRIO`, `NORMALPRIO`, …) sind in `chschd.h` definiert.

## Kern-APIs

- `chSchGoSleepS(newstate)` (`os/rt/src/chschd.c:310`)
- `chSchGoSleepTimeoutS(newstate, timeout)` (`os/rt/src/chschd.c:363`)
- `chSchWakeupS(ntp, msg)` (`os/rt/src/chschd.c:401`)
- `chSchRescheduleS()` (`os/rt/src/chschd.c:462`)
- `chSchIsPreemptionRequired()` (`os/rt/src/chschd.c:489`)
- `chSchDoPreemption()` (`os/rt/src/chschd.c:521`)
- `chSchDoYieldS()` (`os/rt/src/chschd.c:606`)
- `chSchSelectFirst()` (`os/rt/src/chschd.c:631`)

## Kernlogik

## Ready-Einreihung

Interne Varianten:

- `__sch_ready_behind`: hinter Peers gleicher Priorität
- `__sch_ready_ahead`: vor Peers gleicher Priorität

Diese Reihenfolge ist wesentlich für Round-Robin-Verhalten und Fairness.

## Sleep + optional Timeout

- Sleep setzt den aktuellen Thread in Zielzustand, zieht den höchsten Ready-Thread und führt `chSysSwitch`.
- Timeout-Sleep nutzt virtuellen Timer (`__sch_wakeup`) und liefert `MSG_TIMEOUT`.

## Wakeup

`chSchWakeupS` kann:

- nur einreihen (wenn Zielprio nicht höher als aktuelle Prio),
- oder sofort umschalten (wenn Zielprio höher ist).

## Präemption

`chSchIsPreemptionRequired` bewertet Prioritäten + (optional) Quantumzustand.  
`chSchDoPreemption` führt den eigentlichen Wechsel aus und behandelt die Requeue-Position des verdrängten Threads.

## SMP-Hinweis

Bei SMP kann Ready-Machen fremde Instanzen benachrichtigen (`chSysNotifyInstance`-Pfad in `chSchReadyI`/`chSchWakeupS`).

## Dokumentationslücken

- Kein vollständiger Beweis/Modell der Scheduler-Eigenschaften für alle SMP-Interleavings.
