# Common OOP/Utils/Abstractions

## Quellen

- `os/common/oop/src/oop_base_object.c`
- `os/common/oop/src/oop_referenced_object.c`
- `os/common/oop/src/oop_synchronized_object.c`
- `os/common/oop/src/oop_chprintf.c`
- `os/common/oop/src/oop_chscanf.c`
- `os/common/utils/src/paths.c`
- `os/common/utils/src/sglob.c`
- `os/common/utils/src/packbits.c`
- `os/common/abstractions/cmsis_os/cmsis_os.c`
- `os/common/abstractions/cmsis_os/cmsis_os.h`
- `os/common/abstractions/nasa_cfe/osal/src/osapi.c`
- `os/common/abstractions/nasa_cfe/psp/src/*.c`

## OOP-Bausteine

Die OOP-Schicht stellt codegen-basierte Basisklassen bereit:

- `base_object` (VMT-Grundlage),
- `referenced_object` (Referenzzählung),
- `synchronized_object`,
- Stream- und Formatierungsbausteine (`chprintf`/`chscanf`, Memory/Null-Streams).

## Utility-Bausteine

- `paths.c`: Pfadoperationen (append/prepend/normalize/element parsing),
- `sglob.c`: String-Glob-Matching,
- `packbits.c`: PackBits Encode/Decode.

Diese Utilities werden unabhängig vom HAL-Port in mehreren Subsystemen wiederverwendet.

## Abstraktionslayer

### CMSIS-RTOS Wrapper

`cmsis_os` mappt CMSIS-API auf ChibiOS-Primitiven:

- Kernel-Init/Start,
- Thread-/Timer-/Semaphore-/Queue-Abstraktionen,
- Compile-Time-Abhängigkeiten auf ChibiOS-Featureflags.

### NASA cFE OSAL/PSP

- `osapi.c` implementiert OSAL-APIs gegen ChibiOS-Kern+OSLIB.
- `psp/*.c` ergänzt platform support package (Timer/Memory/Exception/Support).
- Buildeinbindung über `cfe_osal.mk` und `cfe_psp.mk`.

## Einordnung

`os/common` liefert damit sowohl low-level Port/Startup als auch high-level Wiederverwendungsbausteine und externe API-Adapter in einem zentralen Querschnittsbereich.
