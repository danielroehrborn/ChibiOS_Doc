# NIL-Kernel (`os/nil`)

## Quellen

- `os/nil/include/ch.h`
- `os/nil/src/ch.c`
- `os/nil/src/chevt.c`
- `os/nil/src/chmsg.c`
- `os/nil/src/chsem.c`
- `os/nil/nil.mk`

## Zweck und Abgrenzung

NIL ist der schlankere ChibiOS-Kernelpfad mit reduziertem Feature-Set gegenüber RT:

- kein Mutex-Subsystem (`CH_CFG_USE_MUTEXES == FALSE`),
- kein SMP (`CH_CFG_SMP_MODE == FALSE`),
- Fokus auf festen Threadsatz und minimalen Scheduling-Overhead.

## Build-/Feature-Gating

`nil.mk` bindet immer `ch.c` ein und schaltet optionale Module per `chconf.h`:

- `chevt.c` bei `CH_CFG_USE_EVENTS`,
- `chmsg.c` bei `CH_CFG_USE_MESSAGES`,
- `chsem.c` bei `CH_CFG_USE_SEMAPHORES`.

Zusätzlich wird OSLIB über `include $(CHIBIOS)/os/oslib/oslib.mk` eingebunden.

## Kernlaufzeitpfade

`ch.c` enthält u. a.:

- Kernelstart (`chSysInit`),
- Rescheduling/Preemption (`chSchRescheduleS`, `chSchDoPreemption`),
- Sleep-/Wait-Pfade (`chSchGoSleepTimeoutS`, `chThdSleep*`, `chThdWait`),
- Queue-Operationen (`chThdEnqueueTimeoutS`, `chThdDequeue*`),
- Systemhalt/Debug-Guards (`chSysHalt`, `chDbgCheckClassI/S`).

## Modulergänzungen

- `chevt.c`: Eventregistrierung, Signalisierung, Broadcast, Wait-APIs.
- `chmsg.c`: Thread-zu-Thread-Nachrichtenpfade.
- `chsem.c`: Semaphore-Wait/Signal/Reset (inkl. I-/S-Pfade).

## Konfigurations- und Lizenzrestriktionen

`ch.h` enthält harte Checks und Feature-Grenzen, inklusive Lizenzabhängigkeiten (z. B. Reduktionen in Basic/Intermediate-Modi).
