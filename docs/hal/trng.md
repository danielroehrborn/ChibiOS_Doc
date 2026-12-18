# HAL-Modul: TRNG (`hal_trng`)

## Quellen

- `os/hal/include/hal_trng.h`
- `os/hal/src/hal_trng.c`

## Zweck

Klassischer True-RNG-Treiber für:

- Start/Stop der Zufallshardware,
- blockierendes Erzeugen von Zufallsbytes in einen Ausgabepuffer.

## Kern-APIs

- `trngInit`, `trngObjectInit`, `trngStart`, `trngStop`
- `trngGenerate`

## Verhalten

- `trngGenerate` verlangt Zustand `TRNG_READY`.
- Während der Erzeugung wechselt der Treiber auf `TRNG_RUNNING`, danach zurück auf `TRNG_READY`.
- Rückgabewert ist boolesch (`false` Erfolg, `true` HW-Fehler).

## Dokumentationslücken

- Entropiequelle, Health-Checks und Durchsatzgrenzen sind LLD-/MCU-spezifisch.
