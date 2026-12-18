# OSLIB IPC- und Runtime-Bausteine

## Quellen

- `os/oslib/src/chmboxes.c`
- `os/oslib/src/chpipes.c`
- `os/oslib/src/chobjcaches.c`
- `os/oslib/src/chdelegates.c`
- `os/oslib/include/chmboxes.h`
- `os/oslib/include/chpipes.h`
- `os/oslib/include/chdelegates.h`
- `os/oslib/include/chjobs.h`

## Mailboxen

`chmboxes.c` implementiert Ringpuffer-basierte Nachrichtenslots:

- Init/Dispose/Reset (`chMBObjectInit`, `chMBObjectDispose`, `chMBReset*`),
- Einfügen vorne/hinten (Post/PostAhead),
- Fetch mit Timeout in Thread- und Systemlock-Kontext.

## Pipes

`chpipes.c` bietet Byte-Streams mit Backpressure:

- Objektinitialisierung/Reset,
- Write-/Read-Operationen mit Timeout,
- geeignet für producer/consumer-artige Datenpfade.

## Object Caches

`chobjcaches.c` stellt Objektcache-Logik über Pools/FIFOs bereit:

- Initialisierung,
- Release-/Read-/Write-Pfade,
- zur Glättung von Allokationskosten in wiederkehrenden Pfaden.

## Delegates

`chdelegates.c` kapselt deferred Funktionsaufrufe:

- Veneer-basierte Aufrufanpassung (`__ch_delegate_fn*`, `chDelegateCallVeneer`),
- Dispatch direkt oder mit Timeout (`chDelegateDispatch*`).

## Einordnung

Diese Bausteine liegen oberhalb der Kernelprimitiven und werden über OSLIB-Featureflags selektiv eingebunden.
