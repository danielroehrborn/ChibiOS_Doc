# RT-Modul: Debug (`chdebug`)

## Quellen
- `os/rt/src/chdebug.c`

## Zweck
Laufzeit-Checks für Systemzustand und Kontextprotokolle (SV#1..SV#11), inkl. I-/S-Class-Guards.

## Kern-APIs
- interne Guardfunktionen `__dbg_check_*`
- `chDbgCheckClassI`
- `chDbgCheckClassS`

## Verhalten
- Erkennt falsche Lock/ISR/API-Kontexte und stoppt über `chSysHalt("SV#...")`.
- Nutzt pro-Core Debugzähler (`isr_cnt`, `lock_cnt`) zur Protokollvalidierung.

