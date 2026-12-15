---
titel: E-Mail verbinden
kurzfassung: Ein E-Mail-Postfach über IMAP und SMTP an Messaging anbinden, mit der Test-E-Mail aktivieren und später bearbeiten.
description: "E-Mail-Postfach an Messaging anbinden: IMAP und SMTP mit TLS, Server, die LeoFlex meist selbst ermittelt, Test-E-Mail, Bearbeiten und häufige Fehler."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# E-Mail verbinden

Jedes Postfach, das IMAP und SMTP mit TLS anbietet, lässt sich verbinden: das Postfach beim eigenen Webhoster oder
bei einem E-Mail-Anbieter. Meist genügen E-Mail-Adresse und Kennwort; die Server
ermittelt LeoFlex selbst. Ein Microsoft-365-Postfach wird anders verbunden, siehe [Microsoft 365](microsoft-365.md).

| | Postfach | Weg |
| --- | --- | --- |
| <img class="guide-logo" src="../../assets/logos/imap.svg" alt="IMAP"> | Webhoster, E-Mail-Anbieter, eigener Mailserver | „IMAP / SMTP“ mit Adresse und Kennwort |
| <img class="guide-logo" src="../../assets/logos/google.svg" alt="Google"> | Google Workspace | in Vorbereitung, noch nicht verfügbar |
| <img class="guide-logo" src="../../assets/logos/ms365.svg" alt="Microsoft 365"> | Microsoft 365, Exchange Online | eigener Weg: [Microsoft 365](microsoft-365.md) |

## Voraussetzungen

- Das Postfach erlaubt den Zugriff über IMAP und SMTP mit TLS: IMAP auf Port 993 (TLS) oder 143 (STARTTLS), SMTP
  auf Port 465 (TLS) oder 587 (STARTTLS).
