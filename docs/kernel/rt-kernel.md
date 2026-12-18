# ChibiOS/RT Kernel (`os/rt`) – Architektur und Kernabläufe

## Modulzweck

`os/rt` implementiert den präemptiven Kernel mit:

- Threadverwaltung
- Scheduler/Ready-Listen
- Zeitbasis und virtuelle Timer
- Synchronisationsprimitiven
- Kontext-/Interrupt-Abstraktion über Port-Layer

Zentrale Header-Aggregation: `os/rt/include/ch.h`.

## Wichtige Datenstrukturen

## `thread_t` (`struct ch_thread`)

Definiert in `os/rt/include/chobjects.h:166`.  
Wesentliche Felder:

- `hdr` (Listen-/Queue-/Prio-Queue-Knoten)
- `ctx` (Portkontext)
- `owner` (OS-Instanz)
- `wabase`/`waend` (Stack-/WA-Grenzen)
- `state`, `flags`
- zustandsabhängige Union `u` (z. B. `rdymsg`, `wtobjp`, `ewmask`, ...)

Zusatzfelder sind featureabhängig (`CH_CFG_USE_*`).

## `ready_list_t`

Definiert in `os/rt/include/chobjects.h:373`:

- Prio-Queue-Header `pqueue`
- `current` (laufender Thread)

## `ch_system_t`

Globalzustand in `os/rt/include/chobjects.h:485`:

- `state` (`ch_sys_uninit` … `ch_sys_halted`)
- `instances[PORT_CORES_NUMBER]`
- optionale globale Registry-/RFCU-/TM-Felder

## Threadzustände

Zustandswerte `CH_STATE_*` liegen in `os/rt/include/chschd.h:61` ff.  
Beispiele:

- `CH_STATE_READY`
- `CH_STATE_CURRENT`
- `CH_STATE_WTSEM`
- `CH_STATE_SLEEPING`
- `CH_STATE_FINAL`

## Initialisierungspfad (RT-Kernel)

1. `chSysInit()` startet den Kernel (`os/rt/src/chsys.c:154`).
2. Systemzustand -> `ch_sys_initializing` (`os/rt/src/chsys.c:158`).
3. OSLIB-Init (`os/rt/src/chsys.c:182`).
4. Instanzaufbau (`chInstanceObjectInit`) (`os/rt/src/chsys.c:185`).
5. Zustand -> `ch_sys_running` (`os/rt/src/chsys.c:188`).

`chInstanceObjectInit()` baut Instanzinterna (Port, Ready-Queue, VT, Main-/Idle-Threads) auf (`os/rt/src/chinstances.c:88`).

## Scheduler-Mechanik

## Ready-Machen

- `chSchReadyI(tp)` (`os/rt/src/chschd.c:248`) markiert Thread `READY` und reiht ihn prio-sortiert ein.
- Interne Varianten:
  - hinter Peers gleicher Prio (`__sch_ready_behind`)
  - vor Peers gleicher Prio (`__sch_ready_ahead`)

## Schlafen

- `chSchGoSleepS(newstate)` (`os/rt/src/chschd.c:310`) setzt den laufenden Thread in Wartestatus, nimmt den höchsten Ready-Thread und führt `chSysSwitch`.

## Wecken

- `chSchWakeupS(ntp, msg)` (`os/rt/src/chschd.c:401`) setzt Wakeup-Message und schaltet ggf. sofort auf den geweckten Thread um, wenn dessen Priorität höher ist.

## Präemption

- Entscheidung: `chSchIsPreemptionRequired()` (`os/rt/src/chschd.c:489`)
- Ausführung: `chSchDoPreemption()` (`os/rt/src/chschd.c:521`)

Round-Robin berücksichtigt `ticks` nur wenn `CH_CFG_TIME_QUANTUM > 0`.

## Thread-Lebenszyklus

## Erzeugen

- Objektbasis: `chThdObjectInit()` (`os/rt/src/chthreads.c:115`) setzt Startzustand `CH_STATE_WTSTART`.
- Suspended-Create: `chThdCreateSuspendedI()` (`os/rt/src/chthreads.c:381`)
  - legt `thread_t` im oberen Teil der Working Area an,
  - ruft `PORT_SETUP_CONTEXT(...)` zur architekturspezifischen Kontextinitialisierung.
- Running-Create: `chThdCreate()` (`os/rt/src/chthreads.c:490`) erzeugt und weckt unmittelbar.

