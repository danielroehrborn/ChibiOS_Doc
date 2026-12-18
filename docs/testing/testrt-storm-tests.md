# `testrt` Storm-Tests (IRQ/VT/FPU/WKP)

## Quellen

- Szenarien: [`testrt/IRQ_STORM/`](../../testrt/IRQ_STORM), [`testrt/VT_STORM/`](../../testrt/VT_STORM), [`testrt/FPU_STORM/`](../../testrt/FPU_STORM), [`testrt/WKP_STORM/`](../../testrt/WKP_STORM)
- Beispiel-Entrypoints: [`testrt/IRQ_STORM/main.c`](../../testrt/IRQ_STORM/main.c), [`testrt/WKP_STORM/main.c`](../../testrt/WKP_STORM/main.c)
- Kernlogik: [`testrt/IRQ_STORM/source/irq_storm.c`](../../testrt/IRQ_STORM/source/irq_storm.c), [`testrt/VT_STORM/source/vt_storm.c`](../../testrt/VT_STORM/source/vt_storm.c), [`testrt/FPU_STORM/source/fpu_storm.c`](../../testrt/FPU_STORM/source/fpu_storm.c)
- Buildprofile: z. B. [`testrt/WKP_STORM/make/stm32g474re_nucleo64.make`](../../testrt/WKP_STORM/make/stm32g474re_nucleo64.make)

## Zielsetzung pro Szenario

## IRQ_STORM

Belastet das Zusammenspiel aus Timer-ISR, Mailboxen und Threadketten unter hoher Interruptfrequenz; meldet Sättigungsschwellen über periodisch verkleinerte Timerintervalle.

## VT_STORM

Hammer-Test für Virtual-Timer-Pfade (`chVTSetI/chVTResetI`) inklusive Watchdog-/Guard-Logik und optionaler Hammer-Timer.

## FPU_STORM

Validiert FPU-Kontextkonsistenz unter gleichzeitiger Last aus Thread- und ISR-Kontext (inkl. gezielter Register-/Arithmetik-Konsistenzprüfungen, Halt bei Korruption).

## WKP_STORM

Misst ISR-Aktivierungslatenz plus Thread-Flyback-Latenz mit `time_measurement_t` über viele Iterationen.

## Build-/Konfigurationsmuster

Jedes Storm-Projekt ist als Multiprojekt aufgebaut:

- Top-Level-`makefile` iteriert über `make/*.make`,
- Board-/Variante wird über `CONFDIR := ./cfg/<profil>` in der jeweiligen `.make` gewählt,
- Buildartefakte sind profilgetrennt (`BUILDDIR`, `DEPDIR`).

Aktuelle Profilanzahl:

- FPU_STORM: 4 cfg / 4 `.make`,
- IRQ_STORM: 5 cfg / 5 `.make`,
- VT_STORM: 5 cfg / 5 `.make`,
- WKP_STORM: 6 cfg / 6 `.make`.

## Einordnung

`testrt` ergänzt die klassischen `test/*`-Suites um langlaufende, zeitkritische Belastungstests, die explizit auf Scheduler-, ISR-, Timer- und Kontextwechselverhalten zielen.
