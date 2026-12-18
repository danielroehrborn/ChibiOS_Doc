# VFS-Treiberfamilien und Aktivierung (`os/vfs`)

## Quellen

- `os/vfs/include/vfs.h`
- `os/vfs/src/vfs.c`
- `os/vfs/drivers/`
- `os/vfs/codegen/`

## Aktivierungsmodell

Treiber werden über `vfsconf.h`-Schalter aktiviert und in `vfsInit()` initialisiert:

- `VFS_CFG_ENABLE_DRV_OVERLAY` → `__drv_overlay_init()`
- `VFS_CFG_ENABLE_DRV_STREAMS` → `__drv_streams_init()`
- `VFS_CFG_ENABLE_DRV_CHFS` → `__drv_chfs_init()`
- `VFS_CFG_ENABLE_DRV_FATFS` → `__drv_fatfs_init()`
- `VFS_CFG_ENABLE_DRV_LITTLEFS` → `__drv_littlefs_init()`
- `VFS_CFG_ENABLE_DRV_ROMFS` → `__drv_rom_init()`

## Treiberfamilien

- **Overlay**: Union-/Overlay-Ansatz über mehrere Backends.
- **Streams**: Stream-Adapter als VFS-Knoten.
- **CHFS/FATFS/LittleFS/ROMFS**: konkrete Dateisystem-Backends.
- **TemplateFS**: nur Test/Beispiel, standardmäßig deaktiviert.

## Architekturhinweise

- Die VFS-Core-API kennt nur `vfs_driver_c`/`vfs_node_c`; konkrete Backends bleiben austauschbar.
- Treiberinitialisierung ist statisch vorgegeben; Reihenfolge in `vfsInit()` bestimmt Verfügbarkeit beim Systemstart.
