# Testlandschaft (`test*`) – Überblick und Einordnung

## Ziel und Scope

Diese Seite beschreibt die Implementierungsstruktur der ChibiOS-Testlandschaft über:

- `test/` (funktionale Unit-/Subsystem-Suites),
- `testrt/` (Langläufer-/Stressszenarien für RT-Verhalten),
- `testhal/` (hardware- und plattformnahe HAL-Demos/Validierung),
- `os/test/` (gemeinsame Test-Engine).

## Bausteine und Verantwortlichkeiten

### 1) Gemeinsame Test-Engine (`os/test`)

- Build-Einbindung über [`os/test/test.mk`](../../os/test/test.mk).
- Laufzeitkern über [`os/test/src/ch_test.c`](../../os/test/src/ch_test.c) und [`os/test/src/ch_test_printf.c`](../../os/test/src/ch_test_printf.c).
- API/Makros/Resultatmodell über [`os/test/include/ch_test.h`](../../os/test/include/ch_test.h).
- Generierungsbasis für Suite-Grundgerüste über [`os/test/ftl/processors/unittest/test/test_root.c.ftl`](../../os/test/ftl/processors/unittest/test/test_root.c.ftl).

### 2) Klassische Testsuites (`test/*`)

Die einzelnen Domänen hängen ihre Sequenzen über `<suite>_test.mk` an `TESTSRC` an (Root + `sequence_XXX.c`).
Beispiele:

- RT: [`test/rt/rt_test.mk`](../../test/rt/rt_test.mk) (12 Sequenzen),
- NIL: [`test/nil/nil_test.mk`](../../test/nil/nil_test.mk) (8 Sequenzen),
- OSLIB: [`test/oslib/oslib_test.mk`](../../test/oslib/oslib_test.mk) (9 Sequenzen),
- CRYPTO: [`test/crypto/crypto_test.mk`](../../test/crypto/crypto_test.mk) (9 Sequenzen + Referenzvektoren),
- NASA OSAL: [`test/nasa_osal/nasa_osal_test.mk`](../../test/nasa_osal/nasa_osal_test.mk) (6 Sequenzen),
- MFS: [`test/mfs/mfs_test.mk`](../../test/mfs/mfs_test.mk) (3 Sequenzen),
- Core Benchmark: [`test/corebmk/corebmk_test.mk`](../../test/corebmk/corebmk_test.mk) (1 Sequenz + Bench-Helfer).

Zusätzlich existieren Build-Validierungsprojekte:

- [`test/hal/testbuild/`](../../test/hal/testbuild) (HAL-Template-/Buildprüfung),
- [`test/rt-ports/testbuild/`](../../test/rt-ports/testbuild) (RT-Port-Buildmatrix).

### 3) RT-Stresstests (`testrt/*_STORM`)

Vier spezialisierte Szenariotypen:

- [`testrt/IRQ_STORM/`](../../testrt/IRQ_STORM),
- [`testrt/VT_STORM/`](../../testrt/VT_STORM),
- [`testrt/FPU_STORM/`](../../testrt/FPU_STORM),
- [`testrt/WKP_STORM/`](../../testrt/WKP_STORM).

Alle folgen demselben Muster:

- Top-Level-Multiprojekt-Makefile (iteriert `make/*.make`),
- `cfg/<board>/`-Konfigurationen,
- `make/<board>.make` Buildprofile.

### 4) HAL-/Board-Matrix (`testhal`)

- Hauptfokus liegt auf [`testhal/STM32/multi/`](../../testhal/STM32/multi) mit breiter Treiber- und Boardabdeckung.
- Weitere Ziele: [`testhal/AVR/multi/`](../../testhal/AVR/multi), [`testhal/RP/multi/`](../../testhal/RP/multi), [`testhal/ADUCM/ADUCM36x/`](../../testhal/ADUCM/ADUCM36x), [`testhal/simulator/EFL-MFS/`](../../testhal/simulator/EFL-MFS).

## Architekturkonsequenz

Die Testlandschaft ist nicht ein monolithischer Runner, sondern eine Schichtung:

1. Einheitliche Test-Engine (`os/test`),
2. modulare Testsuiten (`test/*`),
3. langlaufende Kernel-Stresstests (`testrt/*`),
4. plattform-/boardnahe Integrationsdemos (`testhal/*`).

Damit lassen sich API-Korrektheit, Scheduler/ISR-Verhalten und Hardware-Integration getrennt, aber mit wiederkehrenden Buildmustern, absichern.
