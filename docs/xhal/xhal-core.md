# XHAL-Core (`os/xhal`)

## Modulzweck und Position

Der XHAL-Core ist der zentrale Einstieg des neuen HAL-Stacks und ergänzt den klassischen HAL um einen zentralen Treibermanager.

Primärdateien:

- `os/xhal/include/hal.h`
- `os/xhal/src/hal.c`

## Kern-API

## `void halInit(void)`

Quelle: `os/xhal/src/hal.c:56`

Ablauf:

1. `osalInit()` (`os/xhal/src/hal.c:59`)
2. `drvInit()` (`os/xhal/src/hal.c:62`) – Initialisierung des Base-Driver-Managers/Registry
3. `hal_lld_init()` (`os/xhal/src/hal.c:65`)
4. `HAL_USE_*`-gesteuerte Treiberinitialisierung
5. optional `halCommunityInit()`
6. `boardInit()` (`os/xhal/src/hal.c:150`)
7. optional `stInit()` falls `OSAL_ST_MODE != OSAL_ST_MODE_NONE` (`os/xhal/src/hal.c:157`)

Wesentliche Abweichung zum klassischen HAL-Core: zusätzlicher Schritt `drvInit()` vor LLD- und Treiberinitialisierung.

## Clock-API

- `halClockGetPointX()` delegiert auf `hal_lld_get_clock_point()` (`os/xhal/include/hal.h:282`).
- `halClockSwitchMode()` ist nur bei `HAL_LLD_USE_CLOCK_MANAGEMENT` verfügbar (`os/xhal/include/hal.h:300`).

## Makros, Rückgabecodes, Konfiguration

- Version: `CH_HAL_VERSION` = `"10.0.0"` (`os/xhal/include/hal.h:57`).
- Rückgabecodes enthalten zusätzlich `HAL_RET_INV_STATE` (`os/xhal/include/hal.h:101`), passend zu den zustandsbasierten XHAL-Basistreibern.
- Konfiguration über `xhalconf.h` (`os/xhal/include/hal.h:34`), Defaults für nicht gesetzte `HAL_USE_*` auf `FALSE`.

## Integrationspunkte

- Board-Layer: `board.h` / `boardInit()`
- Port-/LLD-Layer: `hal_lld.h`
- Basistreiberinfrastruktur: `drvInit()` und Base-Driver-API (siehe `docs/xhal/base-driver.md`)

## Bekannte Dokumentationslücken (dieses Modul)

- Treiberspezifische Initialisierungsdetails pro XHAL-Treiberfamilie sind noch nicht in Einzelmodulen dokumentiert.
