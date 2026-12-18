# EX-Subsystem: Sensor-Interfaces und Gerätetreiber (`os/ex`)

## Quellen

- `os/ex/include/ex.h`
- `os/ex/include/ex_sensors.h`
- `os/ex/include/ex_*.h`
- `os/ex/devices/`
- Beispieltreiber: `os/ex/devices/ST/hts221.c`

## Zweck

EX bündelt wiederverwendbare Sensor-/Aktor-Interfaces und konkrete Gerätetreiber:

- generische Basisschnittstellen (z. B. `BaseSensor`),
- fachspezifische Interfacefamilien (Accelerometer, Gyroscope, Thermometer, …),
- herstellerspezifische Treiber in `os/ex/devices`.

## Kernstruktur

1. **`ex.h` als Sammel-Header**
   - bindet alle EX-Interfaceheader zentral ein.
2. **Basisschnittstelle `BaseSensor`**
   - Methoden: Kanalanzahl, Rohdaten lesen, „cooked“ Daten lesen.
   - reine VMT-Schnittstelle ohne eigene Datenhaltung/Implementierung.
3. **Gerätetreiber**
   - implementieren konkrete Interface-VMTs und Buszugriffe (I2C/SPI etc.).
   - Beispiel `hts221.c`: Registerzugriffe, Kalibrierung, Raw/Cooked-Pfade.

## Implementierungsbeobachtungen am Beispiel HTS221

- Rohzugriff über I2C-Helfer (`*_ReadRegister`, `*_WriteRegister`).
- Initiale Kalibrierung aus Sensor-Registern (Bias/Sensitivity-Berechnung).
- Öffentliche Read-Pfade prüfen Treiberzustand und Buszustand explizit.

## Einordnung für Phase 4

EX ist modular aufgebaut: einheitliche Interfaceverträge im `include`-Bereich, konkrete Geräteimplementierungen im `devices`-Baum.
