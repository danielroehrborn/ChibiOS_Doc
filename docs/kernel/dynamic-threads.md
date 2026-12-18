# RT-Modul: Dynamic Threads (`chdynamic`)

## Quellen
- `os/rt/include/chdynamic.h`
- `os/rt/src/chdynamic.c`

## Zweck
Dynamische Thread-Erzeugung aus Heap oder Memory-Pool.

## Kern-APIs
- `chThdCreateFromHeap`
- `chThdCreateFromMemoryPool`

## Verhalten
- Gating über `CH_CFG_USE_DYNAMIC` und Abhängigkeiten (`WAITEXIT`, `REGISTRY`, Heap/Pool).
- Setzt Cleanup-Callbacks (`thd_heapfree`/`thd_poolfree`) und startet Threads aus suspended Zustand.

