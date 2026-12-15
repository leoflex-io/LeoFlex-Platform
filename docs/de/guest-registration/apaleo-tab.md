---
titel: Gästemeldung in apaleo
kurzfassung: Die Gästemeldung in apaleo einblenden, Gästedaten direkt an der Reservierung ergänzen und dort Meldeschein und Gästekarte drucken.
description: "Gästemeldung in apaleo einblenden, Zugriff nach Rollen festlegen, Gästedaten melden sowie Feratel-Meldeschein und Gästekarte an der Reservierung drucken."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-14
---

# Gästemeldung in apaleo

Die Rezeption arbeitet in apaleo. Damit sie für die Gästemeldung nicht in LeoFlex wechseln muss, blendet LeoFlex die
Gästemeldung an vier Stellen in apaleo ein. Die wichtigste ist die Registerkarte „Gästemeldung“ an jeder Reservierung:
dort ergänzt die Rezeption beim Check-in die fehlenden Angaben und sendet die Meldung.

## Voraussetzungen

- Die Gästemeldung ist für das Hotel eingerichtet, siehe [Einrichten](setup.md).
- Zum Aktivieren: ein Benutzer, der in apaleo Account-Administrator ist.

## Die vier Stellen in apaleo

LeoFlex meldet jede Stelle in apaleo mit einem deutschen und einem englischen Namen an („Gästemeldung“ / „Guest
Registration“, „Meldestatistik“ / „Registration statistics“).

| Kachel in LeoFlex | Wo in apaleo | Was dort steht |
| --- | --- | --- |
| „Meldestatus“ | Dashboard der Unterkunft, als Widget „Gästemeldung“ | Die wichtigsten Kennzahlen der Gästemeldung dieses Hotels. |
| „Meldestatistik“ | Dashboard der Unterkunft, als Widget „Meldestatistik“ | Die Meldestatistik der letzten 7 Tage. |
| „Gästemeldungen“ | Menü der Unterkunft, unter den Apps, als „Gästemeldung“ | Die Seite [Gästemeldungen](status.md) mit Einzelreservierungen und Reisegruppen. |
| „Reservierungsansicht“ | An jeder Reservierung, als Registerkarte „Gästemeldung“ | Gästedaten der Reservierung, Prüfung, Meldung und Protokoll. |

## Aktivieren

1. In LeoFlex das Hotel als Kontext wählen und „Einstellungen“ › „Gästemeldungen“ öffnen.
2. Die Registerkarte „apaleo-Einbindung“ anklicken.
3. Auf der Kachel die drei Punkte anklicken, dann „Aktivieren“.
4. Im Dialog die Rollen wählen, die die Stelle sehen dürfen, und „Zugriff speichern“ anklicken.

![Die Registerkarte „apaleo-Einbindung“ mit vier Kacheln. Rahmen 1 markiert „Meldestatus“ (Inaktiv), Rahmen 2 „Meldestatistik“ (Inaktiv), Rahmen 3 „Gästemeldungen“ (Aktiv, Zugriff: Alle Rollen), Rahmen 4 „Reservierungsansicht“ (Aktiv, Zugriff: Property Admin, Front Desk, Front Desk Senior). Jede Kachel hat oben rechts drei Punkte.](bilder/apaleo-targets.png)

| Nr. | Kachel | Wofür |
| --- | --- | --- |
| 1 | Meldestatus | Widget im Dashboard der Unterkunft. |
| 2 | Meldestatistik | Widget mit der Statistik der letzten 7 Tage. |
| 3 | Gästemeldungen | Eintrag im Menü der Unterkunft. |
| 4 | Reservierungsansicht | Registerkarte an jeder Reservierung. |

„Aktiv“ oder „Inaktiv“ steht rechts neben dem Namen; bei einer aktiven Kachel steht darunter, welche Rollen sie sehen.
Das Menü der drei Punkte bietet bei einer aktiven Kachel „Zugriff ändern“ und „Deaktivieren“. „Deaktivieren“ nimmt die
Stelle sofort aus apaleo.

### Zugriff festlegen

![Der Dialog „Zugriff für Reservierungsansicht festlegen“ mit dem Hinweis „Wählen Sie aus, welche apaleo-Rollen diese Einbindung sehen dürfen.“ und je einem Schalter für die Rollen Account Admin, Property Admin, Accountant, Revenue Manager, Reservation Manager, Front Desk, Front Desk Senior, Housekeeping und weitere. Property Admin, Front Desk und Front Desk Senior sind eingeschaltet. Unten „Abbrechen“ und „Zugriff speichern“.](bilder/apaleo-access-dialog.png)

| Schalter | Bedeutung |
| --- | --- |
| Schalter in der Kopfzeile („Rollenbezeichnung“) | Ein: alle Rollen sehen die Stelle; die einzelnen Schalter sind dann gesperrt. |
| Schalter je Rolle | Nur die eingeschalteten apaleo-Rollen sehen die Stelle. |

Ist keine Rolle gewählt, sehen alle Rollen die Stelle. Die Rollen werden in apaleo vergeben.

