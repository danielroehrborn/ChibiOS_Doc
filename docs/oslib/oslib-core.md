# OSLIB-Core (`os/oslib`)

## Quellen

- `os/oslib/include/chlib.h`
- `os/oslib/oslib.mk`
- `os/oslib/src/chmemcore.c`
- `os/oslib/src/chmemheaps.c`
- `os/oslib/src/chmempools.c`
- `os/oslib/src/chmemchecks.c`
- `os/oslib/src/chfactory.c`

## Zweck

OSLIB ergänzt RT/NIL um höhere Laufzeitbausteine:

- Speichermanagement (Core/Heap/Pools),
- Interthread-Container (Mailbox, Pipe, FIFOs, Caches),
- Delegates/Jobs,
- optionale Objektfabrik mit Namensregistry.

## Initialisierung und Gating

`chlib.h` validiert Konfigurations-/Lizenzoptionen und ruft in `__oslib_init()` abhängig von Flags:

- `__core_init()` (Memcore),
- `__heap_init()` (Heap),
- `__factory_init()` (Objektfabrik).

`oslib.mk` steuert Quellmodule per `CH_CFG_USE_*`-Flags aus `chconf.h`.

## Speicherkern

`chmemcore.c` implementiert den linearen Core-Allocator:

- Allokation von Base aufwärts (`chCoreAllocFromBase[I]`),
- Allokation von Top abwärts (`chCoreAllocFromTop[I]`),
- integerbasierte Overflow-/Bounds-Checks vor Pointerbildung.

Der Memcore dient als Fundament für Heap/Pools und optionale weitere Allocatorpfade.

## Erweiterte Subsysteme

- `chmemheaps.c`: variabler Heap-Allocator (`chHeap*`).
- `chmempools.c`: feste Blockpools (`chPool*`, `chGuardedPool*`).
- `chmemchecks.c`: Lesbar-/Schreibbar-/Containment-Prüfungen.
- `chfactory.c`: benannte dynamische Objekte mit Referenzzählung und Freigabe-APIs.

## Kompatibilität

OSLIB ist für RT und NIL ausgelegt; `chlib.h` erzwingt explizit Einbindung nach `ch.h`.
