# VFS Codegen und Treiberdetails (`os/vfs`)

## Quellen

- `os/vfs/codegen/modules.xml`
- `os/vfs/codegen/vfs_drivers.xml`
- `os/vfs/codegen/vfs_nodes.xml`
- `os/vfs/codegen/vfs_driver_*.xml`
- `os/vfs/src/vfsdrivers.c`
- `os/vfs/drivers/*/*.c`

## Codegen-Prinzip

VFS basiert auf XML-beschriebenen Klassenmodellen:

- `vfs_drivers.xml` → `vfsdrivers.h/.c`,
- `vfs_nodes.xml` → `vfsnodes.h/.c`,
- `vfs_driver_<backend>.xml` → backend-spezifische Treiberklassen.

`modules.xml` bindet diese Module in den Generatorlauf ein.

## Treiberfamilien im Detail

Backends unter `os/vfs/drivers/`:

- `chfs` (`chfsdrvMount/Unmount/Format`)
- `fatfs` (`ffdrvMount/Unmount`)
- `littlefs` (`lfsdrvMount/Unmount/Format`)
- `overlay` (`ovldrvRegisterDriver/UnregisterDriver`)
- `romfs`
- `streams`
- `tmplfs` (Template/Testtreiber)

Alle implementieren den `vfs_driver_c`-Vertrag (`setcwd/getcwd/stat/opendir/openfile/unlink/rename/mkdir/rmdir`).

## Gemeinsames Verhalten

- `vfsDrvOpen()` versucht zunächst `openfile`; bei `CH_RET_EISDIR` wird auf `opendir` gewechselt (nur bei Read-Only-Zugriff).
- Default-Implementierungen in `vfsdrivers.c` geben `CH_RET_ENOSYS` zurück und definieren den Mindestvertrag für abgeleitete Treiber.
