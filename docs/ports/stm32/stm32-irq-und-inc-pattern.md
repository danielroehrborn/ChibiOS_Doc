# STM32 IRQ- und `.inc`-Pattern

## Quellen

- Beispiel-Familie: `os/hal/ports/STM32/STM32G4xx/stm32_isr.c`
- Beispiel-Familie: `os/hal/ports/STM32/STM32G4xx/stm32_isr.h`
- Shared-Handler:
  - `os/hal/ports/STM32/LLD/TIMv1/stm32_tim1_15_16_17.inc`
  - `os/hal/ports/STM32/LLD/USART/stm32_usart3_4_5_6.inc`
  - `os/hal/ports/STM32/LLD/I2C/stm32_i2c2_3_4.inc`
  - `os/hal/ports/STM32/LLD/EXTIv1/stm32_exti10_15.inc`

## Grundprinzip

`stm32_isr.c` enthält die ISR-Topologie und bindet shared `.inc`-Dateien ein:

- EXTI-, TIM-, I2C-, USART-, FDCAN-Handlergruppen werden per `#include "stm32_*.inc"` zusammengesetzt.
- `irqInit()`/`irqDeinit()` delegieren in je Block definierte `*_irq_init()`/`*_irq_deinit()`.

`stm32_isr.h` enthält dazu:

- Vektor-/IRQ-Nummer-Makros,
- Suppress-Makros für Standardtreiberkollisionen,
- pro Plattform gültige Namenskonventionen für Handler.

## Shared-IRQ-Implementierung

In den `.inc`-Dateien ist das wiederkehrende Muster:

1. Registry-Checks (`STM32_HAS_*`) und Config-Checks (`STM32_*_USE_*`, Prioritäten).
2. NVIC-Enable/Disable als lokale Inline-Helfer.
3. Ein gemeinsamer ISR-Entry ruft pro aktivierter Unterinstanz die jeweilige `*_lld_serve_interrupt()`-Routine auf.

Beispiele:

- TIM shared IRQ verteilt auf GPT/ICU/PWM/ST-Servicepfade.
- USART shared IRQ verteilt auf Serial/SIO/UART.
- I2C shared IRQ verarbeitet mehrere Controller in einem globalen Handler.

## Bedeutung für Erweiterungen

Die `.inc`-Struktur ist zentral für wiederverwendbare Vektorlogik über Familiengrenzen:

- neue geteilte Vektoren werden als eigener shared Include-Baustein integriert,
- Zuordnung von Vektornamen/-nummern bleibt in `stm32_isr.h`,
- `stm32_isr.c` bleibt der Kompositionspunkt.
