---
titel: Buchungen des Channel Managers
kurzfassung: Die Buchungsübersicht unter Channel Manager › Buchungen – Spalten, Status, Suche und Filter, die Zimmer einer Buchung mit ihrem Status in apaleo, die Aktionen, die Zuordnung zu einer apaleo-Buchung sowie Storno und No-Show.
description: "Buchungen im Channel Manager: Status und Filter, Zimmer mit Status aus apaleo, Zuordnung zur apaleo-Buchung, fehlgeschlagener Import, Storno und No-Show."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Buchungen

Channel Manager › Buchungen listet jede Buchung, die ein Portal an LeoFlex geschickt hat, mit ihrem Stand in apaleo.
Hier sieht das Hotel, ob eine Buchung in apaleo angekommen ist, wie sie bezahlt wird und was noch zu tun ist. Die
Liste aktualisiert sich von selbst, sobald eine Buchung eintrifft.

## Die Buchungsübersicht

![Die Seite „Buchungen“ von Alpenblick Innsbruck. Rahmen 1 markiert den Hinweis „1 Buchung braucht eine Zuordnung“ mit der Schaltfläche „Nur diese anzeigen“, Rahmen 2 das Suchfeld „Buchungen suchen“ und „Filter“. Darunter die Liste mit den Spalten Zeitpunkt, Gast, Betrag, Zahlung und Status. Rahmen 3 markiert den Pfeil links in der ersten Zeile, Rahmen 4 ihren Status „Importiert“, Rahmen 5 die Schaltfläche „Zuordnen“ in der Zeile von James Miller mit dem Status „Zuordnung nötig“. In der letzten Zeile steht unter Lukas Bauer rot „Nicht in apaleo importiert“.](bilder/bookings-overview.png)

