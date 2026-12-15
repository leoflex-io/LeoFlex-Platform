---
titel: Einstellungen von Messaging
kurzfassung: Die Einstellungen von Messaging – Verbindungen mit Status und Menü, Zeitfenster einer Konversation, Kontext einer Verbindung, Auslastung, Einmalcodes und die übrigen Reiter.
description: "Einstellungen von Messaging: Verbindungen mit Status und Menü, Zeitfenster einer Konversation, Kontext einer Verbindung, Auslastung und Einmalcodes."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Einstellungen von Messaging

Die Einstellungen liegen im Kontext „Account“ unter **Einstellungen › Messaging**. Sie haben vier Reiter:

| Reiter | Inhalt | Seite |
| --- | --- | --- |
| „Verbindungen“ | Postfächer und WhatsApp-Nummern, Zeitfenster, Auslastung | diese Seite |
| „Signatur“ | Die Signatur je Sprache | [Signaturen](signatures.md) |
| „KI-Concierge“ | Der KI-Assistent; nur mit Tarif „AI Concierge“ | [KI-Concierge](ai-concierge.md) |
| „apaleo-Einbindung“ | Messaging in apaleo einblenden | [In apaleo](apaleo-tab.md) |

## Voraussetzungen

- Messaging ist gebucht; der Benutzer ist Account-Administrator.
- Für neue Verbindungen ist mindestens ein Hotel aktiv.

## Reiter „Verbindungen“

