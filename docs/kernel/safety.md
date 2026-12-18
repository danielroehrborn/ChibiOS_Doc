# RT-Modul: Safety (`chsafety`)

## Quellen
- `os/rt/src/chsafety.c`

## Zweck
Funktionale Integritätsprüfungen für Listen/Queues und Kernstrukturen.

## Kern-APIs
- `chSftCheckListX`
- `chSftCheckQueueX`
- `chSftIntegrityCheckI`

## Verhalten
- Umfang abhängig von `CH_CFG_HARDENING_LEVEL`.
- `chSftIntegrityCheckI` prüft u. a. Ready-List, VT-Liste und optional Registry/Port-Hooks.

