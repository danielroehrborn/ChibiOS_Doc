# RT-Modul: Semaphore (`chsem`)

## Quellen

- `os/rt/include/chsem.h`
- `os/rt/src/chsem.c`

## Zweck

`chsem` implementiert zählende Semaphore mit:

- blockierendem Wait,
- Wait mit Timeout,
- Signal (Thread- und ISR-Kontext),
- Reset (inkl. Wakeup-Message),
- atomischer Signal+Wait-Operation.

## Datenstruktur

`semaphore_t` (`os/rt/include/chsem.h`) enthält:

- `queue`: Warteschlange schlafender Threads
- `cnt`: Zählerwert

Zustandsinvariante (laufend geprüft):  
`cnt >= 0` => Queue leer, `cnt < 0` => Queue nicht leer (`os/rt/src/chsem.c` Assertions in Wait/Signal/Reset-Pfaden).

## Queue-Strategie

Die Einreihung wartender Threads ist konfigurationsabhängig:

- bei `CH_CFG_USE_SEMAPHORES_PRIORITY == TRUE`: Prioritätsqueue (`ch_sch_prio_insert`)
- sonst FIFO (`ch_queue_insert`)

Quelle: `sem_insert`-Makro in `os/rt/src/chsem.c:79` ff.

## Kern-APIs und Ablauf

## Initialisierung/Dispose

- `chSemObjectInit(sp, n)` setzt Queue leer und Zähler auf `n`.
- `chSemObjectDispose(sp)` erzwingt leeres Objekt (Queue leer, `cnt >= 0`), optionales Hardening-Zeroing.

## Wait

- `chSemWaitS(sp)` dekrementiert `cnt`.
  - Wenn Ergebnis `< 0`: Thread wird eingereiht, Zustand `CH_STATE_WTSEM`, Sleep via Scheduler.
  - Sonst sofort `MSG_OK`.
- `chSemWaitTimeoutS(sp, timeout)` analog, mit `TIME_IMMEDIATE`-Soforttimeout und `MSG_TIMEOUT`.

Quellen:
- `os/rt/src/chsem.c:221`
- `os/rt/src/chsem.c:287`

## Signal

- `chSemSignal(sp)` erhöht `cnt`; bei `cnt <= 0` wird ein wartender Thread geweckt (`MSG_OK`).
- `chSemSignalI(sp)` ist I-Klasse-Variante ohne implizite Reschedule.

Quellen:
- `os/rt/src/chsem.c:318`
- `os/rt/src/chsem.c:343`

## Reset

- `chSemResetWithMessageI(sp, n, msg)` setzt `cnt = n` und weckt alle wartenden Threads mit `msg`.
- Wrapper:
  - `chSemResetWithMessage(...)` (mit Lock+Reschedule)
  - `chSemReset(...)`/`chSemResetI(...)` senden implizit `MSG_RESET`.

Quellen:
- `os/rt/src/chsem.c:173`
- `os/rt/include/chsem.h` (Inline-Wrapper)

## Atomische Kombioperation

`chSemSignalWait(sps, spw)` signalisiert `sps` und wartet atomisch auf `spw` in einer kritischen Sequenz (`os/rt/src/chsem.c:402`).

## Inline-Helfer

- `chSemFastWaitI` / `chSemFastSignalI` sind schnelle reine Zähleroperationen mit I-Klassen-Vertrag.
- `chSemGetCounterI` liest den Zähler im I-Kontext.

Quelle: `os/rt/include/chsem.h`.

## Kontext- und Synchronisationsregeln

- `S`- und `I`-Varianten trennen explizit Reschedule-Verantwortung.
- ISR-Pfade müssen vor Unlock selbst reschedulen oder auf IRQ-Epilog vertrauen.

## Dokumentationslücken

- Keine separate Laufzeitanalyse der Prioritäts- vs. FIFO-Queue-Performance über reale Lastprofile.
