# XHAL-Modul: GPT (`hal_gpt`)

## Quellen

- `os/xhal/include/hal_gpt.h`
- `os/xhal/src/hal_gpt.c`

## Zweck

XHAL-GPT auf Basis von `hal_cb_driver` für:

- Continuous-/One-Shot-Timerläufe,
- Intervalländerungen zur Laufzeit,
- Polling-Delay,
- callbackgesteuerte Ablaufsignalisierung.

## Treiberklassenintegration

- Objektinit: `__gpt_objinit_impl`
- VMT-Overrides:
  - `__gpt_start_impl`, `__gpt_stop_impl`
  - `__gpt_setcfg_impl`, `__gpt_selcfg_impl`
  - `__gpt_oncbset_impl`

## Kern-APIs

- `gptChangeInterval[I]`
- `gptStartContinuous[I]`
- `gptStartOneShot[I]`
- `gptStopTimer[I]`
- `gptPolledDelay`

## Konfigurationsschalter

- `GPT_DEFAULT_FREQUENCY` (Default `1000000U`)
- `GPT_USE_CONFIGURATIONS` (Default `FALSE`)

## Verhalten

- One-Shot verlangt gesetzten Callback (`drvGetCallbackX(self) != NULL`).
- Zustände erweitern den Basiszustand um `GPT_CONTINUOUS`/`GPT_ONESHOT`.
- ISR-Helfer `_gpt_isr_invoke_cb` beendet One-Shot über Complete-Callbackpfad.

## Dokumentationslücken

- Tickquelle/Timerauflösung und Genauigkeit hängen vom LLD ab.
