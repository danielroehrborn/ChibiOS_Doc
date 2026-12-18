# XHAL-Modul: ADC (`hal_adc`)

## Quellen

- `os/xhal/include/hal_adc.h`
- `os/xhal/src/hal_adc.c`

## Zweck

XHAL-ADC auf Basis von `hal_cb_driver` mit:

- linearen und zirkulären Konvertierungsstarts,
- Event-/Error-Latching im Treiberobjekt,
- optionalen Synchronisations-APIs auf Zielzustände.

## Treiberklassenintegration

- Objektinit: `__adc_objinit_impl` (Events/Errors/Sync-Felder initialisieren).
- VMT-Overrides:
  - `__adc_start_impl`, `__adc_stop_impl`
  - `__adc_setcfg_impl`, `__adc_selcfg_impl`
  - `__adc_oncbset_impl` (delegiert in `adc_lld_set_callback`)

## Kern-APIs

- `adcStartConversionLinear[I]`
- `adcStartConversionCircular[I]`
- `adcStopConversion[I]`
- optional (`ADC_USE_SYNCHRONIZATION`):
  - `adcConvert`
  - `adcSynchronizeStateS`, `adcSynchronizeState`

## Konfigurationsschalter

- `ADC_USE_SYNCHRONIZATION` (Default `TRUE`)
- `ADC_USE_CONFIGURATIONS` (Default `FALSE`)

## Verhalten

- Linear/Circular nutzen unterschiedliche Zustände (`ADC_ACTIVE_LINEAR`, `ADC_ACTIVE_CIRCULAR`).
- ISR-Makros setzen Eventflags (`ADC_EVENT_HALF/FULL/COMPLETE`) und wecken ggf. wartende Threads.
- Fehlerpfade sammeln LLD-Fehler in `self->errors` und setzen den Treiber zurück auf `READY`.

## Dokumentationslücken

- Gruppenmapping (`grpnum`) und Hardwaretrigger sind LLD-spezifisch.
