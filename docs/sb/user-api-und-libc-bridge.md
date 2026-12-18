# SB User-API und libc-Bridge (`os/sb/user`)

## Quellen

- `os/sb/user/sbuser.h`
- `os/sb/user/sbuser.c`
- `os/sb/user/lib/syscalls.c`
- `os/sb/user/lib/libdir.c`

## User-ABI-Grundlagen

`sbuser.h` definiert:

- Parameterblock `sb_parameters_t` (`argc/argv/envp`, Heap-/Sandbox-Ende),
- Zeit-/Event-/Message-Typen und Basiskonstanten,
- `__syscall*`-Makros als direkte `svc`-Wrapper.

Die Inline-APIs (`sbOpen`, `sbRead`, `sbWrite`, `sbSleep`, …) sind reine Wrapper auf die in `sbsysc.h` definierten Opcodes.

## newlib-Integration

`lib/syscalls.c` mappt newlib-Reentrancy-Hooks auf SB-APIs:

- `_open_r`, `_close_r`, `_read_r`, `_write_r`, `_lseek_r`, `_stat_r`, `_fstat_r`, …
- Fehler werden über `CH_DECODE_ERROR()` nach `errno` übersetzt.
- `_sbrk_r` begrenzt Heap-Wachstum auf `__sb_parameters.heap_end`.

## POSIX-Verzeichnisfunktionen

`lib/libdir.c` implementiert u. a.:

- `opendir`, `fdopendir`, `readdir`, `closedir`,
- `chdir`, `getcwd`, `unlink`, `rename`, `mkdir`, `rmdir`.

`readdir()` nutzt `_getdents_r` und validiert Record-Längen, bevor Einträge zurückgegeben werden.
