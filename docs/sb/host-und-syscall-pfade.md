# SB Host- und Syscall-Pfade (`os/sb/host`)

## Quellen

- `os/sb/host/sbhost.h`
- `os/sb/host/sbhost.c`
- `os/sb/host/sbsyscall.h`
- `os/sb/host/sbsyscall.c`
- `os/sb/host/sbapi.h`
- `os/sb/common/sbsysc.h`

## Host-Lifecycle-APIs

Zentrale Host-Einstiegspunkte (Deklaration in `sbhost.h`, Implementierung in `sbhost.c`):

- `sbObjectInit()` initialisiert ein Sandbox-Objekt.
- `sbStart()` startet die Sandbox-Thread-Ausführung.
- `sbExecStatic()` lädt/exec't eine ELF in statisch zugewiesene Regionen.
- `sbExecDynamic()` ist der dynamische Exec-Pfad (falls aktiviert).
- `sbSendMessageTimeout()` stellt Host→Sandbox-Nachrichtenübergabe bereit.

Zusatz-Helfer:

- `sbSetRegion()` setzt MPU-Regionseinträge im Objekt.
- `sbSetFileSystem()` bindet einen VFS-Root-Treiber direkt ein.
- `sbSetVirtualIO()` bindet eine VIO-Konfiguration ein.

## Syscall-Dispatcher

`sbsyscall.c` bildet den SVC-Dispatch:

- Für alle `SB_SVC0..255` werden Handler-Makros aufgelöst.
- Nicht gesetzte Slots fallen auf `sb_undef_handler` (`CH_RET_ENOSYS`) zurück.
- `sb_fastcalls[]` enthält Fastcall-Slots `0..127`.
- `sb_syscalls[]` enthält Syscall-Slots `128..255`.

### Entry-/Return-Pfade

- `__port_do_syscall_entry()`:
  - sichert unprivilegierten Kontext (`u_psp`),
  - baut privilegierten Return-Kontext auf,
  - springt in `__sb_dispatch_syscall`.
- `__port_do_syscall_return()`:
  - stellt PSP wieder her,
  - integriert optional VRQ-Pending-Handling.
- `__port_do_fastcall_entry()` ruft direkt `sb_fastcalls[n]`.

## API-/Opcode-Zuordnung

`sbsysc.h` legt die numerische ABI fest:

- Fastcalls u. a. `SB_FASTC_GET_SYSTIME`, `SB_FASTC_VRQ_*`, `SB_FASTC_VIO_*`.
- Syscalls u. a. `SB_SYSC_POSIX`, `SB_SYSC_EXIT`, `SB_SYSC_SLEEP`, `SB_SYSC_LOADELF`, `SB_SYSC_VIO_*`, `SB_SYSC_VRQ_*`.

Diese Konstantschnittstelle ist der Contract zwischen Host (`os/sb/host`) und User (`os/sb/user`).
