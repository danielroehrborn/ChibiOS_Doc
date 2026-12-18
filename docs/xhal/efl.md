# XHAL-Modul: EFL (`hal_efl`)

## Quellen
- `os/xhal/include/hal_efl.h`
- `os/xhal/src/hal_efl.c`

## Zweck
XHAL-Embedded-Flash-Treiber auf Basis der Flash-Interfaces.

## Kern-APIs
- Lifecycle/VMT: `__efl_start_impl`, `__efl_stop_impl`
- Flash-Operationen: `__efl_read_impl`, `__efl_program_impl`
- Erase-Steuerung: `__efl_start_erase_all_impl`, `__efl_start_erase_sector_impl`, `__efl_query_erase_impl`, `__efl_verify_erase_impl`

## Verhalten
- Exponiert Flash-Operationen über Interfacemethoden statt klassischer freier APIs.
- Trennt Start von long-running Erase-Pfaden.

