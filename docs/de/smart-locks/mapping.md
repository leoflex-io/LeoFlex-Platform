---
titel: Schlösser Zimmern zuordnen
kurzfassung: Jedes Schloss auf der Registerkarte „Mapping“ einem apaleo-Zimmer oder einem Allgemeinbereich zuordnen, einschalten und verstehen, warum ein Schloss sich nicht zuordnen lässt.
description: "Schlösser Zimmern zuordnen: jedes Schloss einem apaleo-Zimmer oder Allgemeinbereich zuweisen, einschalten, Akkustand lesen, Schlösser ohne PIN-Funktion."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Schlösser Zimmern zuordnen

Die Zuordnung sagt LeoFlex, welches Schloss zu welchem apaleo-Zimmer gehört. Nur zugeordnete und eingeschaltete
Schlösser bekommen Codes. Ein Schloss an einer gemeinsamen Tür (Haupteingang, Skiraum, Garage) wird als
Allgemeinbereich zugeordnet und erhält dann den Code jedes Gastes.

## Voraussetzungen

- Mindestens eine Verbindung zu einem Hersteller besteht ([Einrichten](setup.md)).
- Die Einstellungen sind entsperrt ([Einstellungen sperren und entsperren](setup.md#einstellungen-sperren-und-entsperren)).
- Die Zimmer sind in apaleo angelegt. LeoFlex liest sie von dort.

## Schritte

1. „Einstellungen“ › „Smart Locks“ öffnen. Die Registerkarte „Mapping“ ist voreingestellt.
2. In der Zeile eines Schlosses unter „Zuordnungsmodus“ „Zimmer“ oder „Allgemeinbereich mit Vererbung“ wählen.
3. Bei „Zimmer“: unter „Zimmer (apaleo)“ das Zimmer wählen.
4. Bei „Allgemeinbereich mit Vererbung“: „Startzeit“ und „Endzeit“ prüfen.
5. Den Schalter „Aktiv“ einschalten.

LeoFlex speichert jede Änderung eine halbe Sekunde nach der Eingabe; eine Schaltfläche zum Speichern gibt es nicht.

![Die Registerkarte „Mapping“ mit zwölf Schlössern. Rahmen 1 markiert den Status „Zugesperrt“ von Zimmer 101, Rahmen 2 die Felder „Zuordnungsmodus“ (Zimmer) und „Zimmer (apaleo)“ (101), Rahmen 3 die Felder „Startzeit“ 06:00 und „Endzeit“ 23:00 des Haupteingangs, Rahmen 4 den Hinweis auf das fehlende Smart-Hosting-Abo bei Zimmer 106, Rahmen 5 den Schalter „Aktiv“ von Zimmer 101. Weiter unten stehen ein Opener ohne Keypad und das nicht erreichbare Zimmer 109.](bilder/mapping-overview.png)

| Nr. | Spalte | Bedeutung |
| --- | --- | --- |
| 1 | Status | Was das Schloss zuletzt gemeldet hat, siehe [Status eines Schlosses](#status-eines-schlosses). |
| 2 | Zuordnung | Zuordnungsmodus und Zimmer. |
| 3 | Zuordnung eines Allgemeinbereichs | Die Uhrzeiten, zu denen der Gastcode an dieser Tür öffnet. |
| 4 | Hinweis statt Zuordnung | Das Schloss nimmt keine PIN-Codes an; der Hinweis nennt den Grund. |
| 5 | Aktiv | Ob LeoFlex für dieses Schloss Codes erstellt. |

Unter dem Namen jedes Schlosses steht die „Smart Lock Id“ des Herstellers.

## Felder

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| Zuordnungsmodus | ja | „Zimmer“, „Allgemeinbereich mit Vererbung“ | Zimmer | „Zimmer“: das Schloss gehört zu genau einem apaleo-Zimmer und bekommt den Code der Gäste dieses Zimmers. „Allgemeinbereich mit Vererbung“: das Schloss sitzt an einer gemeinsamen Tür und bekommt den Code jedes Gastes des Hotels – denselben PIN wie am Zimmer. |
| Zimmer (apaleo) | bei „Zimmer“ | die Zimmer aus apaleo, als „Name (Kennung)“, und „– Kein Zimmer zugeordnet –“ | – Kein Zimmer zugeordnet – | Das Zimmer des Schlosses. Ein Zimmer, das schon ein anderes Schloss hat, steht nicht zur Wahl. |
| Startzeit | bei Allgemeinbereich | Uhrzeit HH:mm | „Freigabezeit am Anreisetag“ aus der Konfiguration | Ab dieser Uhrzeit öffnet der Gastcode an dieser Tür am Anreisetag. Tipp: früher als am Zimmer, damit der Gast Gepäck abstellen oder den Skiraum nutzen kann. |
| Endzeit | bei Allgemeinbereich | Uhrzeit HH:mm | „Deaktivierungszeit am Abreisetag“ aus der Konfiguration | Bis zu dieser Uhrzeit öffnet der Gastcode an dieser Tür am Abreisetag. Tipp: später als am Zimmer, damit der Gast nach dem Check-out an Ski oder Gepäck kommt. |
| Aktiv | – | an, aus | aus | An: LeoFlex erstellt für dieses Schloss Codes. Aus: keine neuen Codes; Notfall- und Housekeeping-Codes nimmt LeoFlex vom Schloss. Der Schalter fehlt bei Schlössern ohne PIN-Funktion und ist bei nicht erreichbaren Schlössern ausgegraut. |

Welche Allgemeinbereiche den Code einer einzelnen Reservierung bekommen, lässt sich je Code ändern
([Codes](codes.md#abhangigkeiten-anzeigen)).

## Bestätigungen

Ändert jemand ein Schloss, das schon arbeitet (eingeschaltet und zugeordnet), fragt LeoFlex nach:

| Dialog | Wann | Bestätigen mit |
| --- | --- | --- |
| Zimmerzuordnung ändern | ein anderes Zimmer gewählt | „Zuordnung ändern“ |
| Zimmerzuordnung entfernen | „– Kein Zimmer zugeordnet –“ gewählt | „Zuordnung entfernen“ |
| Zuordnungsmodus ändern | von „Zimmer“ auf „Allgemeinbereich mit Vererbung“ oder zurück | „Modus ändern“ |
| SmartLock deaktivieren | „Aktiv“ ausgeschaltet | „Deaktivieren“ |

„Abbrechen“ lässt alles, wie es war.

## Status eines Schlosses

| Anzeige | Bedeutung |
| --- | --- |
| Zugesperrt, Aufgesperrt | Zustand des Riegels beim letzten Abruf. |
| Tür offen, Tür geschlossen | Zustand der Tür, wenn das Schloss einen Türsensor hat. |
| Online | Das Gerät ist erreichbar; einen Riegelzustand meldet es nicht. |
| Nicht erreichbar | Das Schloss ist offline. Zuordnung und Schalter „Aktiv“ lassen sich dann nicht ändern; statt der Felder steht „Das Gerät ist derzeit nicht erreichbar.“ |
| Kalibriert gerade, Wird gesperrt, Wird entsperrt, Aktualisiert gerade, Startet gerade | Das Schloss ist gerade beschäftigt. |
| Unkalibriert, Blockiert, Deaktiviert, Entfernt, Nicht gekoppelt | Das Schloss braucht Aufmerksamkeit in der App des Herstellers. |

## Akkustand

Die Spalte „Akkustand“ zeigt den Akku des Schlosses in Prozent und den Zustand des Keypad-Akkus („OK“ oder
„Kritisch“). Das Symbol ist grün über 40 %, orange von 21 bis 40 % und rot bis 20 %. Der Wert stammt vom letzten
Abgleich mit dem Hersteller. Bei einem nicht erreichbaren Schloss ist es der zuletzt bekannte Stand.

![Ausschnitt der Registerkarte „Mapping“ in einem breiten Fenster mit der Spalte „Akkustand“. Rahmen 1 markiert bei Zimmer 103 „Akku: 18 %“ mit rotem Symbol und „Keypad-Akku: OK“.](bilder/mapping-battery.png)

Die Spalte erscheint nur, wenn das Fenster breit genug für alle Spalten ist, etwa auf einem großen Bildschirm im
Vollbild. In einem schmaleren Fenster zeigt sie der Pfeil links in der Zeile im aufgeklappten Bereich. Den
Akkustand des Zimmerschlosses zeigt auch die Registerkarte an der Reservierung in apaleo ([In apaleo](apaleo.md)).
Sinkt ein Akku unter 20, 10 oder 5 %, meldet LeoFlex das als Benachrichtigung
([Benachrichtigungen](../account/notifications.md)).

## Schlösser, die sich nicht zuordnen lassen

Statt der Felder steht ein Hinweis, wenn das Schloss keine PIN-Codes annimmt:

| Hinweis (gekürzt) | Ursache | Abhilfe |
| --- | --- | --- |
| „Für dieses Nuki SmartLock ist ein aktives Smart Hosting Abo erforderlich. …“ | Die Verbindung zu NUKI ist automatisch hergestellt, und das Schloss hat kein Smart-Hosting-Abo. | Über „hier bestellen“ das Abo bei Nuki kaufen und dort die genannte Smart Lock Id eintragen. Oder NUKI manuell mit API-Token verbinden ([Einrichten](setup.md#nuki-manuell-verbinden-api-token)). |
| „Mit diesem Nuki-Gerät ist kein Nuki Keypad gekoppelt. …“ | Kein Keypad am Schloss; ein Nuki Opener hat nie eines. | In der Nuki App ein Keypad koppeln, dann die Verbindung synchronisieren. |
| „Mit diesem Tedee-Schloss ist kein Tedee Keypad gekoppelt. …“ | Kein Keypad am Schloss. | In der Tedee App ein Keypad koppeln, dann synchronisieren. |
| „Dieses Gerät kann laut Seam keine Zugangscodes speichern.“ | Das Gerät hat keine Codefunktion. | – |
| „Dieses Gerät kann nur Offline-Codes vergeben, …“ | Das Gerät berechnet seine Codes selbst; LeoFlex schreibt Codes online. | – |
| „Dieses Gerät vergibt seine PIN-Codes selbst. …“ | LeoFlex gibt Zimmer und Allgemeinbereichen denselben PIN; das Gerät lässt das nicht zu. | – |
| „Dieses Gerät unterstützt keine PIN-Codes.“ | Allgemeiner Fall. | – |

Ein Schloss ohne PIN-Funktion zählt trotzdem zu den verbundenen Schlössern der Abrechnung, solange seine Verbindung
besteht.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Keine Smart-Lock-Geräte gefunden. Bitte zuerst einen Provider verbinden.“ | Keine Verbindung, oder das Konto beim Hersteller enthält keine Schlösser. | Verbinden ([Einrichten](setup.md)) bzw. beim Hersteller Schlösser anlegen und synchronisieren. |
| Zimmer fehlt in der Auswahl | Es ist schon einem anderen Schloss zugeordnet. | Beim anderen Schloss die Zuordnung entfernen. |
| Felder ausgegraut | Die Einstellungen sind gesperrt, oder das Schloss ist nicht erreichbar. | Entsperren bzw. das Schloss in der App des Herstellers prüfen. |
| „Bitte korrigieren Sie die Uhrzeiten, bevor Sie die Zuordnungen speichern.“ | „Startzeit“ oder „Endzeit“ ist unvollständig. | Uhrzeit vollständig eingeben. |
| „Zuordnungen konnten nicht gespeichert werden.“ | Die Verbindung zu LeoFlex ist unterbrochen, oder die Einstellungen wurden inzwischen gesperrt. | Seite neu laden. |

## Was diese Funktion nicht tut

- Sie legt keine Zimmer an; die kommen aus apaleo.
- Sie benennt keine Schlösser um; der Name kommt aus der App des Herstellers.
- Sie ordnet einem Zimmer nicht zwei Schlösser zu. Für eine zweite Tür eines Zimmers ist „Allgemeinbereich mit
  Vererbung“ der Weg; dann bekommt sie aber den Code jedes Gastes, solange die Abhängigkeiten nicht je Code
  eingeschränkt sind.

## Verwandte Seiten

- [Einrichten](setup.md) – Verbindung, Konfiguration, Sperre
- [Codes](codes.md) – was zugeordnete Schlösser an Codes bekommen
- [Status](status.md) – Schlösser online und offline auf einen Blick
