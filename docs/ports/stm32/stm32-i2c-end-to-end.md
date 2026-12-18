# STM32 I2C End-to-End (I2Cv4 und Fallbackpfad)

## Quellen

- HAL I2Cv4-Gating: [`os/hal/ports/STM32/LLD/I2Cv4/driver.mk`](../../../os/hal/ports/STM32/LLD/I2Cv4/driver.mk)
- XHAL I2Cv4-Gating: [`os/xhal/ports/STM32/LLD/I2Cv4/driver.mk`](../../../os/xhal/ports/STM32/LLD/I2Cv4/driver.mk)
- HAL I2Cv3 (familienabhängig): [`os/hal/ports/STM32/LLD/I2Cv3/driver.mk`](../../../os/hal/ports/STM32/LLD/I2Cv3/driver.mk)
- Shared-IRQ-Handler: [`os/hal/ports/STM32/LLD/I2C/stm32_i2c1.inc`](../../../os/hal/ports/STM32/LLD/I2C/stm32_i2c1.inc)
- Familien-ISR-Einbindung (Beispiel G4): [`os/hal/ports/STM32/STM32G4xx/stm32_isr.c`](../../../os/hal/ports/STM32/STM32G4xx/stm32_isr.c)
- HAL-Laufzeitpfad: [`os/hal/ports/STM32/LLD/I2Cv4/hal_i2c_lld.c`](../../../os/hal/ports/STM32/LLD/I2Cv4/hal_i2c_lld.c)
- XHAL-Laufzeitpfad: [`os/xhal/ports/STM32/LLD/I2Cv4/hal_i2c_lld.c`](../../../os/xhal/ports/STM32/LLD/I2Cv4/hal_i2c_lld.c)

## Buildkette

1. Familien-`platform.mk` wählt I2C-LLD-Generation (`I2Cv4` bei neueren Linien, `I2Cv3` z. B. bei H7-HAL).
2. `driver.mk` nutzt optionalen Fallback:
   - `USE_HAL_I2C_FALLBACK=yes` -> Software-Treiber aus `os/hal/lib/fallback/I2C/`
   - sonst Hardware-LLD (`I2Cv4` bzw. Variantenpfad).
3. Smart-Build bindet I2C nur bei `HAL_USE_I2C TRUE`.

## IRQ-zu-Treiber-Dispatch

- Die Shared-`.inc`-Dateien kapseln:
  - Registry-/Makroprüfungen,
  - NVIC-Init/Deinit,
  - Dispatch auf:
    - `i2c_lld_serve_global_interrupt` (single-IRQ-Layout) oder
    - `i2c_lld_serve_ev_interrupt` + `i2c_lld_serve_er_interrupt` (separate EV/ER-Vektoren).

## Laufzeitpfade im LLD

- `i2c_lld_init`
- `i2c_lld_start`
- `i2c_lld_stop`
- IRQ-Servicefunktionen:
  - `i2c_lld_serve_global_interrupt`
  - `i2c_lld_serve_ev_interrupt`
  - `i2c_lld_serve_er_interrupt`

Diese Struktur ist in HAL und XHAL gleichartig; Unterschiede liegen vor allem in den Treibertypen/Objektmodellen.

## Ergebnisbild

Die I2C-End-to-End-Kette ist als kombinierbares Modell ausgelegt: Plattform entscheidet die Hardwaregeneration, Konfiguration entscheidet HW-vs-SW-Fallback und IRQ-Topologie, LLD kapselt den Rest in einheitlichen Servicepfaden.
