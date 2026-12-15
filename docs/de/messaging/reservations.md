---
titel: Reservierungen des KI-Concierge
kurzfassung: Die Seite „Buchungen“ unter Messaging – jede Buchung, die der KI-Concierge in apaleo angelegt hat, mit ihren Zimmern, dem Status aus apaleo und dem Zahlungsstand.
description: "Reservierungen des KI-Concierge unter Messaging › Buchungen: jede Buchung, die die KI in apaleo angelegt hat, mit Zimmern, Status aus apaleo, Zahlungsstand."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Reservierungen des KI-Concierge

Unter **Messaging › Buchungen** steht jede Buchung, die der KI-Concierge für einen Gast in apaleo angelegt hat. Eine
Zeile ist eine Buchung; ihre Zimmer (die Reservierungen in apaleo) stehen aufgeklappt darunter. Status und Zahlung
liest LeoFlex bei jedem Öffnen aus apaleo.

## Voraussetzungen

- Messaging mit dem Tarif „AI Concierge“. Ohne ihn fehlt der Eintrag „Buchungen“.
- Der KI-Concierge darf reservieren: „Neue Reservierungen erlauben“ ist für das Hotel eingeschaltet, siehe
  [KI-Concierge](ai-concierge.md#aktionen-berechtigungen).

## Die Liste

![Die Seite „Buchungen“ mit drei Buchungen. Rahmen 1 markiert das Suchfeld, Rahmen 2 den aufgeklappten Pfeil der Buchung LF-2511-0039 von Erika Musterfrau mit zwei Zimmern, Rahmen 3 den Zahlungsstand „Link versendet“, 1.236,00 € offen, der Buchung von Max Mustermann, Rahmen 4 den Pfeil „Buchung in apaleo öffnen“.](bilder/reservations.png)

Rahmen 1 markiert die Suche, Rahmen 2 den Pfeil, der eine Buchung aufklappt, Rahmen 3 den Zahlungsstand, Rahmen 4
den Weg nach apaleo.

| Spalte | Bedeutung |
| --- | --- |
| „Gebucht am“ | Wann der KI-Concierge gebucht hat. |
| „Referenz“ | Die Nummer, unter der LeoFlex die Buchung führt. |
| „apaleo-Buchung“ | Die Buchungsnummer in apaleo. |
| „Gast“ | Der Gast, für den gebucht wurde. |
| „Anreise“, „Abreise“ | Früheste Anreise und späteste Abreise der Zimmer. |
| „Zimmer“ | Zahl der Zimmer. |
| „Preis“ | Gesamtpreis der Buchung. |
| „Status“ | Status der Zimmer in apaleo; haben die Zimmer verschiedene Status, steht je Status die Zahl davor, zum Beispiel „1 × Storniert“. |
| „Zahlung“ | Zahlungsstand und Betrag, siehe unten. |
| Pfeil rechts (Rahmen 4) | „Buchung in apaleo öffnen“. |

Bei schmalem Fenster stehen „Gebucht am“, „apaleo-Buchung“, „Abreise“ und „Zimmer“ erst nach dem Aufklappen.

Aufgeklappt (Rahmen 2) zeigt jede Buchung ihre Zimmer:

| Spalte | Bedeutung |
| --- | --- |
| „apaleo-Reservierung“ | Die Reservierungsnummer in apaleo. |
| „Anreise“, „Abreise“, „Preis“, „Status“ | Die Angaben dieses Zimmers. |
| „Erwachsene (Kinder)“ | Belegung, zum Beispiel „2 (+1)“. |
| „Zahlung“ | Zahlungsstand dieses Zimmers; „Zahlung über die Buchung“, wenn es mit der ganzen Buchung bezahlt wird. |
| Pfeil rechts | „Reservierung in apaleo öffnen“. |

## Suchen und filtern

| Bedienelement | Wirkung |
| --- | --- |
| „Suche“ | Referenz, apaleo-Nummer oder Gastname. |
| „Filter“ › „Anreise“ | Nur Buchungen mit Anreise im gewählten „Anreisezeitraum“. |
| Spaltenköpfe „Gebucht am“, „Gast“, „Anreise“, „Abreise“ | Sortieren. |

Aktive Filter stehen als Chips über der Liste; das Kreuz am Chip entfernt ihn.

## Status

| Status | Bedeutung |
| --- | --- |
| „Bestätigt“ | Die Reservierung steht, der Gast ist noch nicht angereist. |
| „Im Haus“ | Der Gast ist eingecheckt. |
| „Abgereist“ | Der Gast ist ausgecheckt. |
| „Storniert“ | Die Reservierung wurde storniert. |
| „No-Show“ | Der Gast ist nicht erschienen. |
| „Unbekannt“ | apaleo hat keinen Status geliefert. |

## Zahlung

LeoFlex liest den Zahlungsstand aus den Folios in apaleo. Rückbuchungen liest LeoFlex zweimal am Tag, um 05:00 und
17:00 Uhr.

| Zahlungsstand | Bedeutung |
| --- | --- |
| „Bezahlt“ | Der Betrag ist vollständig bezahlt. |
| „Teilweise bezahlt“ | Ein Teil ist bezahlt; der offene Rest steht darunter. |
| „Offen“ | Fällig und nicht bezahlt. |
| „Link versendet“ | Der KI-Concierge hat dem Gast einen Zahlungslink geschickt. |
| „Link vorbereitet“ | Ein Zahlungslink ist erstellt, aber noch nicht versendet. |
| „Fällig, Link ausständig“ | Die Zahlung ist fällig, ein Link fehlt noch. |
| „Aktuell nichts fällig“ | Nach den Bedingungen des Tarifs ist noch nichts zu zahlen. |
| „Nichts zu bezahlen“ | Es gibt keinen Betrag. |
| „Guthaben“ | Der Gast hat mehr bezahlt als berechnet. |
| „Zurückgebucht“, „Teilweise zurückgebucht“ | apaleo hat den Betrag ganz oder teilweise erstattet. |
| „Zahlungspflicht ungeklärt“ | LeoFlex kann nicht bestimmen, ob etwas fällig ist. |
| „Nicht in apaleo geprüft“ | LeoFlex durfte die Folios nicht lesen und zeigt den eigenen Stand des KI-Concierge. |

### Zahlung erneut prüfen

Hat ein Zimmer einen offenen Betrag, steht in seiner Zeile „Zahlung prüfen und Link vorbereiten“.

1. Die Buchung aufklappen.
2. „Zahlung prüfen und Link vorbereiten“ anklicken. LeoFlex liest die Zahlung neu aus apaleo und erstellt einen
   Zahlungslink, wenn einer fällig ist.
3. Ist ein Link fällig, erscheint „Zahlungslink öffnen“. Den Link bei Bedarf selbst an den Gast weitergeben.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Noch keine Buchungen — sobald der KI-Concierge bucht, erscheinen sie hier.“ | Der KI-Concierge hat noch nicht gebucht. | – |
| „Die Zahlungsabwicklung konnte nicht erneut geprüft werden. Prüfen Sie die Berechtigungen und den Vorgang in apaleo.“ | apaleo hat die Prüfung abgelehnt. | Die [apaleo-Berechtigungen](../account/apaleo-permissions.md) prüfen; den Vorgang in apaleo ansehen. |

## Was diese Funktion nicht tut

- Die Liste zeigt keine Buchungen, die ein Mitarbeiter oder ein Portal angelegt hat; die stehen in apaleo bzw. im
  [Channel Manager](../channel-manager/bookings.md).
- Ändern oder stornieren lässt sich eine Buchung hier nicht; dafür führt der Pfeil nach apaleo.

## Verwandte Seiten

- [KI-Concierge](ai-concierge.md) – was die KI buchen darf
- [Unterhaltung](conversation.md) – wo der Gast gebucht hat
