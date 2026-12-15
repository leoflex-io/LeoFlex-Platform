---
titel: Fehlercodes
kurzfassung: Der rote Fehlerdialog mit Code, Endpunkt, Sitzungscode, Status und QR-Code, was davon der Support braucht, und alle Fehlercodes, die ein Kunde sehen kann, mit Bedeutung und Abhilfe.
description: "Fehlercodes von LeoFlex: der rote Fehlerdialog mit Code, Endpunkt und Sitzungscode, was der Support davon braucht, und jeder Code mit Bedeutung und Abhilfe."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-14
---

# Fehlercodes

Scheitert eine Aktion, zeigt LeoFlex einen Fehlercode: einen Buchstaben und drei Ziffern, z. B. `E203`. `E` steht für
einen Fehler, `W` für eine Warnung. Der Code sagt, was schiefging; die Tabellen unten sagen, was zu tun ist.

## Der rote Fehlerdialog

Die meisten Fehler zeigt der Dialog „Es ist ein Fehler aufgetreten“. Manche Seiten zeigen einen Fehler auch direkt am
Feld oder in einer Meldung am Bildschirmrand.

![Der rote Dialog „Es ist ein Fehler aufgetreten“. Rahmen 1 markiert die Meldung „Zammad rejected the support request.“, Rahmen 2 die Angaben Code E203, Endpunkt, Sitzungscode und Status 502, Rahmen 3 den QR-Code mit dem Hinweis darunter, Rahmen 4 „Support erhalten“, Rahmen 5 „OK“.](bilder/error-dialog.png)

| Nr. | Angabe | Bedeutung |
| --- | --- | --- |
| 1 | Meldung | Was der Server zur Ursache sagt. Die Meldung kommt vom Server und ist derzeit englisch, auch in der deutschen Oberfläche. |
| 2 | Code | Der Fehlercode, erklärt in den Tabellen unten. |
| 2 | Endpunkt | Die Adresse, an die das Dashboard die Anfrage geschickt hat, z. B. `https://api.leoflex.io/platform/v1/support?scope=account`. Sie sagt dem Support, welche Funktion betroffen war. |
| 2 | Sitzungscode | Die Kennung dieser einen Anfrage, 32 Zeichen. Mit ihr findet der Support die Anfrage in seinen Protokollen. „Nicht gesetzt“ heißt: der Server hat keinen geliefert, meist weil er nicht erreichbar war. |
| 2 | Status | Der technische Antwortcode des Servers, z. B. `404` (nicht gefunden) oder `502` (ein Fremdsystem hat nicht geantwortet). |
| 3 | QR-Code | Enthält alle Angaben des Dialogs mit Datum und Uhrzeit. Wer dem Support auf anderem Weg schreibt, schickt ein Foto des Codes mit. |
| 4 | Support erhalten | Öffnet eine Supportanfrage mit allen Angaben und einem Bild des Dialogs, siehe [Supportanfrage senden](support-request.md). |
| 5 | OK | Schließt den Dialog. Derselbe Fehler meldet sich 10 Sekunden lang nicht erneut. |

Schlägt der Server ein Neuladen vor, steht neben „OK“ zusätzlich „Neu laden“. Das lädt die Seite neu und zeigt den
aktuellen Stand.

Bricht die Internetverbindung ab, heißt der Dialog „Verbindung unterbrochen“ und meldet: „Die Verbindung zum Server
wurde unterbrochen. Bitte prüfen Sie Ihre Internetverbindung und versuchen Sie es erneut.“ Der Code ist dann
`request_failed`, der Sitzungscode „Nicht gesetzt“.

Warnungen (Codes mit `W`) erscheinen nicht als Dialog, sondern als gelbe Meldung am Bildschirmrand.

### Was der Support braucht

1. „Support erhalten“ anklicken: das schickt alle Angaben und ein Bild des Dialogs mit.
2. In der Nachricht ergänzen, was vor dem Fehler getan wurde: Seite, Hotel, Reservierungs- oder Buchungsnummer.

Geht das nicht, genügen Code, Sitzungscode und die Uhrzeit, per E-Mail an `support@leoflex.io`.

## Allgemeine Fehler

Diese Codes kommen in allen Bereichen vor. Die Meldung im Dialog nennt den genauen Grund.

