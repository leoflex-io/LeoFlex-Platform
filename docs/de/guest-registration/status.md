---
titel: Gästemeldungen prüfen und senden
kurzfassung: Auf der Seite „Gästemeldungen“ den Meldestatus prüfen, Gästedaten ergänzen, Meldungen verwalten und für Feratel Meldeschein und Gästekarte drucken.
description: "Gästemeldungen für Reservierungen und Reisegruppen prüfen und senden, Gästedaten ergänzen und Feratel-Meldescheine sowie Gästekarten in LeoFlex drucken."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-02
---

# Gästemeldungen prüfen und senden

Die Seite „Gästemeldungen“ zeigt alle Reservierungen eines Zeitraums mit ihrem Meldestatus. Hier sieht die Rezeption,
welche Meldung fehlt, welche abgelehnt wurde und welche nach einer Änderung nicht mehr aktuell ist, und behebt es:
Gästedaten ergänzen, Meldung senden, aktualisieren oder stornieren.

## Voraussetzungen

- Die Gästemeldung ist für das Hotel gebucht und eingerichtet, siehe [Einrichten](setup.md).
- Der Benutzer ist in apaleo Account-Administrator.

## Seite öffnen

1. Oben in der Navigation das Hotel als Kontext wählen.
2. „Gästemeldungen“ anklicken.

