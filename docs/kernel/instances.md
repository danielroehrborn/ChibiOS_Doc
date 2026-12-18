# RT-Modul: Instances (`chinstances`)

## Quellen
- `os/rt/src/chinstances.c`

## Zweck
Initialisierung einer OS-Instanz (`os_instance_t`) inkl. Core-Bindung, Listen, Hauptthread/Idlethread.

## Kern-APIs
- `chInstanceObjectInit`

## Verhalten
- Registriert Instanz in `ch_system.instances`.
- Initialisiert Ready-List, VT-Liste, Debug/Trace/Stats und optional Registry/RFCU.
- Baut Main-Thread und optional Idle-Thread im Instanzkontext auf.

