# XHAL-Modul: Queues (`hal_queues`)

## Quellen
- `os/xhal/include/hal_queues.h`
- `os/xhal/src/hal_queues.c`

## Zweck
Gemeinsame Input-/Output-Queue-Basis auch im XHAL-Bereich.

## Kern-APIs
- Input: `iqObjectInit`, `iqResetI`, `iqPutI`, `iqGetI`, `iqReadTimeout`
- Output: `oqObjectInit`, `oqResetI`, `oqPutTimeout`, `oqGetI`, `oqWriteTimeout`

## Verhalten
- Stellt dieselben Queue-Primitiven wie im klassischen HAL bereit.
- Dient als Fundament für channelorientierte Treibermodule.

