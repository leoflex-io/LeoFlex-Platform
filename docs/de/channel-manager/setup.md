---
titel: Channel Manager einrichten
kurzfassung: Die Reihenfolge der Einrichtung des Channel Managers und jedes Feld der Seite Einstellungen › Channel Manager mit Bedeutung, Vorgabe und Tipp – Preisformat, Zahlungen, Wiederholungen, Synchronisation, Preisanpassung.
description: "Channel Manager einrichten: Reihenfolge und jedes Feld der Einstellungen – Preisformat, Zahlungen, Wiederholungen, Synchronisation und Preisanpassung."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-21
---

# Channel Manager einrichten

Nach dem Aktivieren des Moduls überträgt LeoFlex die Zimmerkategorien und Raten des Hotels aus apaleo selbst. Danach
legt das Hotel fest, wie Preise übergeben und Zahlungen verbucht werden, verbindet die Portale und ordnet ihre Zimmer
zu. Erst ein aktiviertes Portal mit vollständigem Mapping verkauft.

## Voraussetzungen

- Der Channel Manager ist für das Hotel gebucht, siehe [Module aktivieren und verwalten](../account/modules.md).
- Der angemeldete Benutzer ist in apaleo Account-Administrator.
- Für die automatische Belastung virtueller Kreditkarten: apaleo Pay ist für das Hotel eingerichtet.

::: warning Wichtig: Buchungskanal „Channel Manager“ in apaleo
LeoFlex überträgt nur Ratenpläne, die in apaleo unter „Buchungskanäle“ den Kanal „Channel Manager“ haben. Ein
Ratenplan ohne diesen Kanal fehlt im Mapping; seine Preise und Verfügbarkeiten gehen an kein Portal.

Dasselbe gilt für Zusatzleistungen: Zur Auswahl stehen nur Leistungen, die in apaleo als Extra verkauft werden und
unter „Buchungskanäle“ „Channel Manager“ haben.

