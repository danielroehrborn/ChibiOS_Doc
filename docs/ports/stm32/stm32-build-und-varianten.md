# STM32 Build-Pfade und Variantenauswahl

## Quellen

- Beispiel: `os/hal/ports/STM32/STM32F4xx/platform.mk`
- Beispiel: `os/xhal/ports/STM32/STM32G4xx/platform.mk`
- `os/hal/ports/STM32/LLD/*/driver.mk`
- `os/xhal/ports/STM32/LLD/*/driver.mk`

## Build-Komposition

Die Plattform-Makefiles folgen einem konsistenten Schema:

1. **Pflichtquellen (`PLATFORMSRC`)**
   - NVIC-Portdatei (`common/ARMCMx/nvic.c`)
   - Familien-ISR (`stm32_isr.c`)
   - Familien-HAL-LLD (`hal_lld.c`)
   - ggf. zusätzliche Familienquellen (z. B. `hal_efl_lld.c`)
2. **Pflicht-Includes (`PLATFORMINC`)**
   - Common ARMCMx + Familienordner.
3. **Treiberinklusion**
   - `include .../LLD/<Variante>/driver.mk` pro unterstütztem Funktionsblock.

## Smart-Build-Gating

Bei `USE_SMART_BUILD=yes` werden Treiberquellen nur bei aktivierten Features eingehängt:

- HAL: Prüfung gegen `halconf.h` (`HALCONF`).
- XHAL: Prüfung gegen `xhalconf.h` (`HALCONF` in diesem Kontext).

Beispielmuster aus `driver.mk`:

- `HAL_USE_GPT`/`HAL_USE_ICU`/`HAL_USE_PWM` (TIMv1),
- `HAL_USE_SERIAL`/`HAL_USE_SIO`/`HAL_USE_UART` (USARTv3),
- `HAL_USE_CAN` (FDCANv2).

## HAL vs. XHAL in der Variantenauswahl

- HAL-Plattformen binden klassisch HAL-Treiberfamilien ein (u. a. `USARTv1/2/3`, `SPIv1..4`, `USBv1/v2`).
- XHAL-Plattformen binden die XHAL-LLD-Teilmenge ein; teilweise sind klassische HAL-Pfade bewusst auskommentiert (z. B. nur `hal_sio_lld.c` in XHAL-`USARTv3/driver.mk`).

## Fazit

Die Buildlogik ist bewusst deklarativ:

- **`platform.mk`** bestimmt das verfügbare Treiberset pro MCU-Familie,
- **`driver.mk`** bestimmt die featureabhängige Quellenaktivierung,
- Smart-Build reduziert die Übersetzung auf wirklich genutzte Teiltreiber.
