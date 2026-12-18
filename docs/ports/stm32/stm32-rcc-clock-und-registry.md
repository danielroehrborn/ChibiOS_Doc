# STM32 RCC/Clock/Registry-Pfade

## Quellen

- Beispiel: `os/hal/ports/STM32/STM32G4xx/hal_lld.c`
- Beispiel: `os/hal/ports/STM32/STM32G4xx/hal_lld.h`
- Beispiel: `os/hal/ports/STM32/STM32G4xx/stm32_rcc.h`
- Beispiel: `os/hal/ports/STM32/STM32G4xx/stm32_registry.h`

## Clock- und Power-Fluss (`hal_lld.c/.h`)

Wesentliche Bausteine:

- `hal_clkcfg_reset` und `hal_clkcfg_default` als formalisierte Clockkonfigurationen.
- `SystemCoreClock`-Pflege für timeoutrelevante Laufzeitkonsistenz.
- statische PWR-/Clock-Setups (`hal_lld_set_static_pwr`, `hal_lld_set_static_clocks`).
- Clock-Management mit Grenzen/Thresholds (z. B. VOS-/PLL-/Flash-Waitstate-abhängig).

`hal_lld.h` liefert dazu:

- Clock-Point-Indizes (`CLK_*`, `CLK_ARRAY_SIZE`),
- Bitfeld-/Mux-Makros für RCC/CCIPR/PLL/RTC/MCO,
- Plattformidentifikation und Subfamiliengating.

## RCC-Helfer (`stm32_rcc.h`)

RCC-Helfermakros kapseln:

- Enable/Disable/Reset je Busdomäne (`APB*`, `AHB*`),
- optional Low-Power-Clock-Bits,
- notwendige Read-Backs zur Register-Synchronisierung.

Diese Makros werden von LLDs als einheitliche Clock-Gate-Abstraktion genutzt.

## Capability-Registry (`stm32_registry.h`)

Die Registry bildet den hardwarebezogenen Contract:

- Vorhandensein von Peripherieinstanzen (`STM32_HAS_*`),
- Eigenschaftsflags (z. B. DMA-Features, Timerbreite, I2C-IRQ-Modell),
- IRQ-/EXTI-bezogene Konstante und Hilfsmakros.

Damit kann derselbe LLD-Code über Präprozessorgating plattformrichtig spezialisiert werden.

## Fazit

Clock-/Power- und Capabilitylogik sind sauber getrennt:

- `hal_lld*` steuert den Initialisierungsablauf,
- `stm32_rcc.h` bietet Bus-/Reset-Primitiven,
- `stm32_registry.h` liefert die deklarative Hardwarematrix.
