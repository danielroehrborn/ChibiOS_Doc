# XHAL-Modul: PAL (`hal_pal`)

## Quellen
- `os/xhal/include/hal_pal.h`
- `os/xhal/src/hal_pal.c`

## Zweck
GPIO/Pad/Line-Abstraktionsschicht (Read/Write/Mode/Callbacks/Waits) im XHAL-Bereich.

## Kern-APIs
- `palReadBus`, `palWriteBus`, `palSetBusMode`
- `palSetPadCallbackI`, `palSetLineCallbackI`
- `palWaitPadTimeout[S]`, `palWaitLineTimeout[S]`

## Konfigurationsschalter
- `PAL_USE_CALLBACKS`
- `PAL_USE_WAIT`

## Verhalten
- Entspricht funktional der klassischen PAL-Schicht, wird im XHAL-Kontext wiederverwendet.

