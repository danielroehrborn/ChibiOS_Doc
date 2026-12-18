# RT-Modul: System (`chsys`)

## Quellen

- `os/rt/include/chsys.h`
- `os/rt/src/chsys.c`

## Zweck

`chsys` enthält globale Kernel-Systemdienste:

- Systemstart/-halt,
- Lock/Unlock- und ISR-Rahmen-Makros,
- Tick-Handler-Einstieg,
- zentrale Context-Switch-Delegation in den Port-Layer.

## Globale Kernobjekte

- `ch_system` als globales Root-Objekt (`os/rt/src/chsys.c`).
- Instanzobjekte (`ch0`, optional weitere Cores) inkl. Konfigurationen (`ch_core0_cfg`, `ch_core1_cfg`).

## Kern-APIs

- `chSysWaitSystemState(state)` (`os/rt/src/chsys.c:137`): Busy-Wait auf Zielzustand.
- `chSysInit()` (`os/rt/src/chsys.c:154`): setzt System auf `initializing`, initialisiert OSLIB/Instanz, wechselt zu `running`.
- `chSysHalt(reason)` (`os/rt/src/chsys.c:204`): Haltpfad mit Trace/Hook und Endlosschleife.
- `chSysGetIdleThreadX()` (`os/rt/src/chsys.c:243`): Zugriff auf Idle-Thread.
- `chSysTimerHandlerI()` (`os/rt/src/chsys.c:262`): Quantum-/Profiling-Update + `chVTDoTickI`.
- `chSysRestoreStatusX(sts)` (`os/rt/src/chsys.c:324`): rekursiver Lockstatus-Restore (portabhängig).

## Kritische Makros/Funktionen in `chsys.h`

- IRQ-Rahmen:
  - `CH_IRQ_PROLOGUE`
  - `CH_IRQ_EPILOGUE`
- Kernel-Locks:
  - `chSysLock` / `chSysUnlock`
  - `chSysLockFromISR` / `chSysUnlockFromISR`
- Context Switch:
  - `chSysSwitch(ntp, otp)` delegiert zu `port_switch`.

## Port-/Architekturkopplung

`chsys` ist die Brücke zu Port-Primitiven (`port_*`), z. B.:

- `port_lock`, `port_unlock`,
- `port_disable`/`port_enable`,
- `port_switch`,
- IRQ-Prolog/Epilog-Hooks.

Die genaue Semantik dieser Primitiven ist portabhängig.

## Dokumentationslücken

- Kein vollständiger portübergreifender Vergleich der `port_*`-Implementierungen in diesem Kapitel.
