# HAL/XHAL-Initialisierung und Startreihenfolge

## Zweck

Dieses Kapitel beschreibt den tatsächlichen Initialisierungspfad des XHAL-Stacks anhand der Implementierung.

## Primäre Einstiegsfunktion

- `halInit()` in `os/xhal/src/hal.c:56`

## Tatsächliche Reihenfolge in `halInit()`

1. `osalInit()` (OS-Abstraktionsschicht)  
   Quelle: `os/xhal/src/hal.c:59`
2. `drvInit()` (zentraler Treibermanager/Registry)  
   Quelle: `os/xhal/src/hal.c:62`
3. `hal_lld_init()` (plattformnahe HAL-LLD-Initialisierung)  
   Quelle: `os/xhal/src/hal.c:65`
4. Treiber-`*Init()` abhängig von `HAL_USE_*`-Makros  
   Quellenbeispiel: `os/xhal/src/hal.c:67` bis `os/xhal/src/hal.c:127`
5. Optional Community-Overlay `halCommunityInit()`  
   Quelle: `os/xhal/src/hal.c:142` bis `os/xhal/src/hal.c:145`
6. `boardInit()` (board-spezifische Initialisierung)  
   Quelle: `os/xhal/src/hal.c:149`
7. Optionales `stInit()` abhängig von `OSAL_ST_MODE`  
   Quelle: `os/xhal/src/hal.c:155`

## Konfigurationsabhängigkeit

Die Initialisierung einzelner Treiberblöcke ist präprozessorgesteuert.  
Beispiel: `#if (HAL_USE_SPI == TRUE)` in `os/xhal/src/hal.c:112`.

Die Makros werden über `xhalconf.h` eingespeist (Einbindung in `os/xhal/include/hal.h:32`), wobei `hal.h` Defaults auf `FALSE` setzt, falls ein `HAL_USE_*` nicht definiert ist (z. B. `HAL_USE_SPI` in `os/xhal/include/hal.h`).

## Ablaufdiagramm

```mermaid
flowchart TD
  A[halInit] --> B[osalInit]
  B --> C[drvInit]
  C --> D[hal_lld_init]
  D --> E{HAL_USE_*}
  E -->|TRUE je Treiber| F[*Init je Treiber]
  E -->|FALSE| G[Überspringen]
  F --> H[halCommunityInit optional]
  G --> H
  H --> I[boardInit]
  I --> J{OSAL_ST_MODE != NONE}
  J -->|ja| K[stInit]
  J -->|nein| L[Ende]
  K --> L
```

## Architekturimplikationen

- Die Reihenfolge erzwingt, dass OSAL und Treibermanager vor allen Treiber-`Init()`-Aufrufen stehen.
- `boardInit()` erfolgt **nach** den globalen Treiber-Init-Funktionen; board-spezifischer Code darf daher auf global initialisierte HAL-Infrastruktur aufsetzen.
- Der ST-Treiber ist bewusst separat an `OSAL_ST_MODE` gekoppelt und nicht Teil des normalen `HAL_USE_*`-Schemas.

## Dokumentationslücken in diesem Kapitel

- Nicht alle einzelnen `*Init()`-Funktionen wurden bereits bis in ihre LLD-Endpunkte verfolgt.
- Portspezifische Unterschiede (z. B. STM32 vs. andere Familien) sind hier noch nicht detailliert.
