# HAL-Modul: Crypto (`hal_crypto`)

## Quellen
- `os/hal/include/hal_crypto.h`
- `os/hal/src/hal_crypto.c`

## Zweck
Kryptografie-Framework mit einheitlichen APIs für Blockcipher, Hash und HMAC.

## Kern-APIs
- Lifecycle: `cryInit`, `cryObjectInit`, `cryStart`, `cryStop`
- AES/DES-Familie: `cryEncrypt*`, `cryDecrypt*`, Key-Load-APIs
- Hash/HMAC: `crySHA*`, `cryHMAC*`
- optional: `cryAcquireBus`, `cryReleaseBus`

## Konfigurationsschalter
- `CRY_USE_MUTUAL_EXCLUSION` (Default `TRUE`)
- `HAL_CRY_USE_FALLBACK` und `CRY_LLD_SUPPORTS_*` capability-Masken

## Verhalten
- API-Verfügbarkeit wird über `CRY_LLD_SUPPORTS_*` und Fallbackpfade gesteuert.
- Lebenszyklus und Zustand werden im generischen Layer verwaltet.