Nach einer Änderung an einem Ratenplan „Stammdaten synchronisieren“ anklicken, siehe
[Grundeinstellungen](#grundeinstellungen). Die Zusatzleistungen liest der Reiter „Zusatzleistungen“ beim Öffnen neu.
:::

## Ablauf

1. Unter Einstellungen › Channel Manager die Grundeinstellungen und die Preisanpassung prüfen (diese Seite).
2. Im Extranet des Portals Channex als Channel Manager hinterlegen, siehe
   [Channex beim Portal freischalten](extranet.md). Für Airbnb entfällt das.
3. Unter Channel Manager › Portale das erste Portal verbinden, siehe [Portale verbinden](portals.md); für Airbnb
   siehe [Airbnb](airbnb.md).
4. Im Reiter „Mapping“ des Portals jedem Zimmer und jeder Rate des Portals eine Zimmerkategorie und Rate in apaleo
   zuordnen, siehe [Mapping](mapping.md).
5. Das Portal aktivieren. LeoFlex fragt nach dem Speichern des Mappings: „Jetzt aktivieren?“.
6. Gibt es beim Portal schon Buchungen für die Zukunft, sie mit „Zukünftige Reservierungen abrufen“ holen, siehe
   [Portale verbinden](portals.md#zukunftige-reservierungen-abrufen).

## Die Seite „Einstellungen“

Einstellungen › Channel Manager hat zwei Reiter: „Grundeinstellungen“ und „Preisanpassung“. „Speichern“ rechts oben
speichert beide Reiter zusammen. Nach dem Speichern sendet LeoFlex alle Preise und Verfügbarkeiten neu an die Portale.

### Grundeinstellungen

![Der Reiter „Grundeinstellungen“ von Alpenblick Innsbruck. Rahmen 1 markiert die Felder „Preisformat für Channel Manager“ und „Preisformat aus Buchungen“, beide mit „Bruttobetrag ohne Ortstaxe“. Darunter die Schalter „Zusätzliche Gästedaten bei Änderungen senden“, „Überweisungen automatisch verarbeiten“ und „Virtuelle Kreditkarten automatisch verarbeiten“. Rahmen 2 markiert die Felder „Fehlgeschlagene Belastung wiederholen“ (3× wiederholen) und „Abstand zwischen den Versuchen“ (30 Minuten), Rahmen 3 die Schaltflächen „Stammdaten synchronisieren“ und „Preise und Verfügbarkeiten aktualisieren“.](bilder/settings-basic.png)

| Nr. | Feld | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| 1 | Preisformat für Channel Manager | „Bruttobetrag ohne Ortstaxe“, „Bruttobetrag mit Ortstaxe“, „Nettobetrag ohne Ortstaxe“ | Bruttobetrag ohne Ortstaxe | Welcher Preis aus apaleo an die Portale geht: mit Mehrwertsteuer ohne Ortstaxe, mit Mehrwertsteuer und Ortstaxe, oder ohne Steuern. |
| 1 | Preisformat aus Buchungen | dieselben drei Werte | Bruttobetrag ohne Ortstaxe | Wie apaleo die Beträge der Buchungen versteht. LeoFlex übergibt die Beträge der Portale unverändert; apaleo rechnet die Steuern daraus. |
| – | Zusätzliche Gästedaten bei Änderungen senden | an, aus | an | Derzeit ohne Wirkung: LeoFlex speichert den Schalter, wertet ihn aber nicht aus. |
| – | Überweisungen automatisch verarbeiten | an, aus | an | Hauptschalter für das Verbuchen der Zahlungen, die ein Portal kassiert hat (Überweisung von Booking.com und Expedia, Auszahlung von Airbnb), als Zahlung auf der Rechnung in apaleo. Jedes Portal hat dazu einen eigenen Schalter; beide müssen an sein. Siehe [Zahlungen](payments.md). |
| – | Virtuelle Kreditkarten automatisch verarbeiten | an, aus | aus | Belastet die virtuellen Kreditkarten der Portale über apaleo Pay, sobald sie gültig sind. Nur mit apaleo Pay; beim Einschalten fragt ein Dialog nach. Siehe [Zahlungen](payments.md#virtuelle-kreditkarten). |
| 2 | Fehlgeschlagene Belastung wiederholen | „Nicht wiederholen“, „1× wiederholen“, „2× wiederholen“, „3× wiederholen“ | 3× wiederholen | Wie oft LeoFlex eine Belastung wiederholt, die die Bank vorübergehend abgelehnt hat. Nur sichtbar, wenn „Virtuelle Kreditkarten automatisch verarbeiten“ an ist. |
| 2 | Abstand zwischen den Versuchen | 30, 60, 90 oder 120 Minuten | 30 Minuten | Die Zeit zwischen zwei Versuchen. Gesperrt bei „Nicht wiederholen“. |
| 3 | Stammdaten synchronisieren | Schaltfläche | – | Überträgt neue oder geänderte Zimmerkategorien und Raten aus apaleo. Danach stehen sie im [Mapping](mapping.md) zur Auswahl. |
| 3 | Preise und Verfügbarkeiten aktualisieren | Schaltfläche | – | Sendet alle Preise, Verfügbarkeiten und Restriktionen aus apaleo neu an die Portale. |

Tipps:

- Beide Preisformate gleich einstellen. Die Buchungen bringen die Preise so zurück, wie LeoFlex sie gesendet hat;
  nur wenn beide Formate übereinstimmen, verbucht apaleo die Steuern richtig.
- Berechnet apaleo die Ortstaxe als eigene Position auf der Rechnung, „Bruttobetrag ohne Ortstaxe“ wählen. Die
  Ortstaxe bleibt dann offen auf der Rechnung und wird im Hotel kassiert.
- „Stammdaten synchronisieren“ nach jeder neuen Zimmerkategorie oder Rate in apaleo ausführen, dann im Mapping des
  Portals zuordnen.
- Mit 3 Wiederholungen im Abstand von 30 Minuten versucht LeoFlex eine Karte, die um 6:00 Uhr noch nicht geladen ist,
  bis 7:30 Uhr viermal.

#### Preisformate angleichen

Wer eines der beiden Preisformate ändert, bekommt den Vorschlag, das andere gleich einzustellen.

![Der Dialog „Preisformate angleichen?“ mit dem Text, dass die Preise in den Buchungen so zurückkommen, wie sie an die Portale gesendet werden, und der Frage, das Preisformat aus Buchungen ebenfalls auf „Bruttobetrag mit Ortstaxe“ zu setzen. Unten die Schaltflächen „Nein“ und „Ja, angleichen“.](bilder/settings-price-format-align.png)

„Ja, angleichen“ setzt das andere Feld. „Nein“ lässt es, wie es ist. Gespeichert wird erst mit „Speichern“.

#### Virtuelle Kreditkarten einschalten

1. Den Schalter „Virtuelle Kreditkarten automatisch verarbeiten“ anklicken.
2. Im Dialog „Virtuelle Kreditkarten sicher aktivieren“ den Text lesen und „OK“ anklicken.
3. Die Felder „Fehlgeschlagene Belastung wiederholen“ und „Abstand zwischen den Versuchen“ prüfen.
4. „Speichern“ anklicken.

![Der Dialog „Virtuelle Kreditkarten sicher aktivieren“: LeoFlex verarbeitet Kreditkarten PCI-konform und übermittelt sie ohne Zwischenspeicherung an apaleo Pay; virtuelle Kreditkarten werden automatisch belastet, sobald sie gültig werden. Darunter der Link „Erfahren Sie mehr über PCI-DSS“ und die Schaltflächen „Abbrechen“ und „OK“.](bilder/settings-vcc-confirm.png)

Ist für das Hotel kein apaleo Pay eingerichtet, ist der Schalter gesperrt, und darunter steht „Die Automatisierung
virtueller Kreditkarten benötigt apaleo Pay für dieses Hotel.“

### Preisanpassung

Die globale Preisanpassung verändert jeden Preis, bevor er an ein Portal geht. Sie gilt für alle Portale des Hotels.
Jedes Portal kann zusätzlich eine eigene haben, siehe
[Preisanpassung eines Portals](portals.md#preisanpassung-eines-portals).

![Der Reiter „Preisanpassung“ von Alpenblick Innsbruck. Rahmen 1 markiert zwei Zeilen: „Aufschlag – Prozent – 15.00“ und „Aufschlag – Fixbetrag – 2.00“. Rahmen 2 markiert die Schaltflächen „Preisanpassung hinzufügen“ und „Alle Preisanpassungen löschen“. Rahmen 3 markiert die Vorschau: Ausgangspreis 100.00, nach 15 % 115.00, nach 2.00 Aufschlag 117.00, Ergebnis 117.00.](bilder/settings-price-adjustment.png)

1. „Preisanpassung hinzufügen“ anklicken (Rahmen 2). Eine neue Zeile erscheint am Ende.
2. In der Zeile „Aufschlag“ oder „Nachlass“ wählen, dann „Prozent“ oder „Fixbetrag“, dann den Wert eintragen
   (Rahmen 1).
3. Die Vorschau prüfen (Rahmen 3). Sie rechnet mit einem Ausgangspreis von 100.00.
4. „Speichern“ anklicken.

Die Zeilen wirken in ihrer Reihenfolge: jede rechnet auf das Ergebnis der Zeile davor. Das Minus am Ende einer Zeile
entfernt sie; „Alle Preisanpassungen löschen“ entfernt alle Zeilen. Eine Zeile ohne Wert zählt nicht.

| Feld | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- |
| Art | „Aufschlag“, „Nachlass“ | Aufschlag | Erhöht oder senkt den Preis. |
| Berechnung | „Prozent“, „Fixbetrag“ | Prozent | Prozent vom bisherigen Preis oder ein fester Betrag in der Währung des Hotels. |
| Wert | 0 bis 999.99, höchstens zwei Nachkommastellen, Punkt oder Komma | leer | Die Höhe der Anpassung. |

Tipp: Ein Aufschlag von 15 % gleicht eine Provision von 15 % nicht ganz aus. Damit nach 15 % Provision der
apaleo-Preis übrig bleibt, braucht es 17,65 % Aufschlag (Provision ÷ (100 − Provision) × 100).

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Channel Manager ist nicht aktiv“ | Für das gewählte Hotel ist der Channel Manager nicht gebucht oder nicht mehr aktiv. | Im Feld „Kontext“ das richtige Hotel wählen; den Channel Manager unter „Module“ buchen. |
| „Die Channel-Manager-Einstellungen konnten nicht gespeichert werden.“ | LeoFlex hat die Änderung nicht übernommen. Der Grund steht im Fehlerdialog, der dazu erscheint. | Den Grund beheben und erneut speichern. Bleibt der Fehler, eine [Supportanfrage senden](../help/support-request.md). |
| Ein neues Zimmer fehlt im Mapping | Die Zimmerkategorie wurde in apaleo nach dem Aktivieren angelegt. | „Stammdaten synchronisieren“ anklicken, dann im Mapping „Aktualisieren“. |
| Eine Rate fehlt im Mapping | Der Ratenplan hat in apaleo den Buchungskanal „Channel Manager“ nicht. | In apaleo beim Ratenplan unter „Buchungskanäle“ „Channel Manager“ wählen, dann „Stammdaten synchronisieren“ und im Mapping „Aktualisieren“. |

## Was diese Seite nicht einstellt

- Die Portale selbst: Sie werden unter Channel Manager › Portale verbunden, siehe [Portale verbinden](portals.md).
- E-Mail und WhatsApp: Die Verbindungen (Microsoft 365, IMAP, WhatsApp) richtet das Modul Messaging für den ganzen
  Account ein, im Reiter „Verbindungen“, siehe [Einstellungen von Messaging](../messaging/settings.md).
- Preise, Raten und Restriktionen: Sie werden in apaleo gepflegt.

## Verwandte Seiten

- [So funktioniert es](how-it-works.md) – was LeoFlex wann überträgt
- [Zahlungen](payments.md) – was die Zahlungsschalter genau bewirken
- [Portale verbinden](portals.md) – die Einstellungen je Portal
