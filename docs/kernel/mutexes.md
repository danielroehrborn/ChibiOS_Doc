# RT-Modul: Mutexe (`chmtx`)

## Quellen

- `os/rt/include/chmtx.h`
- `os/rt/src/chmtx.c`

## Zweck

`chmtx` implementiert Mutexe mit:

- Besitzmodell pro Thread,
- optionaler Rekursion (`CH_CFG_USE_MUTEXES_RECURSIVE`),
- vollständiger Priority Inheritance entlang von Abhängigkeitspfaden,
- Unlock in Lock-Reverse-Order.

## Datenstruktur

`mutex_t` enthält:

- `queue`: wartende Threads
- `owner`: aktueller Besitzer oder `NULL`
- `next`: Verkettung in der Besitzerliste (`thread_t::mtxlist`)
- optional `cnt`: Rekursionszähler

Quelle: `os/rt/include/chmtx.h`.

## Kernalgorithmen

## Lock (`chMtxLockS`)

Quelle: `os/rt/src/chmtx.c:172`

Pfad:

1. Falls unbesetzt: Mutex wird dem aktuellen Thread zugeordnet und in `mtxlist` eingehängt.
2. Falls besetzt:
   - rekursiver Fast-Path (wenn erlaubt und Besitzer==aktueller Thread),
   - sonst Priority-Inheritance-Walk über Thread-/Mutex-Abhängigkeiten.
3. Danach Einreihung des wartenden Threads in die Mutex-Queue und Sleep in `CH_STATE_WTMTX`.

Bemerkung: Der PI-Walk reordnet je nach Zielzustand auch andere Queues um (inkl. Ready-Liste, Condvar-/Sem-Queue und bei aktivierter Nachrichtenpriorität `CH_STATE_SNDMSGQ`).

## Unlock (`chMtxUnlockS`)

Quelle: `os/rt/src/chmtx.c:449`

Pfad:

1. Assert: Reverse-Unlock-Reihenfolge (`currtp->mtxlist == mp`).
2. Entfernen aus Besitzerliste.
3. Falls Wartende vorhanden:
   - Recompute der effektiven Priorität aus verbleibenden besessenen Mutexen,
   - Übergabe des Mutex an nächsten Wartenden,
   - Wartenden ready machen.
4. Sonst Owner auf `NULL`.

`chMtxUnlock` ergänzt den S-Pfad um Reschedule/Unlock-Hülle.

## Bulk-Unlock (`chMtxUnlockAllS`)

Quelle: `os/rt/src/chmtx.c:526`

- gibt alle besessenen Mutexe effizient frei,
- weist wartenden Threads ggf. Mutexe direkt zu,
- setzt Thread-Priorität auf `realprio`,
- reschedult einmal am Ende.

## Try-Lock

- `chMtxTryLockS` versucht lockfrei ohne Sleep und ohne PI-Walk.
- bei Rekursion und gleichem Owner wird nur `cnt` erhöht.

Quelle: `os/rt/src/chmtx.c:320`.

## Konfigurationsschalter

- `CH_CFG_USE_MUTEXES`: Modul aktiv.
- `CH_CFG_USE_MUTEXES_RECURSIVE`: Rekursionszähler aktiv.
- Interaktion mit:
  - `CH_CFG_USE_CONDVARS`
  - `CH_CFG_USE_SEMAPHORES_PRIORITY`
  - `CH_CFG_USE_MESSAGES_PRIORITY`

## Kritische Invarianten

- Unlock-Reihenfolge muss LIFO auf der Besitzerliste sein.
- Priority-Inheritance muss Queue-Reihenfolgen konsistent halten.
- Rekursionszähler darf nie negativ/inkonsistent werden.

## Dokumentationslücken

- Noch kein separater Zustandsgraph für den vollständigen PI-Walk über gemischte Wartetypen.
