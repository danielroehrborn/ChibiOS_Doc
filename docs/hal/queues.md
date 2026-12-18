# HAL-Modul: Queues (`hal_queues`)

## Quellen
- `os/hal/include/hal_queues.h`
- `os/hal/src/hal_queues.c`

## Zweck
Generische Byte-Queues (`InputQueue`/`OutputQueue`) für Channel-Treiber.

## Kern-APIs
- Input: `iqObjectInit`, `iqResetI`, `iqPutI`, `iqGetI`, `iqGetTimeout`, `iqReadI`, `iqReadTimeout`
- Output: `oqObjectInit`, `oqResetI`, `oqPutI`, `oqPutTimeout`, `oqGetI`, `oqWriteI`, `oqWriteTimeout`

## Verhalten
- Stellt non-blocking, blocking und Timeout-Zugriffe bereit.
- Dient als Kernbaustein für `serial`, `sio` und verwandte Module.