![Der Reiter „Verbindungen“. Rahmen 1 markiert die Reiter, Rahmen 2 die Schaltfläche „Verbindung hinzufügen“, Rahmen 3 das „Zeitfenster einer Konversation“ mit „14 Tage“, Rahmen 4 die Karte der Microsoft-365-Verbindung rezeption.innsbruck@example.com, Rahmen 5 die Leiste „Auslastung“. Daneben die Karten „Reservierung Salzburg“ (IMAP) und „WhatsApp Alpenblick“, alle „Aktiv“.](bilder/settings-connections.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Reiter | Die vier Bereiche der Einstellungen. |
| 2 | „Verbindung hinzufügen“ | Neue Verbindung; dasselbe macht die Kachel mit dem Plus. |
| 3 | „Zeitfenster einer Konversation“ | Wie weit zurück Postfächer gelesen werden, siehe unten. |
| 4 | Karte einer Verbindung | Status und Angaben; das Menü mit drei Punkten bietet die Aktionen. |
| 5 | „Auslastung“ | Wie viele Verbindungen belegt und erlaubt sind. |

### Zeitfenster einer Konversation

| Werte | Vorgabe | Wirkung |
| --- | --- | --- |
| 7, 14, 21, 30 oder 45 Tage | 14 Tage | So weit zurück liest LeoFlex die Postfächer. Schreibt ein Gast später erneut, beginnt ein neuer Fall statt der alten Unterhaltung. WhatsApp-Unterhaltungen, die so lange ruhen, wandern automatisch ins Archiv. |

Die Auswahl gilt sofort; „Zeitfenster gespeichert.“ bestätigt sie. Typisch sind 14 Tage: lang genug für eine
Anfrage vor der Anreise, kurz genug, dass ein Gast vom Vorjahr nicht in seiner alten Unterhaltung landet. Ältere
Mails bleiben im Posteingang mit „Ältere laden“ erreichbar.

### Die Karte einer Verbindung

| Angabe | Bedeutung |
| --- | --- |
| Titel | Bei Microsoft 365 die Adresse, von der gesendet wird; sonst die „Bezeichnung“ der Verbindung. |
| Status | „Aktiv“: sendet und empfängt. „Nicht verifiziert“: noch nicht getestet, sendet nicht. „Neu verbinden“: die Anmeldung ist abgelaufen. |
| „Konto“ | Nur Microsoft 365: das Microsoft-Konto, mit dem angemeldet wurde. |
| „Postfach“ | Nur Microsoft 365: „Persönliches Postfach“ oder „Freigegebenes Postfach“. |
| „Adresse“ | Nur IMAP: die Absenderadresse. |
| „Nummer“ | Nur WhatsApp: die Telefonnummer. |
| „Kontext“ | „Gesamtes Konto“ oder das Hotel, dem die Verbindung gehört, siehe unten. |
| „Verifiziert“ | Wann der letzte Test gelang; „Noch nicht verifiziert“, wenn nie. |
| Hinweis unten | „Inaktiv – bitte testen, um die Verbindung zu aktivieren.“ oder die letzte Fehlermeldung. |

### Das Menü einer Verbindung

![Das geöffnete Menü der Microsoft-365-Verbindung mit „Verbindung testen“, „Kontext ändern“, „Absender-Postfach“, „Administratorzustimmung“, „Erneut authentifizieren“ und „Verbindung trennen“.](bilder/connection-menu.png)

| Eintrag | Verbindung | Wirkung |
| --- | --- | --- |
| „Verbindung testen“ | alle | E-Mail: sendet eine Test-E-Mail, siehe [E-Mail verbinden](connect-email.md#test-e-mail). WhatsApp: prüft die Verbindung bei Meta. Ist die Verbindung danach in Ordnung, gilt sie als „Aktiv“. |
| „Einstellungen bearbeiten“ | IMAP, WhatsApp | Server, Zugangsdaten bzw. Schlüssel ändern, ohne die Verbindung neu anzulegen. Braucht einen Einmalcode. |
| „Kontext ändern“ | alle | „Gesamtes Konto“ oder ein Hotel. Braucht einen Einmalcode. |
| „Absender-Postfach“ | Microsoft 365 | Persönliches oder freigegebenes Postfach wählen, siehe [Microsoft 365](microsoft-365.md#absender-postfach-einrichten). |
| „Administratorzustimmung“ | Microsoft 365 | Die Zustimmung eines Microsoft-Administrators für die ganze Organisation einholen, siehe [Microsoft 365](microsoft-365.md#administratorzustimmung). |
| „Erneut authentifizieren“ | Microsoft 365 | Neu bei Microsoft anmelden, wenn der Status „Neu verbinden“ zeigt. Braucht einen Einmalcode. |
| „Verbindung trennen“ | alle | Trennt die Verbindung und löscht ihre Zugangsdaten, nach Rückfrage und mit Einmalcode. Nachrichten dieses Kanals kommen danach nicht mehr an. Innerhalb von 7 Tagen stellt der LeoFlex-Support die Verbindung auf Anfrage wieder her. |

### Kontext einer Verbindung

Der Kontext legt fest, wem die Nachrichten einer Verbindung gehören.

| Kontext | Wirkung |
| --- | --- |
| „Gesamtes Konto“ | Nachrichten bleiben zunächst kontoweit; ein Mitarbeiter ordnet sie im Posteingang einem Hotel zu. Typisch für eine gemeinsame Nummer oder ein zentrales Reservierungspostfach. |
| ein Hotel | Jede Nachricht über diese Verbindung gehört sofort diesem Hotel und wird in dessen Namen beantwortet – mit dessen Signaturangaben und Hotelwissen. Typisch für das Postfach der Rezeption eines Hauses. |

Eine Änderung gilt für Nachrichten, die ab jetzt eintreffen; bereits zugeordnete Unterhaltungen behalten ihr Hotel.

### Einmalcode

Zugangsdaten, Server, Absender und Kontext einer Verbindung ändern sich nur mit einem Einmalcode, für jede Änderung
mit einem neuen. So kann niemand mit einer offenen Sitzung unbemerkt ein Postfach umleiten.

1. Die Änderung eingeben und bestätigen. Der Dialog „Änderung der Verbindung bestätigen“ erscheint.
2. „Code anfordern“ anklicken. LeoFlex sendet einen sechsstelligen Code an die E-Mail-Adresse des angemeldeten
   Benutzers; der Dialog nennt sie.
3. Den Code unter „Einmalcode“ eingeben, „Änderung bestätigen“ anklicken.

Der Code gilt nur für diese eine Änderung und nur kurz; die verbleibende Zeit steht im Dialog. „Neuen Code
anfordern“ sendet einen neuen. Schlägt die Änderung fehl, bleiben die Eingaben erhalten; für den nächsten Versuch
braucht es einen neuen Code.

Keinen Code brauchen: eine neue Verbindung, die Signatur, das Zeitfenster und der Reiter „apaleo-Einbindung“. Die
Einstellungen des KI-Concierge haben eine eigene Sperre, siehe [KI-Concierge](ai-concierge.md#einstellungen-sperren).

### Auslastung

Die Leiste unten zählt die Verbindungen je Bereich: „E-Mail (IMAP + Microsoft 365)“ und „WhatsApp“, zum Beispiel
„2 von 4“. Je aktivem Hotel sind in jedem Bereich zwei Verbindungen erlaubt; Test-Hotels aus apaleo zählen mit.
Ist die Grenze erreicht, lässt sich keine weitere Verbindung anlegen; eine trennen oder ein weiteres Hotel aktivieren
schafft Platz. Ist kein Hotel aktiv, steht dort „Kein Hotel aktiv: Verbindungen gibt es je aktivem Hotel. Aktivieren
Sie zuerst unter Hotels ein Hotel.“

## Verbindung hinzufügen

1. „Verbindung hinzufügen“ anklicken.
2. Den Verbindungstyp wählen.

![Der Dialog „Verbindungstyp wählen“ mit „IMAP / SMTP – Beliebiges Postfach über IMAP + SMTP (TLS).“, „Microsoft 365 – Microsoft-365-Postfach per OAuth.“ und „WhatsApp – WhatsApp Business Cloud API.“](bilder/connection-types.png)

| Typ | Weiter auf |
| --- | --- |
| „IMAP / SMTP“ | [E-Mail verbinden](connect-email.md) |
| „Microsoft 365“ | [Microsoft 365](microsoft-365.md) |
| „WhatsApp“ | [WhatsApp](whatsapp.md) |

## Ungespeicherte Änderungen

Wer den Reiter „KI-Concierge“ mit ungespeicherten Änderungen verlässt, sieht „Ungespeicherte Änderungen“ mit „Weiter
ohne Speichern“ und „Speichern und weiter“. Die Reiter „Verbindungen“ und „Signatur“ fragen nicht: Verbindungen
speichern sofort, die Signatur mit „Speichern“.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Verbindungstest fehlgeschlagen.“ | Server, Zugangsdaten oder Schlüssel stimmen nicht mehr. | „Einstellungen bearbeiten“ bzw. „Erneut authentifizieren“, dann erneut testen. |
| „The e-mail connection limit is reached …“ bzw. „The WhatsApp connection limit is reached …“ | Die Auslastung ist voll. | Eine Verbindung trennen oder ein Hotel aktivieren. |
| „Der Code ist abgelaufen. Fordern Sie einen neuen Code an.“ | Der Einmalcode ist zu alt. | „Neuen Code anfordern“. |
| „Der Kontext konnte nicht gespeichert werden.“ | Die Änderung wurde abgelehnt. | Mit neuem Einmalcode erneut versuchen. |

## Was diese Funktion nicht tut

- Eine Verbindung gehört immer zum ganzen Account oder zu genau einem Hotel, nie zu mehreren Hotels.
- Dieselbe Adresse oder Nummer lässt sich nicht zweimal verbinden.

## Verwandte Seiten

- [E-Mail verbinden](connect-email.md), [Microsoft 365](microsoft-365.md), [WhatsApp](whatsapp.md)
- [Posteingang](inbox.md) – wo die Nachrichten ankommen
