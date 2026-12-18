# HAL-Modul: PAL (`hal_pal`)

## Quellen
- `os/hal/include/hal_pal.h`
- `os/hal/src/hal_pal.c`

## Zweck
Port Abstraction Layer für GPIO-Read/Write/Mode sowie Callback-/Wait-Mechanismen.

## Kern-APIs
- `palReadBus`, `palWriteBus`, `palSetBusMode`
- Callback-Registrierung: `palSetPadCallbackI`, `palSetLineCallbackI`
- Wait-APIs: `palWaitPadTimeout[S]`, `palWaitLineTimeout[S]`

## Konfigurationsschalter
- `PAL_USE_CALLBACKS`
- `PAL_USE_WAIT`

## Verhalten
- Unterstützt sowohl eventbasierte Callbacks als auch blockierendes Warten auf Pad/Line-Ereignisse.

