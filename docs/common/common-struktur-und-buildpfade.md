# Common-Subsystem: Struktur und Buildpfade (`os/common`)

## Quellen

- `os/common/oop/oop.mk`
- `os/common/utils/utils.mk`
- `os/common/ports/*/compilers/*/*.mk`
- `os/common/startup/*/compilers/*/*.mk`
- `os/common/abstractions/*/*.mk`
- `os/common/portability/GCC/ccportab.mk`

## Zweck

`os/common` liefert die plattform- und kernelübergreifenden Bausteine:

- Port-/Startup-Infrastruktur,
- externe Header-Sets (CMSIS, Vendor-Device-Headers),
- OOP-/Utility-Subsysteme,
- optionale API-Abstraktionen (CMSIS-RTOS, NASA cFE OSAL/PSP).

## Build-Komposition

Die Buildpfade sind stark moduliert über `.mk`-Bausteine:

- **Port-Makefiles** wählen `chcore.c` + Assemblerkontextdateien je Architektur.
- **Startup-Makefiles** wählen `crt0/1`, Vektorlisten, Include-Pfade, Linkerskriptpfade.
- **Subsystem-Makefiles** (`oop.mk`, `utils.mk`, `cmsis_os.mk`, `cfe_*.mk`) hängen optionale Quellgruppen an.

## OOP-/Utils-Auswahl

- `oop.mk`: modulare Auswahl via `OOPSELECT` (base/referenced/synchronized/streams/printf/scanf).
- `utils.mk`: modulare Auswahl via `UTILSSELECT` (`paths`, `sglob`, `packbits`).

## Portability-Layer

`portability/GCC/ccportab.mk` setzt primär Include-Pfade für compilerabhängige Portierbarkeit; weitere Compilerpfade liegen in den jeweiligen Startup-/Port-Unterbäumen.
