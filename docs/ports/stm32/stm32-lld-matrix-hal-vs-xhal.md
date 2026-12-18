# STM32 LLD-Matrix: HAL vs. XHAL

## Quellen

- `os/hal/ports/STM32/LLD/*`
- `os/xhal/ports/STM32/LLD/*`
- zugehörige `driver.mk`-Dateien

## Inventar (aktueller Stand)

- HAL LLD-Verzeichnisse: **63**
- XHAL LLD-Verzeichnisse: **38**
- gemeinsame HAL/XHAL-LLD-Verzeichnisse: **33**

## Gemeinsame Varianten (Auszug)

- `ADCv3`, `ADCv6`
- `DMAv1`, `DMAv2`, `DMA3v1`, `BDMAv1`, `MDMAv1`
- `GPIOv2`, `GPIOv3`
- `I2Cv4`
- `FDCANv1`
- `RCCv1`, `RTCv4`, `RNGv1`
- `SPIv2`, `TIMv1`, `USARTv3`, `USBv1`, `SYSTICKv1`, `xWDGv1`
- gemeinsame Include-Bäume wie `USART`, `SPI`, `I2C`, `DAC`, `ADC`, `USB`

## HAL-only Varianten (charakteristisch)

- ältere oder zusätzliche Treibergenerationen:
  - `ADCv1/v2/v4/v5/v7`, `I2Cv1/v2/v3`, `USARTv1/v2`, `SPIv1/v3/v4`,
  - `RTCv1/v2/v3`, `SDIOv1`, `SDMMCv1`, `USBv2`, `SYSTICKv2`.
- zusätzliche Funktionsblöcke:
  - `CANv1`, `CRYPv1`, `MACv1/v2`, `OTGv1`, `GPDMAv1`, `FDCANv2`, `RCCv2`.

## XHAL-only Varianten

- `ETHv2`
- `OCTOSPIv3`
- einige gemeinsame Include-Sammelordner als eigene Verzeichnisknoten (`ADC`, `OCTOSPI`, `QUADSPI`) ohne HAL-Pendant als direkte Variante.

## Fazit

Die Matrix zeigt eine **evolutionäre Koexistenz**:

- HAL trägt breitere historische/kompatibilitätsorientierte Varianten.
- XHAL fokussiert auf modernisierte Treibergenerationen und ausgewählte neue Pfade.
- gemeinsame LLD-Kerne ermöglichen funktionale Überschneidung bei divergierender API-Schicht.
