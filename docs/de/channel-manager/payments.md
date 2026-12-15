---
titel: Zahlungen im Channel Manager
kurzfassung: Wie LeoFlex die Zahlungen der Portalbuchungen verarbeitet – virtuelle Kreditkarten belasten, Zahlungen der Portale verbuchen, Gebühren und Erstattungen bei Storno und No-Show –, was das Hotel selbst tut und wie Kartendaten geschützt sind.
description: "Zahlungen im Channel Manager: virtuelle Kreditkarten über apaleo Pay belasten, Zahlungen der Portale verbuchen, Storno und No-Show, Schutz der Kartendaten."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Zahlungen

Zu jeder Buchung meldet das Portal, wer das Geld kassiert: das Portal selbst oder das Hotel. Kassiert das Portal,
verbucht LeoFlex die Zahlung auf der Rechnung in apaleo oder belastet die virtuelle Kreditkarte, die das Portal dem
Hotel ausstellt. Kassiert das Hotel, tut LeoFlex nichts. Alles geschieht nur, wenn die Schalter dafür an sind.

## Die Schalter

| Schalter | Wo | Vorgabe | Wirkung |
| --- | --- | --- | --- |
| Überweisungen automatisch verarbeiten | Einstellungen › Channel Manager › Grundeinstellungen | an | Hauptschalter für das Verbuchen der Zahlungen, die ein Portal kassiert hat. |
| Zahlungen dieses Portals automatisch verbuchen | Portale › Bearbeiten › Konfiguration | an | Derselbe Schalter je Portal; nur bei Booking.com, Expedia und Airbnb. Beide müssen an sein. |
| Virtuelle Kreditkarten automatisch verarbeiten | Einstellungen › Channel Manager › Grundeinstellungen | aus | Belastet virtuelle Kreditkarten über apaleo Pay. |
| Stornos & No-Shows automatisch bearbeiten | Portale › Bearbeiten › Konfiguration | an | Bucht bei Storno und No-Show die Gebühr und erstattet den Rest. |

