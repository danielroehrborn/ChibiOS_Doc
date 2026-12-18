# Glossar (ChibiOS-Implementierungskontext)

## A

**API-Suffixe (`X`/`S`/`I`)**  
Kontextvertrag von ChibiOS-APIs: ohne Suffix = Thread-Kontext, `X` = beliebiger Kontext, `S` = systemgelockter Kontext, `I` = ISR/systemgelockter Kontext.

## B

**Board Layer**  
Boardspezifische Initialisierung und Pin-/Peripheriemapping, üblicherweise über `board.mk`/`board.h`.

## C

**CH_CFG_\***  
Konfigurationsmakros des RT-Kernels (z. B. Scheduler-, Debug-, Zeit- und Feature-Gating).

**ChibiOS/RT**  
Der präemptive RT-Kernel unter `os/rt` mit Threads, Scheduler, Timer- und Synchronisationsdiensten.

## D

**Driver VMT**  
Virtuelle Methodentabelle in HAL/XHAL-Treiberobjekten zur Kapselung treiberspezifischer Operationen.

## F

**Fastcall**  
SB-Pfad für nicht blockierende, kontextverträgliche Aufrufe; nur APIs verwenden, die den Fast-/ISR-Kontextvertrag erfüllen.

## H

**HAL (klassisch)**  
Klassische Hardware-Abstraktionsschicht unter `os/hal` mit Treiber-Frontend plus Port-/LLD-Backend.

**Host (SB)**  
Sandbox-Hostanteil unter `os/sb/host`, der Lifecycle, Syscalls und VIO/VRQ-Kopplung steuert.

## I

**ISR**  
Interrupt Service Routine; Kontext mit strikten API-/Locking-Anforderungen.

## L

**LLD (Low Level Driver)**  
Plattform-/MCU-spezifischer Treiberunterbau unterhalb der HAL/XHAL-Frontend-APIs.

## N

**NIL**  
Kompakter Kernelpfad unter `os/nil` mit reduziertem Funktionsumfang gegenüber `os/rt`.

## O

**OSAL**  
Abstraktionsschicht für Betriebssystemdienste zwischen HAL und Kernel (`rt`, `nil` oder andere Backends).

**OSLIB**  
Zusätzliche Laufzeit-/Hilfsbausteine unter `os/oslib` (z. B. Heap/Pool/IPC-nahe Utilities).

## P

**Port Layer**  
Architektur-/Compiler-spezifische Kernelanbindung (`os/common/ports/*`), inkl. Kontextwechsel- und IRQ-Mechanik.

## R

**Registry (RT)**  
Optionale Thread-Registrierungsfunktionen (`CH_CFG_USE_REGISTRY`) für Diagnose/Iteration über aktive Threads.

## S

**SB (Sandbox)**  
Subsystem unter `os/sb` zur Ausführung isolierter Komponenten mit Host-/User-/Syscall- und VIO-Pfaden.

**Smart Build (`USE_SMART_BUILD`)**  
Buildoption zur Reduktion unnötiger Kompilate auf aktiv genutzte Module in der aktuellen Konfiguration.

**Syscall (SB)**  
Kontrollierter Übergang von SB-Usercode in Hostdienste, typischerweise über Opcode-/Dispatch-Tabellen.

## T

**TESTSRC / TESTINC**  
Make-Variablen zur Einbindung von Testquellen und Includepfaden (`os/test`, `test/*`).

## V

**VFS**  
Virtuelles Dateisystem unter `os/vfs` mit Parser-, Node- und Treiberabstraktionen.

**VIO / VRQ (SB)**  
Virtuelle I/O- und Request-Pfade der Sandbox, über die Host und Userdienste gekoppelt werden.

**VNS**  
Netzwerknahe Abstraktionsschicht unter `os/vns` (aktuell v. a. `vnsnetif`-zentrierter Umfang).

## X

**XHAL**  
Erweiterte HAL-Schicht unter `os/xhal` mit zustandsbehafteter Treiberbasis (`hal_base_driver`) und konsistenter Lifecycle-API.