## Beenden/Warten

- Exit: `chThdExitS(msg)` (`os/rt/src/chthreads.c:711`) setzt Exit-Code, weckt Waiter, wechselt in `CH_STATE_FINAL`.
- Join-artiges Warten: `chThdWait(tp)` (`os/rt/src/chthreads.c:768`) blockiert bis Finalzustand und liefert Exit-Code.

## Sleep/Suspend/Resume

- `chThdSleep()` (`os/rt/src/chthreads.c:862`)
- `chThdSuspendTimeoutS()` (Suspend mit Timeout)
- `chThdResumeI()` (`os/rt/src/chthreads.c:999`) kann ISR-sicher ohne direkte Reschedule arbeiten.

## Zeitverwaltung und Timer

- Tickhandler: `chSysTimerHandlerI()` (`os/rt/src/chsys.c:262`) dekrementiert Quantum/Profiling und ruft `chVTDoTickI()`.
- Timeroperationen:
  - Setzen `chVTDoSetI()` (`os/rt/src/chvt.c:334`)
  - Rücksetzen `chVTDoResetI()` (`os/rt/src/chvt.c:394`)
  - Tick-Verarbeitung `chVTDoTickI()` (`os/rt/src/chvt.c:520`)

Die Callbackausführung geschieht außerhalb des ISR-Locks und wird danach erneut gesperrt (Jitter-Reduktion; siehe `chVTDoTickI`-Implementierung).

## Synchronisationspfade (ausgewählt)

## Semaphore

- Wait: `chSemWaitS()` (`os/rt/src/chsem.c:221`)
- Wait mit Timeout: `chSemWaitTimeoutS()` (`os/rt/src/chsem.c:287`)
- ISR-Signal: `chSemSignalI()` (`os/rt/src/chsem.c:343`)

Semaphorinterne Konsistenz (`cnt` vs Queue-Füllung) wird laufend per Assert abgesichert.

## Events

- Signal: `chEvtSignalI()` (`os/rt/src/chevents.c:340`)
- Broadcast: `chEvtBroadcastFlagsI()` (`os/rt/src/chevents.c:391`)
- Warten: `chEvtWaitOne()` (`os/rt/src/chevents.c:477`), `chEvtWaitAny()` (`os/rt/src/chevents.c:507`)

## Interrupt-/Port-Grenze

- Kernel-Makros:
  - `CH_IRQ_PROLOGUE` (`os/rt/include/chsys.h:112`)
  - `CH_IRQ_EPILOGUE` (`os/rt/include/chsys.h:127`)
  - `chSysSwitch` (`os/rt/include/chsys.h:270`)
- Beispiel ARMv7-M:
  - `PORT_SETUP_CONTEXT` (`os/common/ports/ARMv7-M/chcore.h:659`)
  - `port_switch`/`__port_switch` (`os/common/ports/ARMv7-M/chcore.h:737`, `os/common/ports/ARMv7-M/chcore.h:788`)
  - IRQ-Epilog mit Präemptionsprüfung (`os/common/ports/ARMv7-M/chcore.c:227`, `os/common/ports/ARMv7-M/chcore.c:259`)

## Ablaufdiagramme

## Thread-Erzeugung und Start

```mermaid
flowchart TD
  A[chThdCreate] --> B[chSysLock]
  B --> C[chThdCreateSuspendedI]
  C --> D[chThdObjectInit]
  D --> E[PORT_SETUP_CONTEXT]
  E --> F[chSchWakeupS]
  F --> G[chSysSwitch optional]
  G --> H[chSysUnlock]
```

## Sleep/Timeout/Wakeup

```mermaid
flowchart TD
  A[chSemWaitTimeoutS oder anderer Wait] --> B[chSchGoSleepTimeoutS]
  B --> C[chVTDoSetI mit __sch_wakeup]
  C --> D[chSchGoSleepS]
  D --> E[Thread blockiert]
  E --> F{Signal oder Timeout}
  F -->|Signal| G[chSchWakeupS/chSchReadyI]
  F -->|Timeout| H[__sch_wakeup setzt MSG_TIMEOUT]
  G --> I[READY/CURRENT]
  H --> I
```

## Dokumentationslücken

- Mutex-/Condvar-/Message-Implementierungsdetails sind noch nicht vollständig in dieses Kapitel integriert.
- SMP-spezifische Remote-Ready/Notify-Pfade sind erst auf Grundniveau erfasst.
