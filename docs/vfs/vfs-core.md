# VFS-Subsystem: Core und API-Fluss (`os/vfs`)

## Quellen

- `os/vfs/include/vfs.h`
- `os/vfs/src/vfs.c`
- `os/vfs/include/vfsdrivers.h`
- `os/vfs/include/vfsnodes.h`
- `os/vfs/src/vfsdrivers.c`
- `os/vfs/src/vfsnodes.c`

## Zweck

ChibiOS VFS stellt eine Posix-ähnliche API oberhalb austauschbarer Treiber bereit:

- Pfad-/Datei-/Verzeichnis-Operationen,
- Referenzzählung für Node-Objekte,
- Treiberabstraktion über `vfs_driver_c` VMT.

## Core-Fluss

1. `vfsInit()` initialisiert Buffer-Manager und aktivierte Treiber (`__drv_*_init`).
2. Globale Wurzel `vfs_root` dient als Einstiegspunkt aller API-Calls.
3. API-Funktionen (`vfsOpen`, `vfsStat`, `vfsMkdir`, …) delegieren in `vfsDrv*`-Methoden.
4. Geöffnete Nodes werden über `vfsClose()` via `roRelease()` freigegeben.

## API-Gruppen

- CWD/Metadaten: `vfsChangeCurrentDirectory`, `vfsGetCurrentDirectory`, `vfsStat`
- Öffnen/Schließen: `vfsOpen`, `vfsOpenDirectory`, `vfsOpenFile`, `vfsClose`
- Mutierende FS-Operationen: `vfsUnlink`, `vfsRename`, `vfsMkdir`, `vfsRmdir`
- Verzeichnisiteration: `vfsReadDirectoryFirst`, `vfsReadDirectoryNext`
- Datei-I/O: `vfsReadFile`, `vfsWriteFile`, `vfsSetFilePosition`, `vfsGetFilePosition`

## Implementierungsbeobachtungen

- `vfs_driver_c` VMT kapselt die Dateisystem-Operationen treiberneutral.
- Unterstützte Open-Flags sind über `VO_*`-Makros in `vfsdrivers.h` definiert.
- Teile der VFS-Treiberschicht sind codegen-basiert (`os/vfs/codegen`).