| Nr. | Bereich | Bedeutung |
| --- | --- | --- |
| 1 | Hinweis zur Zuordnung | Erscheint, solange Buchungen auf eine Zuordnung warten. „Nur diese anzeigen“ filtert die Liste darauf. Siehe [Buchung zuordnen](#buchung-zuordnen). |
| 2 | Suche und Filter | Sucht nach Buchungsnummer des Portals, Reservierungsnummer in apaleo oder Gastname; filtert nach Status, Quelle, Zeitpunkt, Anreise und Abreise. |
| 3 | Pfeil | Klappt die Zeile auf: Quelle, Buchungsnummern und die Zimmer der Buchung, siehe [Die Zimmer einer Buchung](#die-zimmer-einer-buchung). |
| 4 | Status | Der Stand der Buchung in LeoFlex, siehe die Tabelle unten. |
| 5 | Zuordnen | Nur bei „Zuordnung nötig“: öffnet den Dialog „Buchung zuordnen“. |

| Spalte | Inhalt |
| --- | --- |
| Zeitpunkt | Wann die letzte Nachricht des Portals zu dieser Buchung kam (neu, Änderung, Storno). Die neueste steht oben. |
| Quelle | Das Portal. |
| OTA-Buchung | Die Buchungsnummer des Portals. |
| apaleo-Buchung | Die Buchungsnummer in apaleo; leer, solange die Buchung nicht in apaleo ist. |
| Gast | Der Name des Gastes und die Zahl der Reservierungen (Zimmer), die noch gelten. |
| Betrag | Was das Hotel für die Buchung bekommt: die Summe ihrer Zimmer, siehe [Die Zimmer einer Buchung](#die-zimmer-einer-buchung). „nicht verfügbar“, wenn apaleo gerade nicht antwortet. |
| Zahlung | Wie bezahlt wird und wie weit die Zahlung ist, siehe [Zahlungen](payments.md#zahlungsstand-in-der-buchungsliste). |
| Status | Siehe unten. |

Ist das Fenster schmaler, stehen „Quelle“, „OTA-Buchung“ und „apaleo-Buchung“ im aufgeklappten Bereich der Zeile.

### Status einer Buchung

| Status | Bedeutung |
| --- | --- |
| Ausstehend | LeoFlex schreibt die Buchung gerade nach apaleo. |
| Importiert | Die Buchung steht in apaleo. |
| Geändert | Das Portal hat die Buchung geändert; LeoFlex hat die Änderung in apaleo übernommen. |
| Storniert | Das Portal hat die Buchung storniert. |
| No-Show | Der Gast ist nicht angereist: in apaleo auf No-Show gesetzt, oder das Portal hat nach dem Anreisetag storniert. |
| Zuordnung nötig | LeoFlex hat zu einer Änderung oder einem Storno keine eindeutige apaleo-Buchung gefunden. Siehe [Buchung zuordnen](#buchung-zuordnen). |
| Fehlgeschlagen | Die Buchung ist nicht in apaleo. Der Grund steht rot unter dem Gast: „Nicht in apaleo importiert: …“. |
| Mapping erforderlich | Ältere Buchungen, die auf die Zuordnung einer Leistung warteten. Neue Buchungen bekommen diesen Status nicht mehr. |

## Suchen und filtern

1. Im Feld „Buchungen suchen“ eine Buchungsnummer, Reservierungsnummer oder einen Namen eingeben.
2. „Filter“ anklicken und einen Bereich wählen: „Status“, „Quelle“, „Zeitpunkt“, „Anreise“ oder „Abreise“.
3. Werte anhaken oder einen Zeitraum wählen.

Jeder gesetzte Filter erscheint als Feld über der Liste; das Kreuz darin entfernt ihn, „Alle Filter entfernen“
entfernt alle. Bei „Quelle“ zeigt die Liste die Buchungen jedes angehakten Portals.

## Die Zimmer einer Buchung

Der Pfeil links klappt eine Buchung auf. Für jedes Zimmer steht eine Zeile da; ihren Status liest LeoFlex beim
Aufklappen frisch aus apaleo und noch einmal, sobald sich die Buchung ändert, während sie aufgeklappt ist – etwa wenn
das Portal sie storniert.

![Die aufgeklappte Buchung von Giulia Rossi mit dem Betrag 575,00 € und „2 Reservierungen“: Quelle Booking.com, OTA-Buchung 4711000097, apaleo-Buchung ALPBAAAD. Darunter drei Zimmer vom 26.11. bis 28.11.2026, jeweils „Einzelzimmer · Flexibel“: Giulia Rossi und Marco Rossi mit Status „Im Haus“ zu je 230,00 € und einem Pfeil, Lucia Rossi ausgegraut mit „No-Show“, 115,00 € und ohne Pfeil.](bilder/booking-rooms.png)

| Spalte | Inhalt |
| --- | --- |
| Anreise, Abreise | Der Aufenthalt des Zimmers. Zimmer einer Buchung können verschiedene Daten haben. |
| OTA-Reservierung | Die Nummer des Zimmers beim Portal. Auf schmalen Bildschirmen „OTA“. |
| apaleo-Reservierung | Die Reservierungsnummer in apaleo. Auf schmalen Bildschirmen „apaleo“. |
| Gast | Der Gast dieses Zimmers. |
| Zimmer / Tarif | Zimmerkategorie und Rate in apaleo. |
| Status | Der Status in apaleo: „Bestätigt“, „Im Haus“, „Abgereist“, „Storniert“ oder „No-Show“. Ein Strich, wenn apaleo gerade nicht antwortet („Der Status aus apaleo ist gerade nicht verfügbar.“). |
| Betrag | Was das Hotel für das Zimmer bekommt: bei einem geltenden Zimmer sein Betrag laut Portal, bei einem stornierten oder No-Show-Zimmer die Storno- oder No-Show-Gebühr, die in apaleo auf seiner Rechnung steht, ohne Gebühr 0,00 €. |
| Pfeil | Öffnet die Reservierung in apaleo in einem neuen Fenster. |

Der Status eines Zimmers kann von dem der Buchung abweichen. Im Bild ist die Buchung „Importiert“, ein Zimmer aber
„No-Show“: Wird in apaleo ein Zimmer von mehreren storniert oder auf No-Show gesetzt, bleibt die Buchung aktiv, und das
Zimmer bleibt in der Liste.

### Ausgegraute Zimmer

Ein Zimmer, das nicht mehr gilt, steht ausgegraut in der Liste. Es hat keine Aktion, auch keinen Pfeil nach apaleo,
und zählt nicht zu den Reservierungen unter dem Gast. Das gilt für jedes Zimmer, das

- in apaleo storniert oder auf No-Show gesetzt wurde,
- mit der ganzen Buchung vom Portal storniert wurde, auch nach einem an Booking.com gemeldeten No-Show,
- vom Portal bei einer Änderung aus der Buchung genommen wurde.

Beim Status steht, was apaleo gerade über die Reservierung sagt. Zimmer, die ein Portal vor dem 27.11.2026 aus einer
Buchung genommen hat, zeigt die Liste nicht.

### Der Betrag

Der Betrag zeigt, was das Hotel bekommt. Ein geltendes Zimmer zeigt seinen Betrag, ein ausgegrautes die Storno- oder
No-Show-Gebühr auf seiner Rechnung in apaleo – gleich, ob LeoFlex, das Portal oder das Hotel sie gebucht hat. Der
Betrag der Buchung ist die Summe ihrer Zimmer; im Bild 230,00 € + 230,00 € + 115,00 € No-Show-Gebühr = 575,00 €.
LeoFlex liest die Gebühren direkt aus apaleo; eine Gebühr, die das Hotel in apaleo bucht oder ändert, erscheint
spätestens nach einer Minute. Antwortet apaleo gerade nicht, steht „nicht verfügbar“. Was mit dem Geld geschah, zeigt
die Spalte „Zahlung“, siehe [Zahlungen](payments.md#zahlungsstand-in-der-buchungsliste).

## Das Menü einer Buchung

Die drei Punkte am Ende einer Zeile öffnen das Menü. Was für die Buchung nicht möglich ist, steht grau da.

![Das Menü der Buchung von Max Mustermann: „Zahlung jetzt auslösen“, grau „Rückbuchung jetzt auslösen“, „In apaleo anzeigen“, grau „No-Show melden“ und „Karte als ungültig melden“.](bilder/booking-menu.png)

| Eintrag | Wann möglich | Was er tut |
| --- | --- | --- |
| Import erneut ausführen | Der Import ist fehlgeschlagen. | Schreibt den neuesten Stand der Buchung erneut nach apaleo. |
| Zahlung jetzt auslösen | Eine Belastung der virtuellen Kreditkarte ist geplant. | Belastet die Karte sofort statt zur geplanten Zeit, siehe [Zahlungen](payments.md#zahlung-jetzt-auslosen). |
| Rückbuchung jetzt auslösen | Eine Erstattung wartet. | Führt die Erstattung sofort aus statt nach der Wartezeit. |
| In apaleo anzeigen | Die Buchung ist in apaleo. | Öffnet die Buchung in apaleo in einem neuen Fenster. |
| No-Show melden | Nur Booking.com, vom Anreisetag bis 48 Stunden danach. | Siehe [No-Show melden](#no-show-melden). |
| Karte als ungültig melden | Nur Booking.com, Buchung mit Kreditkarte. | Meldet Booking.com, dass die Karte des Gastes nicht belastet werden kann. Den weiteren Ablauf bestimmt Booking.com. |
| Import löschen | Der Import ist fehlgeschlagen. | Siehe [Import fehlgeschlagen](#import-fehlgeschlagen). |

Bei einer stornierten Buchung und bei einem No-Show ist keine dieser Aktionen außer „In apaleo anzeigen“ und
„Rückbuchung jetzt auslösen“ möglich.

## No-Show melden

„No-Show melden“ setzt die Reservierungen in apaleo auf No-Show und meldet den No-Show an Booking.com. Booking.com
antwortet mit einem Storno, das die No-Show-Gebühr enthält; LeoFlex bucht die Gebühr dann wie bei jedem Storno, siehe
[Zahlungen](payments.md#storno-und-no-show).

Die Aktion fragt nicht nach und lässt sich nicht rückgängig machen. Setzt das Hotel oder der Nachtabschluss in apaleo
eine ganze Booking.com-Buchung auf No-Show, meldet LeoFlex das ebenfalls an Booking.com; dafür braucht es die Aktion
nicht.

## Buchung zuordnen

Nach einem Wechsel des Channel Managers stehen in apaleo Buchungen, die der bisherige Channel Manager angelegt hat.
Ändert oder storniert der Gast eine solche Buchung beim Portal, sucht LeoFlex die passende Buchung in apaleo. Findet
LeoFlex keine eindeutige, wartet die Buchung mit „Zuordnung nötig“, und das Hotel bekommt die Benachrichtigung
„Buchung konnte nicht zugeordnet werden“. Eine neue Buchung legt LeoFlex immer selbst an.

1. In der Zeile „Zuordnen“ anklicken, oder im Hinweis „Nur diese anzeigen“ und dann „Zuordnen“.
2. Oben die Buchung des Portals prüfen (Rahmen 1).
3. Unter „Vorschläge aus apaleo“ die passende Buchung anklicken (Nummer 3). Fehlt sie, im Feld „In apaleo suchen“
   (Rahmen 2) mindestens 3 Zeichen eingeben und Enter drücken.
4. Hat die Buchung mehrere Zimmer, unter „Zimmer zuordnen“ je Zimmer die Reservierung in apaleo prüfen.
5. „Zuordnen“ anklicken (Rahmen 5).

![Der Dialog „Buchung zuordnen“. Rahmen 1 markiert die Buchung von Booking.com 4711000099 mit „Änderung wartet“, Gast James Miller, Anreise 03.12.2026, Abreise 05.12.2026, 1 × Doppelzimmer Standard · Flexibel, 356,00 EUR. Darunter der Hinweis, dass die Portal-Buchung gilt und LeoFlex Zeitraum, Personen und Preise der gewählten apaleo-Buchung überschreibt. Rahmen 2 markiert das Feld „In apaleo suchen“. Darunter die „Vorschläge aus apaleo“; die Nummer 3 steht an der Auswahl des Vorschlags ALPBAAAA mit „Buchungsnummer passt“, „Zeitraum weicht ab“ und „Gast passt“, darunter angeschnitten „Zimmeranzahl passt“. Rahmen 4 markiert „Neu in apaleo anlegen“, Rahmen 5 „Zuordnen“.](bilder/booking-assignment.png)

Jeder Vorschlag zeigt, was übereinstimmt: „Buchungsnummer passt“, „Zeitraum passt“, „Gast passt“, „Zimmeranzahl
passt“ in Grün, Abweichungen mit „… weicht ab“ in Orange.

Die Buchung des Portals gilt. Beim Zuordnen überschreibt LeoFlex Zeitraum, Personen und Preise der gewählten
apaleo-Buchung, ohne etwas zu belasten. Bei einem Storno storniert LeoFlex die gewählte apaleo-Buchung.

Gibt es die Buchung in apaleo nicht:

| Schaltfläche | Wann | Wirkung |
| --- | --- | --- |
| Neu in apaleo anlegen (Rahmen 4) | Änderung | LeoFlex legt die Buchung neu an, mit Zahlung oder Kartenbelastung. Nur wählen, wenn sie in apaleo wirklich fehlt – sonst entsteht eine Doppelbuchung. |
| Nicht in apaleo – abschließen | Storno | LeoFlex vermerkt das Storno als erledigt und ändert in apaleo nichts. |

Beide fragen vorher nach.

## Import fehlgeschlagen

Konnte LeoFlex eine Buchung auch nach mehreren Versuchen nicht nach apaleo schreiben, steht sie mit „Fehlgeschlagen“
in der Liste, und unter dem Gast steht der Grund: „Nicht in apaleo importiert: …“. Der Grund kommt aus dem System
und ist englisch.

| Vorgehen | Wann |
| --- | --- |
| Den Grund beheben, dann im Menü „Import erneut ausführen“ | Der Grund ist behebbar, etwa ein fehlendes Mapping oder eine falsche Währung beim Portal. |
| Im Menü „Import löschen“ | Das Hotel legt die Buchung selbst in apaleo an. LeoFlex entfernt sie aus der Liste und importiert sie nicht mehr. |

„Import löschen“ fragt vorher nach. Ändert oder storniert der Gast die Buchung später, kommt sie als neue Buchung
wieder.

## Storno und No-Show

### Storno beim Portal

| Lage in apaleo | Was LeoFlex tut |
| --- | --- |
| Reservierung bestätigt, Anreise heute oder später | Storniert die Reservierung. Am Anreisetag selbst lässt apaleo weder Storno noch No-Show zu; LeoFlex setzt die Reservierung dann kurz nach Mitternacht auf No-Show. |
| Reservierung bestätigt, Anreise vorbei | Setzt die Reservierung auf No-Show. |
| Gast im Haus oder abgereist | Ändert nichts. Das Hotel bekommt die Benachrichtigung „Stornierung konnte nicht angewendet werden“. |

Danach bucht LeoFlex die Gebühr des Portals und erstattet den Rest, sofern beim Portal „Stornos & No-Shows
automatisch bearbeiten“ an ist, siehe [Zahlungen](payments.md#storno-und-no-show).

### Storno oder No-Show direkt in apaleo

Storniert das Hotel eine Reservierung in apaleo oder setzt sie auf No-Show (auch im Nachtabschluss), hat das Hotel
Vorrang. LeoFlex wartet fünf Minuten und greift nur ein, wenn in apaleo noch niemand abgerechnet hat, siehe
[Zahlungen](payments.md#storno-oder-no-show-in-apaleo). Das Hotel bekommt die Benachrichtigung „Reservierung direkt in
apaleo storniert“.

Ein Storno in apaleo erreicht das Portal nicht. Das Hotel storniert die Buchung zusätzlich im Extranet des Portals,
sonst bleibt sie dort bestehen.

### Änderungen nach dem Check-in

Ist ein Gast eingecheckt, übernimmt LeoFlex nur noch:

| Änderung | Was passiert |
| --- | --- |
| Neue Kreditkarte | LeoFlex übernimmt die Karte; war noch nichts belastet, plant LeoFlex die Belastung neu. |
| Kürzerer Aufenthalt | Wird übernommen, aber nicht vor heute. |
| Längerer Aufenthalt | Wird übernommen, im selben Zimmer, wenn es frei ist. |
| Gästedaten und alles andere | Wird nicht übernommen. |

Was nicht übernommen werden kann, meldet die Benachrichtigung „In-House-Änderung erfordert Aufmerksamkeit“. Eine
Änderung, die nach dem Check-out oder nach einem Storno ankommt, wendet LeoFlex nicht an
(„Buchungsänderung konnte nicht angewendet werden“).

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Nicht in apaleo importiert: The booking is in USD, but the property books in EUR. …“ | Das Portal führt das Hotel in einer anderen Währung. | Die Währung beim Portal umstellen lassen, dann „Import erneut ausführen“. |
| „Die Buchung wird gerade verarbeitet oder wurde inzwischen erledigt. Die Ansicht ist aktualisiert.“ | Während der Zuordnung kam eine neue Nachricht des Portals, oder jemand anderes hat zugeordnet. | Die aktualisierte Liste prüfen. |
| „Diese apaleo-Buchung lässt sich nicht verknüpfen – …“ | Die apaleo-Buchung hat sich geändert oder gehört schon zu einer anderen Buchung. | Einen anderen Vorschlag wählen oder suchen. |
| „No-Show konnte nicht gemeldet werden.“ | Booking.com hat die Meldung abgelehnt. | Den No-Show im Extranet von Booking.com melden. |

## Was diese Seite nicht tut

- Buchungen anlegen oder ändern: das geschieht beim Portal oder in apaleo.
- Gästenachrichten zeigen: sie stehen im [Posteingang](../messaging/inbox.md) des Moduls Messaging.

## Verwandte Seiten

- [Zahlungen](payments.md) – die Spalte „Zahlung“, Belastung, Erstattung
- [Portale verbinden](portals.md#zukunftige-reservierungen-abrufen) – Buchungen vom bisherigen Channel Manager übernehmen
- [Protokoll und Aufträge](logs.md) – was LeoFlex im Hintergrund mit einer Buchung getan hat
