# HAL-Modul: PWM (`hal_pwm`)

## Quellen

- `os/hal/include/hal_pwm.h`
- `os/hal/src/hal_pwm.c`

## Zweck

PWM-Treiberrahmen für:

- Start/Stop,
- Periodenänderung,
- Kanalaktivierung/-deaktivierung,
- periodische und kanalbezogene Notifications.

## Kern-APIs

- `pwmInit`, `pwmObjectInit`, `pwmStart`, `pwmStop`
- `pwmChangePeriod`
- `pwmEnableChannel`, `pwmDisableChannel`
- `pwmEnablePeriodicNotification`, `pwmDisablePeriodicNotification`
- `pwmEnableChannelNotification`, `pwmDisableChannelNotification`

## Wichtige Header-Helfer

`hal_pwm.h` enthält Inline-/Makrohilfen für:

- Duty-Cycle-Berechnung,
- I-Klassen-Varianten (`pwmChangePeriodI`, `pwmEnableChannelI`, …).

## Verhalten

- Start/Stop delegieren in `pwm_lld_*` und verwalten Treiberzustand.
- Perioden-/Kanaländerungen sind nur in gültigen Zuständen zulässig.
- Notification-APIs steuern Callback-basierte Ereignisquellen.

## Dokumentationslücken

- Auflösungs-/Timerbindung und Kanal-Mapping sind LLD-/MCU-spezifisch.
