---
titel: Mapping – Zimmer und Raten eines Portals zuordnen
kurzfassung: Wie man die Zimmer und Raten eines Portals den Zimmerkategorien und Raten in apaleo zuordnet, das Mapping prüft und ändert, fehlende Belegungspreise bestätigt, Zusatzleistungen zuordnet und typische Fehler behebt.
description: "Mapping im Channel Manager: Zimmer und Raten eines Portals den Zimmerkategorien und Raten in apaleo zuordnen, fehlende Belegungspreise, Zusatzleistungen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-21
---

# Mapping

Das Mapping legt fest, welches Zimmer und welche Rate eines Portals zu welcher Zimmerkategorie und Rate in apaleo
gehören. Nur was zugeordnet ist, verkauft das Portal: LeoFlex sendet dafür Preise und Verfügbarkeit aus apaleo, und
eine Buchung landet auf der zugeordneten Rate. Jedes Portal hat sein eigenes Mapping.

Die Zimmer und Raten des Portals legt das Hotel im Extranet des Portals an. Das Mapping verbindet sie nur.

## Voraussetzungen

- Das Portal ist verbunden, siehe [Portale verbinden](portals.md). Airbnb ordnet Inserate statt Zimmern zu, siehe
  [Airbnb](airbnb.md#inserate-zuordnen).
- Die Zimmerkategorien und Raten sind in apaleo angelegt und übertragen. Neue erscheinen erst nach „Stammdaten
  synchronisieren“ unter Einstellungen › Channel Manager.
- Jeder Ratenplan hat in apaleo unter „Buchungskanäle“ den Kanal „Channel Manager“; sonst fehlt er unter
  „Rate-Pläne“, siehe [Einrichten](setup.md#voraussetzungen).

## Mapping anlegen

1. Unter Channel Manager › Portale im Menü der Karte „Bearbeiten“ anklicken.
2. Den Reiter „Mapping“ anklicken. Links stehen die Zimmer des Portals, je Zimmer seine Raten.
3. Für jedes Zimmer des Portals im Feld „Zimmertypen“ die Zimmerkategorie aus apaleo wählen.

   ![Der Reiter „Mapping“ von „HRS - Alpenblick Innsbruck“, oben der Verweis „Wie werden Zimmer und Raten zugeordnet?“ und „Aktualisieren“, darunter die HRS-Zimmer „Doppelzimmer“ (DZ) und „Einzelzimmer“ (EZ). Das Feld „Zimmertypen“ des Doppelzimmers ist aufgeklappt und zeigt die Zimmerkategorien aus apaleo: Apartment, Doppelzimmer Standard, Doppelzimmer Superior, Einzelzimmer, Junior Suite. Die Schaltfläche „Speichern“ ist gesperrt.](bilder/mapping-room-options.png)

4. Unter dem Zimmer erscheinen seine Raten. Für jede Rate im Feld „Rate-Pläne“ die Rate aus apaleo wählen. Das Feld
   bietet nur Raten der gewählten Zimmerkategorie an.
5. Schritt 3 und 4 für alle Zimmer wiederholen. „Speichern“ wird erst wählbar, wenn jedes Zimmer und jede Rate
   zugeordnet ist.
6. „Speichern“ anklicken.

![Der Reiter „Mapping“ von „Booking.com - Alpenblick Innsbruck“, vollständig zugeordnet, oben der Verweis „Wie werden Zimmer und Raten zugeordnet?“. Rahmen 1 markiert das Booking.com-Zimmer „Double Room“ mit der Nummer 812345601 und sein Feld „Zimmertypen“ mit „Doppelzimmer Standard“. Darunter die Booking.com-Rate „Standard Rate“ mit „Flexibel“. Rahmen 2 markiert die Booking.com-Rate „Non-refundable Rate“ mit der Nummer 24680102 und ihr Feld „Rate-Pläne“ mit „Nicht stornierbar“. Darunter die Zimmer „Junior Suite“ und „Superior Double Room“. Rahmen 3 markiert „Speichern“.](bilder/mapping-booking.png)

| Nr. | Bereich | Bedeutung |
| --- | --- | --- |
| 1 | Zimmer | Links Name und Nummer des Zimmers beim Portal, rechts im Feld „Zimmertypen“ die Zimmerkategorie in apaleo, deren Verfügbarkeit das Portal bekommt. |
| 2 | Rate | Links Name und Nummer der Rate beim Portal, rechts im Feld „Rate-Pläne“ die Rate in apaleo, deren Preise das Portal bekommt. |
| 3 | Speichern | Übernimmt das Mapping in LeoFlex und bei Channex. |

### Ergebnis

Die Meldung „Die Channel-Manager-Mappings wurden gespeichert.“ erscheint, und die Karte des Portals zeigt die Zahl
unter „Mappings“. Ist das Portal noch deaktiviert, fragt LeoFlex: „Jetzt aktivieren?“. „Ja“ schaltet es ein, „Nein“
lässt es aus; aktivieren geht später über das Menü der Karte.

## Regeln der Zuordnung

| Regel | Folge |
| --- | --- |
| Jede Rate des Portals braucht eine Rate in apaleo. | Fehlt eine, bleibt „Speichern“ gesperrt und das Portal lässt sich nicht aktivieren. Booking.com verlangt das auch für schreibgeschützte Raten. |
| Eine Zimmerkategorie gehört je Mapping zu einem Zimmer des Portals. | Eine Kategorie, die schon einem anderen Zimmer dieses Portals zugeordnet ist, steht nicht mehr zur Auswahl. |
| Eine Rate in apaleo gehört je Zimmerkategorie zu einer Rate des Portals. | Bereits gewählte Raten verschwinden aus den übrigen Feldern dieser Kategorie. |
| Hat das Hotel zwei Verbindungen desselben Portals, teilen sie sich nichts. | Was die eine Verbindung vollständig zugeordnet hat, bietet die andere nicht an. |
| Eine andere Zimmerkategorie leert die Raten. | Nach dem Wechsel der Kategorie die Raten des Zimmers neu wählen. |

Tipp: Raten mit gleichem Namen (zwei Mal „Flexibel“) gehören zu verschiedenen Zimmerkategorien. Das Feld „Rate-Pläne“
zeigt nur die Raten der gewählten Kategorie; so gibt es keine Verwechslung.

## Fehlende Belegungspreise

Viele Portale verkaufen eine Rate je Personenzahl, etwa für 1, 2 und 3 Personen. Hat die Rate in apaleo für eine
dieser Belegungen keinen Preis, fragt LeoFlex beim Speichern nach.

![Der Dialog „Belegungspreis wiederverwenden?“ mit einer Tabelle: Junior Suite, Standard Rate zugeordnet zu „Flexibel“, fehlende Belegung 3, Ersatz 2; Non-refundable Rate zugeordnet zu „Nicht stornierbar“, fehlende Belegung 3, Ersatz 2. Unten „Nein“ und „Ja“.](bilder/mapping-occupancy-fallback.png)

| Spalte | Bedeutung |
| --- | --- |
| OTA-Rate | Zimmer und Rate des Portals. |
| Zuordnung | Zimmerkategorie und Rate in apaleo. |
| Belegung | Die Personenzahlen, für die apaleo keinen Preis hat. |
| Ersatz | Die Belegung, deren Preis LeoFlex stattdessen sendet: die nächstkleinere mit Preis. |

„Ja“ speichert und sendet für die fehlende Belegung den Ersatzpreis, im Bild für 3 Personen den Preis für
2 Personen. „Nein“ speichert nicht. Danach in apaleo einen Preis für die Belegung anlegen oder die Belegung beim
Portal entfernen.

## Mapping prüfen und ändern

- „Aktualisieren“ über der Liste lädt die Zimmer und Raten des Portals neu. Danach erscheinen Zimmer oder Raten, die
  das Hotel im Extranet neu angelegt hat; sie müssen zugeordnet werden, bevor „Speichern“ wieder wählbar ist.
- Eine Zuordnung ändern: im Feld eine andere Kategorie oder Rate wählen, „Speichern“ anklicken. Das Kreuz im Feld
  „Rate-Pläne“ leert die Auswahl.
- Das ganze Mapping löschen: im Menü der Karte „Mapping entfernen“, siehe
  [Portale verbinden](portals.md#ein-portal-herausnehmen).

## Zusatzleistungen zuordnen

Portale verkaufen Zusatzleistungen wie Frühstück, Parkplatz oder Haustier. Der Reiter „Zusatzleistungen“ legt fest,
als welche Leistung in apaleo LeoFlex sie bucht. Die Zuordnung gilt für alle Portale des Hotels. Unter
„apaleo-Leistung“ stehen nur Leistungen, die in apaleo als Extra verkauft werden und unter „Buchungskanäle“ den Kanal
„Channel Manager“ haben.

![Der Reiter „Zusatzleistungen“ mit drei Zeilen: „Frühstück (BREAKFAST)“ zu „Frühstücksbuffet (BRKF)“, „Parkplatz (PARKING)“ zu „Garage (GAR)“, „Haustier (PET)“ zu „Hund (DOG)“. Rahmen 1 markiert die letzte Zeile mit dem Feld „OTA-Leistung“ links und dem Feld „apaleo-Leistung“ rechts. Darunter die Schaltfläche „Zuordnung hinzufügen“.](bilder/mapping-services.png)

1. Den Reiter „Zusatzleistungen“ anklicken.
2. „Zuordnung hinzufügen“ anklicken. Am Ende erscheint eine neue Zeile.
3. In der Zeile links im Feld „OTA-Leistung“ die Leistung wählen, rechts im Feld „apaleo-Leistung“ die Leistung in
   apaleo (Rahmen 1).
4. „Speichern“ anklicken.

| Feld | Werte | Bedeutung |
| --- | --- | --- |
| OTA-Leistung | Die Leistungsarten von LeoFlex, etwa „Frühstück (BREAKFAST)“, „Endreinigung (CLEANINGFEE)“ | Die Art, unter der LeoFlex die Zusatzleistungen aller Portale führt. Jede Art nur einmal. |
| apaleo-Leistung | Die Leistungen des Hotels in apaleo, mit Code | Die Leistung, die LeoFlex auf die Reservierung bucht. Jede Leistung nur einmal. |

Was mit einer Leistung ohne Zuordnung passiert: LeoFlex versucht, sie selbst einer Leistungsart zuzuordnen, und
meldet eine neue Zuordnung als Benachrichtigung. Gelingt das nicht, rechnet LeoFlex ihren Betrag in den Zimmerpreis
ein; die Rechnung in apaleo stimmt dann im Betrag, aber die Leistung steht nicht einzeln darauf. Eine Leistung, die
laut Portal im Zimmerpreis enthalten ist, bucht LeoFlex nie dazu.

Tipp: Die Leistung in apaleo so anlegen, dass ihr Tag passt: eine Endreinigung am Abreisetag, ein Frühstück täglich.
LeoFlex bucht die Leistung an dem Tag, den apaleo für sie vorsieht.

### Buchungen, die direkt in Channex angelegt werden

Eine Buchung, die man direkt in Channex anlegt (Kanal „Offline“), führt jede Zusatzleistung unter dem Namen, den man
dort einträgt. LeoFlex erkennt diese Namen, Groß- und Kleinschreibung egal:

| Name in Channex | Leistungsart in LeoFlex |
| --- | --- |
| Breakfast | Frühstück (BREAKFAST) |
| Cleaning fee | Reinigungsgebühr (CLEANINGFEE) |
| Parking | Parken (PARKING) |
| Pet fee | Haustier (PET) |
| Bed linen | Bettwäsche (BEDLINEN) |
| Extra bed | Zusatzbett (EXTRABED) |
| Baby cot | Babybett (BABYCOT) |

Den apaleo-Code trägt man in Channex nicht ein: Welche Leistung in apaleo gebucht wird, legt die Zuordnung in diesem
Reiter fest. Ein anderer Name, etwa „BRKF“, wird wie eine Leistung ohne Zuordnung behandelt.

## Häufige Fehler

| Meldung oder Zeichen | Ursache | Abhilfe |
| --- | --- | --- |
| „Speichern“ bleibt grau | Mindestens ein Zimmer oder eine Rate ist nicht zugeordnet. | Die Liste nach leeren Feldern „Zimmertypen“ und „Rate-Pläne“ durchsehen. |
| „Es gibt noch keine Mappings.“ | Das Portal meldet keine Zimmer und Raten, etwa weil sie im Extranet fehlen. | Im Extranet Zimmer und Raten anlegen, dann „Aktualisieren“. |
| „Die Channel-Manager-Mappings konnten nicht geladen werden.“ | Channex oder das Portal hat nicht geantwortet. | Später „Aktualisieren“ anklicken. Bleibt der Fehler, eine [Supportanfrage senden](../help/support-request.md). |
| Eine Zimmerkategorie fehlt in der Auswahl | Sie ist neu in apaleo oder schon einem anderen Zimmer zugeordnet. | „Stammdaten synchronisieren“ unter Einstellungen › Channel Manager; sonst die andere Zuordnung prüfen. |
| Eine Rate fehlt unter „Rate-Pläne“ | Der Ratenplan hat in apaleo den Buchungskanal „Channel Manager“ nicht, oder er ist neu. | In apaleo beim Ratenplan unter „Buchungskanäle“ „Channel Manager“ wählen, dann „Stammdaten synchronisieren“ und „Aktualisieren“. |
| Eine Leistung fehlt unter „apaleo-Leistung“ | Die Leistung wird in apaleo nicht als Extra verkauft oder hat den Buchungskanal „Channel Manager“ nicht. | Beides in apaleo bei der Leistung einstellen, dann den Reiter „Zusatzleistungen“ neu öffnen. |
| Eine Buchung hat einen falschen Preis | Die Rate des Portals ist der falschen Rate in apaleo zugeordnet, oder das Preisformat passt nicht. | Mapping prüfen; die Preisformate unter [Einrichten](setup.md#grundeinstellungen) prüfen. |

## Was das Mapping nicht tut

- Es legt keine Zimmer oder Raten beim Portal an und keine Kategorien oder Raten in apaleo.
- Es setzt keine Preise. Die Preise kommen aus apaleo, verändert durch die
  [Preisanpassung](setup.md#preisanpassung).

## Verwandte Seiten

- [Portale verbinden](portals.md) – verbinden, aktivieren, herausnehmen
- [Airbnb](airbnb.md) – Inserate statt Zimmer zuordnen
- [So funktioniert es](how-it-works.md) – was nach dem Mapping übertragen wird
