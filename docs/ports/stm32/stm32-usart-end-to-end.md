# STM32 USART End-to-End (Serial/SIO/UART, v3-Fokus)

## Quellen

- HAL v3-Gating: [`os/hal/ports/STM32/LLD/USARTv3/driver.mk`](../../../os/hal/ports/STM32/LLD/USARTv3/driver.mk)
- XHAL v3-Gating: [`os/xhal/ports/STM32/LLD/USARTv3/driver.mk`](../../../os/xhal/ports/STM32/LLD/USARTv3/driver.mk)
- HAL v1/v2 (historische Pfade): [`os/hal/ports/STM32/LLD/USARTv1/driver.mk`](../../../os/hal/ports/STM32/LLD/USARTv1/driver.mk), [`os/hal/ports/STM32/LLD/USARTv2/driver.mk`](../../../os/hal/ports/STM32/LLD/USARTv2/driver.mk)
- Shared-IRQ-Handler: [`os/hal/ports/STM32/LLD/USART/stm32_usart3_4_5_6.inc`](../../../os/hal/ports/STM32/LLD/USART/stm32_usart3_4_5_6.inc), [`os/hal/ports/STM32/LLD/USART/stm32_lpuart1.inc`](../../../os/hal/ports/STM32/LLD/USART/stm32_lpuart1.inc)
- Familien-ISR-Einbindung (Beispiel G4): [`os/hal/ports/STM32/STM32G4xx/stm32_isr.c`](../../../os/hal/ports/STM32/STM32G4xx/stm32_isr.c), [`os/xhal/ports/STM32/STM32G4xx/stm32_isr.c`](../../../os/xhal/ports/STM32/STM32G4xx/stm32_isr.c)
- HAL-Laufzeitpfade: [`os/hal/ports/STM32/LLD/USARTv3/hal_serial_lld.c`](../../../os/hal/ports/STM32/LLD/USARTv3/hal_serial_lld.c), [`os/hal/ports/STM32/LLD/USARTv3/hal_sio_lld.c`](../../../os/hal/ports/STM32/LLD/USARTv3/hal_sio_lld.c), [`os/hal/ports/STM32/LLD/USARTv3/hal_uart_lld.c`](../../../os/hal/ports/STM32/LLD/USARTv3/hal_uart_lld.c)
- XHAL-Laufzeitpfad: [`os/xhal/ports/STM32/LLD/USARTv3/hal_sio_lld.c`](../../../os/xhal/ports/STM32/LLD/USARTv3/hal_sio_lld.c)

## Buildkette

1. Familien-`platform.mk` bindet eine USART-Variante ein (bei neueren Familien typischerweise `USARTv3`).
2. `USARTv3/driver.mk` steuert modulweise:
   - Serial (`hal_serial_lld.c`)
   - SIO (`hal_sio_lld.c`)
   - UART (`hal_uart_lld.c`)
3. Smart-Build aktiviert je nach `HAL_USE_SERIAL/HAL_USE_SIO/HAL_USE_UART`.

XHAL-Spezifik:

- In `os/xhal/.../USARTv3/driver.mk` ist aktuell der SIO-Pfad aktiv; Serial/UART sind dort auskommentiert.

## IRQ-zu-Treiber-Dispatch

- Shared `.inc`-Dateien kapseln Mehrfachvektoren (z. B. USART3/4/5/6 in einem Handler).
- Ein Handler kann parallel auf mehrere Frontends dispatchen:
  - `sd_lld_serve_interrupt` (Serial),
  - `sio_lld_serve_interrupt` (SIO),
  - `uart_lld_serve_interrupt` (UART),
  abhängig von `HAL_USE_*` und `STM32_*_USE_*`.

## Laufzeitpfade im LLD

- Serial: `sd_lld_init`, `sd_lld_start`, `sd_lld_stop`, `sd_lld_serve_interrupt`
- SIO: `sio_lld_init`, `sio_lld_start`, `sio_lld_stop`, `sio_lld_serve_interrupt`
- UART: `uart_lld_init`, `uart_lld_start`, `uart_lld_stop`, DMA-gekoppelte RX/TX-End-IRQ-Serviceroutinen plus `uart_lld_serve_interrupt`

## Ergebnisbild

USART ist in STM32 als gemeinsamer IRQ-Fächer mit mehreren API-Frontends modelliert. Die Plattformwahl bestimmt die LLD-Version, die Konfiguration bestimmt, welche Frontendschichten im finalen Build tatsächlich aktiv sind.
