---
titel: Microsoft 365 verbinden
kurzfassung: Ein Microsoft-365-Postfach an Messaging anbinden – Anmeldung über die Microsoft-Anwendung von LeoFlex, Administratorzustimmung, angeforderte Berechtigungen, persönliches oder freigegebenes Postfach mit „Senden als“ und „Vollzugriff“, neu anmelden.
description: "Microsoft 365 mit Messaging verbinden: Anmeldung über die LeoFlex-Anwendung, Administratorzustimmung, Berechtigungen, eigenes oder freigegebenes Postfach."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Microsoft 365 verbinden

Ein Postfach in Microsoft 365 (Exchange Online) verbindet sich durch eine Anmeldung bei Microsoft. LeoFlex verwendet
dafür **seine eigene, bei Microsoft registrierte Anwendung**: Der Kunde registriert keine eigene App in Microsoft
Entra und erzeugt kein Secret. Er meldet sich an, stimmt den Berechtigungen zu und wählt, von welchem Postfach
LeoFlex sendet – dem eigenen oder einem freigegebenen.

## Voraussetzungen

- Ein Microsoft-365-Konto mit Postfach, oder ein Konto mit Zugriff auf ein freigegebenes Postfach.
- Der Browser erlaubt Pop-up-Fenster für LeoFlex; die Anmeldung öffnet ein eigenes Fenster.
- Wenn die Organisation keine Zustimmung durch Benutzer zulässt: ein Microsoft-Administrator, siehe
  [Administratorzustimmung](#administratorzustimmung).
- Die Auslastung lässt eine weitere E-Mail-Verbindung zu, siehe [Einstellungen](settings.md#auslastung).

## Postfach verbinden

1. Im Kontext „Account“ **Einstellungen › Messaging** öffnen, Reiter „Verbindungen“.
2. „Verbindung hinzufügen“ anklicken und „Microsoft 365“ wählen.
3. Den „Kontext“ wählen: „Gesamtes Konto“ oder das Hotel, dem das Postfach gehört.
4. „Bei Microsoft anmelden“ anklicken. Ein Fenster von Microsoft öffnet sich.

   ![Der Dialog „Microsoft 365 verbinden“ mit dem Hinweis „Wählen Sie, wem das Postfach gehört …“, dem Feld „Kontext“ (Gesamtes Konto) und den Schaltflächen „Zurück“ und „Bei Microsoft anmelden“.](bilder/connection-ms365.png)

5. Im Microsoft-Fenster mit dem Konto anmelden, das das Postfach besitzt oder darauf zugreifen darf.
6. Microsoft zeigt die angeforderten Berechtigungen („Permissions requested“, deutsch „Angeforderte
   Berechtigungen“). „Accept“ („Akzeptieren“) anklicken.
7. Das Fenster schließt sich. In LeoFlex öffnet sich „Absender-Postfach einrichten“; weiter unter
   [Absender-Postfach einrichten](#absender-postfach-einrichten).

Bis das Absender-Postfach getestet ist, steht die Verbindung auf „Nicht verifiziert“ und sendet nicht.

## Was der Microsoft-Dialog zeigt

Der Dialog nennt das angemeldete Konto, den Namen der Anwendung, ihren Herausgeber und die Berechtigungen, die sie
anfordert. Ein Administrator sieht zusätzlich das Kästchen „Consent on behalf of your organization“ („Im Namen
Ihrer Organisation zustimmen“).

![Beispiel aus der Microsoft-Dokumentation: der Dialog „Permissions requested“ einer Beispielanwendung „Best Practices Demo“ mit der Liste der Berechtigungen, dem Kästchen „Consent on behalf of your organization“ und den Schaltflächen „Cancel“ und „Accept“. Bei LeoFlex stehen dort die Anwendung von LeoFlex und die Berechtigungen der Tabelle unten.](bilder/microsoft-consent-admin.png)

<small>Bild: Microsoft, aus „[Consent experience for applications in Microsoft Entra ID](https://learn.microsoft.com/entra/identity-platform/application-consent-experience)“, Microsoft Learn, Lizenz [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Unverändert.</small>

### Angeforderte Berechtigungen

Alle Berechtigungen sind **delegiert**: LeoFlex handelt nur im Namen des angemeldeten Kontos und sieht nur, was dieses
Konto selbst sehen darf. Keine Berechtigung gilt für alle Postfächer der Organisation.

| Berechtigung bei Microsoft | Bedeutung für das Hotel |
| --- | --- |
| `openid`, `email`, `User.Read` | Anmelden und Name sowie E-Mail-Adresse des Kontos lesen, damit LeoFlex weiß, wessen Postfach verbunden ist. |
| `offline_access` | Den Zugriff behalten, ohne dass sich jemand täglich neu anmeldet. |
| `Mail.ReadWrite` | E-Mails im eigenen Postfach lesen, als gelesen markieren, archivieren und verschieben. |
| `Mail.Send` | E-Mails aus dem eigenen Postfach senden. |
| `Mail.ReadWrite.Shared` | Dasselbe in freigegebenen Postfächern, auf die das Konto Zugriff hat. |
| `Mail.Send.Shared` | Aus freigegebenen Postfächern senden, für die das Konto „Senden als“ oder „Senden im Auftrag von“ hat. |

Nach der Microsoft-Dokumentation braucht keine dieser delegierten Berechtigungen grundsätzlich die Zustimmung eines
Administrators ([Microsoft Graph permissions reference](https://learn.microsoft.com/graph/permissions-reference)).
Ob ein Benutzer selbst zustimmen darf, legt die Organisation fest.

## Administratorzustimmung

Viele Organisationen erlauben ihren Benutzern nicht, Anwendungen selbst zuzustimmen. Dann zeigt Microsoft statt der
Berechtigungen „Need admin approval“ („Genehmigung durch Administrator erforderlich“), und die Verbindung kommt nicht
zustande.

![Beispiel aus der Microsoft-Dokumentation: der Dialog „Need admin approval“ für die Beispielanwendung „Best Practices Demo“ mit dem Text, dass nur ein Administrator die Berechtigung erteilen kann, und den Verweisen „Have an admin account? Sign in with that account“ und „Return to the application without granting consent“.](bilder/microsoft-consent-approval.png)

<small>Bild: Microsoft, aus „[Consent experience for applications in Microsoft Entra ID](https://learn.microsoft.com/entra/identity-platform/application-consent-experience)“, Microsoft Learn, Lizenz [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Unverändert.</small>

**Wer zustimmen kann:** ein Konto mit einer der Microsoft-Entra-Rollen „Privileged Role Administrator“ oder „Global
Administrator“; für delegierte Berechtigungen auch „Cloud Application Administrator“ und „Application
Administrator“ ([Grant tenant-wide admin consent](https://learn.microsoft.com/entra/identity/enterprise-apps/grant-admin-consent)).
Die Zustimmung gilt danach für die ganze Organisation; kein Benutzer wird mehr gefragt.

Es gibt vier Wege:

| Weg | Schritte |
| --- | --- |
| Der Administrator verbindet selbst | Er führt [Postfach verbinden](#postfach-verbinden) aus, setzt im Microsoft-Dialog das Kästchen „Consent on behalf of your organization“ und klickt „Accept“. Das Kästchen sehen nach Microsoft nur Konten ab „Privileged Role Administrator“. |
| Im Microsoft-Dialog wechseln | Im Dialog „Need admin approval“ „Have an admin account? Sign in with that account“ anklicken und mit dem Administratorkonto anmelden. |
| Schaltfläche in LeoFlex | Besteht schon eine Microsoft-365-Verbindung, im Menü ihrer Karte „Administratorzustimmung“ wählen. Ein Microsoft-Fenster öffnet die Zustimmung für die Organisation; der Administrator meldet sich an und stimmt zu. LeoFlex meldet „Administratorzustimmung erteilt.“ |
| Microsoft Entra Admin Center | Ist die Anwendung von LeoFlex schon in der Organisation angelegt (nach der ersten Anmeldung eines Benutzers): **Entra ID › Enterprise apps › All applications**, die Anwendung von LeoFlex wählen, **Security › Permissions**, „Grant admin consent“. Anleitung: [Grant tenant-wide admin consent](https://learn.microsoft.com/entra/identity/enterprise-apps/grant-admin-consent). |

Hat die Organisation den Ablauf für Zustimmungsanfragen eingerichtet, zeigt Microsoft statt „Need admin approval“
den Dialog „Approval required“: Der Benutzer schreibt eine Begründung und sendet die Anfrage an die Prüfer seiner
Organisation ([Admin consent workflow](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-admin-consent-workflow)).

## Absender-Postfach einrichten

Nach der Anmeldung legt „Absender-Postfach einrichten“ fest, von welchem Postfach LeoFlex sendet und liest. Eine
Test-E-Mail beweist, dass das Konto dort senden darf, und aktiviert die Verbindung.

1. Unter „Absender-Postfach“ wählen:
   - „Eigenes Postfach des verbundenen Kontos“: das Postfach des Kontos, mit dem angemeldet wurde.
   - „Freigegebenes (Shared) Postfach“: ein Postfach wie `rezeption.innsbruck@example.com`, das sich mehrere
     Mitarbeiter teilen. Dann die „Adresse des freigegebenen Postfachs“ eingeben.
2. Den „Empfänger der Test-E-Mail“ prüfen.
3. „Testen & aktivieren“ anklicken.

![Der Dialog „Absender-Postfach einrichten“ mit „Absender-Postfach“ (Freigegebenes (Shared) Postfach), „Adresse des freigegebenen Postfachs“ (rezeption.innsbruck@example.com) mit dem Hinweis, dass „Senden als“ oder „Senden im Auftrag von“ erforderlich ist, „Empfänger der Test-E-Mail“ (lena.moser@example.com) und den Schaltflächen „Abbrechen“ und „Testen & aktivieren“.](bilder/mailbox-setup.png)

„Postfach verifiziert – die Verbindung ist aktiv.“ bestätigt die Einrichtung. Die Karte der Verbindung zeigt als
Titel die Absenderadresse, darunter „Konto“ (das angemeldete Konto) und „Postfach“ („Persönliches Postfach“ oder
„Freigegebenes Postfach“).

Hat das angemeldete Konto selbst kein Postfach, steht „Das verbundene Konto hat kein persönliches Postfach. Bitte ein
freigegebenes Postfach angeben.“

Später ändern: im Menü der Karte „Absender-Postfach“. Bei einer aktiven Verbindung braucht die Änderung einen
[Einmalcode](settings.md#einmalcode).

## Geteiltes Postfach freigeben

Damit LeoFlex aus einem freigegebenen Postfach liest und sendet, braucht das Konto, das sich in LeoFlex anmeldet,
zwei Rechte an diesem Postfach:

| Recht bei Microsoft | Wofür LeoFlex es braucht |
| --- | --- |
| „Full Access“ („Vollzugriff“; im Microsoft 365 Admin Center „Read and manage“) | Die Mails des Postfachs lesen und verwalten. |
| „Send As“ („Senden als“) oder „Send on Behalf“ („Senden im Auftrag von“) | Aus dem Postfach senden. Mit „Senden als“ sieht der Gast nur das Postfach als Absender, mit „Senden im Auftrag von“ „Lena Moser im Auftrag von Rezeption Innsbruck“. |

Die Rechte vergibt ein Exchange- oder Microsoft-365-Administrator. Nach der Anleitung von Microsoft
([Create a shared mailbox](https://learn.microsoft.com/microsoft-365/admin/email/create-a-shared-mailbox)):

1. Im [Exchange Admin Center](https://admin.exchange.microsoft.com) **Recipients › Mailboxes** öffnen.
2. Das freigegebene Postfach wählen.
3. Unter **Mailbox permissions** „Manage mailbox delegation“ wählen.
4. Bei „Read and manage (Full Access)“ und bei „Send as“ jeweils „Add“ wählen und das Konto hinzufügen, mit dem sich
   in LeoFlex angemeldet wird.
5. Speichern.

Im Microsoft 365 Admin Center geht es auch über **Teams & groups › Shared mailboxes**: das Postfach wählen und unter
den Mitgliedern das Konto hinzufügen. Die Rechte können laut Microsoft bis zu einer Stunde brauchen, bis sie wirken.

## Neu anmelden

Microsoft kann eine Anmeldung beenden, etwa nach einer Kennwortänderung, wenn das Konto gesperrt wurde oder ein
Administrator die Zustimmung zurückgenommen hat. Die Karte zeigt dann den Status „Neu verbinden“.

1. Im Menü der Karte „Erneut authentifizieren“ wählen.
2. Den Einmalcode anfordern und eingeben, siehe [Einmalcode](settings.md#einmalcode).
3. Im Microsoft-Fenster anmelden.
4. „Absender-Postfach einrichten“ öffnet sich; das Postfach bestätigen und „Testen & aktivieren“ anklicken.

Die Verbindung behält ihre Bezeichnung, ihren Kontext und ihre Unterhaltungen.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Das Anmelde-Popup wurde blockiert. Bitte Popups erlauben und erneut versuchen.“ | Der Browser hat das Microsoft-Fenster blockiert. | Pop-ups für LeoFlex erlauben, erneut „Bei Microsoft anmelden“. |
| „Need admin approval“ im Microsoft-Fenster | Die Organisation erlaubt keine Zustimmung durch Benutzer. | [Administratorzustimmung](#administratorzustimmung) einholen. |
| „Microsoft-365-Postfach konnte nicht verbunden werden.“ | Die Anmeldung wurde abgebrochen oder abgelehnt. | Erneut versuchen; das Fenster nicht vorzeitig schließen. |
| „Sie dürfen aus diesem Postfach nicht lesen oder senden. Bitte „Senden als"/„Vollzugriff" im Microsoft-365-Admin-Center erteilen.“ | Dem Konto fehlen Rechte am freigegebenen Postfach. | [Geteiltes Postfach freigeben](#geteiltes-postfach-freigeben), dann erneut „Testen & aktivieren“. |
| „Dieses freigegebene Postfach existiert nicht. Bitte die Adresse prüfen.“ | Tippfehler in der Adresse oder kein Postfach dieser Organisation. | Adresse prüfen. |
| „Die Microsoft-365-Anmeldung ist abgelaufen. Bitte das Postfach neu verbinden.“ | Microsoft hat die Anmeldung beendet. | [Neu anmelden](#neu-anmelden). |
| „Administratorzustimmung fehlgeschlagen oder abgebrochen.“ | Das Konto ist kein Administrator, oder das Fenster wurde geschlossen. | Mit einem Konto mit einer der genannten Rollen wiederholen. |

## Was diese Funktion nicht tut

- LeoFlex richtet keine Rechte in Microsoft 365 ein und legt keine Postfächer an.
- LeoFlex speichert kein Kennwort des Microsoft-Kontos; die Anmeldung geschieht nur im Fenster von Microsoft.
- Die Zustimmung lässt sich in LeoFlex nicht zurücknehmen; das geschieht im Microsoft Entra Admin Center unter den
  Berechtigungen der Anwendung.

## Verwandte Seiten

- [Einstellungen](settings.md) – Karte, Menü, Einmalcode
- [E-Mail verbinden](connect-email.md) – Postfächer anderer Anbieter
- [Posteingang](inbox.md) – wo die Mails erscheinen
