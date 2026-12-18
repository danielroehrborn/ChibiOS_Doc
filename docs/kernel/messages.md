# RT-Modul: Synchronous Messages (`chmsg`)

## Quellen

- `os/rt/include/chmsg.h`
- `os/rt/src/chmsg.c`

## Zweck

`chmsg` implementiert synchrone Thread-zu-Thread-Nachrichten:

- Sender blockiert bis Antwort des Empfängers,
- Empfänger verarbeitet Sender in seiner Message-Queue,
- Antwort erfolgt über `chMsgRelease`.

## Einreihungsstrategie

Makro `__ch_msg_insert`:

- Prioritätsreihenfolge bei `CH_CFG_USE_MESSAGES_PRIORITY == TRUE`
- sonst FIFO

Quelle: `os/rt/include/chmsg.h`.

## Kernablauf

## Senden (`chMsgSend`)

Quelle: `os/rt/src/chmsg.c:84`

1. Sender setzt `sentmsg` und Backpointer `u.wtobjp` auf Empfängerqueue.
2. Sender wird in Empfänger-Queue einsortiert.
3. Falls Empfänger auf Nachricht wartet (`CH_STATE_WTMSG`), wird er ready gemacht.
4. Sender schläft in `CH_STATE_SNDMSGQ` bis Release.

## Empfangen (`chMsgWaitS` / `chMsgWaitTimeoutS` / `chMsgPollS`)

- Entnimmt Sender aus eigener Queue.
- setzt Senderzustand auf `CH_STATE_SNDMSG`.

Quellen:
- `os/rt/src/chmsg.c:120`
- `os/rt/src/chmsg.c:151`
- `os/rt/src/chmsg.c:190`

## Nachricht lesen + Antworten

- Inhalt lesen: `chMsgGet(tp)` (assertet Zustand `CH_STATE_SNDMSG`)
- Antwort geben: `chMsgRelease[S](tp, msg)` -> weckt Sender

Quellen:
- `os/rt/include/chmsg.h`
- `os/rt/src/chmsg.c:214`

## Besondere Designstelle

Das Feld `sentmsg` liegt absichtlich außerhalb der zustandsabhängigen Union in `thread_t`, damit es mit `u.wtobjp` koexistieren kann (relevant bei PI/Requeue-Szenarien in `CH_STATE_SNDMSGQ`; siehe Kommentar in `chobjects.h`).

## Dokumentationslücken

- Kein separates Timing-/Backpressure-Kapitel für Server mit gemischter Senderpriorität.