| Code | Bedeutung | Abhilfe |
| --- | --- | --- |
| `E101` | Nicht gefunden: der Eintrag existiert nicht mehr, etwa weil ihn jemand anderes gelöscht hat. | Die Seite neu laden. |
| `E102` | Eine Eingabe ist ungültig oder fehlt. | Die Meldung lesen, die Eingabe korrigieren und erneut speichern. |
| `E103` | Die Anmeldung ist abgelaufen. | Das Dashboard leitet zur Anmeldung weiter; danach öffnet sich dieselbe Seite. Siehe [Anmelden](../getting-started/sign-in.md). |
| `E104` | Keine Berechtigung: die Aktion ist dem Account-Administrator vorbehalten, oder der Benutzer hat in apaleo keinen Zugriff auf das Hotel. | Den Account-Administrator die Aktion ausführen lassen oder den Zugriff in apaleo erteilen. |
| `E105` | Konflikt: der Eintrag wurde inzwischen geändert, oder es gibt ihn schon. | Die Seite neu laden, die Änderung erneut vornehmen. |
| `E106` | Die Aktion ist im aktuellen Zustand nicht möglich, z. B. ein Modul kündigen, das schon gekündigt ist. | Die Meldung lesen; sie nennt die Bedingung. |
| `E108` | Eine Einstellung fehlt oder passt nicht zusammen. | Die Einstellungen des betroffenen Moduls prüfen und vervollständigen. |
| `E203` | Ein Fremdsystem hat die Anfrage abgelehnt oder nicht beantwortet: apaleo, ein Portal über Channex, Stripe, Microsoft, Meta, ein Schlosshersteller oder das Ticketsystem. | Einige Minuten warten, dann erneut versuchen. Hält es an, [status.leoflex.io](https://status.leoflex.io) prüfen und eine [Supportanfrage](support-request.md) senden. |
| `E205` | apaleo nimmt gerade keine weiteren Anfragen an: zu viele Änderungen an derselben Reservierung in kurzer Zeit oder zu viele Anfragen des Accounts. | Die Meldung nennt die Wartezeit, auf Deutsch. Danach erneut versuchen. |
| `E501` | Unerwarteter Fehler im Server. | Erneut versuchen. Tritt er wieder auf, über „Support erhalten“ melden. |
| `request_failed` | Das Dashboard hat den Server nicht erreicht. | Internetverbindung prüfen, Seite neu laden. |

## Anmeldung und Account

Die Codes der Anmeldeseite „Die Anmeldung ist fehlgeschlagen“ erklärt [Anmelden](../getting-started/sign-in.md).

| Code | Bedeutung | Abhilfe |
| --- | --- | --- |
| `E107` | LeoFlex hat den Account gesperrt. Anmeldung, Onboarding und das Aktivieren von Modulen sind gesperrt; die Module sind aus apaleo genommen. | An `support@leoflex.io` schreiben. Nach dem Aufheben der Sperre richtet LeoFlex die Module in apaleo wieder ein. |
| `E114` | Die Onboarding-Sitzung ist abgelaufen: 30 Minuten ohne Eingabe oder älter als 4 Stunden. | „Onboarding neu starten“, siehe [Onboarding](../getting-started/onboarding.md). |
| `E115` | Das Onboarding kann nur ein Account-Administrator von apaleo durchführen. | Einen Account-Administrator anmelden lassen. |
| `E116` | Die apaleo-App des Tarifs ist nicht verbunden oder erreicht nicht jedes gebuchte Hotel; das Modul wird erst danach aktiviert. | Der Account-Administrator verbindet die App in apaleo und wählt dabei die gebuchten Hotels oder alle Hotels aus; „Nächster Schritt“ im Dialog zum Aktivieren führt dorthin. Siehe [apaleo-Berechtigungen](../account/apaleo-permissions.md). |

## Geschützte Einstellungen

Manche Einstellungen, etwa das Löschen einer Schlossverbindung, bestätigt ein Einmalcode. LeoFlex schickt ihn an die
E-Mail-Adresse des angemeldeten Benutzers; er gilt 5 Minuten.

| Code | Bedeutung | Abhilfe |
| --- | --- | --- |
| `E110` | Die Einstellung ist geschützt; die Änderung braucht einen Einmalcode. | Den Code anfordern und im Dialog eingeben. |
| `E111` | Der Code ist falsch. Die Meldung nennt die verbleibenden Versuche; es sind 5. | Den Code aus der letzten E-Mail genau abtippen. |
| `E112` | Zu viele falsche Codes, oder ein neuer Code wurde zu früh angefordert. | Eine Minute warten, dann einen neuen Code anfordern. |
| `E113` | Der Code ist abgelaufen. | Einen neuen Code anfordern. |

## Abrechnung und Zahlung

| Code | Bedeutung | Abhilfe |
| --- | --- | --- |
| `E201` | Kein Zahlungsmittel hinterlegt: das gewählte Rechnungsprofil hat keine Kreditkarte. | Unter [Rechnungsprofile](../account/billing-profiles.md) eine Karte hinterlegen. |
| `E202` | Die Zahlung ist gescheitert. | Die Karte prüfen oder ersetzen, siehe [Rechnungen](../account/invoices.md). |
| `W302` | Eine Rechnung ist über die Frist hinaus unbezahlt; LeoFlex hat die Module des Accounts angehalten. | Die offene Rechnung bezahlen oder das Zahlungsmittel erneuern, siehe [Rechnungen](../account/invoices.md). |

## Webhook Queue

Diese Codes stehen bei einzelnen Ereignissen unter [Webhook Queue](../account/webhooks.md).

| Code | Bedeutung | Abhilfe |
| --- | --- | --- |
| `E301` | Die Signatur des Ereignisses stimmt nicht; LeoFlex verarbeitet es nie. | Nichts tun, wenn es einzeln bleibt. Häufen sich solche Ereignisse, den Support informieren. |
| `E303` | Das Ereignis kam ohne Signatur; LeoFlex verarbeitet es nie. | Wie bei `E301`. |
| `E304` | Die Verarbeitung wurde unterbrochen. | Nichts tun: LeoFlex verarbeitet das Ereignis erneut. |

## E-Mail

Diese Codes zeigen das Verbinden und Testen eines E-Mail-Postfachs, siehe [E-Mail verbinden](../messaging/connect-email.md).

| Code | Bedeutung | Abhilfe |
| --- | --- | --- |
| `E401` | Die E-Mail konnte nicht zugestellt werden. | Später erneut versuchen; hält es an, den Support informieren. |
| `E402` | Für den Versand ist kein Postfach eingerichtet. | Ein Postfach verbinden. |
| `E403` | Der Mailserver ist nicht erreichbar. | Servername und Port prüfen. |
| `E404` | Die verschlüsselte Verbindung zum Mailserver ist gescheitert. | Die Einstellung zur Verschlüsselung und den Port prüfen; beides nennt der Anbieter des Postfachs. |
| `E405` | Der Mailserver hat Benutzername oder Passwort abgelehnt. | Zugangsdaten prüfen; manche Anbieter verlangen ein eigenes App-Passwort. |
| `E406` | Der Mailserver hat die Absenderadresse abgelehnt. | Eine Adresse verwenden, für die das Postfach senden darf. |
| `E407` | Der Mailserver hat die Empfängeradresse abgelehnt. | Die Adresse des Empfängers prüfen. |

## Smart Locks

| Code | Bedeutung | Abhilfe |
| --- | --- | --- |
| `E601` | Das Tageslimit für Öffnen und Schließen dieses Schlosses ist erreicht. | Am nächsten Tag erneut versuchen. |
| `E604` | Die Verbindung zu Nuki oder Tedee ist abgelaufen. | Die Verbindung neu herstellen, siehe [Smart Locks einrichten](../smart-locks/setup.md). |
| `E605` | Der Dienst des Schlossherstellers ist vorübergehend nicht erreichbar. | Später erneut versuchen. |
| `E606` | Das Schloss oder sein Dienst hat den PIN-Code abgelehnt. | Die Meldung nennt den Grund; den Code ändern, siehe [Codes](../smart-locks/codes.md). |

## Channel Manager

| Code | Bedeutung | Abhilfe |
| --- | --- | --- |
| `E701` | Die Verbindung zum Portal besteht in Channex nicht mehr, oder die Hotel-ID ist dort schon vergeben. | Die Verbindung entfernen und neu anlegen bzw. eine andere Hotel-ID verwenden, siehe [Portale verbinden](../channel-manager/portals.md). |
| `W301` | Die Belastung einer virtuellen Kreditkarte (VCC) wurde verschoben; LeoFlex versucht es zur genannten Zeit erneut. | Nichts tun. Bleibt sie erfolglos, siehe [Zahlungen](../channel-manager/payments.md). |

## Messaging

| Code | Bedeutung | Abhilfe |
| --- | --- | --- |
| `E702` | Meta hat die WhatsApp-Verbindung gesperrt oder eingeschränkt. | Die Meldung nennt den Grund; den Support informieren. Siehe [WhatsApp](../messaging/whatsapp.md). |
| `E703` | Der Gast hat seit mehr als 24 Stunden nicht geschrieben; WhatsApp nimmt dann nur eine bei Meta freigegebene Vorlage an. | Den Gast über einen anderen Kanal erreichen, etwa per E-Mail, oder warten, bis er wieder schreibt. |
| `E704` | Der Anhang wurde nach Ablauf der Aufbewahrungsfrist gelöscht. | Den Gast bitten, die Datei erneut zu schicken. |

## Gästemeldung

| Code | Bedeutung | Abhilfe |
| --- | --- | --- |
| `E109` | Der Anbieter der Gästemeldung lässt sich nicht wechseln, solange in den letzten 14 Tagen Meldungen offen sind. | Die offenen Meldungen abschließen, dann wechseln. |
| `E118` | Die Reservierung hat keine gemeinsame Nacht mit der Reisegruppe und kann ihr nicht beitreten. | Eine passende Reisegruppe wählen oder eine neue anlegen. |
| `E119` | Ohne diese Reservierung zerfiele die Reisegruppe in getrennte Aufenthalte. | Zuerst die Reservierungen am Rand des Aufenthalts entfernen. |
| `E120` | Die Reservierung ist storniert oder ein No-Show und wird nicht gemeldet. | Nichts tun; LeoFlex sendet für sie nichts. |

## Was diese Seite nicht beschreibt

- Die Meldungen der einzelnen Module im Detail: sie stehen im Kapitel des Moduls unter „Häufige Fehler“.
- Fehlermeldungen von apaleo, Stripe oder Meta auf deren eigenen Seiten.

## Verwandte Seiten

- [Supportanfrage senden](support-request.md) – mit allen Angaben des Fehlers
- [Anmelden](../getting-started/sign-in.md) – die Codes der Anmeldeseite
- [Begriffe](glossary.md) – Sitzungscode, Endpunkt und andere Begriffe
