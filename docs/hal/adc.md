# HAL-Modul: ADC (`hal_adc`)

## Quellen

- `os/hal/include/hal_adc.h`
- `os/hal/src/hal_adc.c`

## Zweck

Klassischer ADC-Treiberrahmen für:

- Start/Stop des ADC-Peripherietreibers,
- lineare oder zirkuläre asynchrone Konvertierungen,
- optional synchrones Warten auf Konvertierungsende,
- optional Mutual-Exclusion für Mehrthread-Zugriffe.

## Kern-APIs

- `adcInit`, `adcObjectInit`, `adcStart`, `adcStop`
- `adcStartConversion`, `adcStartConversionI`
- `adcStopConversion`, `adcStopConversionI`
- optional (`ADC_USE_WAIT`): `adcConvert`
- optional (`ADC_USE_MUTUAL_EXCLUSION`): `adcAcquireBus`, `adcReleaseBus`

## Konfigurationsschalter

- `ADC_USE_WAIT` (Default `TRUE`)
- `ADC_USE_MUTUAL_EXCLUSION` (Default `TRUE`)

## Verhalten

- Conversion-Start verlangt gültige Puffertiefe (`1` oder gerade Zahl) und Zustand `ADC_READY`/`ADC_ERROR`.
- Der Treiber pflegt `state`, `samples`, `depth` und `grpp` zentral im generischen Layer.
- ISR-Helfermakros (`_adc_isr_*`) steuern Callback-Aufruf, Zustandswechsel und Thread-Wakeup.

## Dokumentationslücken

- Sampling-Trigger, Kanalzuordnung und DMA-Details sind LLD-/MCU-spezifisch.