![Die Seite „Gästemeldungen“ mit acht Einzelreservierungen. Rahmen 1 markiert die Registerkarten „Einzelreservierungen“ und „Reisegruppen“, Rahmen 2 das Suchfeld, die Schaltfläche „Filter“ und den Filter „Anreisedatum: 16.11.2026 - 30.11.2026“, Rahmen 3 den Meldestatus „Voranmeldung gesendet“ der ersten Reservierung, Rahmen 4 die Schaltfläche mit den drei Punkten in derselben Zeile, Rahmen 5 die Schaltfläche „Aktualisieren“.](bilder/status-singles.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Registerkarten | „Einzelreservierungen“: jede Reservierung für sich. „Reisegruppen“: Reservierungen, die gemeinsam gemeldet werden. |
| 2 | Suche und Filter | Nach Reservierungsnummer, Name des Hauptgastes oder Meldeblatt-Nummer suchen; nach Meldestatus und Zeitraum filtern. |
| 3 | Meldestatus | Wie weit die Meldung ist. Der Mauszeiger auf dem Status zeigt Hinweise, falls es welche gibt. |
| 4 | Aktionen | Die drei Punkte öffnen die Aktionen der Zeile. |
| 5 | Aktualisieren | Lädt die Liste neu, mit den aktuellen Daten aus apaleo. |

Die Seite öffnet mit den Anreisen der letzten 11 und der nächsten 3 Tage, neueste Anreise oben. Der Zeitraum lässt
sich im Filter ändern, höchstens auf einen Monat.

## Spalten

| Spalte | Inhalt |
| --- | --- |
| Anreise, Abreise | Die Daten der Reservierung in apaleo. |
| Reservierung | Die Reservierungsnummer. Ein Ausrufezeichen davor zeigt einen Hinweis zu den Daten, der die Meldung nicht aufhält, z. B. eine Postleitzahl, die nicht zum Land passt. |
| Meldeblatt | Die Meldeblatt-Nummer beim Anbieter; „–“, solange keine vergeben ist. |
| Status | Der Status der Reservierung in apaleo: „Bestätigt“, „Im Haus“, „Ausgecheckt“, „Storniert“, „No-Show“. |
| Hauptgast | Der Name des Hauptgastes; „+1“, „+2“ … nennt die weiteren Gäste. |
| Meldestatus | Siehe nächster Abschnitt. |

Auf einem schmalen Bildschirm stehen „Abreise“, „Meldeblatt“ und „Status“ hinter dem Pfeil am Zeilenanfang.

## Meldestatus

| Meldestatus | Bedeutung | Was tun |
| --- | --- | --- |
| „Daten unvollständig“ | Pflichtangaben laut [Feldmatrix](setup.md) fehlen. LeoFlex meldet diese Reservierung nicht. Der Mauszeiger auf dem Status nennt, was fehlt. | Gästedaten ergänzen, in apaleo, in der Registerkarte „Gästemeldung“ oder mit „Gästedaten bearbeiten“. |
| „Bereit“ | Alle Pflichtangaben sind da. LeoFlex meldet beim Check-in von selbst. | Nichts. Wer früher melden will: „Meldung senden“. |
| „Voranmeldung gesendet“ | Nur feratel: die Reservierung ist vor der Anreise vorangemeldet. | Beim Check-in „Registrieren“, oder LeoFlex wartet auf den Check-in. |
| „Grunddaten gesendet“ | Die Meldung ist mit Meldeblatt-Nummer gesendet, die Abreise fehlt noch. | Nichts. Der Check-out schließt die Meldung ab. |
| „Daten nicht aktuell“ | Nach der Meldung haben sich Gästedaten oder Aufenthalt in apaleo geändert. | „Meldung aktualisieren“. |
| „Meldung erfolgreich“ | Die Meldung ist mit der Abreise abgeschlossen. Änderungen sind nicht mehr möglich. | Nichts. |
| „Storniert“ | Die Meldung wurde storniert, z. B. weil der Check-in rückgängig gemacht wurde. | Bei erneutem Check-in meldet LeoFlex mit neuer Nummer. |
| „Meldungsfehler“ | Der Anbieter hat die Meldung abgelehnt oder war nicht erreichbar. Der Mauszeiger auf dem Status nennt den Grund. | Grund beheben, dann „Meldung senden“. |
| „Nicht zu melden“ | Ein No-Show oder eine stornierte Reservierung, nur sichtbar mit dem Filter „Anzeigen“. Nichts wird gemeldet. | Nichts. |

Während eine Aktion läuft, zeigt der Status „Übermitteln …“, „Aktualisieren …“, „Registrieren …“, „Stornieren …“ oder
„In Arbeit“.

Die Hinweise unter dem Mauszeiger schreibt die Verarbeitung auf Englisch, z. B. „Primary guest: birth date is
required.“ (beim Hauptgast fehlt das Geburtsdatum).

## Aktionen einer Reservierung

1. In der Zeile die drei Punkte anklicken.
2. Die Aktion wählen.

Welche Aktionen das Menü zeigt, hängt vom Meldestatus und vom Anbieter ab.

| Aktion | Wann sichtbar | Was geschieht |
| --- | --- | --- |
| „Protokoll anzeigen“ | immer | Öffnet das [Protokoll](logs.md), gefiltert auf die Reservierung. |
| „Datenvorschau anzeigen“ | immer | Zeigt die Daten, die LeoFlex für die Meldung aus apaleo vorbereitet. |
| „Formular öffnen“ | feratel, „Signaturformular aktivieren“ ist ein, die Meldung ist gesendet | Öffnet das Formular von feratel zum Unterschreiben in einem neuen Fenster. |
| „Meldeschein drucken“ | Feratel, je nach [Meldestatus](#feratel-drucken) | Öffnet den Meldeschein zum Drucken. |
| „Gästekarte drucken“ | Feratel, „Datenfreigabe für Gästekarten“ ist ein, je nach [Meldestatus](#feratel-drucken) | Öffnet die Gästekarte zum Drucken. |
| „PDF herunterladen“ | myWinTOP, wenn ein Meldeschein vorliegt | Lädt den Meldeschein als PDF. |
| „Gästedaten bearbeiten“ | solange die Meldung nicht abgeschlossen ist | Öffnet den Dialog „Gästedaten bearbeiten“. |
| „Zu Reisegruppe hinzufügen“ | „Daten unvollständig“, „Bereit“, „Storniert“, „Meldungsfehler“ ohne Nummer | Öffnet den Dialog „Reservierung zu Reisegruppe hinzufügen“. |
| „Voranmeldung“ | feratel, „Bereit“, noch keine Voranmeldung | Meldet die Reservierung vor der Anreise voran. |
| „Meldung senden“ | ohne Meldeblatt-Nummer: jeder Status außer „Meldung erfolgreich“ und „Voranmeldung gesendet“; mit Nummer: „Bereit“ und „Storniert“ | Sendet die Meldung jetzt. |
| „Registrieren“ | „Voranmeldung gesendet“ | Macht aus der Voranmeldung die Meldung, mit neuer Meldeblatt-Nummer. |
| „Meldung aktualisieren“ | mit Meldeblatt-Nummer, nicht abgeschlossen und nicht storniert | Sendet die aktuellen Daten unter derselben Nummer. |
| „Meldung stornieren“ | wie „Meldung aktualisieren“ | Storniert die Meldung beim Anbieter, ohne Rückfrage. |

Nach jeder Aktion meldet ein Hinweis unten das Ergebnis, z. B. „Die Gästemeldung wurde ausgelöst.“ oder „Die
Gästemeldung wurde storniert.“ Lehnt der Anbieter ab, steht seine Meldung im Hinweis.

Eine stornierte Meldeblatt-Nummer wird nicht wieder vergeben; die nächste Meldung bekommt eine neue.

### Meldeschein oder Gästekarte drucken {#feratel-drucken}

Die Druckaktionen erscheinen für Feratel, sobald eine bestätigte Voranmeldung vorliegt oder die Meldung eine
Meldeblatt-Nummer und den Status „Grunddaten gesendet“ oder „Meldung erfolgreich“ hat. „Gästekarte drucken“
erscheint zusätzlich nur, wenn für die Unterkunft [„Datenfreigabe für Gästekarten“](setup.md#werte-eintragen)
eingeschaltet ist. „Meldeschein drucken“ ist von dieser Einstellung unabhängig.

1. Öffnen Sie unter „Einzelreservierungen“ das Aktionsmenü mit den drei Punkten in der Zeile der Reservierung.
2. Wählen Sie „Meldeschein drucken“ (1) oder „Gästekarte drucken“ (2).
3. Drucken Sie das Dokument in der PDF-Ansicht des Browsers oder in der Druckansicht des Feratel-WebClients.
   Melden Sie sich im WebClient an, wenn er Sie dazu auffordert.

![Aktionsmenü einer Einzelreservierung. Rahmen 1 markiert „Meldeschein drucken“, Rahmen 2 „Gästekarte drucken“.](bilder/status-actions-menu.png)

Blockiert der Browser den neuen Tab, finden Sie ein von Feratel geliefertes PDF in den Downloads. Für eine
Druckansicht im WebClient lassen Sie neue Tabs für LeoFlex zu und wählen die Druckaktion erneut.

## Gästedaten bearbeiten

Fehlende Angaben lassen sich hier ergänzen, ohne apaleo zu öffnen. LeoFlex speichert sie in apaleo.

1. In der Zeile die drei Punkte anklicken, dann „Gästedaten bearbeiten“.
2. Die Felder ausfüllen. Ein Stern markiert eine Pflichtangabe laut Feldmatrix.
3. „Gästedaten speichern“ anklicken.

![Der Dialog „Gästedaten bearbeiten“ für Sophie Martin aus Frankreich. Unter „Persönliche Daten“ sind Anrede, Vorname, Nachname, E-Mail und Geschlecht ausgefüllt, das Pflichtfeld „Geburtsdatum*“ ist leer. Darunter „Adresse“ mit Land Frankreich, Postleitzahl 69002, Ort Lyon, Straße und Hausnummer, „Reiseart“ mit „Privat“, „Identifikation“ und unten „Abbrechen“ und „Gästedaten speichern“.](bilder/status-guest-data.png)

| Bereich | Felder |
| --- | --- |
| Persönliche Daten | „Anrede“, „Vorname“, „Nachname“, „Telefon“, „E-Mail“, „Geburtsdatum“, „Geschlecht“ („Männlich“, „Weiblich“, „Divers“) |
| Adresse | „Land“, „Postleitzahl“, „Ort“, „Straße“, „Hausnummer“ |
| Reiseart | „Grund der Reise“ („Business“, „Privat“) und „Firmenname“; bei „Business“ ist der Firmenname Pflicht. Nur bei Einzelreservierungen. |
| Identifikation | „Ausweisart“ („Reisepassnummer“, „Personalausweisnummer“, „Führerscheinnummer“, „Sozialversicherungsnummer“), „ID-Nummer“, „Ausstellungsdatum“, „Ablaufdatum“, „Nationalität“ |
| Weitere Gäste | Je Mitreisendem dieselben Angaben; „Gast hinzufügen“ und „Gast entfernen“ |

Gespeichert wird nur, wenn alle Pflichtangaben ausgefüllt sind und jede E-Mail-Adresse gültig ist; sonst erscheint
„Bitte korrigieren Sie die markierten Felder.“ Danach berechnet LeoFlex den Meldestatus neu.

## Reisegruppen

Eine Reisegruppe meldet mehrere Reservierungen auf einem gemeinsamen Meldeblatt, z. B. einen Skiclub oder eine
Busreise. Der Reiseleiter steht auf dem Meldeblatt; die Meldung schließt erst, wenn das letzte Mitglied abgereist ist.

![Die Registerkarte „Reisegruppen“ mit „Chorreise Linz“ (apaleo-Gruppe, „Daten unvollständig“) und der geöffneten Gruppe „Skiclub Wilten“ (LeoFlex-Gruppe, 3 Mitglieder, „Grunddaten gesendet“). Rahmen 1 markiert den Namen „Skiclub Wilten“ mit „LeoFlex-Gruppe“, Rahmen 2 den aufgeklappten Bereich mit Abreise 29.11.2026, Meldeblatt 120245 und den drei Reservierungen, Rahmen 3 die Markierung „Reiseleiter“ bei Markus Hofer, Rahmen 4 die drei Punkte der Gruppe.](bilder/status-groups.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Reisegruppe | Name der Gruppe. Darunter „LeoFlex-Gruppe“ für eine Gruppe, die LeoFlex führt, oder „apaleo-Gruppe“ für eine aus apaleo übernommene. |
| 2 | Mitglieder | Der Pfeil am Zeilenanfang klappt die Reservierungen der Gruppe auf, mit Status und „Daten“: „Vollständig“, „Daten fehlen“ oder „Nicht geprüft“. |
| 3 | Reiseleiter | Die Reservierung, deren Hauptgast auf dem Meldeblatt steht. |
| 4 | Aktionen | Die Aktionen der Gruppe. |

Die Aktionen der Gruppe entsprechen denen einer Reservierung; dazu kommt „Reisegruppe umbenennen“ für eine
LeoFlex-Gruppe. Die drei Punkte einer Reservierung in der Gruppe bieten „Als Reiseleiter wählen“, „Gästedaten
bearbeiten“ und „Aus Reisegruppe entfernen“.

### Meldeschein oder Gästekarte einer Reisegruppe drucken

Für Reisegruppen gelten die [Druckvoraussetzungen für Feratel](#feratel-drucken) für die gemeinsame Meldung.

1. Öffnen Sie „Reisegruppen“ und klicken Sie auf die drei Punkte in der Zeile der Reisegruppe.
2. Wählen Sie „Meldeschein drucken“ (1) oder „Gästekarte drucken“ (2), um das Dokument der Gruppe zu öffnen.

![Aktionsmenü einer Reisegruppe. Rahmen 1 markiert „Meldeschein drucken“, Rahmen 2 „Gästekarte drucken“.](bilder/status-group-print-actions.png)

### Reservierung einer Reisegruppe zuordnen

1. In der Registerkarte „Einzelreservierungen“ bei der Reservierung die drei Punkte anklicken.
2. „Zu Reisegruppe hinzufügen“ anklicken.
3. „Neue Reisegruppe anlegen“ wählen und unter „Name der Reisegruppe“ einen Namen eintragen, oder „Zu bestehender
   Reisegruppe hinzufügen“ wählen und unter „Bestehende Reisegruppe“ die Gruppe wählen.
4. „Reisegruppen-Zuordnung speichern“ anklicken.

Eine Reservierung passt nur in eine Reisegruppe, mit der sie mindestens eine Nacht teilt. Die Auswahl zeigt je Gruppe
die gemeinsamen Nächte; Gruppen ohne gemeinsame Nacht sind grau. Eine Gruppe, deren Meldung abgeschlossen ist, nimmt
keine Reservierung mehr auf.

## Filter

![Das geöffnete Menü „Filter“ mit den Einträgen „Meldestatus“, „Zeitraum“ und „Anzeigen“; daneben der aktive Filter „Anreisedatum: 16.11.2026 - 30.11.2026“.](bilder/status-filter.png)

| Filter | Werte | Wirkung |
| --- | --- | --- |
| Meldestatus | die Meldestatus der Tabelle oben | Zeigt nur Reservierungen mit den gewählten Status. |
| Zeitraum | „Filtern nach“: „Anreisedatum“ oder „Abreisedatum“; dazu der Zeitraum, höchstens ein Monat | Welche Reservierungen geladen werden. |
| Anzeigen | „No-Shows anzeigen“, „Stornierte anzeigen“ | Zeigt auch No-Shows und stornierte Reservierungen, mit „Nicht zu melden“. Beide sind voreingestellt aus. |

Jeder aktive Filter steht als Chip unter der Suche; „Alle Filter entfernen“ stellt den Ausgangszustand her.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die Gästemeldung ist aktiv, aber noch nicht vollständig konfiguriert.“ | Für das Hotel ist kein Anbieter gespeichert. | Über den Link „Einstellungen“ im Hinweis den Anbieter einrichten. |
| „Die Reservierungsübersicht konnte nicht geladen werden.“ | apaleo oder LeoFlex war nicht erreichbar. | „Aktualisieren“ anklicken. |
| „Die Aktion für die Gästemeldung ist fehlgeschlagen.“ | Die Aktion wurde nicht ausgeführt. | Im [Protokoll](logs.md) nachsehen und erneut versuchen. |
| „Die Reservierung teilt keine Nacht mit dem Zeitraum der Reisegruppe und kann ihr deshalb nicht hinzugefügt werden.“ | Die Aufenthalte überschneiden sich in keiner Nacht. | Eine andere Gruppe wählen oder eine neue anlegen. |
| „Ohne die Reservierung … hätten die übrigen Reservierungen der Reisegruppe keine gemeinsame Nacht mehr. …“ | Das Entfernen würde die Gruppe in zwei Aufenthalte teilen. | Zuerst die Reservierungen am Rand des Zeitraums entfernen. |
| „Das Meldeschein-PDF konnte nicht geladen werden.“ | myWinTOP hat das PDF nicht geliefert. | Später erneut versuchen. |

## Was diese Funktion nicht tut

- Sie zeigt keine Reservierungen außerhalb des gewählten Zeitraums; ältere Meldungen stehen im [Protokoll](logs.md).
- Sie ändert keine Meldung, die mit „Meldung erfolgreich“ abgeschlossen ist.
- Eine Stornierung hier storniert nicht die Reservierung in apaleo, nur die Meldung.

## Verwandte Seiten

- [Einrichten](setup.md) – Anbieter und Pflichtfelder
- [In apaleo](apaleo-tab.md) – dieselben Aktionen an der Reservierung in apaleo
- [Protokoll](logs.md) – jede Übermittlung mit der Antwort des Anbieters