Wo die Schalter stehen, zeigen [Einrichten](setup.md#grundeinstellungen) und
[Portale verbinden](portals.md#die-einstellungen-eines-portals).

## Wer kassiert

| Zahlungsart | Portale | Wer hat das Geld | Was LeoFlex tut |
| --- | --- | --- | --- |
| Virtuelle Kreditkarte | Booking.com, Expedia | Das Portal hat vom Gast kassiert und stellt dem Hotel eine Karte über den Betrag aus. | Belastet die Karte, sobald sie gültig ist, siehe [Virtuelle Kreditkarten](#virtuelle-kreditkarten). |
| Überweisung | Booking.com und Expedia, wenn sie selbst kassieren | Das Portal überweist dem Hotel später. | Verbucht die Zahlung auf der Rechnung in apaleo, siehe [Zahlungen der Portale verbuchen](#zahlungen-der-portale-verbuchen). |
| Airbnb-Auszahlung | Airbnb | Airbnb zahlt dem Gastgeber aus. | Wie bei der Überweisung. |
| Kreditkarte des Gastes | HRS und HyperGuest (sie liefern nur die Karte des Gastes); jedes Portal, wenn der Gast im Hotel zahlt | Das Hotel kassiert im Haus. | Nichts. Eine Karte des Gastes belastet LeoFlex nie. |
| Zahlung im Hotel | HRS, HyperGuest, Feratel und jedes Portal ohne Vorauszahlung | Das Hotel kassiert im Haus. | Nichts. |

### Der Betrag

LeoFlex verbucht und belastet immer den Betrag, den das Portal gemeldet hat – also das, was der Gast beim Portal
bezahlt hat. Der Saldo der Rechnung in apaleo zählt nicht. Was in apaleo dazukommt, bleibt offen auf der Rechnung und
wird im Hotel kassiert: eine Ortstaxe, die apaleo berechnet, oder Extras, die das Hotel nachträglich bucht.

Bei Expedia ist die virtuelle Karte mit dem Betrag nach Abzug der Provision geladen; LeoFlex belastet nur diesen
Betrag.

## Zahlungsstand in der Buchungsliste

Die Spalte „Zahlung“ unter Channel Manager › Buchungen zeigt mit einem Symbol, wie bezahlt wird, und mit einem Feld,
wie weit die Zahlung ist.

![Die Buchungsliste mit je einer Buchung pro Zahlungsstand: Max Mustermann „Geplant“, Helena Schmid „Karte noch nicht aktiv“, Tomasz Nowak „Fehler“, Clara Weiss mit dem Symbol für Zahlung im Hotel ohne Feld, Erika Musterfrau „Abgebucht“, Sophie Martin „Gebucht“, Jan Novák mit dem Kartensymbol ohne Feld, Giulia Rossi „Teilerstattung“ und Anna Berger „Erstattet“ mit Status „Storniert“, beide mit dem Info-Symbol daneben.](bilder/payments-states.png)

| Symbol | Bedeutung |
| --- | --- |
| Karte im Rahmen | Virtuelle Kreditkarte |
| Karte | Kreditkarte des Gastes |
| Bank mit Pfeil | Überweisung oder Airbnb-Auszahlung |
| Geldscheine | Zahlung im Hotel |

| Feld | Bedeutung |
| --- | --- |
| Geplant | Die Belastung der virtuellen Karte ist geplant. |
| Abbuchung läuft | apaleo führt die Belastung gerade aus. |
| Karte noch nicht aktiv | Die Bank hat vorübergehend abgelehnt; der nächste Versuch ist geplant. |
| Abgebucht | Die virtuelle Karte ist belastet. |
| Gebucht | Die Zahlung des Portals ist auf der Rechnung in apaleo verbucht. |
| Fehler | Die Belastung ist endgültig gescheitert. Das Hotel zieht die Zahlung selbst ein. |
| Teilerstattung | Ein Teil der Belastung ist auf die Karte zurückgegangen, etwa für ein storniertes Zimmer. Das Info-Symbol daneben öffnet den [Zahlungsverlauf](#zahlungsverlauf). |
| Erstattet | Die ganze Belastung ist auf die Karte zurückgegangen. Das Info-Symbol daneben öffnet den [Zahlungsverlauf](#zahlungsverlauf). |
| kein Feld | Für LeoFlex ist nichts zu tun, etwa bei Zahlung im Hotel. |

### Zahlungsverlauf

Der Zahlungsverlauf zeigt, wann was abgebucht und wann wie viel zurückerstattet wurde, und was das Hotel einbehält.
Damit ist zu sehen, warum eine Buchung „Teilerstattung“ oder „Erstattet“ zeigt.

1. Unter Channel Manager › Buchungen in der Spalte „Zahlung“ neben „Teilerstattung“ oder „Erstattet“ das Info-Symbol
   („Zahlungsverlauf anzeigen“) anklicken.
2. Der Dialog „Zahlungsverlauf“ öffnet sich und liest die Zahlungen in diesem Moment aus apaleo.

![Der Dialog „Zahlungsverlauf“ der Buchung 4711000097: drei Zeilen „Abgebucht“ vom 26.11.2026, 06:00, für die Zimmer ALPBAAAD-1 bis -3 mit je € 230,00 per Visa, eine Zeile „Zurückerstattet“ vom 27.11.2026, 03:36, für ALPBAAAD-3 mit € 115,00. Darunter Abgebucht € 690,00, Zurückerstattet € 115,00, Einbehalten € 575,00.](bilder/payments-history.png)

| Spalte | Bedeutung |
| --- | --- |
| Datum | Wann die Zahlung oder Erstattung in apaleo gebucht wurde. |
| Zimmer | Die Reservierung in apaleo, auf deren Rechnung sie steht. „Buchung“: die Rechnung der ganzen Buchung. |
| Vorgang | „Abgebucht“: Geld eingenommen. „Zurückerstattet“: Geld zurückgegeben. |
| Zahlungsart | Wie apaleo die Zahlung führt, etwa Visa oder Airbnb. |
| Betrag | Der Betrag dieser Zahlung oder Erstattung. |

| Summe | Bedeutung |
| --- | --- |
| Abgebucht | Alle Abbuchungen zusammen. |
| Zurückerstattet | Alle Erstattungen zusammen. |
| Einbehalten | Abgebucht minus zurückerstattet: was das Hotel behält, etwa die Storno- oder No-Show-Gebühr. |

Im Bild sind drei Zimmer zu je 230 € abgebucht. Ein Zimmer war ein No-Show mit 115 € Gebühr; der Rest dieses Zimmers,
115 €, ging auf die Karte zurück. Einbehalten bleiben 575 € – derselbe Betrag wie in der Spalte „Betrag“.

- Der Verlauf zeigt alles, was apaleo auf den Rechnungen der Buchung führt, auch Zahlungen und Erstattungen, die das
  Hotel dort selbst gebucht hat.
- Eine Zahlung, die in apaleo auf eine andere Rechnung verschoben wurde, steht einmal da.
- LeoFlex speichert den Verlauf nicht. Jedes Öffnen fragt apaleo neu.

| Meldung | Ursache | Was zu tun ist |
| --- | --- | --- |
| „Der Zahlungsverlauf ist gerade nicht verfügbar. LeoFlex liest ihn beim Öffnen aus apaleo – bitte öffnen Sie ihn später noch einmal.“ | apaleo hat nicht oder nicht vollständig geantwortet. Der Dialog zeigt dann keinen Betrag. | Später erneut öffnen. Bleibt die Meldung, die Rechnungen der Buchung in apaleo ansehen. |
| „apaleo führt zu dieser Buchung keine Zahlung.“ | Auf den Rechnungen der Buchung steht keine Zahlung. | Die Rechnungen der Buchung in apaleo prüfen. |

## Virtuelle Kreditkarten

### Voraussetzungen

- apaleo Pay ist für das Hotel eingerichtet.
- „Virtuelle Kreditkarten automatisch verarbeiten“ ist an, siehe [Einrichten](setup.md#virtuelle-kreditkarten-einschalten).
- Das Portal wurde verbunden, als apaleo Pay schon eingerichtet war. Kam apaleo Pay erst später dazu, eine
  [Supportanfrage senden](../help/support-request.md).
- LeoFlex hat die Kartenverarbeitung für den Account freigeschaltet. Dafür gibt es keinen Schalter im Dashboard;
  der Support gibt Auskunft.
- apaleo hat zur Buchung eine Karte gespeichert.

### Wann LeoFlex belastet

Der erste Versuch läuft zum spätesten dieser Zeitpunkte:

| Zeitpunkt | Warum |
| --- | --- |
| 6:00 Uhr Hotelzeit am Tag, ab dem die Karte gültig ist | Booking.com will die Karte bis Mitternacht des Hotels freischalten; das Geld kann später kommen. |
| die Uhrzeit, die das Portal für die Karte nennt | Expedia nennt eine genaue Zeit. |
| 30 Minuten nach Eingang der Buchung | Bei einer Buchung für heute braucht das Portal etwas Zeit, die Karte zu laden. |

Lehnt die Bank vorübergehend ab (Karte noch nicht aktiv, nicht genug Guthaben, allgemeine Ablehnung, Bank nicht
erreichbar), versucht LeoFlex es nach den Einstellungen „Fehlgeschlagene Belastung wiederholen“ und „Abstand zwischen
den Versuchen“ erneut, am Abreisetag nie nach 8:00 Uhr. Eine endgültige Ablehnung (Karte abgelaufen, gesperrt,
ungültig) wiederholt LeoFlex nie. Jede Karte wird höchstens fünfmal abgelehnt; danach fragt LeoFlex sie nicht mehr.

Jeder abgelehnte Versuch löst eine Benachrichtigung aus. Ist der letzte Versuch gescheitert, kommt die
Benachrichtigung „VKK-Belastung fehlgeschlagen“, und in der Spalte „Zahlung“ steht „Fehler“. Das Hotel zieht die
Zahlung dann selbst ein und prüft vorher die Rechnung in apaleo.

### Wie LeoFlex belastet

- LeoFlex lässt die Karte über apaleo Pay einmal über den Gesamtbetrag autorisieren und bucht dann je Zimmer den
  Betrag des Zimmers auf dessen Rechnung.
- Hat jemand an der Rezeption die Karte in apaleo schon belastet, zieht LeoFlex das ab: Jede Kartenzahlung auf der
  Rechnung zählt. Ist nichts mehr offen, belastet LeoFlex nicht.
- Ändert das Portal die Buchung, belastet LeoFlex einen höheren Betrag nach fünf Minuten nach und erstattet einen
  niedrigeren auf die Karte.
- Wird ein Zimmer storniert, bevor es belastet ist, belastet LeoFlex es nicht; was die Autorisierung dafür noch hält,
  gibt LeoFlex frei.

### Zahlung jetzt auslösen

Im Menü einer Buchung führt „Zahlung jetzt auslösen“ die geplante Belastung sofort aus, statt auf die geplante Zeit
zu warten. Es ist dieselbe Belastung: Was schon per Karte bezahlt ist, wird nicht noch einmal belastet; eine
Ablehnung zählt zu den fünf; der nächste Versuch bleibt zur geplanten Zeit. Der Eintrag ist nur möglich, solange eine
Belastung geplant ist.

## Zahlungen der Portale verbuchen

Kassiert Booking.com, Expedia oder Airbnb vom Gast, bucht LeoFlex beim Import die Zahlung auf die Rechnung jeder
Reservierung in apaleo, mit der Zahlungsart des Portals. Das ist ein Buchungseintrag; Geld fließt dabei nicht. Das
Portal überweist dem Hotel getrennt davon. In der Spalte „Zahlung“ steht danach „Gebucht“.

| Ereignis | Was LeoFlex tut |
| --- | --- |
| Neue Buchung | Bucht den Betrag des Portals je Reservierung. |
| Erneuter Import ohne Änderung | Bucht nichts dazu. |
| Änderung mit höherem Betrag | Bucht die Differenz dazu. |
| Änderung mit niedrigerem Betrag | Bucht die Differenz zurück. |
| Storno | Bucht die Zahlung zurück, soweit keine Gebühr bleibt, siehe unten. |

Feratel, HRS und HyperGuest überweisen nichts, das LeoFlex verbuchen könnte; dort kassiert das Hotel.

## Storno und No-Show

Ist beim Portal „Stornos & No-Shows automatisch bearbeiten“ an, rechnet LeoFlex ein Storno so ab:

1. **Gebühr buchen:** LeoFlex bucht die Storno- oder No-Show-Gebühr, die das Portal meldet, auf die Rechnung –
   höchstens so viel, wie LeoFlex kassiert hat. Meldet das Portal keine Gebühr, behält LeoFlex bei einem No-Show den
   ganzen Betrag und bei einem Storno nichts. Eine Gebühr von 0 € bucht LeoFlex nie.
2. **Rest erstatten:** Fünf Minuten später erstattet LeoFlex, was über die Gebühr hinaus kassiert wurde. Eine
   virtuelle Karte bekommt das Geld zurück; eine Überweisung des Portals bucht LeoFlex zurück, und das Portal
   erstattet dem Gast selbst.
3. **Korrektur:** Meldet das Portal später eine andere Gebühr, bucht LeoFlex die alte zurück und die neue ein.

„Rückbuchung jetzt auslösen“ im Menü der Buchung führt die wartende Erstattung sofort aus. Lehnt apaleo eine
Erstattung ab, kommt die Benachrichtigung „Manuelle Rückerstattung offen“; das Hotel bucht sie dann selbst.

Ist der Schalter aus, erfasst LeoFlex das Storno nur. Gebühr und Erstattung bucht das Hotel selbst.

### Storno oder No-Show in apaleo

Storniert das Hotel eine Reservierung in apaleo oder setzt sie auf No-Show, auch im Nachtabschluss, hat das Hotel
Vorrang. Nach fünf Minuten prüft LeoFlex die Rechnung:

| Lage auf der Rechnung | Was LeoFlex tut |
| --- | --- |
| Eine Storno- oder No-Show-Gebühr ist gebucht, eine Erstattung ist gebucht, oder der Saldo ist etwa null | Nichts. Benachrichtigung „Reservierung bereits in apaleo abgewickelt“. |
| Nichts davon | Bucht die Gebühr, die apaleo für die Rate vorsieht – höchstens so viel, wie LeoFlex kassiert hat – und erstattet den Rest. |

Bei einer ganzen Booking.com-Buchung meldet LeoFlex einen No-Show an Booking.com und bucht stattdessen die Gebühr, die
Booking.com zurückmeldet. LeoFlex rechnet nur ab, was LeoFlex selbst kassiert hat, und nur bei eingeschalteten
Schaltern.

## Kartendaten

- LeoFlex speichert keine Kartennummer und keine Prüfziffer. Gespeichert sind höchstens Kartenmarke, die letzten vier
  Ziffern und ob die Karte virtuell ist.
- Kartendaten stehen in keinem Protokoll, keinem Auftrag, keiner Fehlermeldung und keinem Download. Die Einträge zu
  Belastungsversuchen nennen auch keine Beträge.
- Zum Belasten sendet LeoFlex keine Kartennummer. LeoFlex weist apaleo an, die zur Buchung gespeicherte Karte über
  apaleo Pay zu belasten.
- Buchungen mit Kartendaten verarbeitet ein eigener, abgeschirmter Dienst. In der Aufgabenqueue zeigt ein Schild
  diese Aufträge an.
- Das Dashboard zeigt keine Kartennummer.

## Was das Hotel tut

| Lage | Was zu tun ist |
| --- | --- |
| Der Gast zahlt im Hotel | Wie gewohnt kassieren. |
| „VKK-Belastung fehlgeschlagen“ oder „Fehler“ in der Spalte „Zahlung“ | Die Rechnung in apaleo prüfen, dann die Zahlung selbst einziehen. |
| „Manuelle Rückerstattung offen“ | Die Erstattung in apaleo selbst buchen. |
| Ortstaxe oder Extras offen auf der Rechnung | Im Hotel kassieren. |
| Die Überweisung des Portals kommt auf dem Konto an | In der Buchhaltung abgleichen; LeoFlex bucht nur auf der Rechnung in apaleo. |
| Storno in apaleo | Auch beim Portal stornieren, siehe [Buchungen](bookings.md#storno-oder-no-show-direkt-in-apaleo). |

## Was die Zahlungsverarbeitung nicht tut

- Sie belastet keine Karte des Gastes und kassiert nichts, was das Hotel im Haus kassiert.
- Sie rechnet keine Währung um.
- Sie gleicht die Überweisungen der Portale nicht mit dem Bankkonto ab.
- Was in apaleo von Hand erstattet wurde, rechnet sie nicht mit; der [Zahlungsverlauf](#zahlungsverlauf) zeigt es nur an.

## Verwandte Seiten

- [Einrichten](setup.md) – die Zahlungsschalter und Wiederholungen
- [Buchungen](bookings.md) – Menü, Storno, No-Show
- [Benachrichtigungen](../account/notifications.md) – wer die Zahlungsbenachrichtigungen bekommt
