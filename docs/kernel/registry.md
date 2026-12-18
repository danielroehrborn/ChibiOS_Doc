# RT-Modul: Thread Registry (`chregistry`)

## Quellen

- `os/rt/include/chregistry.h`
- `os/rt/src/chregistry.c`

## Zweck

`chregistry` verwaltet eine doppelt verkettete Liste aktiver Threads (primär Debug/Inspektionszwecke) und bietet Such-/Iterierfunktionen.

## Kernkomponenten

## Registry-Zugriffsmakros

- `REG_HEADER(oip)` (SMP/Non-SMP unterschiedlich)
- `REG_INSERT(oip, tp)`
- `REG_REMOVE(tp)`

Quelle: `os/rt/include/chregistry.h`.

## Debug-Signatur `ch_debug`

`chregistry.c` exportiert ein ROM-Objekt `ch_debug` mit:

- Versions-/Größeninfos,
- Offsets zentraler Felder in `thread_t`, `ch_system_t`, `os_instance_t`,
- Port-/Instanzmetadaten.

Quelle: `os/rt/src/chregistry.c:76`.

Dieses Objekt ermöglicht externen Debugger-/Tooling-Code, Strukturen robust auszulesen.

## Iteration und Suche

- `chRegFirstThread()` liefert ersten Registry-Eintrag (`os/rt/src/chregistry.c:158`).
- `chRegNextThread(tp)` liefert Nachfolger oder `NULL` (`os/rt/src/chregistry.c:184`).
- Suchfunktionen:
  - `chRegFindThreadByName`
  - `chRegFindThreadByPointer`
  - `chRegFindThreadByWorkingArea`

Quellen:
- `os/rt/src/chregistry.c:225`
- `os/rt/src/chregistry.c:252`
- `os/rt/src/chregistry.c:279`

## Referenzzählerverhalten

Bei dynamischen Threads (`CH_CFG_USE_DYNAMIC`) erhöhen Iterations-/Suchfunktionen Referenzen auf gefundene Threads und geben alte Referenzen kontrolliert frei (über `chThdRelease` in `chRegNextThread`).

## Threadnamen-API

Inline-Helfer in `chregistry.h`:

- `chRegSetThreadName`
- `chRegGetThreadNameX`
- `chRegSetThreadNameX`

Diese sind bei deaktivierter Registry als No-Op bzw. `NULL`-Rückgabe ausgelegt.

## Dokumentationslücken

- Noch kein separates How-to für externe Debuggerintegration mit `ch_debug`-Offsets.
