# Klassischer HAL-Core (`os/hal`)

## Modulzweck und Position

Der klassische HAL-Core kapselt:

- globale HAL-Initialisierung (`halInit`),
- zentrale Feature-/Treiberaktivierung über `HAL_USE_*`,
- Einbindung der port-/plattformspezifischen LLD-Schicht (`hal_lld.h`),
- Clock-Point-Abstraktion (`halClockGetPointX`, optional `halClockSwitchMode`).

Hauptquellen:

- `os/hal/include/hal.h`
- `os/hal/src/hal.c`

## Öffentliche Kern-API

## `void halInit(void)`

Quelle: `os/hal/src/hal.c:56`

### Ablauf

1. `osalInit()` (`os/hal/src/hal.c:59`)
2. `hal_lld_init()` (`os/hal/src/hal.c:62`)
3. Treiber-`*Init()` abhängig von `HAL_USE_*` (z. B. `spiInit`, `usbInit`, `rtcInit`)
4. optionales Community-Overlay `halCommunityInit()` (`os/hal/src/hal.c:144`)
5. `boardInit()` (`os/hal/src/hal.c:149`)
6. optionales `stInit()` falls `OSAL_ST_MODE != OSAL_ST_MODE_NONE` (`os/hal/src/hal.c:155`)

### Seiteneffekte

- Initialisiert globale OSAL-/HAL-Zustände.
- Ruft plattformnahe Initialisierung auf (`hal_lld_init`), damit sind Register-/Clock-Pfade betroffen (portabhängig).
- Initialisiert nur Treiber, die über Konfigurationsmakros aktiviert sind.

### Fehler-/Rückgabeverhalten

- Kein Rückgabewert; Fehlerbehandlung liegt in untergeordneten Komponenten (Debug-Asserts/Hooks/portabhängige Mechanismen).

## `halfreq_t halClockGetPointX(halclkpt_t clkpt)`

Quelle: `os/hal/include/hal.h:282`

- Inline-Wrapper auf `hal_lld_get_clock_point(clkpt)` (`os/hal/include/hal.h:286`).
- Rückgabe `0`, wenn Frequenz unbekannt ist (laut API-Kommentar).
- `X`-Klasse: für lockfreie/kontextnahe Nutzung vorgesehen.

## `bool halClockSwitchMode(const halclkcfg_t *ccp)` (optional)

Quelle: `os/hal/include/hal.h:300`

- Nur verfügbar, wenn `HAL_LLD_USE_CLOCK_MANAGEMENT` definiert ist.
- Delegiert auf `hal_lld_clock_switch_mode(ccp)`.
- Semantik (Clock-Switch erfolgreich/fehlgeschlagen) ist LLD-spezifisch.

## Makro- und Präprozessorlogik

## Versions-/Identifikationsmakros

- `CH_HAL_VERSION` = `"9.1.0"` (`os/hal/include/hal.h:55`)
- `CH_HAL_MAJOR/MINOR/PATCH` (`os/hal/include/hal.h:60` bis `os/hal/include/hal.h:70`)

## Rückgabecodes

Definiert in `os/hal/include/hal.h:93` bis `os/hal/include/hal.h:123`, u. a.:

- `HAL_RET_SUCCESS`
- `HAL_RET_CONFIG_ERROR`
- `HAL_RET_NO_RESOURCE`
- `HAL_RET_HW_BUSY`
- `HAL_RET_HW_FAILURE`
- `HAL_RET_UNKNOWN_CTL`
- `HAL_RET_IS_INVALID`

## Feature-Gating (`HAL_USE_*`)

`hal.h` setzt für nicht definierte Treiberflags Defaults auf `FALSE` (z. B. `HAL_USE_SPI`, `HAL_USE_USB`, `HAL_USE_RTC`; `os/hal/include/hal.h:144` ff.).  
`hal.c` verwendet dieselben Flags zur Initialisierungsselektion (`os/hal/src/hal.c:64` ff.).

Konsequenz: Die Treiberauswahl ist build-/konfigurationsgetrieben, nicht zur Laufzeit dynamisch.

## Datenstrukturen und Typen

- `halclkpt_t` (`unsigned`): Clock-Point-Identifier (`os/hal/include/hal.h:243`)
- `halfreq_t` (`uint32_t`): Clock-Frequenz in Hz (`os/hal/include/hal.h:248`)

## Abhängigkeiten und Integrationspunkte

- Konfigurationsheader: `halconf.h` (`os/hal/include/hal.h:32`)
- Board-Layer: `board.h` + `boardInit()` (`os/hal/include/hal.h:31`, `os/hal/src/hal.c:149`)
- LLD-Port-Layer: `hal_lld.h` (`os/hal/include/hal.h:267`)
- ST-Treiber als Spezialfall über `OSAL_ST_MODE` (`os/hal/include/hal.h:355`, `os/hal/src/hal.c:155`)

## Ablaufdiagramm `halInit`

```mermaid
flowchart TD
  A[halInit] --> B[osalInit]
  B --> C[hal_lld_init]
  C --> D{HAL_USE_*}
  D -->|TRUE je Treiber| E[*Init je Treiber]
  D -->|FALSE| F[skip]
  E --> G[halCommunityInit optional]
  F --> G
  G --> H[boardInit]
  H --> I{OSAL_ST_MODE != NONE}
  I -->|ja| J[stInit]
  I -->|nein| K[Ende]
  J --> K
```

## Bekannte Dokumentationslücken (dieses Modul)

- Treiberspezifische Initialisierungsdetails (`adcInit`, `spiInit`, `usbInit`, …) sind hier nur als Core-Einstieg dokumentiert.
- LLD-spezifische Clock-Management-Semantik ist pro Portfamilie separat zu dokumentieren.
