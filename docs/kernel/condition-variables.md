# RT-Modul: Condition Variables (`chcond`)

## Quellen

- `os/rt/include/chcond.h`
- `os/rt/src/chcond.c`

## Zweck

`chcond` implementiert Condition Variables als Monitor-Erweiterung zu Mutexen.

Wichtige Compile-Time-Bedingung:  
`CH_CFG_USE_CONDVARS` erfordert `CH_CFG_USE_MUTEXES` (`os/rt/include/chcond.h`).

## Datenstruktur

`condition_variable_t` enthält eine Thread-Queue (`queue`) der wartenden Threads.

## Signalisierung

- `chCondSignalI`: weckt genau einen wartenden Thread mit `MSG_OK`.
- `chCondBroadcastI`: weckt alle wartenden Threads mit `MSG_RESET`.

Quellen:
- `os/rt/src/chcond.c:141`
- `os/rt/src/chcond.c:179`

Die unterschiedliche Wakeup-Message erlaubt die Unterscheidung zwischen Signal und Broadcast.

## Warten (mit Mutex-Freigabe)

## `chCondWaitS`

Quelle: `os/rt/src/chcond.c:235`

Ablauf:

1. aktueller Thread muss mindestens einen Mutex besitzen (`chMtxGetNextMutexX`).
2. „oberster“ Mutex wird via `chMtxUnlockS` freigegeben.
3. Thread wird in Condvar-Queue eingereiht und schläft (`CH_STATE_WTCOND`).
4. Nach Wakeup wird derselbe Mutex wieder per `chMtxLockS` genommen.

## `chCondWaitTimeoutS`

Quelle: `os/rt/src/chcond.c:323`

- analog, aber mit Timeout.
- Wichtiger Unterschied: bei `MSG_TIMEOUT` wird der Mutex **nicht** erneut genommen (explizit dokumentiert).

## Kontextmodell

- API-Varianten (`api`, `sclass`, `iclass`) folgen Kernelkonvention:
  - `...I` ohne implizite Reschedule
  - `...S` in System-Lock-Kontext
  - Wrapper ohne Suffix mit Lock/Unlock-Hülle

## Dokumentationslücken

- Kein separates Deadlock-/Spurious-Wakeup-Pattern-Kapitel; Nutzungsmuster folgt im übergeordneten Kernelleitfaden.