- Die Auslastung lässt eine weitere E-Mail-Verbindung zu, siehe [Einstellungen](settings.md#auslastung).
- Der Benutzer ist Account-Administrator.

## Postfach verbinden

1. Im Kontext „Account“ **Einstellungen › Messaging** öffnen, Reiter „Verbindungen“.
2. „Verbindung hinzufügen“ anklicken und „IMAP / SMTP“ wählen.
3. Unter „Allgemein“ eine „Bezeichnung“ eingeben, zum Beispiel „Info Innsbruck“, und den „Kontext“ wählen (Rahmen 1).
4. Unter „Postfach“ „E-Mail-Adresse“ und „Passwort“ eingeben (Rahmen 2).
5. „Verbinden“ anklicken. LeoFlex ermittelt die Server, meldet sich damit an und zeigt „Servereinstellungen von
   … erkannt.“
6. Der Dialog „Test-E-Mail senden“ öffnet sich; weiter unter [Test-E-Mail](#test-e-mail).

![Der Dialog „IMAP-Postfach verbinden“. Rahmen 1 markiert den Abschnitt „Allgemein“ mit „Bezeichnung“ (Info Innsbruck) und „Kontext“ (Gesamtes Konto), Rahmen 2 den Abschnitt „Postfach“ mit „E-Mail-Adresse“ (info.innsbruck@example.com), „Passwort“ und „Servereinstellungen selbst eingeben“.](bilder/connection-imap.png)

Findet LeoFlex die Server nicht, öffnet der Dialog die Felder für die Server selbst und nennt den Grund. Die Felder
lassen sich auch vorher mit „Servereinstellungen selbst eingeben“ öffnen. Lehnt der Server die Anmeldung ab, legt
LeoFlex die Verbindung nicht an und meldet den Fehler.

![Der Dialog mit den geöffneten Servereinstellungen: Abschnitt „Posteingang (IMAP)“ mit „IMAP-Server“, „IMAP-Port“ (993) und „Benutzername“, Abschnitt „Postausgang (SMTP)“ mit „SMTP-Server“, „SMTP-Port“ und dem Schalter „Eigene SMTP-Zugangsdaten (abweichend von IMAP)“, darunter „Absender“ mit „Absendername (optional)“ und die Schaltflächen „Zurück“ und „Verbinden“.](bilder/connection-imap-servers.png)

## Felder

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| „Bezeichnung“ | ja | Text | – | Frei wählbarer Name in der Verbindungsübersicht und im Posteingang, zum Beispiel „Rezeption Salzburg“. |
| „Kontext“ | ja | „Gesamtes Konto“ oder ein Hotel | Gesamtes Konto | Wem die Mails gehören, siehe [Kontext einer Verbindung](settings.md#kontext-einer-verbindung). |
| „E-Mail-Adresse“ | ja | E-Mail-Adresse | – | Die Adresse des Postfachs; zugleich die Absenderadresse. |
| „Passwort“ | ja | Text | – | Das Kennwort des Postfachs. Wird verschlüsselt gespeichert und nie wieder angezeigt. |
| „IMAP-Server“ | ja, wenn geöffnet | Hostname | ermittelt | Server für den Posteingang, zum Beispiel `imap.example.com`. |
| „IMAP-Port“ | ja | 993, 143 | 993 | 993 mit TLS, 143 mit STARTTLS. |
| „Benutzername“ | ja | Text | die E-Mail-Adresse | Der Anmeldename; bei den meisten Anbietern die E-Mail-Adresse. |
| „SMTP-Server“ | ja, wenn geöffnet | Hostname | wie IMAP-Server | Server für den Versand, zum Beispiel `smtp.example.com`. |
| „SMTP-Port“ | ja | 465, 587 | 587 | 465 mit TLS, 587 mit STARTTLS. |
| „Eigene SMTP-Zugangsdaten (abweichend von IMAP)“ | nein | an/aus | aus | Nur einschalten, wenn der Anbieter für den Versand eine eigene Anmeldung verlangt. Dann sind „SMTP-Benutzername“ und „SMTP-Kennwort“ Pflicht. |
| „Absendername (optional)“ | nein | Text | – | Erscheint beim Gast als Absender, zum Beispiel „Alpenblick Innsbruck“. Leer: nur die Adresse. |

Unverschlüsselte Verbindungen nimmt LeoFlex nicht an.

## Test-E-Mail

Eine neue E-Mail-Verbindung steht auf „Nicht verifiziert“, bis eine Test-E-Mail angekommen ist. Erst dann gilt sie
als „Aktiv“ und empfängt und sendet.

1. Im Dialog „Test-E-Mail senden“ den „Empfänger der Test-E-Mail“ prüfen. Vorbelegt ist die eigene Adresse.
2. „Test-E-Mail senden“ anklicken.
3. Im Postfach des Empfängers nachsehen, ob die Mail ankam.

![Der Dialog „Test-E-Mail senden“ mit dem Text zur Aktivierung, dem Feld „Empfänger der Test-E-Mail“ (lena.moser@example.com) und den Schaltflächen „Abbrechen“ und „Test-E-Mail senden“.](bilder/test-mail.png)

Die Karte der Verbindung zeigt danach „Aktiv“ und unter „Verifiziert“ den Zeitpunkt. Wer den Dialog abbricht,
holt den Test später über das Menü der Karte nach: „Verbindung testen“.

## Verbindung bearbeiten

Ein neues Kennwort oder ein Umzug zu einem anderen Server braucht keine neue Verbindung; die Unterhaltungen bleiben.

1. Auf der Karte der Verbindung das Menü (drei Punkte) öffnen und „Einstellungen bearbeiten“ wählen.
2. Im Dialog „IMAP-Verbindung bearbeiten“ die Angaben ändern. Ein leeres Kennwortfeld behält das gespeicherte
   Kennwort.
3. Speichern und die Änderung mit dem Einmalcode bestätigen, siehe [Einmalcode](settings.md#einmalcode).

LeoFlex prüft die neuen Angaben gegen den Server, bevor es sie speichert.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Für diese Adresse konnten die Server nicht automatisch ermittelt werden. Bitte tragen Sie sie unten ein.“ | Der Anbieter veröffentlicht seine Servereinstellungen nicht. | Server und Ports beim Anbieter nachsehen und eintragen. |
| „The IMAP/SMTP credentials could not be verified: …“ | Server, Port, Benutzername oder Kennwort stimmen nicht, oder der Anbieter verlangt ein App-Passwort. | Angaben prüfen; verlangt der Anbieter ein App-Passwort, dieses verwenden. |
| Verbindung bleibt „Nicht verifiziert“ | Die Test-E-Mail wurde nicht gesendet oder kam nicht an. | „Verbindung testen“ im Menü der Karte; ein Postfach wählen, das selbst geöffnet werden kann. |
| „Bitte eine gültige E-Mail-Adresse eingeben.“ | Der Empfänger der Test-E-Mail ist keine gültige Adresse. | Adresse korrigieren. |
| Karte zeigt eine Fehlermeldung | Der Server hat die Anmeldung später abgelehnt, etwa nach einer Kennwortänderung. | „Einstellungen bearbeiten“ und das neue Kennwort eingeben. |

## Was diese Funktion nicht tut

- LeoFlex legt kein Postfach an und ändert keine Einstellungen beim Anbieter.
- Die Mails werden nicht in LeoFlex kopiert; gelesen wird bei jedem Öffnen im Postfach.
- POP3 und unverschlüsselte Verbindungen werden nicht unterstützt.

## Verwandte Seiten

- [Einstellungen](settings.md) – Karte, Menü, Kontext, Auslastung
- [Microsoft 365](microsoft-365.md) – Postfächer bei Microsoft
- [Posteingang](inbox.md) – wo die Mails erscheinen
