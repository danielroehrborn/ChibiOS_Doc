# Dokumentationsplanung (Phase 1)

Diese Planung listet die für die Gesamtdokumentation vorgesehenen Module und den jeweiligen Detaillierungsumfang.

## Modulplan

| Bereich | Geplanter Dokumentationsumfang | Zielpfad |
|---|---|---|
| Repository-Topologie | Verzeichnisse, Artefakttypen, Build-/Test-/Generatorpfade | `docs/REPOSITORY_MAP.md` |
| Gesamtarchitektur (Phase 2) | Schichten, Startpfade, Scheduler, IRQ/Port, Zeit, Sync, Fehlerbehandlung | `docs/architecture/gesamtarchitektur.md` |
| HAL/XHAL Init | Initialisierungsreihenfolge, Feature-Gating, Board-Hooks | `docs/architecture/hal-xhal-initialisierung.md` |
| RT-Kernel (`os/rt`) | Datenstrukturen, Zustände, Scheduler, Thread-Lifecycle, Timer, Sync | `docs/kernel/rt-kernel.md` |
| XHAL Base Driver | Zustandsautomat, Start/Stop/Reconfigure, Registry/Mutex | `docs/xhal/base-driver.md` |
| Klassischer HAL (`os/hal`) | API- und LLD/Port-Architektur, Treiberfamilien, Konfiguration | `docs/hal/` (geplant) |
| STM32-Ports/LLDs | RCC/Clock/IRQ/Treiberpfade und Varianten nach MCU-Familie | `docs/ports/stm32/` (geplant) |
| NIL-Kernel (`os/nil`) | Architektur und Unterschiede zu RT | `docs/kernel/nil-kernel.md` (geplant) |
| OSLIB (`os/oslib`) | Heap/Pool/Memory Utilities, Kernel-Integration | `docs/oslib/` (geplant) |
| Common (`os/common`) | Portlayer, Startup, Utilities, OOP-Bausteine | `docs/common/` (geplant) |
| SB/VFS/VNS/EX | Subsystem-Architektur, Integrationspunkte, Konfigurationspfade | `docs/sb/`, `docs/vfs/`, `docs/vns/`, `docs/ex/` (geplant) |
| Tests/Demos | Testabdeckung, Integrationspfade, Validierungsszenarien | `docs/testing/` (geplant) |
| Glossar | Begriffe und ChibiOS-spezifische Semantik | `docs/glossar.md` (geplant) |

## Priorisierte Abarbeitung

1. RT-Kernel + XHAL-Basis + Gesamtarchitektur (bereits begonnen/erstellt).
2. HAL klassisch + STM32-Port/LLD-End-to-End.
3. NIL/OSLIB/Common.
4. SB/VFS/VNS/EX.
5. Test-/Validierungsdokumente + Glossar.

## Abgrenzung

- Implementierungsstand ist maßgeblich; bestehende `doc/`-Manuals werden nur als Sekundärquelle genutzt.
- Generierte Konfigurationsdateien werden nicht als Primärlogik interpretiert; maßgeblich sind Templates + Generatorpfade.