> **Tipp:** Die Registerkarte an der Reservierung für „Front Desk“, „Front Desk Senior“ und „Property Admin“
> freigeben – wer eincheckt, ergänzt die Gästedaten.

## Die Registerkarte „Gästemeldung“ an der Reservierung

In apaleo die Reservierung öffnen und die Registerkarte „Gästemeldung“ anklicken. Die Registerkarte zeigt die
Reservierung, die gerade offen ist.

![Die Registerkarte „Gästemeldung“ der Reservierung von Max Mustermann. Rahmen 1 markiert die Angaben des Hauptgastes mit den Bereichen „Persönliche Daten“, „Adresse“, „Reiseart“ und „Identifikation“, Rahmen 2 den Bereich „Weitere Gäste“ mit der Mitreisenden Erika Mustermann, Rahmen 3 die Spalte „Prüfung“ mit dem Status „Bereit“, „Pflichtangaben 12/12“, dem offenen Punkt „Meldeblatt-Nummer ist nicht gesetzt“, den Angaben zu Meldeblatt, Anbieter und Gemeindenummer und den Schaltflächen „Meldung senden“, „Voranmeldung“ und „Zu Reisegruppe hinzufügen“, Rahmen 4 die Schaltfläche „Speichern und melden“, Rahmen 5 den Bereich „Protokoll“ mit dem Hinweis, dass noch keine Einträge vorliegen.](bilder/apaleo-reservation-tab.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Hauptgast | Die Angaben des Hauptgastes: „Persönliche Daten“, „Adresse“, „Reiseart“, „Identifikation“. Ein Stern markiert eine Pflichtangabe. |
| 2 | Weitere Gäste | Je Mitreisendem die Angaben, die die Feldmatrix verlangt; „x offene Angaben“ zeigt, was fehlt. |
| 3 | Prüfung | Meldestatus, Fortschritt der Pflichtangaben, offene Punkte, Angaben zur Meldung und die Aktionen. |
| 4 | Speichern und melden | Speichert die Angaben in apaleo und sendet die Meldung. |
| 5 | Protokoll | Die Übermittlungen dieser Reservierung. |

### Gästedaten ergänzen und melden

1. In der Spalte „Prüfung“ unter „Offene Punkte“ nachsehen, was fehlt.
2. Die fehlenden Felder ausfüllen.
3. „Speichern und melden“ anklicken.

„Speichern und melden“ und „Meldung senden“ sind erst aktiv, wenn alle Pflichtangaben ausgefüllt sind; vorher zeigt der
Mauszeiger darauf „Erst wenn alle Pflichtangaben ausgefüllt sind, kann die Meldung gesendet werden.“ Ein Erfolg
erscheint in der Meldungsleiste von apaleo, z. B. „Die Einzelmeldung wurde ausgelöst.“; ein Fehler bleibt in der
Registerkarte stehen.

![Die Spalte „Prüfung“ der Reservierung von Sophie Martin: Status „Daten unvollständig“, „Pflichtangaben 10/11“, „Offene Punkte“ 2 mit „Hauptgast – Geburtsdatum fehlt“ und „Meldung – Meldeblatt-Nummer ist nicht gesetzt“; „Meldung senden“ ist grau.](bilder/apaleo-review-incomplete.png)

„Meldeblatt-Nummer ist nicht gesetzt“ steht bei jeder Reservierung, die noch nicht gemeldet ist; die Nummer vergibt
LeoFlex beim Senden.

### Aktionen in der Spalte „Prüfung“

| Schaltfläche | Wann sichtbar | Was geschieht |
| --- | --- | --- |
| „Meldung senden“ | die Meldung kann gesendet werden | Speichert die Angaben und sendet die Meldung. |
| „Registrieren“ | „Voranmeldung gesendet“ | Macht aus der Voranmeldung die Meldung. |
| „Voranmeldung“ | feratel, „Bereit“, noch keine Voranmeldung | Meldet die Reservierung vor der Anreise voran. |
| „Meldung aktualisieren“ | die Meldung ist gesendet, aber nicht abgeschlossen | Sendet die aktuellen Angaben unter derselben Nummer. |
| „Zu Reisegruppe hinzufügen“ | die Reservierung gehört zu keiner Reisegruppe | Ordnet sie einer Reisegruppe zu, siehe [Gästemeldungen](status.md). |
| „Reisegruppe bearbeiten“ | die Reservierung gehört zu einer LeoFlex-Gruppe | Öffnet die Reisegruppe mit ihren Reservierungen. |
| „Formular öffnen“ bzw. „Formular der Reisegruppe öffnen“ | feratel mit „Signaturformular aktivieren“, Meldung gesendet | Öffnet das Unterschriftenformular von feratel. |
| „Meldeschein drucken“ | Feratel, je nach [Meldestatus](status.md#feratel-drucken) | Öffnet den Meldeschein zum Drucken. |
| „Gästekarte drucken“ | Feratel, „Datenfreigabe für Gästekarten“ ist ein, je nach [Meldestatus](status.md#feratel-drucken) | Öffnet die Gästekarte zum Drucken. |
| „PDF Meldeschein“ bzw. „PDF Meldeschein der Reisegruppe“ | myWinTOP, wenn ein Meldeschein vorliegt | Lädt den Meldeschein als PDF. |
| „Meldung stornieren“ | die Meldung ist gesendet, aber nicht abgeschlossen | Fragt mit „Möchten Sie diese Gästemeldung wirklich stornieren?“ nach; „Jetzt stornieren“ storniert die Meldung. |

### Meldeschein oder Gästekarte in apaleo drucken

1. Öffnen Sie in apaleo die Reservierung und dort die Registerkarte „Gästemeldung“.
2. Wählen Sie rechts unter „Prüfung“ „Meldeschein drucken“ (1) oder „Gästekarte drucken“ (2).
3. Drucken Sie das Dokument in der PDF-Ansicht des Browsers oder in der Druckansicht des Feratel-WebClients.
   Melden Sie sich im WebClient an, wenn er Sie dazu auffordert.

![Rechte Spalte „Prüfung“ einer übermittelten Feratel-Meldung in apaleo. Rahmen 1 markiert „Meldeschein drucken“, Rahmen 2 „Gästekarte drucken“.](bilder/apaleo-guest-card.png)

Bei einer in LeoFlex geführten Reisegruppe mit eigener Feratel-Meldung öffnen die Schaltflächen das Dokument der
Gruppe. Die [Druckvoraussetzungen und Hinweise zu neuen Tabs](status.md#feratel-drucken) gelten auch für den
apaleo-Reiter.

### Besondere Fälle

| Hinweis in der Registerkarte | Bedeutung |
| --- | --- |
| „Diese Reservierung ist Teil einer Reisegruppe. Sie können hier nur Daten ändern, aber keine Meldungen durchführen.“ | Die Gruppe wird gemeinsam gemeldet, unter „Gästemeldungen“ › „Reisegruppen“. Hier gibt es nur „Speichern“. |
| „Diese Reservierung wurde ausgecheckt und ist Teil einer Reisegruppe. Sie können keine Daten mehr bearbeiten.“ | Nach dem Check-out ist nichts mehr zu ändern. |
| „Nach einer erfolgreichen Meldung sind keine Änderungen mehr möglich.“ | Die Meldung ist mit „Meldung erfolgreich“ abgeschlossen. |

Gehören mehrere Reservierungen zu einer Buchung, listet „Verknüpfte Reservierungen“ die anderen; „In apaleo öffnen“
wechselt zu ihnen.

In einem schmalen apaleo-Fenster steht die Prüfung oben als Leiste mit Status und „Pflichtangaben“; die Schaltfläche
„Prüfung“ bzw. „… offen“ öffnet sie.

## Das Menü „Gästemeldung“ und die Widgets

Der Eintrag im Menü der Unterkunft zeigt die Seite [Gästemeldungen](status.md) innerhalb von apaleo, mit denselben
Registerkarten, Filtern und Aktionen. Zusätzlich bietet das Aktionsmenü „Zur Reservierung“: es öffnet die Reservierung
in apaleo. Die Widgets zeigen im Dashboard der Unterkunft die Kennzahlen bzw. die Statistik der Gästemeldung.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die übergebene apaleo-Sitzung passt nicht zu Ihrer aktuellen Anmeldung in LeoFlex.“ | In apaleo ist ein anderer Benutzer oder Account angemeldet als in der Sitzung von LeoFlex. | Die Registerkarte in apaleo neu laden. |
| „Das übergebene Hotel ist in LeoFlex nicht verfügbar oder Sie haben keinen Zugriff darauf.“ | Das Hotel ist in LeoFlex nicht angelegt oder für den Benutzer nicht freigegeben. | Unter „Hotels“ prüfen, siehe [Hotels](../account/hotels.md). |
| „Die eingebettete Reservierung konnte nicht aufgelöst werden.“ | LeoFlex findet die Reservierung nicht. | Die Reservierung in apaleo neu öffnen. |
| „Die Einbindung in apaleo konnte nicht aktiviert werden.“ | apaleo hat die Stelle nicht angelegt. | Erneut aktivieren; bleibt es, unter „Account“ › [„apaleo Berechtigungen“](../account/apaleo-permissions.md) prüfen, ob die App des Tarifs verbunden ist. |

## Was diese Funktion nicht tut

- Sie ändert nicht die Rollen in apaleo; sie legt nur fest, welche Rollen die Stellen sehen.
- Die Registerkarte meldet keine Reisegruppe; das geschieht unter „Gästemeldungen“ › „Reisegruppen“.
- Sie ersetzt nicht den Check-in in apaleo; gemeldet wird automatisch beim Check-in oder mit den Schaltflächen.

## Verwandte Seiten

- [Gästemeldungen](status.md) – alle Meldungen eines Zeitraums
- [Einrichten](setup.md) – Pflichtfelder der Feldmatrix
- [Protokoll](logs.md) – jede Übermittlung
