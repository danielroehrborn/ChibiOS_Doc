# Repository-Map (Implementierungsfokus)

## Top-Level-Struktur

| Pfad | Rolle |
|---|---|
| `os/` | Kernkomponenten von ChibiOS (Kernel, HAL/XHAL, Middleware-nahe Subsysteme) |
| `demos/` | Beispielprojekte für viele Targets/Boards |
| `test/`, `testhal/`, `testxhal/`, `testrt/`, `testsb/`, `testex/` | Test- und Integrationsprojekte |
| `tools/` | Generatoren, Updater, Build-/Style-Helfer |
| `doc/` | Bestehende Doku-Build-/Manual-Einstiege (HTML-Launcher) |
| `ext/` | Externe Bibliotheken (nicht originärer ChibiOS-Kern) |

## Hardwareplattformen, Ports und Board-Support (Bestandsaufnahme)

- Architektur-Portfamilien unter `os/common/ports/`: 15 (u. a. `ARMv6-M`, `ARMv7-M`, `ARMv7-M-ALT`, `ARMv8-M-ML`, `AVR`, `SPC5`, Simulator-Ports).
- HAL-Portfamilien unter `os/hal/ports/`: 9 (`ADUCM`, `AVR`, `LPC`, `MAX32`, `RP`, `SPC5`, `STM32`, `simulator`, `common`).
- Board-Definitionen unter `os/hal/boards/`: 141 Verzeichnisse (davon 94 mit `ST_*`-Präfix).

Diese Zahlen sind als Inventar für die Dokumentationspriorisierung gedacht, nicht als API-/Support-Garantie.

## Komponentenübersicht unter `os/`

| Pfad | Komponente | Charakter |
|---|---|---|
| `os/rt` | ChibiOS/RT Kernel | hardwareunabhängiger Kern + portabhängige Anteile |
| `os/nil` | ChibiOS/NIL Kernel | kleinerer Kernel-Variantenzweig |
| `os/hal` | klassischer HAL-Stack inkl. Ports/LLD/Boards | stark hardwareabhängig ab Port/LLD-Ebene |
| `os/xhal` | neuer HAL-Stack mit gemeinsamen Driver-Basisklassen | Mix aus generischen Interfaces + portabhängigen LLDs |
| `os/common` | gemeinsame Infrastruktur (OOP, Startup, Utilities, Ports) | überwiegend plattformübergreifend |
| `os/oslib` | OS-nahe Bibliotheken für RT/NIL | überwiegend plattformübergreifend |
| `os/sb` | Sandbox-Subsystem | architektur-/portabhängige Teile vorhanden |
| `os/vfs` | Virtual File System | überwiegend plattformübergreifend |
| `os/vns` | Virtual Networking Subsystem | plattformübergreifende Kernteile |
| `os/ex` | zusätzliche Komponenten/Erweiterungen | gemischt |

## STM32-Fokusbereiche im Repository

- HAL-Portbasis für STM32: `os/hal/ports/STM32/`
- STM32-LLD-Familien und Versionen: `os/hal/ports/STM32/LLD/`
- Gerätefamilien-spezifische Portordner (z. B. `STM32F4xx`, `STM32H7xx`, `STM32U3xx`): `os/hal/ports/STM32/`

## Generierte bzw. generatornahe Bereiche

| Pfad | Zweck |
|---|---|
| `os/xhal/codegen/` | XML-Beschreibungen für XHAL-API-/Treibergenerierung |
| `tools/ftl/processors/conf/*` | FTL-Templates für Konfigurationsheader (`halconf`, `xhalconf`, `mcuconf`, `xmcuconf`, …) |
| `tools/updater/` | Skripte zur Regeneration/Verteilung der Konfigurationsartefakte |

## Build-/Tooling-Hinweise

- Legacy/klassischer Buildpfad ist Make-zentriert (`tools/mk/autobuild.mk`).
- Demos/Tests enthalten je Ziel eigene Konfigurationssets.

## Testlandschaft

| Pfad | Schwerpunkt |
|---|---|
| `test/rt`, `test/nil` | Kernelnahe funktionale Tests |
| `test/hal` | HAL-Tests |
| `test/oslib`, `test/mfs`, `test/crypto` | Bibliotheks-/Subsystemtests |
| `testhal/`, `testxhal/` | Integrationsdemos für HAL/XHAL-Treiber |
| `testrt/` | RT-Stresstests (z. B. IRQ/VT/FPU-Storm) |

## Zentrale Abhängigkeitsbeziehungen (hochlevelig)

1. Kernel (`os/rt` oder `os/nil`) + OSAL bilden Laufzeitgrundlage.
2. HAL/XHAL liegen darüber und binden hardwareabhängige LLD-/Portschichten ein.
3. Boards und MCU-Konfigurationen (aus `mcuconf`/`xmcuconf`, `halconf`/`xhalconf`) steuern aktivierte Treiber und Verhalten.
4. VFS/VNS/SB/EX bauen je nach Einsatzfall auf Kernel- und HAL-Funktionalität auf.

## Phase-1-Pflichtpunkte (1–7) explizit beantwortet

1. **Welche Komponenten existieren?**  
   Siehe Top-Level + `os/`-Komponentenübersicht in dieser Datei.
2. **Welche Aufgaben erfüllen sie?**  
   Je Komponente in Tabellenform unter „Top-Level-Struktur“ und „Komponentenübersicht unter `os/`“.
3. **Welche Komponenten hängen voneinander ab?**  
   Siehe „Zentrale Abhängigkeitsbeziehungen“.
4. **Welche Komponenten sind hardwareunabhängig?**  
   Vor allem Kernel-/OSLIB-/VFS-/VNS-Kernanteile (mit Port-Grenzen).
5. **Welche sind hardware-/architekturspezifisch?**  
   Primär `os/common/ports`, `os/hal/ports`, `os/hal/boards`, LLDs.
6. **Welche Funktionen sind optional/konfigurationsabhängig?**  
   Treiber- und Kernel-Features via `chconf`/`halconf`/`xhalconf`-Makros und `HAL_USE_*`/`CH_CFG_*`-Schalter.
7. **Welche Teile sind generiert, extern oder nicht primär OS-Kern?**  
   `tools/ftl`, `tools/updater`, `os/xhal/codegen`, `ext/`, Teile von `doc/`.

## Bekannte Grenzen dieser Map (aktueller Stand)

- Detailabhängigkeiten auf Symbol-/Funktionsniveau sind noch nicht vollständig für alle Module erhoben.
- Port-spezifische Unterschiede außerhalb der bisher begonnenen XHAL-Dokumentation sind noch in Analyse.
