# EX Treiberkatalog und Gerätefamilien (`os/ex/devices`)

## Quellen

- `os/ex/include/ex_*.h`
- `os/ex/devices/ADI/*`
- `os/ex/devices/Bosch/*`
- `os/ex/devices/ST/*`

## Interface-Familien

Die EX-Basisinterfaces decken u. a. ab:

- Sensor-Basis (`ex_sensors.h`)
- Accelerometer, Barometer, Compass, Gyroscope
- Hygrometer, Rangefinder, Thermometer
- Displays

Typisches Muster: `ReadRaw`/`ReadCooked` plus kanal-/achsenbezogene Hilfsmakros.

## Treiber nach Hersteller

### ADI

- ADXL317
- ADXL355

### Bosch

- BMP085

### ST

- HTS221
- L3GD20
- LIS302DL
- LIS3DSH
- LIS3MDL
- LPS22HB
- LPS25H
- LSM303AGR
- LSM303DLHC
- LSM6DS0
- LSM6DSL
- VL53L0X (Header im aktuellen Stand)

## Konfigurationsmuster der Gerätetreiber

Geräteheader verwenden konsistente Compile-Time-Schalter, typischerweise:

- `*_USE_I2C`
- `*_USE_SPI` (falls unterstützt)
- `*_USE_ADVANCED`

Damit werden Transportpfad und optionale Features pro Treiber gezielt aktiviert.
