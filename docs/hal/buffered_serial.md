# HAL-Modul: Buffered Serial (`hal_buffered_serial`)

## Quellen
- `os/hal/include/hal_buffered_serial.h`
- `os/hal/src/hal_buffered_serial.c`

## Zweck
Wrapper für gepufferten seriellen I/O über `BufferedSerial` mit ISR-nahen Helfern.

## Kern-APIs
- `bsIncomingDataI`
- `bsRequestDataI`

## Verhalten
- Bindet RX/TX-Queue-Logik an den Buffered-Serial-Kanal.
- Ist als Ergänzung zu `hal_serial`/`hal_buffers` gedacht, nicht als Volltreiber.

