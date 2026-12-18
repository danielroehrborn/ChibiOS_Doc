# XHAL Base Driver (`hal_base_driver`)

## Modulzweck

`hal_base_driver` ist die gemeinsame Basisklasse für zustandsbehaftete XHAL-Treiber.  
Sie bündelt:

- ein einheitliches Zustandsmodell,
- Start/Stop- und Reconfigure-Abläufe,
- optionale Mutual Exclusion,
- optionale Registry-Verkettung inkl. Lookup per Name.

Hauptquellen:
- `os/xhal/include/hal_base_driver.h`
- `os/xhal/src/hal_base_driver.c`

## Zustandsmodell

Definierte Zustände (`driver_state_t`):

- `HAL_DRV_STATE_UNINIT`
- `HAL_DRV_STATE_STOP`
- `HAL_DRV_STATE_STOPPING`
- `HAL_DRV_STATE_STARTING`
- `HAL_DRV_STATE_READY`
- `HAL_DRV_STATE_ACTIVE`

Quelle: `os/xhal/include/hal_base_driver.h:40` bis `os/xhal/include/hal_base_driver.h:45`.

Praktisch verwendet `drvStart()`/`drvStop()` vor allem `STOP`, `STARTING`, `STOPPING`, `READY`; `ACTIVE` ist für abgeleitete Treiber-/Betriebszustände vorgesehen.

## Datenstruktur `hal_base_driver_c`

Wesentliche Felder:

- `state`: aktueller Treiberzustand
- `config`: aktive Konfiguration (Pointer wird behalten, nicht kopiert)
- `arg`: frei nutzbares Argumentfeld
- `mutex` (optional): nur bei `HAL_USE_MUTUAL_EXCLUSION == TRUE`
- `id`, `name`, `regent` (optional): nur bei `HAL_USE_REGISTRY == TRUE`

Quelle: `os/xhal/include/hal_base_driver.h` (Struct-Definition im Abschnitt `struct hal_base_driver`).

## Konfigurationsschalter

- `HAL_USE_MUTUAL_EXCLUSION` (Default `TRUE`)  
  Quelle: `os/xhal/include/hal_base_driver.h:61`
- `HAL_USE_REGISTRY` (Default `TRUE`)  
  Quelle: `os/xhal/include/hal_base_driver.h:69`

## Objektlebenszyklus

### Initialisierung

`__drv_objinit_impl()`:

1. ruft Basisobjekt-Init auf,
2. setzt `state = STOP`, `arg = NULL`, `config = NULL`,
3. initialisiert Mutex,
4. hängt Treiber optional in Registry ein.

Quelle: `os/xhal/src/hal_base_driver.c:211`.

### Finalisierung

`__drv_dispose_impl()` entfernt den Treiber aus der Registry und ruft danach die Basisfinalisierung.  
Quelle: `os/xhal/src/hal_base_driver.c` (Funktion direkt nach `__drv_objinit_impl()`).

## Zentrale APIs und tatsächliches Verhalten

## `drvInit()`

Initialisiert die Registry-Liste (zirkulärer Header), wenn Registry aktiviert ist.  
Quelle: `os/xhal/src/hal_base_driver.c:98`.

## `drvStart(void *ip, const void *config)`

Quelle: `os/xhal/src/hal_base_driver.c:285`.

Verhalten:

- Fehler `HAL_RET_INV_STATE`, wenn Zustand `UNINIT`, `STARTING`, `STOPPING`.
- Bei `STOP`:
  - Zustand unter SysLock auf `STARTING`,
  - außerhalb des Locks physischer Start via VMT (`__drv_start()`),
  - bei Erfolg Zustand `READY`, sonst zurück auf `STOP` und `config = NULL`.
- Bei `READY`:
  - `config == NULL`: no-op (idempotenter Start),
  - `config != NULL` und ungleich bisheriger Konfiguration: Live-Reconfigure via `__drv_set_cfg()`.

Wichtig: Bei erfolgreichem physischem Start wird per Assert erwartet, dass LLD eine gültige `self->config` setzt.

## `drvStop(void *ip)`

Quelle: `os/xhal/src/hal_base_driver.c:355`.

Verhalten:

- Wenn bereits `STOP`/`STARTING`/`STOPPING`: keine physische Stop-Aktion.
- Sonst:
  - Zustand unter Lock auf `STOPPING`,
  - physischer Stop außerhalb Lock via `__drv_stop()`,
  - danach unter Lock Zustand `STOP`, `config = NULL`.

## `drvSetCfgX(void *ip, const void *config)`

Quelle: `os/xhal/src/hal_base_driver.c:407`.

Verhalten:

- Nur in `READY` gültig.
- Reconfiguration via `__drv_set_cfg()`.
- Fehlercodes:
  - `HAL_RET_INV_STATE` (nicht `READY`)
  - `HAL_RET_CONFIG_ERROR` (Konfiguration abgelehnt)

## `drvSelectCfgX(void *ip, unsigned cfgnum)`

Quelle: `os/xhal/src/hal_base_driver.c:449`.

Verhalten:

- Nur in `READY` wirksam.
- Wählt vorkonfigurierte Konfiguration via `__drv_sel_cfg()`.
- Bei Erfolg wird `self->config` auf den zurückgelieferten Pointer gesetzt.

## Registry-spezifische API

Wenn `HAL_USE_REGISTRY == TRUE`:

- `drvRegGetFirstX()` / `drvRegGetNextX()` iterieren über die Registry-Liste.
- `drvStartByName()` sucht nach `drvGetNameX() == name` und ruft `drvStart(..., NULL)`.

Quellen:
- `os/xhal/src/hal_base_driver.c:117`
- `os/xhal/src/hal_base_driver.c:140`
- `os/xhal/src/hal_base_driver.c:165`

## Synchronisations- und Kontextaspekte

- Zustandswechsel erfolgen unter `osalSysLock()` / `osalSysUnlock()`.
- Physische Start/Stop-Operationen werden bewusst außerhalb des SysLocks ausgeführt.
- Mutual-Exclusion-APIs (`drvLock`/`drvUnlock`) arbeiten über Treiber-Mutex (falls aktiviert) und sind getrennt von SysLock-State-Übergängen.

## Fehlercodes im Zusammenspiel mit HAL

Die Basistreiberfunktionen nutzen `HAL_RET_*`-Codes aus `hal.h`, u. a.:

- `HAL_RET_SUCCESS`
- `HAL_RET_INV_STATE`
- `HAL_RET_CONFIG_ERROR`
- `HAL_RET_NO_RESOURCE`
- `HAL_RET_HW_BUSY`
- `HAL_RET_HW_FAILURE`

Quelle: `os/xhal/include/hal.h:95` bis `os/xhal/include/hal.h:123`.

## Offene Punkte / Grenzen dieser Modul-Doku

- Verhalten einzelner abgeleiteter Treiber bei `__drv_start`, `__drv_stop`, `__drv_set_cfg`, `__drv_sel_cfg` ist noch nicht pro Treiberfamilie aufgeschlüsselt.
- Registry-Namenskonventionen (`drvSetNameX`) sind noch nicht repositoryweit inventarisiert.
