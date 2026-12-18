# Dokumentationsstatus

Statuswerte:
- **Noch nicht untersucht**
- **In Analyse**
- **Dokumentation erstellt**
- **Überprüft**
- **Unvollständig**

## Modulstatus

| Bereich | Status | Kommentar |
|---|---|---|
| Repository-Gesamtstruktur | Dokumentation erstellt | Erstfassung in `docs/REPOSITORY_MAP.md` vorhanden |
| Dokumentationsplanung (Phase 1) | Dokumentation erstellt | `docs/DOCUMENTATION_PLAN.md` erstellt |
| Phase-1/2-Abnahmecheck | Dokumentation erstellt | `docs/PHASE1_PHASE2_CHECK.md` erstellt |
| Phase-3-Abnahmecheck | Dokumentation erstellt | `docs/PHASE3_CHECK.md` erstellt |
| Phase-4-Abnahmecheck | Dokumentation erstellt | `docs/PHASE4_CHECK.md` erstellt |
| Phase-5-Abnahmecheck | Überprüft | `docs/PHASE5_CHECK.md` erstellt und mit Inventarabgleich ergänzt |
| Architektur: Gesamtarchitektur (Phase 2) | Überprüft | `docs/architecture/gesamtarchitektur.md` vorhanden, im README verlinkt und deckt den geplanten Scope (Schichten/Startpfade/Scheduler/IRQ/Zeit/Sync/Fehlerpfade) ab |
| Architektur: HAL/XHAL Init-Pfad | Überprüft | `docs/architecture/hal-xhal-initialisierung.md` vorhanden, im README verlinkt und deckt Init-Reihenfolge/Feature-Gating/Board-Hooks ab |
| XHAL-Core (`os/xhal`) | Dokumentation erstellt | Core-Modul in `docs/xhal/xhal-core.md` dokumentiert |
| XHAL `hal_base_driver` | Dokumentation erstellt | Zustandsautomat, API-Verträge, Fehlercodes dokumentiert |
| XHAL `hal_cb_driver` | Dokumentation erstellt | `docs/xhal/cb-driver.md` erstellt |
| XHAL `hal_channels` | Dokumentation erstellt | `docs/xhal/channels.md` erstellt |
| RT-Kernel (`os/rt`) | Dokumentation erstellt | Erstfassung in `docs/kernel/rt-kernel.md` mit Scheduler/Threads/Timer/Sync vorhanden |
| RT `chsem` | Dokumentation erstellt | `docs/kernel/semaphores.md` erstellt |
| RT `chmtx` | Dokumentation erstellt | `docs/kernel/mutexes.md` erstellt |
| RT `chcond` | Dokumentation erstellt | `docs/kernel/condition-variables.md` erstellt |
| RT `chevents` | Dokumentation erstellt | `docs/kernel/events.md` erstellt |
| RT `chmsg` | Dokumentation erstellt | `docs/kernel/messages.md` erstellt |
| RT `chregistry` | Dokumentation erstellt | `docs/kernel/registry.md` erstellt |
| RT `chsys` | Dokumentation erstellt | `docs/kernel/system.md` erstellt |
| RT `chschd` | Dokumentation erstellt | `docs/kernel/scheduler.md` erstellt |
| RT `chthreads` | Dokumentation erstellt | `docs/kernel/threads.md` erstellt |
| RT `chvt` | Dokumentation erstellt | `docs/kernel/virtual-timers.md` erstellt |
| RT `chdebug` | Dokumentation erstellt | `docs/kernel/debug.md` erstellt |
| RT `chdynamic` | Dokumentation erstellt | `docs/kernel/dynamic-threads.md` erstellt |
| RT `chinstances` | Dokumentation erstellt | `docs/kernel/instances.md` erstellt |
| RT `chrfcu` | Dokumentation erstellt | `docs/kernel/rfcu.md` erstellt |
| RT `chsafety` | Dokumentation erstellt | `docs/kernel/safety.md` erstellt |
| RT `chstats` | Dokumentation erstellt | `docs/kernel/statistics.md` erstellt |
| RT `chtm` | Dokumentation erstellt | `docs/kernel/time-measurement.md` erstellt |
| RT `chtrace` | Dokumentation erstellt | `docs/kernel/trace.md` erstellt |
| NIL-Kernel (`os/nil`) | Dokumentation erstellt | Kernelpfade und Modulgating in `docs/kernel/nil-kernel.md` dokumentiert |
| HAL klassisch (`os/hal`) | Dokumentation erstellt | Core-Modul in `docs/hal/klassischer-hal-core.md` dokumentiert |
| HAL `hal_spi` | Dokumentation erstellt | `docs/hal/spi.md` erstellt |
| HAL `hal_rtc` | Dokumentation erstellt | `docs/hal/rtc.md` erstellt |
| HAL `hal_usb` | Dokumentation erstellt | `docs/hal/usb.md` erstellt |
| HAL `hal_i2c` | Dokumentation erstellt | `docs/hal/i2c.md` erstellt |
| HAL `hal_uart` | Dokumentation erstellt | `docs/hal/uart.md` erstellt |
| HAL `hal_can` | Dokumentation erstellt | `docs/hal/can.md` erstellt |
| HAL `hal_pwm` | Dokumentation erstellt | `docs/hal/pwm.md` erstellt |
| HAL `hal_adc` | Dokumentation erstellt | `docs/hal/adc.md` erstellt |
| HAL `hal_gpt` | Dokumentation erstellt | `docs/hal/gpt.md` erstellt |
| HAL `hal_icu` | Dokumentation erstellt | `docs/hal/icu.md` erstellt |
| HAL `hal_sdc` | Dokumentation erstellt | `docs/hal/sdc.md` erstellt |
| HAL `hal_wdg` | Dokumentation erstellt | `docs/hal/wdg.md` erstellt |
| HAL `hal_wspi` | Dokumentation erstellt | `docs/hal/wspi.md` erstellt |
| HAL `hal_serial` | Dokumentation erstellt | `docs/hal/serial.md` erstellt |
| HAL `hal_serial_usb` | Dokumentation erstellt | `docs/hal/serial_usb.md` erstellt |
| HAL `hal_trng` | Dokumentation erstellt | `docs/hal/trng.md` erstellt |
| HAL `hal_mac` | Dokumentation erstellt | `docs/hal/mac.md` erstellt |
| HAL `hal_buffered_serial` | Dokumentation erstellt | `docs/hal/buffered_serial.md` erstellt |
| HAL `hal_buffers` | Dokumentation erstellt | `docs/hal/buffers.md` erstellt |
| HAL `hal_crypto` | Dokumentation erstellt | `docs/hal/crypto.md` erstellt |
| HAL `hal_dac` | Dokumentation erstellt | `docs/hal/dac.md` erstellt |
| HAL `hal_dspl` | Dokumentation erstellt | `docs/hal/dspl.md` erstellt |
| HAL `hal_efl` | Dokumentation erstellt | `docs/hal/efl.md` erstellt |
| HAL `hal_flash` | Dokumentation erstellt | `docs/hal/flash.md` erstellt |
| HAL `hal_i2s` | Dokumentation erstellt | `docs/hal/i2s.md` erstellt |
| HAL `hal_mmc_spi` | Dokumentation erstellt | `docs/hal/mmc_spi.md` erstellt |
| HAL `hal_mmcsd` | Dokumentation erstellt | `docs/hal/mmcsd.md` erstellt |
| HAL `hal_pal` | Dokumentation erstellt | `docs/hal/pal.md` erstellt |
| HAL `hal_queues` | Dokumentation erstellt | `docs/hal/queues.md` erstellt |
| HAL `hal_safety` | Dokumentation erstellt | `docs/hal/safety.md` erstellt |
| HAL `hal_sio` | Dokumentation erstellt | `docs/hal/sio.md` erstellt |
| HAL `hal_st` | Dokumentation erstellt | `docs/hal/st.md` erstellt |
| XHAL `hal_spi` | Dokumentation erstellt | `docs/xhal/spi.md` erstellt |
| XHAL `hal_i2c` | Dokumentation erstellt | `docs/xhal/i2c.md` erstellt |
| XHAL `hal_rtc` | Dokumentation erstellt | `docs/xhal/rtc.md` erstellt |
| XHAL `hal_usb` | Dokumentation erstellt | `docs/xhal/usb.md` erstellt |
| XHAL `hal_adc` | Dokumentation erstellt | `docs/xhal/adc.md` erstellt |
| XHAL `hal_can` | Dokumentation erstellt | `docs/xhal/can.md` erstellt |
| XHAL `hal_pwm` | Dokumentation erstellt | `docs/xhal/pwm.md` erstellt |
| XHAL `hal_sdc` | Dokumentation erstellt | `docs/xhal/sdc.md` erstellt |
| XHAL `hal_sio` | Dokumentation erstellt | `docs/xhal/sio.md` erstellt |
| XHAL `hal_trng` | Dokumentation erstellt | `docs/xhal/trng.md` erstellt |
| XHAL `hal_gpt` | Dokumentation erstellt | `docs/xhal/gpt.md` erstellt |
| XHAL `hal_icu` | Dokumentation erstellt | `docs/xhal/icu.md` erstellt |
| XHAL `hal_wdg` | Dokumentation erstellt | `docs/xhal/wdg.md` erstellt |
| XHAL `hal_wspi` | Dokumentation erstellt | `docs/xhal/wspi.md` erstellt |
| XHAL `hal_usb_cdc` | Dokumentation erstellt | `docs/xhal/usb_cdc.md` erstellt |
| XHAL `hal_dac` | Dokumentation erstellt | `docs/xhal/dac.md` erstellt |
| XHAL `hal_efl` | Dokumentation erstellt | `docs/xhal/efl.md` erstellt |
| XHAL `hal_eth` | Dokumentation erstellt | `docs/xhal/eth.md` erstellt |
| XHAL `hal_flash_base` | Dokumentation erstellt | `docs/xhal/flash_base.md` erstellt |
| XHAL `hal_i2s` | Dokumentation erstellt | `docs/xhal/i2s.md` erstellt |
| XHAL `hal_pal` | Dokumentation erstellt | `docs/xhal/pal.md` erstellt |
| XHAL `hal_queues` | Dokumentation erstellt | `docs/xhal/queues.md` erstellt |
| XHAL `hal_safety` | Dokumentation erstellt | `docs/xhal/safety.md` erstellt |
| XHAL `hal_st` | Dokumentation erstellt | `docs/xhal/st.md` erstellt |
| STM32-Ports/LLDs (`os/hal/ports/STM32`, `os/xhal/ports/STM32`) | Überprüft | Übersichts-/Build-/IRQ-/RCC-/Matrixdoku plus End-to-End-Familienseiten (TIM/USART/I2C/CAN-FDCAN) in `docs/ports/stm32/*.md` erstellt und gegen LLD/ISR/Buildpfade abgeglichen |
| OSLIB (`os/oslib`) | Dokumentation erstellt | Core- sowie IPC/Runtime-Bausteine in `docs/oslib/*.md` dokumentiert |
| Common (`os/common`) | Dokumentation erstellt | Struktur/Build, Port/Startup und OOP/Utils/Abstractions in `docs/common/*.md` dokumentiert |
| SB (`os/sb`) | Überprüft | Architektur, Host/Syscall, VIO/VRQ/Posix und User-Bridge in `docs/sb/*.md` dokumentiert |
| VFS (`os/vfs`) | Überprüft | Core, Treiberfamilien, Parser/Pfade/Nodes und Codegen in `docs/vfs/*.md` dokumentiert |
| VNS (`os/vns`) | Überprüft | `vnsnetif`-Basisklassen und Modulabdeckung in `docs/vns/*.md` dokumentiert |
| EX (`os/ex`) | Überprüft | Interfacearchitektur plus Treiberkatalog in `docs/ex/*.md` dokumentiert |
| Testlandschaft (`test*`) | Überprüft | Überblick, Suite-Architektur, Storm-Tests und HAL-Matrix in `docs/testing/*.md` dokumentiert und gegen Baumstruktur abgeglichen |
| Glossar | Überprüft | `docs/glossar.md` erstellt und als Querschnittsbegriffe für Kernel/HAL/XHAL/SB/VFS/VNS verankert |

## Nächste sinnvolle Arbeitspakete

1. Testlandschaft um detaillierte Einzelanalysen je `testhal`-Kategorie erweitern (z. B. USB, SPI, RTC end-to-end inkl. `cfg`-Diffs).
2. Modulübergreifende Querschnittsdokumente (Call-Graphs, Portierungsleitfäden) ergänzen.
3. Systematische Gegenüberstellung bestehender `doc/`-Manuals gegen Implementierungsstand ergänzen.

## Offene Lücken

- Noch keine modulübergreifende Call-Graph-Darstellung.
- Noch keine vollständige Portierungsdoku pro Architekturport.
- Noch keine systematische Gegenüberstellung bestehender `doc/`-Manuals gegen Implementierungsstand.
- Phase-2-Abdeckung ist begonnen, aber für HAL klassisch/LLDs/Boards noch nicht auf RT-Tiefe.
