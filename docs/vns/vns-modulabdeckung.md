# VNS Modulabdeckung (`os/vns`)

## Quellen

- `os/vns/codegen/modules.xml`
- `os/vns/codegen/vns_netif.xml`
- `os/vns/include/vnsnetif.h`
- `os/vns/src/vnsnetif.c`

## Befund

Im aktuellen `os/vns`-Stand besteht die implementierte Basis aus genau einem codegen-basierten Modul:

- `vnsnetif` (Netif-/Socket-Basisklassen)

`modules.xml` bindet ausschließlich `vns_netif.xml` ein.

## Konsequenz für Phase 4

Die Phase-4-Abdeckung für VNS ist vollständig, wenn `vnsnetif` (API, Default-Verhalten, Codegen-Pfad) dokumentiert ist; weitere VNS-Subsysteme sind im aktuellen Baum nicht vorhanden.
