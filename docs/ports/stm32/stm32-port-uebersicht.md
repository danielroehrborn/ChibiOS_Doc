# STM32-Portübersicht (`os/hal/ports/STM32`, `os/xhal/ports/STM32`)

## Quellen

- `os/hal/ports/STM32/*`
- `os/xhal/ports/STM32/*`
- `os/hal/ports/STM32/LLD/*`
- `os/xhal/ports/STM32/LLD/*`

## Struktur

Der STM32-Port ist zweigeteilt:

1. **Familienverzeichnisse** (z. B. `STM32F4xx`, `STM32G4xx`, `STM32H7xx`)
   - enthalten `hal_lld.c/.h`, `stm32_isr.c/.h`, `stm32_rcc.h`, `stm32_registry.h`, `platform.mk`.
2. **LLD-Variantenverzeichnisse** (`LLD/<Block>vN`)
   - enthalten funktionsblockweise Low-Level-Treiber (`hal_*_lld.c/.h`) und `driver.mk`.
   - zusätzlich gemeinsame IRQ-Includes (`LLD/<Block>/*.inc`) für geteilte Vektoren.

## Familienabdeckung

Aktueller Stand (Dateiinventar):

- HAL STM32-Familien: **26**
- XHAL STM32-Familien: **8**
- Gemeinsame HAL/XHAL-Familien: **8** (`STM32C0xx`, `STM32G0xx`, `STM32G4xx`, `STM32H5xx`, `STM32H7xx`, `STM32L4xx+`, `STM32U0xx`, `STM32U3xx`)

Interpretation:

- HAL deckt auch ältere/zusätzliche Linien (`F0/F1/F3/F4/F7/L0/L1/L4/L5/WB/WL/...`) ab.
- XHAL fokussiert auf neuere Teilmengen und modernisierte LLD-Pfade.

## Port-Dateien pro Familie (typisches Muster)

- `hal_lld.c/.h`: Plattforminitialisierung, Clock-/Power-Pfade, Limits.
- `stm32_isr.c/.h`: IRQ-Mapping, Handler-Composition, Init/Deinit von Vektoren.
- `stm32_rcc.h`: RCC-Helfermakros (Enable/Disable/Reset je Bus).
- `stm32_registry.h`: Capability-Matrix (Peripherie vorhanden/nicht vorhanden, Eigenschaften).
- `platform.mk`: Build-Zusammenstellung der kompatiblen LLD-Varianten.

## Fazit

Der STM32-Port ist als modulare Matrix aus **MCU-Familienprofilen** und **wiederverwendbaren LLD-Versionen** organisiert. Die konkrete Treiberkombination wird nicht im Code hart verdrahtet, sondern primär über `platform.mk` + `driver.mk` selektiert.
