# HAL-Modul: SPI-Selector (`hal_spi`)

## Quellen

- `os/hal/include/hal_spi.h`
- `os/hal/src/hal_spi.c`
- transitiv: `hal_spi_v1.h/.inc` bzw. `hal_spi_v2.h/.inc`

## Zweck

`hal_spi` ist im klassischen HAL kein eigenständiger Funktionskern, sondern ein **Selector-/Dispatch-Modul**:

- es wählt zur Compile-Zeit zwischen SPI-v1 und SPI-v2 Implementierung,
- bindet die passenden Header/Implementierungs-`*.inc` ein.

## Präprozessorlogik

### Header-Seite

`hal_spi.h`:

- inkludiert bei `HAL_LLD_SELECT_SPI_V2` das v2-API (`hal_spi_v2.h`),
- sonst das v1-API (`hal_spi_v1.h`),
- setzt `SPI_SUPPORTS_SLAVE_MODE` auf `FALSE`, falls von v1 nicht definiert.

### Source-Seite

`hal_spi.c`:

- inkludiert `hal_spi_v2.inc`, wenn `HAL_LLD_SELECT_SPI_V2` aktiv ist,
- sonst `hal_spi_v1.inc`.

Damit entstehen die konkreten SPI-Funktionen indirekt über die selektierte Include-Datei.

## Konfigurationsabhängigkeit

- gesamtes Modul ist durch `HAL_USE_SPI` gegated.
- die konkrete API-/Verhaltensvariante ist zusätzlich von `HAL_LLD_SELECT_SPI_V2` abhängig.

## Architekturimplikation

Das SPI-Verhalten muss immer zusammen mit der selektierten v1/v2-Datei dokumentiert werden; `hal_spi.c` selbst enthält absichtlich keine Laufzeitlogik.

## Dokumentationslücken

- Detailverhalten der v1/v2-Transfers ist noch in separaten Treiberkapiteln pro Variante zu erfassen.
