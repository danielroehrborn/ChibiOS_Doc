# XHAL-Modul: Channels Interface (`hal_channels`)

## Quelle

- `os/xhal/include/hal_channels.h`

## Zweck

`hal_channels` definiert ein generisches asynchrones Kanal-Interface über VMT:

- sequenzielles Stream-Read/Write,
- timeoutfähige Byte-/Blockoperationen,
- Eventflag-Abfrage/Löschung,
- generisches `ctl`-Interface.

Es handelt sich primär um **Interface-/Inline-Logik**, nicht um konkrete Peripherieimplementierung.

## Konstante Steuer-/Event-Codes

### Control-Codes

- `CHN_CTL_INVALID`
- `CHN_CTL_NOP`
- `CHN_CTL_TX_WAIT`

### Eventflags

Bits für Fehler-/Zustandsereignisse, z. B.:

- `CHN_FL_PARITY_ERR`
- `CHN_FL_FRAMING_ERR`
- `CHN_FL_OVERRUN_ERR`
- `CHN_FL_TX_NOTFULL`
- `CHN_FL_RX_NOTEMPTY`
- `CHN_FL_TX_END`
- `CHN_FL_CONNECTED` / `CHN_FL_DISCONNECTED`

## Interface-Struktur

`asynchronous_channel_vmt` enthält u. a.:

- stream-kompatible `write/read/put/get/unget`,
- timeoutvarianten `writet/readt/putt/gett`,
- `getclr` für Flags,
- `ctl` für driver-spezifische Control-Operationen.

`asynchronous_channel` enthält nur den VMT-Zeiger.

## Inline-API

`hal_channels.h` liefert Wrapper wie:

- `chnWriteTimeout`
- `chnReadTimeout`
- `chnPutTimeout`
- `chnGetTimeout`
- `chnGetAndClearFlags`

sowie Kompatibilitätsmakros (`chnWrite`, `chnRead`, `chnPut`, `chnGet`) auf Stream-Operationen.

## Architekturimplikation

Das Modul ist eine gemeinsame Abstraktionsebene; semantische Details (z. B. Bedeutung einzelner `ctl`-Operationen) entstehen in den konkreten Treiberklassen.

## Auffälligkeit

`CHN_FL_FULLMASK` referenziert in der vorliegenden Datei `CHN_FL_PARITY_POS` statt `CHN_FL_PARITY_ERR_POS`. Das ist als möglicher Inkonsistenzpunkt zu prüfen, bevor darauf aufbauende Dokumentation/Code Änderungen erfolgen.
