# VNS-Netif-Basis (`os/vns`)

## Quellen

- `os/vns/include/vns.h`
- `os/vns/include/vnsnetif.h`
- `os/vns/src/vnsnetif.c`
- `os/vns/codegen/vns_netif.xml`

## Zweck

VNS definiert eine generische Netzwerkabstraktion mit zwei Kernklassen:

- `vns_netif_c`: Fabrik/Anker für Socket-Erzeugung pro Interface.
- `vns_socket_c`: Socket-Operationen (connect/bind/listen/accept/send/recv/close).

## Klassenmodell

`vnsnetif.h` definiert:

- VMT-basierte Basisklasse `vns_socket_c` inkl. sämtlicher Datenpfad-Methoden.
- VMT-basierte Basisklasse `vns_netif_c` mit `vnsifCreateSocket`.
- Inline-Wrapper (`vnssck*`, `vnsifCreateSocket`) als Aufrufoberfläche.

## Default-Verhalten in der Basisimplementierung

`vnsnetif.c` liefert Default-Implementierungen:

- Objekt-Init/Dispose via `base_object`-Ancestor.
- Alle nicht überschriebenen Socket-/Netif-Methoden geben `CH_RET_ENOSYS` zurück.

Damit fungiert die Basisklasse als **abstraktes Contract-Template** für konkrete Netif-/Socket-Stacks.

## Codegen-Bezug

- XML-Quelle `vns_netif.xml` beschreibt Klassen und Methoden.
- Header/Source (`vnsnetif.h/.c`) sind generiert und sollen nicht manuell editiert werden.
