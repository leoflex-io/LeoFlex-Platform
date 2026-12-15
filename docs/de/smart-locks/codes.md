---
titel: Codes der Smart Locks
kurzfassung: Wie Reservierungs-, Notfall- und Housekeeping-Codes entstehen, wie lange sie gelten, wie sie zum Gast kommen und was die Zugangsverwaltung mit ihnen tun kann.
description: "Codes der Smart Locks: wie Reservierungs-, Notfall- und Housekeeping-Codes entstehen, wie lange sie gelten, wie sie zum Gast kommen; Zugangsverwaltung."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Codes der Smart Locks

LeoFlex kennt drei Arten von PIN-Codes. Den Reservierungscode erstellt und löscht LeoFlex selbst, ausgelöst durch die
Reservierung in apaleo. Notfall- und Housekeeping-Codes hält LeoFlex bereit, wenn sie in der Konfiguration
eingeschaltet sind ([Einrichten](setup.md#konfiguration)). Die Seite „Smart Locks“ › „Zugangsverwaltung“ zeigt die
Codes und erlaubt Eingriffe.

## Die drei Codearten

| Code | Für wen | Wie viele | Gültig | Wo zu sehen |
| --- | --- | --- | --- | --- |
| Reservierungscode | den Gast einer Reservierung | einer je Reservierung, derselbe PIN am Zimmer und an den Allgemeinbereichen | vom Anreisetag zur Freigabezeit bis zum Abreisetag zur Deaktivierungszeit | „Zugangsverwaltung“ › „Reservierungscodes“; Registerkarte an der Reservierung in apaleo |
| Notfallcode | wenn der Reservierungscode nicht öffnet oder fehlt | drei je Schloss, je Schloss verschieden | bis zur nächsten Rotierung; ohne Rotierung ohne Ende | „Zugangsverwaltung“ › „Notfallcode“, nur auf Anforderung |
| Housekeeping-Code | Reinigung und Haustechnik | einer für alle Schlösser des Hotels | ohne Ende oder bis zur nächsten Rotierung | Schaltfläche „Housekeeping-Code“ |

## Wie ein Reservierungscode entsteht

LeoFlex plant den Code, sobald eine Reservierung in apaleo ein Zimmer hat und diesem Zimmer ein eingeschaltetes Schloss
zugeordnet ist ([Zuordnung](mapping.md)). Eine Reservierung, der nur eine Kategorie zugewiesen ist, bekommt noch
keinen Code.

| Ereignis in apaleo | Was LeoFlex tut |
| --- | --- |
| Zimmer zugewiesen | Plant den Code für den Anreisetag zur „Freigabezeit am Anreisetag“, minus „Code-Vorlaufzeit (Tage)“. Liegt der Termin schon zurück, schreibt LeoFlex den Code sofort. |
| Termin erreicht | Schreibt den Code auf das Zimmerschloss und dieselben Ziffern auf jedes Schloss eines Allgemeinbereichs, dort mit dessen Start- und Endzeit. |
| Anreise oder Abreise verschoben | Passt die Gültigkeit an; der PIN bleibt gleich. |
| Zimmer gewechselt | Schreibt denselben PIN auf das Schloss des neuen Zimmers und löscht ihn am alten. |
| Storniert, No-Show | Löscht den Code von allen Schlössern. Ein noch geplanter Code wird nicht geschrieben. |
| Check-out | Löscht den Code zur „Deaktivierungszeit am Abreisetag“. |

Bevor LeoFlex einen geplanten Code schreibt, fragt es apaleo, ob der Aufenthalt noch stattfindet. Ein Code, der nicht
geschrieben werden konnte, wird bis zum Beginn seiner Gültigkeit stündlich erneut versucht; zwei Stunden vor Beginn
meldet LeoFlex dem Team, wenn er immer noch fehlt. LeoFlex löscht so lange, bis der Hersteller die Löschung bestätigt.

### Wie ein PIN aussieht

| Regel | Grund |
| --- | --- |
| nur die Ziffern 1 bis 9 | Das Nuki Keypad hat keine 0. |
| beginnt nicht mit 12 | Nuki lehnt solche Codes ab. |
| mindestens drei verschiedene Ziffern, keine durchgehend auf- oder absteigende Folge | Tedee lehnt sie ab; 111111 oder 234567 sind außerdem leicht zu erraten. |
| 6 Ziffern bei NUKI, 5 bis 8 bei Tedee, bei Seam nach Gerät | Vorgaben der Hersteller |
| kein zweiter gleicher PIN im Hotel zur selben Zeit | Ein Gast soll mit seinem Code keine fremde Tür öffnen. |

Der Name eines Codes beginnt mit `LF_`, beim Reservierungscode gefolgt von der Reservierungsnummer
(`LF_MUSTER01_1`). Daran erkennt LeoFlex seine Codes in der App des Herstellers.

## Wie der Code zum Gast kommt

LeoFlex schickt den Code nicht von sich aus an den Gast. Zwei Wege:

- Das Hotel kopiert den Code aus der „Zugangsverwaltung“ oder aus der Registerkarte an der Reservierung in apaleo und
  schickt ihn über seine eigenen Kanäle.
- Der KI-Concierge des Moduls Messaging gibt den Code heraus, wenn das Hotel „Türcode senden erlauben“ eingeschaltet hat:
  nur an den Gast der Reservierung und erst ab dem Anreisetag ([KI-Concierge](../messaging/ai-concierge.md)).

## Zugangsverwaltung

„Smart Locks“ › „Zugangsverwaltung“ öffnen. Die Registerkarte „Reservierungscodes“ ist voreingestellt.

![Die Seite „Zugangsverwaltung“ mit fünf Reservierungscodes. Rahmen 1 markiert die Registerkarten „Reservierungscodes“ und „Notfallcode“, Rahmen 2 die Schaltfläche „Housekeeping-Code“, Rahmen 3 das Suchfeld „Reservierungscodes suchen“, Rahmen 4 den Code 384915 der Reservierung MUSTER01-1, Rahmen 5 das Menü dieser Zeile. Die Zeile MUSTER02-1 ist ausgegraut, mit Ladekreis.](bilder/codes-reservation.png)

| Nr. | Element | Wofür |
| --- | --- | --- |
| 1 | Registerkarten | „Reservierungscodes“ und „Notfallcode“ |
| 2 | Housekeeping-Code | zeigt den gemeinsamen Housekeeping-Code, siehe [unten](#housekeeping-code) |
| 3 | Suchfeld | sucht in Code, Zimmer, Codename und Reservierungsnummer |
| 4 | Code | der PIN; beim Darüberfahren erscheint daneben ein Symbol zum Kopieren |
| 5 | Menü | die Eingriffe an diesem Code |

Die Tabelle zeigt die Codes der Zimmerschlösser; die Kopien an den Allgemeinbereichen stehen nicht einzeln darin.
Spalten: „Reservierung“, „Zimmer“, „SmartLock“, „Code“, „Gültig ab“, „Gültig bis“. „SmartLock“ und „Gültig ab“ klappt
bei üblicher Fensterbreite der Pfeil links in der Zeile auf.

Eine ausgegraute Zeile hat einen Auftrag unterwegs: Der Code wird geändert oder gelöscht, am Abreisetag etwa ab dem
Check-out bis zur Deaktivierungszeit. Statt der drei Punkte des Menüs dreht sich so lange ein Ladekreis.

### Menü eines Reservierungscodes

![Das geöffnete Menü des Codes von MUSTER01-1 mit den Einträgen „Code ändern“, „Zutritt bearbeiten“, „Abhängigkeiten anzeigen“, „Löschschutz aktivieren“ und „Code löschen“.](bilder/codes-room-menu.png)

| Eintrag | Wirkung |
| --- | --- |
| Code ändern | Erzeugt einen neuen PIN für die Reservierung und schreibt ihn auf Zimmer und Allgemeinbereiche. Der bisherige PIN öffnet danach nicht mehr; die Gültigkeit bleibt. Meldung: „Der Reservierungscode wurde zur Neuerstellung eingeplant.“ Tipp: wenn der Gast den Code an Fremde weitergegeben hat. |
| Zutritt bearbeiten | Ändert Gültigkeit, Wochentage und tägliche Uhrzeiten, siehe unten. |
| Abhängigkeiten anzeigen | Legt fest, welche Allgemeinbereiche diesen Code bekommen, siehe unten. |
| Löschschutz aktivieren / Löschschutz deaktivieren | Schützt den Code vor dem Löschen, siehe unten. |
| Code löschen | Plant das Löschen des Codes von allen Schlössern. Nach „Code löschen“ im Dialog lässt sich das nicht rückgängig machen; einen neuen Code erstellt die Registerkarte an der Reservierung in apaleo. Gesperrt bei aktivem Löschschutz. |

### Zutritt bearbeiten

![Der Dialog „Zutritt bearbeiten“ mit dem Schalter „Immer gültig“, den Feldern „Gültig ab Datum“, „Gültig ab Uhrzeit“, „Gültig bis Datum“, „Gültig bis Uhrzeit“, den Zutrittstagen Montag bis Sonntag, den Feldern „Täglicher Zutritt ab“ und „Täglicher Zutritt bis“ und der Schaltfläche „Speichern“.](bilder/codes-edit-access.png)

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| Immer gültig | – | an, aus | an, wenn der Code kein Ende und keine Einschränkung hat | An: der Code öffnet ab dem Beginn ohne Ende; Enddatum, Zutrittstage und tägliche Zeiten entfallen. LeoFlex löscht ihn dann erst, wenn apaleo den Check-out oder eine Stornierung meldet. Tipp: nur für Langzeitgäste. |
| Gültig ab Datum, Gültig ab Uhrzeit | ja | ab heute | Beginn des Codes | Ab wann der Code öffnet. Das Symbol mit dem Punkt setzt das heutige Datum bzw. die aktuelle Uhrzeit. |
| Gültig bis Datum, Gültig bis Uhrzeit | ja, außer bei „Immer gültig“ | ab dem Tag nach dem Beginn | Ende des Codes | Bis wann der Code öffnet. Tipp: Late Check-out hier eintragen. |
| Zutrittstage | ja, mindestens ein Tag | Montag bis Sonntag | alle | An welchen Wochentagen der Code öffnet. |
| Täglicher Zutritt ab, Täglicher Zutritt bis | nein | Uhrzeit | leer | Der tägliche Zeitraum, in dem der Code öffnet. Leer: rund um die Uhr. Tipp: für Tagesgäste oder Handwerker. |

„Zutrittstage“ und „Täglicher Zutritt“ fehlen bei Schlössern über Seam: Seam-Codes kennen nur Beginn und Ende.
„Speichern“ plant die Änderung; Meldung: „Der Reservierungscode-Zutritt wurde zur Aktualisierung eingeplant.“ Die
Änderung gilt auch für die Allgemeinbereiche dieses Codes.

### Abhängigkeiten anzeigen

Ohne eigene Auswahl bekommt jeder Code alle eingeschalteten Allgemeinbereiche. Der Dialog „Abhängige SmartLocks“
schränkt das für das Zimmer dieses Codes ein.

![Der Dialog „Abhängige SmartLocks“ für LF_MUSTER01_1: links „Verfügbare SmartLocks“ leer, rechts „Zugewiesene SmartLocks“ mit „Haupteingang“ (NUKI: Haupthaus) und „Skiraum“ (Tedee: Anbau), je mit Minuszeichen, darunter „Speichern“.](bilder/codes-dependencies.png)

1. Mit dem Minuszeichen einen Allgemeinbereich aus „Zugewiesene SmartLocks“ entfernen, mit dem Pluszeichen aus
   „Verfügbare SmartLocks“ hinzufügen.
2. „Speichern“ anklicken.

Ein entfernter Allgemeinbereich verliert den Code. Die Auswahl gehört zum Zimmerschloss: Sie gilt auch für die
folgenden Gäste dieses Zimmers. Tipp: Ein Zimmer im Anbau braucht den Haupteingang des Haupthauses vielleicht nicht.

### Löschschutz

Ein Code mit Löschschutz bleibt auf dem Schloss, bis der Schutz aufgehoben ist – auch nach der Abreise und auch,
wenn apaleo eine Stornierung meldet.

- Aktivieren: im Menü „Löschschutz aktivieren“, dann „Ja, Löschschutz aktivieren“.
- Deaktivieren: im Menü „Löschschutz deaktivieren“, dann „Ja, Löschschutz deaktivieren“; im Dialog „Löschschutz
  deaktivieren bestätigen“ einen Einmalcode anfordern und eingeben, der per E-Mail kommt.

Tipp: nur für Ausnahmen, etwa einen Gast, dessen Verlängerung in apaleo noch nicht gebucht ist. Danach den Schutz
wieder aufheben, sonst öffnet der Code weiter.

## Notfallcodes

Die Registerkarte „Notfallcode“ listet jedes Schloss mit bereitstehenden Notfallcodes: „SmartLock“ mit dem Namen der
Verbindung, „Zimmer“, „Gültig ab“, „Gültig bis“. Allgemeinbereiche haben kein Zimmer („Nicht gesetzt“).

![Die Registerkarte „Notfallcode“ mit Zimmer 101 bis 109 und dem Haupteingang, je mit „Gültig ab“ 20.11.2026 und „Gültig bis“ 20.12.2026. Rahmen 1 markiert das Menü der ersten Zeile.](bilder/codes-emergency.png)

### Einen Notfallcode anzeigen

1. In der Zeile des Schlosses das Menü anklicken (Rahmen 1) und „Notfall-Code anzeigen“ wählen.
2. Die Frage „Möchten Sie jetzt einen Notfall-Code für Zimmer 101 anfordern? …“ mit „Notfall-Code anzeigen“
   bestätigen.
3. Der Dialog „Notfall-Code bereit“ zeigt einen der drei Codes und „Gültig bis“. Beim Darüberfahren erscheint ein
   Symbol zum Kopieren.

![Der Dialog „Notfall-Code bereit“ mit dem Code 915372 und „Gültig bis 20.12.2026, 10:00 Uhr“.](bilder/codes-emergency-reveal.png)

LeoFlex wählt den Code zufällig unter den dreien und schreibt jede Anzeige mit dem Namen des Benutzers ins
[Protokoll](logs.md) („Notfall-Code angezeigt“). Nach dem Schließen ist der Code nicht mehr zu sehen; eine neue
Anforderung zeigt wieder einen der drei Codes. Ein
Notfallcode öffnet unabhängig von einer Reservierung, bis er rotiert wird. Tipp: nur herausgeben, wenn der
Reservierungscode nicht öffnet, und danach den Reservierungscode prüfen.

## Housekeeping-Code

„Housekeeping-Code“ rechts oben zeigt den gemeinsamen Code aller zugeordneten Schlösser mit „Gültig bis“ („Läuft nie ab“
oder Datum). Der Code lässt sich auch bei gesperrten Einstellungen anzeigen.

![Der Dialog „Housekeeping-Code“ mit dem Code 736152 und „Gültig bis: Läuft nie ab“.](bilder/codes-housekeeping.png)

Sind Housekeeping-Codes ausgeschaltet, erscheint „Housekeeping-Zugang ist deaktiviert“ mit der Schaltfläche „Zu den
Einstellungen“, die zur Registerkarte „Konfiguration“ führt.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Kein aktives Smart-Locks-Modul“ | Smart Locks ist für dieses Hotel nicht gebucht. | Modul buchen ([Module](../account/modules.md)). |
| „Aktuell sind keine Reservierungscodes vorhanden.“ | Keine Reservierung mit Zimmer und zugeordnetem Schloss hat gerade einen Code. | Zuordnung prüfen ([Zuordnung](mapping.md)); geplante Codes zeigt die [Aufgabenqueue](status.md). |
| „Aktuell sind keine Notfall-Codes vorhanden. …“ | Notfallcodes sind ausgeschaltet oder noch nicht geschrieben. | In der Konfiguration einschalten. |
| „Ein Notfall-Code konnte nicht angezeigt werden.“ | Für das Schloss steht kein Notfallcode bereit, oder Notfallcodes wurden inzwischen ausgeschaltet. | Aufgabenqueue prüfen. |
| „Code in Nuki nicht gefunden“ | Beim Ändern fand LeoFlex den Code auf dem Nuki-Schloss nicht mehr, etwa weil ihn jemand in der Nuki App gelöscht hat. | „Ja“ löscht den Eintrag in LeoFlex; danach in apaleo einen neuen Code erstellen. „Nein“ lässt ihn stehen. |
| „Der Reservierungscode-Zutritt konnte nicht aktualisiert werden.“ | Pflichtfeld leer oder das Schloss (Seam) lehnt Wochentage und Tageszeiten ab. | Felder prüfen. |
| Zeile bleibt ausgegraut | Der Auftrag scheitert am Schloss. | In der [Aufgabenqueue](status.md) den Auftrag prüfen. |

## Was diese Funktion nicht tut

- Sie legt keinen Reservierungscode ohne Reservierung an. Einen Code für eine Reservierung erstellt die Registerkarte
  in apaleo ([In apaleo](apaleo.md)).
- Sie zeigt keine Codes, die das Hotel in der App des Herstellers selbst angelegt hat.
- Sie sendet keinen Code an den Gast.

## Verwandte Seiten

- [Einrichten](setup.md#konfiguration) – Vorlaufzeit, Uhrzeiten, Notfall- und Housekeeping-Codes
- [In apaleo](apaleo.md) – der Code an der Reservierung
- [Status](status.md) – die Aufträge hinter jedem Code
