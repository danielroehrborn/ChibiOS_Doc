# Gesamtarchitektur (Phase 2, Implementierungsstand)

Dieses Kapitel beschreibt die übergreifende Architektur auf Basis des aktuell analysierten Quellcodes.

## 1) Schichtenmodell im Repository

1. **Kernel-Schicht**  
   ChibiOS/RT (`os/rt`) liefert Scheduling, Threads, Zeitverwaltung, Synchronisation und Kernsystemdienste (`os/rt/include/ch.h:80` bis `os/rt/include/ch.h:111`).
2. **OS-Library-Schicht**  
   OSLIB wird durch den Kernel eingebunden (`os/rt/include/ch.h:107`) und bereits während Systemstart initialisiert (`os/rt/src/chsys.c:182`).
3. **HAL/XHAL-Schicht**  
   XHAL initialisiert sich über `halInit()` mit eigener Treiber-Initialisierungsreihenfolge (`os/xhal/src/hal.c:56`).
4. **Port-/Board-Schicht**  
   Portabhängiger Code (z. B. ARMv7-M) definiert Kontextaufbau, IRQ-Epilog und Context-Switch-Primitiven (`os/common/ports/ARMv7-M/chcore.h:659`, `os/common/ports/ARMv7-M/chcore.h:737`, `os/common/ports/ARMv7-M/chcore.c:227`).

## 1.1 Klassischer HAL und XHAL im Vergleich (Einordnung)

- Klassischer HAL bindet `board.h` + `halconf.h` ein (`os/hal/include/hal.h:31` bis `os/hal/include/hal.h:32`) und initialisiert über `halInit()` (`os/hal/src/hal.c:56`).
- XHAL bindet `board.h` + `xhalconf.h` ein (`os/xhal/include/hal.h:31` bis `os/xhal/include/hal.h:32`) und nutzt zusätzlich einen zentralen Basistreibermanager (`drvInit()` in `os/xhal/src/hal.c:62`).
- In beiden Stacks folgt auf LLD-Init die treiberweise `HAL_USE_*`-gesteuerte Initialisierung plus `boardInit()`.

## 2) Start- und Initialisierungsablauf

```mermaid
flowchart TD
  A[chSysInit] --> B[ch_system = initializing]
  B --> C[__oslib_init]
  C --> D[chInstanceObjectInit]
  D --> E[ch_system = running]
  E --> F[chSysUnlock]
```

## 2.1 Kernelstart (`chSysInit`)

`chSysInit()` setzt den globalen Systemzustand, initialisiert optionale Subsysteme und erzeugt die erste OS-Instanz (`os/rt/src/chsys.c:154`):

- `ch_system.state = ch_sys_initializing` (`os/rt/src/chsys.c:158`)
- `__oslib_init()` (`os/rt/src/chsys.c:182`)
- `chInstanceObjectInit(&ch0, &ch_core0_cfg)` (`os/rt/src/chsys.c:185`)
- Zustand auf `ch_sys_running` und Unlock (`os/rt/src/chsys.c:188` bis `os/rt/src/chsys.c:189`)

## 2.2 Instanzaufbau (`chInstanceObjectInit`)

Für eine Instanz werden u. a. folgende Kernobjekte gebaut (`os/rt/src/chinstances.c:88`):

- Port-Initialisierung: `port_init(oip)` (`os/rt/src/chinstances.c:108`)
- Ready-Queue-Header: `ch_pqueue_init(&oip->rlist.pqueue)` (`os/rt/src/chinstances.c:111`)
- Virtuelle Timerliste: `__vt_object_init(&oip->vtlist)` (`os/rt/src/chinstances.c:124`)
- Main-Thread als aktueller Thread: `chThdObjectInit(&oip->mainthread, ...)` (`os/rt/src/chinstances.c:148`)
- Idle-Thread (falls aktiviert) wird als normaler Thread erzeugt und gestartet (`os/rt/src/chinstances.c:189`)

## 3) Scheduler-Architektur

Scheduler-Einstiegspunkte und zentrale Zustandsübergänge liegen in `os/rt/src/chschd.c`.

- Schlafen: `chSchGoSleepS()` (`os/rt/src/chschd.c:310`)
- Wecken: `chSchWakeupS()` (`os/rt/src/chschd.c:401`)
- Reschedule: `chSchRescheduleS()` (`os/rt/src/chschd.c:462`)
- Präemptionsentscheidung: `chSchIsPreemptionRequired()` (`os/rt/src/chschd.c:489`)
- Präemptionsausführung: `chSchDoPreemption()` (`os/rt/src/chschd.c:521`)

Die Threadzustände sind als feste Kernelkonstanten definiert (`os/rt/include/chschd.h:61` ff.).

## 4) Kontextwechsel und Interrupt-Integration

- Kernelseitig läuft ein Context Switch über `chSysSwitch(ntp, otp)` (`os/rt/include/chsys.h:270`), das in `port_switch(...)` delegiert.
- Portseitig wird daraus z. B. auf ARMv7-M `__port_switch(...)` (`os/common/ports/ARMv7-M/chcore.h:737`, `os/common/ports/ARMv7-M/chcore.h:788`).
- ISR-Rahmen wird über `CH_IRQ_PROLOGUE()`/`CH_IRQ_EPILOGUE()` abstrahiert (`os/rt/include/chsys.h:112`, `os/rt/include/chsys.h:127`), der Epilog geht portseitig in IRQ-spezifische Preemption-Logik (`os/common/ports/ARMv7-M/chcore.h:700`, `os/common/ports/ARMv7-M/chcore.c:227`).

