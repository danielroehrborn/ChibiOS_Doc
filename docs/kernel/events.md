# RT-Modul: Events (`chevents`)

## Quellen

- `os/rt/include/chevents.h`
- `os/rt/src/chevents.c`

## Zweck

`chevents` implementiert:

- Pending-Event-Masken pro Thread,
- Event Sources + Event Listeners,
- Signal/Broadcast,
- AND/OR-Warteoperationen,
- Dispatch von Eventbits auf Handler.

## Grundelemente

- `event_source_t`: Liste registrierter Listener
- `event_listener_t`: Zielthread + Eventmaske + Flagfilter
- Makro `EVENT_MASK(eid)` erzeugt Bitmaske

Quelle: `os/rt/include/chevents.h`.

## Listener-Verwaltung

- Registrierung: `chEvtRegisterMaskWithFlags[I]`
- Deregistrierung: `chEvtUnregister`
- Flags pro Listener: `chEvtGetAndClearFlags[I]`

Quellen:
- `os/rt/src/chevents.c:148`
- `os/rt/src/chevents.c:203`
- `os/rt/src/chevents.c:292`

## Signalisierung

## Direktes Thread-Signal

`chEvtSignalI(tp, events)` ORt `events` auf `tp->epending` und weckt nur dann, wenn die aktuelle Wartbedingung erfüllt ist:

- OR-Wait: Zustand `CH_STATE_WTOREVT`
- AND-Wait: Zustand `CH_STATE_WTANDEVT`

Quelle: `os/rt/src/chevents.c:340`.

## Broadcast über Event Source

`chEvtBroadcastFlagsI` iteriert alle Listener:

- ORt `flags` in Listener-Flags,
- signalisiert Listener-Thread bei passendem Flagfilter.

Quelle: `os/rt/src/chevents.c:391`.

## Warte-APIs

- ohne Timeout: `chEvtWaitOne`, `chEvtWaitAny`, `chEvtWaitAll`
- mit Timeout: `chEvtWaitOneTimeout`, `chEvtWaitAnyTimeout`, `chEvtWaitAllTimeout`

Quellen:
- `os/rt/src/chevents.c:477`
- `os/rt/src/chevents.c:572`

Wichtig:

- `WaitOne` liefert nur das niedrigste gesetzte Eventbit (fairness-/prioritätsrelevant für Bitreihenfolge).
- Timeout-Varianten geben `0` bei Ablauf zurück.

## Dispatch

`chEvtDispatch(handlers, events)` iteriert Bits von niedrig nach hoch und ruft je gesetztem Bit den Handler auf.

Quelle: `os/rt/src/chevents.c:442`.

## Konfigurationskopplungen

- `CH_CFG_USE_EVENTS` aktiviert Modul.
- `CH_CFG_USE_EVENTS_TIMEOUT` steuert Timeout-Funktionen und Fallback-Makros.
- `CH_CFG_OPTIMIZE_SPEED` beeinflusst, ob Timeout-lose Varianten direkt kompiliert werden oder via Timeout-Makros abgebildet sind.

## Dokumentationslücken

- Noch kein separates Kapitel zu Listener-Lebenszyklusmustern bei komplexen Broadcast-Topologien.
