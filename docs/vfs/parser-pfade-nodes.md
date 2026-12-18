# VFS Parser/Pfade/Nodes (`os/vfs`)

## Quellen

- `os/vfs/include/vfsparser.h`
- `os/vfs/src/vfsparser.c`
- `os/vfs/include/vfspaths.h`
- `os/vfs/src/vfspaths.c`
- `os/vfs/include/vfsnodes.h`
- `os/vfs/src/vfsnodes.c`
- `os/vfs/include/vfsbuffers.h`
- `os/vfs/src/vfsbuffers.c`

## Parser-Bausteine

`vfsparser` liefert schlanke Parser-Primitiven:

- `vfs_parse_match_separator()`
- `vfs_parse_match_end()`

Diese Funktionen werden von Treiber-/Pfadlogik verwendet, um Token-/Pfadgrenzen robust zu prüfen.

## Pfadfunktionen

`vfspaths` stellt Normalisierungs- und Kompositionsfunktionen bereit:

- Append/Prepend/Separator/Extension,
- Elementextraktion (`copy/get/match_element`),
- `vfs_path_normalize`,
- `vfs_path_make_absolute`.

Separator-Konvention ist `/` (`vfs_path_is_separator`).

## Node-Klassen

`vfsnodes` modelliert die Laufzeitobjekte:

- `vfs_node_c` (Basisknoten, `stat`),
- `vfs_directory_node_c` (`first`/`next`),
- `vfs_file_node_c` (`read`/`write`/`setpos`/`getpos`/`getstream`).

Merkmale:

- Referenzzählung über `referenced_object`,
- Posix-kompatible Modus-/Seek-Makros (`VFS_MODE_*`, `VFS_SEEK_*`),
- Random-Stream-Interface für File-Nodes.

## Buffer-Manager

`vfsbuffers` initialisiert und verwaltet Shared-Buffer-Pools für VFS-Operationen mit variablem Speicherbedarf (z. B. Dirent-Zusammenbau).
