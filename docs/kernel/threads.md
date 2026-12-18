# RT-Modul: Threads (`chthreads`)

## Quellen

- `os/rt/include/chthreads.h`
- `os/rt/src/chthreads.c`

## Zweck

`chthreads` kapselt den Thread-Lebenszyklus:

- Objektinitialisierung,
- Erzeugen/Starten,
- Beenden/Warten,
- Sleep/Yield/Suspend/Resume,
- Thread-Queues.

## Kern-APIs

- `chThdObjectInit` (`os/rt/src/chthreads.c:115`)
- `chThdCreateSuspendedI` (`os/rt/src/chthreads.c:381`)
- `chThdCreate` (`os/rt/src/chthreads.c:490`)
- `chThdExitS` (`os/rt/src/chthreads.c:711`)
- `chThdWait` (`os/rt/src/chthreads.c:768`)
- `chThdSleep` (`os/rt/src/chthreads.c:862`)
- `chThdSleepUntil` (`os/rt/src/chthreads.c:882`)
- `chThdYield` (`os/rt/src/chthreads.c:927`)
- `chThdSuspendTimeoutS` (`os/rt/src/chthreads.c:974`)
- `chThdResumeI` (`os/rt/src/chthreads.c:999`)
- `chThdQueueObjectInit` (`os/rt/src/chthreads.c:1058`)
- `chThdEnqueueTimeoutS` (`os/rt/src/chthreads.c:1116`)

## Erzeugung und Kontextaufbau

`chThdCreateSuspendedI`:

1. validiert Working-Area-Geometrie,
2. legt `thread_t` im oberen WA-Bereich ab,
3. initialisiert Objektfelder,
4. ruft `PORT_SETUP_CONTEXT` für architekturspezifisches initiales Stack/CPU-Context-Setup.

## Beenden und Referenzen

- `chThdExitS` setzt Exit-Code und wechselt in `CH_STATE_FINAL`.
- Bei aktivierter Registry/Refcounting steuert die Referenzzahl, wann ein Thread vollständig freigegeben/ausgetragen wird.
- `chThdWait` wartet auf Finalzustand und liefert Exit-Code.

## Sleep/Suspend/Resume

- Schlafpfade delegieren in Scheduler-Wartezustände.
- Suspend/Resume nutzt `thread_reference_t`.
- Timeout-Suspend liefert `MSG_TIMEOUT` bei Ablauf.

## Queue-Hilfen

`threads_queue_t` unterstützt explizites Enqueue/Dequeue von Threads für Warteprimitive außerhalb dedizierter Sync-Objekte.

## Dokumentationslücken

- Dynamische Erzeugung (`chdynamic`) wird separat dokumentiert; hier nur Kernintegration erwähnt.
