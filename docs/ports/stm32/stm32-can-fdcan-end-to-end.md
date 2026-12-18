# STM32 CAN/FDCAN End-to-End (CANv1, FDCANv1, FDCANv2)

## Quellen

- HAL CANv1: [`os/hal/ports/STM32/LLD/CANv1/driver.mk`](../../../os/hal/ports/STM32/LLD/CANv1/driver.mk), [`os/hal/ports/STM32/LLD/CANv1/hal_can_lld.c`](../../../os/hal/ports/STM32/LLD/CANv1/hal_can_lld.c)
- HAL FDCANv1/v2: [`os/hal/ports/STM32/LLD/FDCANv1/driver.mk`](../../../os/hal/ports/STM32/LLD/FDCANv1/driver.mk), [`os/hal/ports/STM32/LLD/FDCANv1/hal_can_lld.c`](../../../os/hal/ports/STM32/LLD/FDCANv1/hal_can_lld.c), [`os/hal/ports/STM32/LLD/FDCANv2/driver.mk`](../../../os/hal/ports/STM32/LLD/FDCANv2/driver.mk), [`os/hal/ports/STM32/LLD/FDCANv2/hal_can_lld.c`](../../../os/hal/ports/STM32/LLD/FDCANv2/hal_can_lld.c)
- XHAL FDCANv1: [`os/xhal/ports/STM32/LLD/FDCANv1/driver.mk`](../../../os/xhal/ports/STM32/LLD/FDCANv1/driver.mk), [`os/xhal/ports/STM32/LLD/FDCANv1/hal_can_lld.c`](../../../os/xhal/ports/STM32/LLD/FDCANv1/hal_can_lld.c)
- FDCAN Shared-IRQ: [`os/hal/ports/STM32/LLD/FDCANv1/stm32_fdcan1.inc`](../../../os/hal/ports/STM32/LLD/FDCANv1/stm32_fdcan1.inc), [`os/hal/ports/STM32/LLD/FDCANv2/stm32_fdcan1.inc`](../../../os/hal/ports/STM32/LLD/FDCANv2/stm32_fdcan1.inc)
- Familieneinbindung:
  - G4/FDCANv1: [`os/hal/ports/STM32/STM32G4xx/platform.mk`](../../../os/hal/ports/STM32/STM32G4xx/platform.mk)
  - H7/FDCANv2: [`os/hal/ports/STM32/STM32H7xx/platform.mk`](../../../os/hal/ports/STM32/STM32H7xx/platform.mk)
  - H7 ISR-Einbindung: [`os/hal/ports/STM32/STM32H7xx/stm32_isr.c`](../../../os/hal/ports/STM32/STM32H7xx/stm32_isr.c)

## Buildkette

1. Familien-`platform.mk` entscheidet, welcher CAN-Pfad verfügbar ist:
   - klassische Linien: `CANv1`,
   - neuere Linien: `FDCANv1`,
   - H7-HAL: `FDCANv2`.
2. `driver.mk` bindet bei `HAL_USE_CAN TRUE` jeweils `hal_can_lld.c` ein.
3. API-Frontend bleibt dabei konsistent (`hal_can`/`hal_can_lld`), LLD-Version variiert pro Familie.

## IRQ-zu-Treiber-Dispatch

- FDCAN nutzt Shared-`.inc`-Dateien pro Instanz (`stm32_fdcan1.inc`, analog 2/3).
- Handler dispatcht zentral auf `can_lld_serve_interrupt(&CANDx)`.
- Bei CANv1 erfolgt der IRQ-Pfad direkt im LLD-C-File (`hal_can_lld.c`) mit mehreren Vektorvarianten (unified oder getrennte TX/RX/SCE-Handler).

## Laufzeitpfade im LLD

- Gemeinsame Kernschritte:
  - `can_lld_init`
  - `can_lld_start`
  - `can_lld_stop`
  - `can_lld_serve_interrupt`
- Signaturdifferenzen:
  - HAL-FDCANv1/v2: `can_lld_start(...)` liefert `bool`
  - XHAL-FDCANv1: `can_lld_start(...)` liefert `msg_t`
  - CANv1-HAL folgt klassischem HAL-CAN-Lifecycle.

## Ergebnisbild

Die CAN-End-to-End-Kette ist generationsoffen: Frontend bleibt semantisch stabil, Plattformen wählen CANv1 oder FDCANv1/v2, und ISR-Dispatch wird je nach Generation über `.inc`-Komposition oder direkten LLD-Handler realisiert.