Auf ARMv7-M wird bei Exception-Exit geprüft, ob Präemption nötig ist (`chSchIsPreemptionRequired()`), und der Rücksprungpfad entsprechend auf `__port_switch_from_isr` umgebogen (`os/common/ports/ARMv7-M/chcore.c:259` bis `os/common/ports/ARMv7-M/chcore.c:261`).

## 4.1 API-Kontextklassen als „Systemaufrufmodell“

RT verwendet kein monolithisches Syscall-API, sondern kontextklassifizierte Kernel-APIs:

- **Thread-Kontext** (`@api`)
- **System-locked Kontext** (`@sclass`)
- **Interrupt-/I-Klasse** (`@iclass`)
- **Any-Context/X-Klasse** (`@xclass`)

Dieses Modell steuert, welche Aufrufe in ISR/Lock-Kontexten zulässig sind (sichtbar in den Funktionsklassen über die Kernelmodule, z. B. Scheduler-, Timer-, Semaphore- und Event-APIs).

## 5) Zeitverwaltung und virtuelle Timer

- Tickhandler: `chSysTimerHandlerI()` (`os/rt/src/chsys.c:262`) ruft `chVTDoTickI()` auf (`os/rt/src/chsys.c:279`).
- Timer setzen/rücksetzen: `chVTDoSetI()` (`os/rt/src/chvt.c:334`), `chVTDoResetI()` (`os/rt/src/chvt.c:394`).
- Timerlauf: `chVTDoTickI()` (`os/rt/src/chvt.c:520`).

Wichtige Konfigurationskopplung:

- Tickless (`CH_CFG_ST_TIMEDELTA > 0`) ist nicht mit Round-Robin-Quantum kombinierbar (`os/rt/include/chvt.h:47`).
- In Tickless-Modus wird Alarmsetzung über `vt_set_alarm()` mit Deadline-Skip-Erkennung abgesichert (`os/rt/src/chvt.c:69`).

## 6) Synchronisation (aktuell analysiert)

- Semaphore-Wartepfad: `chSemWaitS()` (`os/rt/src/chsem.c:221`), Timeout-Variante `chSemWaitTimeoutS()` (`os/rt/src/chsem.c:287`), Signal in I-Klasse `chSemSignalI()` (`os/rt/src/chsem.c:343`).
- Eventpfad: `chEvtSignalI()` (`os/rt/src/chevents.c:340`), Broadcast `chEvtBroadcastFlagsI()` (`os/rt/src/chevents.c:391`), Wait-APIs `chEvtWaitOne()`/`chEvtWaitAny()` (`os/rt/src/chevents.c:477`, `os/rt/src/chevents.c:507`).

## 7) Speicher- und Thread-Lebenszyklus

- Statischer Threadaufbau über Working-Area + `PORT_SETUP_CONTEXT(...)` (`os/rt/src/chthreads.c:409`, `os/rt/src/chthreads.c:572`).
- Dynamische Threads über Heap/Pool: `chThdCreateFromHeap()` und `chThdCreateFromMemoryPool()` (`os/rt/src/chdynamic.c:95`, `os/rt/src/chdynamic.c:158`) mit OSLIB-Allokatoren (`os/oslib/src/chmemheaps.c:227`, `os/oslib/src/chmempools.c`).
- Termination/Warten: `chThdExitS()` (`os/rt/src/chthreads.c:711`), `chThdWait()` (`os/rt/src/chthreads.c:768`).

## 8) Fehlerbehandlung / Diagnose

- Harte Fehler führen in `chSysHalt()` (`os/rt/src/chsys.c:204`) mit dauerhaftem Haltzustand.
- Umfangreiche Safety-/Debug-Checks (z. B. `chDbgAssert`, Konsistenzprüfungen in Queue/Semaphore-Pfaden) sind in vielen Kernpfaden aktiv.

## 9) Konfigurations- und Build-Architektur (einordnung)

- Kernweite Feature-Schalter kommen über `chconf.h` und Restriktionen (`os/rt/include/ch.h:80` bis `os/rt/include/ch.h:83`, `os/rt/include/chrestrictions.h`).
- HAL/XHAL-Feature-Schalter kommen über `xhalconf.h` (`os/xhal/include/hal.h:32`).
- Build-Infrastruktur ist Make-zentriert (`tools/mk/autobuild.mk`), ergänzt um Generator-/Updater-Tooling unter `tools/ftl/` und `tools/updater/`.

Board- und Port-Kopplung läuft über:

- `board.h`/`board.c` je Demo/Board,
- MCU-/HAL-Konfigurationsheader (`mcuconf`/`xmcuconf`, `halconf`/`xhalconf`),
- Port-/LLD-Auswahl im jeweiligen Buildpfad.

## 10) Bekannte Lücken (Phase 2 noch offen)

- Portübergreifende Detailanalyse (ARMv6/ARMv7-ALT/ARMv8/andere Architekturen) ist noch nicht abgeschlossen.
- Detaillierte Analyse von Mutex/Condvar/Message internen Sonderfällen folgt in separaten Moduldokumenten.
- HAL-klassisch (`os/hal`) und STM32-LLD-Pfade sind noch nicht auf derselben Detailtiefe wie der RT-Kernel dokumentiert.
