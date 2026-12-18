# HAL-Modul: Buffers (`hal_buffers`)

## Quellen
- `os/hal/include/hal_buffers.h`
- `os/hal/src/hal_buffers.c`

## Zweck
Generische Buffer-Queues (Input/Output) für Treiberkanäle.

## Kern-APIs
- Input-Queue: `ibqObjectInit`, `ibqResetI`, `ibqPostFullBufferI`, `ibqGetTimeout`, `ibqReadTimeout`
- Output-Queue: `obqObjectInit`, `obqResetI`, `obqPutTimeout`, `obqWriteTimeout`, `obqFlush`

## Verhalten
- Stellt blockierende und Timeout-Varianten bereit.
- Dient als Basisschicht für Serial-/USB-/SIO-ähnliche Datenpfade.

