# XHAL-Modul: PWM (`hal_pwm`)

## Quellen

- `os/xhal/include/hal_pwm.h`
- `os/xhal/src/hal_pwm.c`

## Zweck

XHAL-PWM auf Basis von `hal_cb_driver` mit:

- Laufzeit-Periodenänderung,
- Kanal-Enable/Disable,
- Eventmasken für Perioden- und Kanalereignisse,
- Event-Latching im Treiberobjekt.

## Treiberklassenintegration

- Objektinit: `__pwm_objinit_impl` (Period/Kanal/Event-Felder nullen).
- VMT-Overrides:
  - `__pwm_start_impl`, `__pwm_stop_impl`
  - `__pwm_setcfg_impl`, `__pwm_selcfg_impl`
  - `__pwm_oncbset_impl`

## Kern-APIs

- `pwmChangePeriod[I]`
- `pwmEnableChannel[I]`, `pwmDisableChannel[I]`
- `pwmEnableEvents[I]`, `pwmDisableEvents[I]`
- Komfort-APIs: `pwmEnablePeriodicNotification`, `pwmDisablePeriodicNotification`, `pwmEnableChannelNotification`, `pwmDisableChannelNotification`

## Konfigurationsschalter

- `PWM_USE_CONFIGURATIONS` (Default `FALSE`)

## Verhalten

- Kanal-/Periodenoperationen verlangen Zustand `HAL_DRV_STATE_READY`.
- Kanalstatus (`enabled`) und aktive Eventmaske (`enabled_events`) werden im generischen Layer gepflegt.
- ISR-Makro `_pwm_isr_invoke_cb` sammelt Events und triggert den Treibercallback.

## Dokumentationslücken

- Timerzuordnung, Totzeit, komplementäre Outputs und Repetition-Counter sind LLD-spezifisch.
