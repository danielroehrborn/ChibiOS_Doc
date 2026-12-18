# STM32 TIMv1 End-to-End (GPT/ICU/PWM)

## Quellen

- HAL-Treiberwahl: [`os/hal/ports/STM32/LLD/TIMv1/driver.mk`](../../../os/hal/ports/STM32/LLD/TIMv1/driver.mk)
- XHAL-Treiberwahl: [`os/xhal/ports/STM32/LLD/TIMv1/driver.mk`](../../../os/xhal/ports/STM32/LLD/TIMv1/driver.mk)
- Familieneinbindung (Beispiel G4): [`os/hal/ports/STM32/STM32G4xx/platform.mk`](../../../os/hal/ports/STM32/STM32G4xx/platform.mk), [`os/xhal/ports/STM32/STM32G4xx/platform.mk`](../../../os/xhal/ports/STM32/STM32G4xx/platform.mk)
- IRQ-Komposition: [`os/hal/ports/STM32/STM32G4xx/stm32_isr.c`](../../../os/hal/ports/STM32/STM32G4xx/stm32_isr.c), [`os/hal/ports/STM32/LLD/TIMv1/stm32_tim1_15_16_17.inc`](../../../os/hal/ports/STM32/LLD/TIMv1/stm32_tim1_15_16_17.inc)
- LLD-Laufzeitpfade (HAL): [`os/hal/ports/STM32/LLD/TIMv1/hal_gpt_lld.c`](../../../os/hal/ports/STM32/LLD/TIMv1/hal_gpt_lld.c), [`os/hal/ports/STM32/LLD/TIMv1/hal_icu_lld.c`](../../../os/hal/ports/STM32/LLD/TIMv1/hal_icu_lld.c), [`os/hal/ports/STM32/LLD/TIMv1/hal_pwm_lld.c`](../../../os/hal/ports/STM32/LLD/TIMv1/hal_pwm_lld.c)
- LLD-Laufzeitpfade (XHAL): [`os/xhal/ports/STM32/LLD/TIMv1/hal_gpt_lld.c`](../../../os/xhal/ports/STM32/LLD/TIMv1/hal_gpt_lld.c), [`os/xhal/ports/STM32/LLD/TIMv1/hal_icu_lld.c`](../../../os/xhal/ports/STM32/LLD/TIMv1/hal_icu_lld.c), [`os/xhal/ports/STM32/LLD/TIMv1/hal_pwm_lld.c`](../../../os/xhal/ports/STM32/LLD/TIMv1/hal_pwm_lld.c)

## Buildkette

1. Familien-`platform.mk` bindet `TIMv1/driver.mk` ein.
2. `driver.mk` hängt (Smart-Build-gated) die drei LLD-Module an:
   - GPT (`hal_gpt_lld.c`)
   - ICU (`hal_icu_lld.c`)
   - PWM (`hal_pwm_lld.c`)
3. Aktivierung erfolgt über `HAL_USE_GPT/HAL_USE_ICU/HAL_USE_PWM` (HAL bzw. XHAL-Konfigurationspfad).

## IRQ-zu-Treiber-Dispatch

- Familien-ISR-Dateien inkludieren TIM-Shared-Handler (`stm32_tim*.inc`), z. B. `stm32_tim1_15_16_17.inc`.
- Die `.inc`-Dateien:
  - validieren Registry-/Prioritätsmakros,
  - initialisieren/deinitialisieren NVIC-Vektoren,
  - dispatchen je nach aktivem Frontend auf `gpt_lld_serve_interrupt`, `icu_lld_serve_interrupt`, `pwm_lld_serve_interrupt` (und ggf. ST-Zeitbasis).

## Laufzeitpfade im LLD

- Initialisierung: `*_lld_init`
- Instanzstart/-stop: `*_lld_start` / `*_lld_stop`
- Betriebsfunktionen:
  - GPT: `gpt_lld_start_timer` / `gpt_lld_stop_timer`
  - ICU: `icu_lld_start_capture` / `icu_lld_stop_capture`
  - PWM: kanal-/periodenbezogene Registerprogrammierung im PWM-Laufzeitpfad
- ISR-Einstieg jeweils über `*_lld_serve_interrupt`.

## HAL vs. XHAL

- Gleiche TIMv1-Hardwarepfade und gleiche Shared-IRQ-Komposition.
- Unterschied primär im Treiberobjekt-/API-Typing (klassische HAL-Typen vs. XHAL-Klassentypen), nicht in der grundlegenden End-to-End-Kette.
