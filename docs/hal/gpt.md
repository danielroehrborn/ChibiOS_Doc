# HAL-Modul: GPT (`hal_gpt`)

## Quellen

- `os/hal/include/hal_gpt.h`
- `os/hal/src/hal_gpt.c`

## Zweck

Generischer Periodic-Timer-Treiber für:

- kontinuierliche Perioden,
- One-Shot-Timer,
- Intervalländerungen zur Laufzeit,
- Polling-Delay über Timerhardware.

## Kern-APIs

- `gptInit`, `gptObjectInit`, `gptStart`, `gptStop`
- `gptStartContinuous`, `gptStartContinuousI`
- `gptChangeInterval`, `gptChangeIntervalI`
- `gptStartOneShot`, `gptStartOneShotI`
- `gptStopTimer`, `gptStopTimerI`
- `gptPolledDelay`

## Verhalten

- Zustände unterscheiden `GPT_READY`, `GPT_CONTINUOUS`, `GPT_ONESHOT`.
- One-Shot erfordert Callback-Konfiguration (`config->callback != NULL`).
- ISR-Makro `_gpt_isr_invoke_cb` beendet One-Shot automatisch und ruft danach Callback.

## Dokumentationslücken

- Tickquelle, Timerbreite und Maximalintervalle hängen vom LLD/Timerblock ab.
