# `testhal`-Matrix (Architektur/Board/Feature)

## Quellen

- Überblick: [`testhal/`](../../testhal)
- STM32-Multi-Katalog: [`testhal/STM32/multi/`](../../testhal/STM32/multi)
- Beispielprojekt: [`testhal/STM32/multi/USB_CDC/main.c`](../../testhal/STM32/multi/USB_CDC/main.c), [`testhal/STM32/multi/USB_CDC/source/usbcfg.c`](../../testhal/STM32/multi/USB_CDC/source/usbcfg.c), [`testhal/STM32/multi/USB_CDC/make/stm32h743zi_nucleo144.make`](../../testhal/STM32/multi/USB_CDC/make/stm32h743zi_nucleo144.make)
- Nicht-STM32-Beispiele: [`testhal/AVR/multi/`](../../testhal/AVR/multi), [`testhal/RP/multi/`](../../testhal/RP/multi), [`testhal/ADUCM/ADUCM36x/SPI/main.c`](../../testhal/ADUCM/ADUCM36x/SPI/main.c), [`testhal/simulator/EFL-MFS/`](../../testhal/simulator/EFL-MFS)

## Strukturprinzip

`testhal` ist primär eine plattformnahe Demo-/Validierungsmatrix:

- Treiber-/Feature-spezifische Projekte (z. B. `USB_CDC`, `SPI`, `RTC`, `ADC`),
- mehrere Boardprofile pro Projekt über `make/*.make`,
- Board-/MCU-spezifische Konfiguration über `cfg/<board>/`.

Die `.make`-Profile binden zielabhängig Startup-, Platform- und Board-Makefragments ein und ergänzen je nach Bedarf auch Test-Engine/Suites (`os/test`, `test/rt`, `test/oslib`).

## Abdeckungsbild (aktueller Stand)

Top-Level-Ziele unter [`testhal/`](../../testhal):

- `STM32` (größter Block, >1000 Dateien),
- `AVR`,
- `RP`,
- `ADUCM`,
- `simulator`.

STM32-Multi-Projekte mit hoher Variantenzahl (Anzahl `.make`-Profile):

- `USB_CDC`: 17,
- `USB_RAW`: 16,
- `SPI`: 16,
- `RTC`: 13,
- `PAL`: 12,
- `ADC`: 10.

Weitere Kategorien reichen von Einzelprofilen (z. B. `CRYPTO`, `SDMMC`) bis zu mittleren Matrizen (`DAC`, `UART`, `TRNG`, `WDG`, `WSPI-*`).

Nicht-STM32:

- AVR: 4 `.make`-Varianten,
- RP: 4 `.make`-Varianten,
- ADUCM/simulator nutzen teils direkte `Makefile`-Layouts statt `make/*.make`.

## Technische Rolle im Gesamtsystem

Im Gegensatz zu den abstrahierenden Unit-Suites aus `test/*` prüft `testhal` die Integration von:

- konkreten HAL-LLDs,
- Board-Pinmux/Clock/Peripherie-Konfiguration,
- Middlewarepfaden (z. B. USB CDC, Dateisystem-Stacks),
- realen Toolchain-/Linkerskript-Kombinationen je Zielplattform.

`testhal` ist damit der breiteste Matrix-Baustein für Port-/Board-Regressionen.
