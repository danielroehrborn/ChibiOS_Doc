# RT-Modul: RFCU (`chrfcu`)

## Quellen
- `os/rt/src/chrfcu.c`

## Zweck
Runtime Fault Collection Unit zum Sammeln/Löschen von Laufzeit-Fehlerflags.

## Kern-APIs
- `chRFCUCollectFaultsI`
- `chRFCUGetAndClearFaultsI`

## Verhalten
- Fault-Masken werden pro Core (SMP aus) oder global (SMP an) geführt.
- Hook `CH_CFG_RUNTIME_FAULTS_HOOK` wird beim Einsammeln getriggert.

