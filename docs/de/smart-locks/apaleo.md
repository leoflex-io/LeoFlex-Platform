---
titel: Smart Locks in apaleo
kurzfassung: Die drei Ansichten von Smart Locks in apaleo freischalten – Registerkarte an der Reservierung, Menü des Hotels, Dashboard-Kachel – und mit dem Code direkt an der Reservierung arbeiten.
description: "Smart Locks in apaleo: Registerkarte an der Reservierung, Menü des Hotels und Dashboard-Kachel freischalten, Zugriff nach Rollen, mit dem Code arbeiten."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-14
---

# Smart Locks in apaleo

Die Rezeption arbeitet meist in apaleo. LeoFlex blendet Smart Locks dort an drei Stellen ein: als Registerkarte an
jeder Reservierung, als Menüpunkt des Hotels und als Kachel im Dashboard des Hotels. Welche davon erscheinen und für
welche apaleo-Rollen, legt die Registerkarte „apaleo-Einbindung“ der Einstellungen fest.

## Voraussetzungen

- Smart Locks ist für das Hotel gebucht und eingerichtet ([Einrichten](setup.md)).
- Der Benutzer ist in apaleo Account-Administrator.
- Für die Registerkarte an der Reservierung: die Schlösser sind zugeordnet ([Zuordnung](mapping.md)).

## Ansichten freischalten

1. „Einstellungen“ › „Smart Locks“ öffnen und die Registerkarte „apaleo-Einbindung“ wählen.
2. Auf der Karte der Ansicht das Menü mit den drei Punkten öffnen und „Aktivieren“ wählen.
3. Im Dialog die Rollen wählen, siehe unten, und „Zugriff speichern“ anklicken.

![Die Registerkarte „apaleo-Einbindung“ mit drei Karten: Rahmen 1 „Smart-Lock-Status“ mit Status „Inaktiv“, Rahmen 2 „Smart Locks“ mit Status „Aktiv“ und „Zugriff: Alle Rollen“, Rahmen 3 „Reservierungszugang“ mit Status „Aktiv“ und „Zugriff: Property Admin, Front Desk, Front Desk Senior“.](bilder/apaleo-settings.png)

