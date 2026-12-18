# XHAL-Modul: ETH (`hal_eth`)

## Quellen
- `os/xhal/include/hal_eth.h`
- `os/xhal/src/hal_eth.c`

## Zweck
XHAL-Ethernet-Treiberrahmen für Linkstatus- und Descriptor/Handle-Wartepfade.

## Kern-APIs
- Lifecycle/VMT: `__eth_start_impl`, `__eth_stop_impl`
- `ethPollLinkStatus`
- `ethWaitReceiveHandle`, `ethWaitTransmitHandle`

## Konfigurationsschalter
- `ETH_USE_SYNCHRONIZATION`
- `ETH_USE_EVENTS`
- `ETH_USE_CONFIGURATIONS`

## Verhalten
- Kombiniert nicht-blockierende Statusabfrage mit optionalen Synchronisationswarteschlangen.

