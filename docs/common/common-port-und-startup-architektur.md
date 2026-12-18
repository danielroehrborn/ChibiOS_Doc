# Common Port- und Startup-Architektur

## Quellen

- `os/common/ports/ARMv7-M/chcore.c`
- `os/common/ports/ARMv7-M/compilers/GCC/mk/port.mk`
- `os/common/ports/ARM-common/arm-common.mk`
- `os/common/startup/ARMCMx/compilers/GCC/crt1.c`
- `os/common/startup/ARMCMx/compilers/GCC/mk/startup_stm32g4xx.mk`

## Port-Schicht (`ports/`)

Portdateien implementieren architekturspezifische Kernelkopplung:

- Exception-/PendSV-/SVC-Pfade,
- Kontextwechselhilfen,
- optional FPU-/MPU-/Guard-Page-Initialisierung,
- IRQ-Epilogpfade mit Reschedule-Entscheidung.

Beispiel ARMv7-M:

- `port_init()` konfiguriert IRQ-Grouping, DWT-Cycle-Counter, Vektorprioritäten und optional MPU/FPU.
- `__port_irq_epilogue()` entscheidet zwischen direktem ISR-Exit und Context-Switch-Entry.

## Startup-Schicht (`startup/`)

Startup-Module liefern den C-Runtime-Übergang:

- RAM-Segmente kopieren/nullen (`__init_ram_areas`),
- schwache Hooks (`__cpu_init`, `__early_init`, `__late_init`, `__default_exit`),
- gerätespezifische Auswahl via Startup-Makefiles (`startup_<device>.mk`).

Beispiel `startup_stm32g4xx.mk`:

- bindet `crt1.c`, `crt0_v7m.S`, `vectors.S`,
- setzt Include-Pfade für CMSIS + ST-Device-Headers.

## Zusammenspiel

Startup bereitet Laufzeitumgebung und Vektoren vor; danach übernimmt die Portschicht die Architekturintegration des gewählten Kernels (RT/NIL/SB-Varianten je Portpfad).
