# SB VIO/VRQ/Posix-Integration (`os/sb`)

## Quellen

- `os/sb/host/sbvrq.h`
- `os/sb/host/sbvrq.c`
- `os/sb/vio/sbvio.h`
- `os/sb/vio/sbvio.c`
- `os/sb/vio/sbvio_*.h`
- `os/sb/vio/sbvio_*.c`
- `os/sb/host/sbposix.h`
- `os/sb/host/sbposix.c`

## VRQ-Modell

Virtuelle IRQs werden über `sb_vrqblock_t` verwaltet:

- Enable-/Pending-Masken (`enmask`, `wtmask`),
- globales VRQ-Statusregister (`isr`),
- Alarm-Timer und per-VRQ-Flags.

Wichtige Host-Operationen:

- `sbVRQSetFlagsI`, `sbVRQTriggerS`, `sbVRQTriggerI`,
- Syscall/Fastcall-Handler `sb_sysc_vrq_*` und `sb_fastc_vrq_*`.

## VIO-Modell

`vio_conf_t` kapselt virtualisierte Einheiten:

- ADC, ETH, GPT, GPIO, I2C, SPI, UART (feature-gated per `VIO_CFG_ENABLE_*`).
- VIO-Callparameter codieren **Unit-ID** und **Subcode** (`VIO_CALL_UNIT`, `VIO_CALL_SUBCODE`).

`sbvio_*.c`-Module implementieren je Familie:

- `sb_sysc_vio_*` (syscall-Pfade),
- `sb_fastc_vio_*` (fastcall-Pfade, falls vorhanden).

`__sb_vio_cleanup()` setzt beim Sandbox-Ende Callback/Argument zurück und stoppt gebundene Treiber.

## Posix-Integration über VFS

`sbposix.c` implementiert die Subcodes aus `SB_POSIX_*`:

- Descriptorverwaltung (`open/close/dup/dup2`),
- Datei-/Verzeichnis-I/O (`read/write/lseek/getdents`),
- Pfadoperationen (`chdir/getcwd/unlink/rename/mkdir/rmdir/stat/fstat`).

Wesentliche Eigenschaften:

- Speicherbereichsprüfung für Pointerparameter über `sbregions`-Checks.
- Referenzzählung von `vfs_node_c` bei Descriptor-Duplizierung.
- FD-Tabelle pro Sandbox (`sb_ioblock_t::vfs_nodes[SB_CFG_FD_NUM]`).
