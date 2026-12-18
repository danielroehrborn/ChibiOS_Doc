# XHAL-Modul: Callback Base Driver (`hal_cb_driver`)

## Quellen

- `os/xhal/include/hal_cb_driver.h`
- `os/xhal/src/hal_cb_driver.c`

## Zweck

`hal_cb_driver` erweitert `hal_base_driver` um ein einheitliches Callback-Modell für asynchrone Treiber.

## Zustandsmodell-Erweiterung

Zusätzliche Callback-bezogene Zustände:

- `HAL_DRV_STATE_HALF`
- `HAL_DRV_STATE_FULL`
- `HAL_DRV_STATE_COMPLETE`
- `HAL_DRV_STATE_ERROR`

Quelle: `hal_cb_driver.h`.

## Strukturerweiterung

`hal_cb_driver` enthält zusätzlich:

- `drv_cb_t cb` (kann `NULL` sein).

## Objektlebenszyklus

- `__cbdrv_objinit_impl` (`hal_cb_driver.c`) ruft Basisklassen-Init und setzt `cb = NULL`.
- `__cbdrv_dispose_impl` delegiert auf Basisklassen-Dispose.

## Callback-Setzen

- `drvSetCallbackX` (inline) -> `__cbdrv_setcb_impl`.
- `__cbdrv_setcb_impl` speichert Callback und ruft danach VMT-Hook `oncbset`.
- Default-Hook `__cbdrv_oncbset_impl` ist No-Op, kann in abgeleiteten Treibern überschrieben werden (z. B. IRQ-Enable/Disable).

## Callback-Invoke-Makros

Makros wie:

- `__cbdrv_invoke_cb`
- `__cbdrv_invoke_half_cb`
- `__cbdrv_invoke_full_cb`
- `__cbdrv_invoke_complete_cb`
- `__cbdrv_invoke_error_cb`

setzen optional Transient-Zustände vor Callback-Aufruf und stellen Endzustände wieder her, sofern Callback den Zustand nicht selbst geändert hat.

## Dokumentationslücken

- Treiberspezifische Nutzungsmuster (welcher Callback bei welchen HW-Events) folgen in den jeweiligen XHAL-Treiberkapiteln.
