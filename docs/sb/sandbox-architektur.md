# SB-Subsystem: Architektur und Laufzeitpfade (`os/sb`)

## Quellen

- `os/sb/host/sb.h`
- `os/sb/host/sbhost.h`
- `os/sb/host/sbhost.c`
- `os/sb/host/sbsyscall.c`
- `os/sb/vio/sbvio.h`
- `os/sb/vio/sbvio.c`
- `os/sb/user/sbuser.h`

## Zweck

Das SB-Subsystem kapselt die Ausführung unprivilegierter Sandboxes auf ARM-MPUs:

- Host-seitiges Sandbox-Objekt und Start/Exec-Pfade,
- Syscall-/SVC-Dispatch zwischen Sandbox und Host,
- optionale Integrationen für VFS, VRQ und VIO,
- User-seitige API-Wrapper (`svc`-Makros).

## Architekturbausteine

1. **Host-Core (`host/`)**
   - `sb_class_t` als Laufzeitobjekt inkl. Regionen, Thread, optional VFS/VIO/VRQ.
   - `sbStart`, `sbExecStatic`, `sbExecDynamic`, `sbSendMessageTimeout`.
2. **Syscall-Schicht**
   - `sbsyscall.c` stellt den SVC-Dispatch mit Handler-Matrix bereit.
3. **Virtual I/O (`vio/`)**
   - `vio_conf_t` beschreibt virtualisierte Einheiten (ADC/ETH/GPT/GPIO/I2C/SPI/UART).
   - `__sb_vio_cleanup` stoppt/entkoppelt gebundene Treiber beim Sandbox-Ende.
4. **User-API (`user/`)**
   - `sbuser.h` definiert Parameterblock, Zeit-/Eventtypen und `__syscall*`-Makros.

## Implementierungsbeobachtungen

- `sb.h` erzwingt umfangreiche Compile-Time-Voraussetzungen (Port, Lizenz, Kernel-Optionen).
- `sbhost.c` enthält MPU-Regionsaufbereitung mit architekturspezifischen Pfaden (ARMv7-M/ARMv8-M).
- VFS-Kopplung ist optional und basiert auf direkt zugewiesenem `vfs_driver_c` (kein automatisches Wrapping).

## Offene Vertiefungspunkte

- Detaillierte Dokumentation einzelner Host-APIs (`sbapi.c`, `sbvrq.c`, `sbposix.c`).
- End-to-End-Ablauf von konkreten Sandbox-Apps in `os/sb/apps`.
