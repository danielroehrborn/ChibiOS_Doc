# Test-Suite-Architektur (`test/` + `os/test/`)

## Quellen

- Engine: [`os/test/include/ch_test.h`](../../os/test/include/ch_test.h), [`os/test/src/ch_test.c`](../../os/test/src/ch_test.c), [`os/test/src/ch_test_printf.c`](../../os/test/src/ch_test_printf.c), [`os/test/test.mk`](../../os/test/test.mk)
- Suite-Root/Sequenzbeispiel: [`test/rt/source/test/rt_test_root.c`](../../test/rt/source/test/rt_test_root.c), [`test/rt/source/test/rt_test_sequence_001.c`](../../test/rt/source/test/rt_test_sequence_001.c)
- Suite-Make-Einbindung: [`test/rt/rt_test.mk`](../../test/rt/rt_test.mk), [`test/nil/nil_test.mk`](../../test/nil/nil_test.mk), [`test/oslib/oslib_test.mk`](../../test/oslib/oslib_test.mk), [`test/crypto/crypto_test.mk`](../../test/crypto/crypto_test.mk), [`test/nasa_osal/nasa_osal_test.mk`](../../test/nasa_osal/nasa_osal_test.mk), [`test/mfs/mfs_test.mk`](../../test/mfs/mfs_test.mk), [`test/corebmk/corebmk_test.mk`](../../test/corebmk/corebmk_test.mk)
- Build-/Analyse-Harness: [`test/rt/testbuild/main.c`](../../test/rt/testbuild/main.c), [`test/rt/testbuild/go.sh`](../../test/rt/testbuild/go.sh), [`test/rt/testbuild/readme.txt`](../../test/rt/testbuild/readme.txt)

## Laufzeitmodell der Test-Engine

Die Engine führt hierarchisch aus:

- Testsuite (`testsuite_t`) enthält Sequenz-Array,
- Sequenz (`testsequence_t`) enthält Case-Array,
- Case (`testcase_t`) enthält `setup/execute/teardown`.

In [`os/test/src/ch_test.c`](../../os/test/src/ch_test.c) wird pro Case ein standardisiertes Protokoll erzeugt (`SUCCESS`/`FAILURE`, Step-ID, Failure-Message/Tokens), optional mit Hooks (`TEST_REPORT_HOOK_*`).

## Assertions und Ergebnissemantik

Die Makros aus [`os/test/include/ch_test.h`](../../os/test/include/ch_test.h) kapseln Abbruch-/Fehlerlogik:

- `test_assert(...)`,
- `test_fail(...)`,
- `test_assert_sequence(...)`,
- plus ChibiOS-spezifische Varianten (z. B. Zeitfenster-Assertions).

Globaler Fehlerzustand wird in `chtest.global_fail` aggregiert.

## Build-Komposition je Suite

Die `<suite>_test.mk`-Dateien hängen die konkreten Sequenzquellen in `TESTSRC` ein und ergänzen `TESTINC`.
Dieses Muster ist für alle Suites konsistent; Unterschiede liegen in Umfang und Referenzdaten (z. B. Crypto-Testvektoren).

## Sequenz-/Abdeckungsumfang (aktueller Stand)

- RT: 12 Sequenzen
- NIL: 8 Sequenzen
- OSLIB: 9 Sequenzen
- CRYPTO: 9 Sequenzen
- NASA OSAL: 6 Sequenzen
- MFS: 3 Sequenzen
- Core Benchmark: 1 Sequenz

## Analyse-/Qualitätsschritte im RT-Testbuild

Das Harness [`test/rt/testbuild/go.sh`](../../test/rt/testbuild/go.sh) kodifiziert fünf Schritte:

1. Build,
2. Execute,
3. Coverage (gcov),
4. MISRA-Analyse (PC-Lint),
5. Cleanup.

Damit trennt ChibiOS die funktionale Testsuite-Ausführung von Build-/Analyse-Orchestrierung (Shell/Make).