| Nr. | Karte | Erscheint in apaleo als |
| --- | --- | --- |
| 1 | Smart-Lock-Status | Kachel im Dashboard des Hotels, siehe [Dashboard-Kachel](#dashboard-kachel) |
| 2 | Smart Locks | Menüpunkt des Hotels mit der Zugangsverwaltung, siehe [Menü des Hotels](#menu-des-hotels) |
| 3 | Reservierungszugang | Registerkarte an jeder Reservierung, siehe [Registerkarte an der Reservierung](#registerkarte-an-der-reservierung) |

Das Menü einer aktiven Karte bietet „Zugriff bearbeiten“ (derselbe Dialog) und „Deaktivieren“ (die Ansicht
verschwindet aus apaleo).

### Rollen wählen

![Der Dialog „Zugriff in apaleo: Reservierungszugang“ mit dem Hinweis zu den Rollen und je einer Zeile mit Schalter für Account Admin, Property Admin, Accountant, Revenue Manager, Reservation Manager, Front Desk, Front Desk Senior, Housekeeping und weitere; eingeschaltet sind Property Admin, Front Desk und Front Desk Senior. Unten „Abbrechen“ und „Zugriff speichern“.](bilder/apaleo-roles.png)

- Der Schalter in der Kopfzeile neben „Rolle“ steht für „Für alle Rollen sichtbar“. Eingeschaltet sieht jede Rolle mit
  Zugriff auf das Hotel die Ansicht.
- Ausgeschaltet: die Rollen einzeln einschalten. Unter jedem Rollennamen steht, wofür die Rolle in apaleo gedacht ist.

Tipp: Den Reservierungszugang für Rezeption und Leitung freigeben (Front Desk, Front Desk Senior, Property Admin), nicht
für Housekeeping – die Registerkarte zeigt den PIN des Gastes.

## Registerkarte an der Reservierung

Die Registerkarte „Reservierungszugang“ zeigt den Code der geöffneten Reservierung und erlaubt dieselben Eingriffe wie
die [Zugangsverwaltung](codes.md). Sie aktualisiert sich alle 15 Sekunden.

![Die Registerkarte an der Reservierung MUSTER01-1. Rahmen 1 markiert den Zugangscode 384915 mit „Gültig 25.11.26, 15:00 – 28.11.26, 11:00“, daneben Zimmer-SmartLock, Anbieter, „Zuletzt programmiert“ und Akku 86 %; Rahmen 2 die Schaltfläche „Neuen Code erstellen“ neben dem Status „Aktiv“, Rahmen 3 das Menü, Rahmen 4 den Bereich der Gültigkeit mit „Immer gültig“, Datum, Uhrzeit, Zutrittstagen und täglichen Zeiten, Rahmen 5 „Verfügbare SmartLocks“ und „Zugewiesene SmartLocks“ mit Haupteingang und Skiraum. Darunter „Aktionsjobs“.](bilder/apaleo-reservation-tab.png)

| Nr. | Bereich | Inhalt |
| --- | --- | --- |
| 1 | Zugangscode | Der PIN und sein Gültigkeitszeitraum. Daneben: das Zimmerschloss („Zimmer-SmartLock“), der „Anbieter“, wann der Code „Zuletzt programmiert“ wurde, und der „Akku“ des Zimmerschlosses (Stand beim Darüberfahren; „Akku schwach“ ab der ersten Warnschwelle). |
| 2 | Neuen Code erstellen | Erzeugt einen neuen PIN für Zimmer und Allgemeinbereiche; der alte öffnet danach nicht mehr. Links daneben der Status des Codes. |
| 3 | Menü | „Löschschutz aktivieren“ bzw. „Löschschutz deaktivieren“ ([Löschschutz](codes.md#loschschutz)). „Zugangscode kopieren“. „Code löschen“. |
| 4 | Gültigkeit | Dieselben Felder wie „Zutritt bearbeiten“ ([Codes](codes.md#zutritt-bearbeiten)); die Wochentage als Chips „Mo“ bis „So“. „Speichern“ wird aktiv, sobald etwas geändert ist. |
| 5 | Zusätzliche SmartLocks | Welche Allgemeinbereiche denselben Code bekommen ([Abhängigkeiten anzeigen](codes.md#abhangigkeiten-anzeigen)). Das farbige Akkusymbol je Schloss nennt beim Darüberfahren Ladung und Stand. |

| Status des Codes | Bedeutung |
| --- | --- |
| Aktiv | Der Code öffnet jetzt. |
| Gültig ab … | Der Code ist auf dem Schloss und öffnet ab dem genannten Tag. |
| Wird programmiert | Eine Änderung ist unterwegs zum Schloss. |
| Abgelaufen | Die Gültigkeit ist vorbei. |

Unter dem Code stehen „Aktionsjobs“ (aufgeklappt) und „Aktivitätsprotokoll“ (zugeklappt): die Aufträge und Vorgänge
nur dieser Reservierung, wie in der [Aufgabenqueue](status.md) und im [Protokoll](logs.md).

Solange eine Änderung zum Schloss unterwegs ist, liegt „Änderung wird übertragen“ über der Registerkarte. Sie lässt
sich dann nicht bedienen; so kommt keine zweite Änderung dazwischen.

### Ohne Code am Zimmerschloss

Hat die Reservierung noch keinen Code, zeigt die Registerkarte, warum:

| Anzeige | Bedeutung | Was tun |
| --- | --- | --- |
| Code in Planung – wird am … erstellt | Der Code ist geplant und kommt zum genannten Zeitpunkt auf das Schloss. | Nichts. „Jetzt erstellen“ schreibt ihn sofort; vorher fragt „Code jetzt erstellen?“ mit Anreise und regulärem Zeitpunkt nach. |
| Der Code wird gerade erstellt … | LeoFlex schreibt den Code. | Warten; die Ansicht aktualisiert sich selbst. |
| Der Code konnte nicht erstellt werden | Alle Versuche sind gescheitert, oder der nächste Versuch steht an. Darunter Grund, Zeitpunkt und gegebenenfalls „Nächster automatischer Versuch um …“. | Grund beheben (Tabelle unten), dann „Erneut versuchen“. |
| Kein aktiver Zugangscode | Kein Code und kein Auftrag. | „Code erstellen“. |
| Kein SmartLock zugeordnet | Dem Zimmer der Reservierung ist kein Schloss zugeordnet. | Zuordnen ([Zuordnung](mapping.md)), wenn das Zimmer ein Schloss hat. |
| Kein Zimmer zugewiesen | apaleo hat der Reservierung noch kein Zimmer zugewiesen. | Zimmer in apaleo zuweisen. |
| Zimmer nicht ermittelbar | LeoFlex hat von apaleo gerade keine Antwort erhalten. | Später erneut öffnen. |
| Kein Zugangscode mehr möglich | Die Reservierung ist storniert, ein No-Show oder der Aufenthalt ist beendet. | – |

![Die Registerkarte einer Reservierung mit geplantem Code: „Code in Planung – wird am 01.12.26, 15:00 erstellt“, der Hinweis, dass der Code automatisch erstellt wird, und die Schaltfläche „Jetzt erstellen“.](bilder/apaleo-reservation-planned.png)

![Die Registerkarte einer Reservierung, deren Code scheiterte: „Der Code konnte nicht erstellt werden“, der Grund „Das Schloss Zimmer 109 war nicht erreichbar oder hat den Code nicht angenommen.“, der Zeitpunkt und die Schaltfläche „Erneut versuchen“.](bilder/apaleo-reservation-failed.png)

| Grund | Was tun |
| --- | --- |
| „Das Schloss … hat den Code abgelehnt.“ | Prüfen, ob am Schloss noch ein Platz für einen Code frei ist; alte Codes in der App des Herstellers löschen. |
| „Die Verbindung zum Anbieter von … muss neu hergestellt werden.“ | In den Einstellungen die Verbindung neu verbinden ([Einrichten](setup.md#verbindungen-verwalten)). |
| „Die Verbindung zum Anbieter von … fehlt oder ist ausgeschaltet.“ | Die Verbindung in den Einstellungen prüfen. |
| „Der Code für … konnte nicht vorbereitet werden.“ | „Erneut versuchen“; bleibt es, Support anfragen. |
| „Das Schloss … war nicht erreichbar oder hat den Code nicht angenommen.“ | Schloss, Bridge und WLAN in der App des Herstellers prüfen, dann „Erneut versuchen“. |

## Menü des Hotels

Der Menüpunkt „Smart Locks“ des Hotels in apaleo öffnet die Zugangsverwaltung mit den Registerkarten „Reservierungscodes“ und
„Notfallcode“ und der Schaltfläche „Housekeeping-Code“. Bedienung wie im Dashboard: [Codes](codes.md).

![Die Zugangsverwaltung im Menü „Smart Locks“ in apaleo mit den Registerkarten „Reservierungscodes“ und „Notfallcode“, den Schaltflächen „Aktualisieren“ und „Housekeeping-Code“ und der Tabelle der Reservierungscodes.](bilder/apaleo-property-menu.png)

## Dashboard-Kachel

Die Kachel „Smart-Lock-Status“ im Dashboard des Hotels in apaleo zählt die erfolgreichen und fehlgeschlagenen
PIN-Erstellungen und -Löschungen der letzten sieben Tage als Ring. Ein Klick auf einen Eintrag der Legende blendet ihn
aus.

![Die Kachel „Smart-Lock-Status“ mit einem Ring „4 Gesamt“ und der Legende „PIN erstellt 3“ und „PIN gelöscht 1“, darunter „Letzte 7 Tage“.](bilder/apaleo-dashboard-tile.png)

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die übergebene apaleo-Sitzung passt nicht zum angemeldeten LeoFlex-Konto.“ | In diesem Browser ist ein anderer apaleo-Benutzer oder Account bei LeoFlex angemeldet. | Die Seite in apaleo neu laden; hilft das nicht, bei LeoFlex abmelden und die Registerkarte erneut öffnen. |
| „Die referenzierte Unterkunft konnte nicht aufgelöst werden.“ | Das Hotel ist in LeoFlex nicht freigegeben oder hat Smart Locks nicht gebucht. | [Hotels](../account/hotels.md) und [Module](../account/modules.md) prüfen. |
| „Von apaleo wurde keine Reservierung übergeben.“ | Die Registerkarte wurde ohne Reservierung geöffnet. | Aus einer Reservierung heraus öffnen. |
| „Der Zielkontext für diese Reservierung konnte noch nicht eindeutig auf ein Zimmer-SmartLock aufgelöst werden.“ | LeoFlex kennt das Zimmerschloss der Reservierung nicht sicher, etwa nach einem Zimmerwechsel. | Zimmer in apaleo und [Zuordnung](mapping.md) prüfen. |
| „Die Integration konnte nicht aktiviert werden.“ | apaleo hat die Anmeldung abgelehnt. | Später erneut versuchen; bleibt es, unter „Account“ › [„apaleo Berechtigungen“](../account/apaleo-permissions.md) prüfen, ob die App des Tarifs verbunden ist. |

## Was diese Funktion nicht tut

- Sie öffnet keine Tür aus apaleo heraus.
- Sie schickt den Code nicht an den Gast; „Zugangscode kopieren“ legt ihn in die Zwischenablage.
- Sie zeigt keine Notfallcodes an der Reservierung; die stehen im Menü „Smart Locks“.

## Verwandte Seiten

- [Codes](codes.md) – dieselben Eingriffe im Dashboard
- [apaleo-Berechtigungen](../account/apaleo-permissions.md) – die Freigaben von LeoFlex in apaleo
