---
titel: WhatsApp verbinden
kurzfassung: Eine WhatsApp-Business-Nummer über die eigene Meta-App an Messaging anbinden – die fünf Werte und wo sie bei Meta stehen, das dauerhafte Zugriffstoken, was LeoFlex beim Verbinden prüft und einrichtet, gesperrte Nummern, Ändern mit Einmalcode.
description: "WhatsApp-Business-Nummer an Messaging anbinden: eigene Meta-App, fünf Werte, dauerhaftes Zugriffstoken, Webhook, gesperrte Nummern, Antworten nach 24 Stunden."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# WhatsApp verbinden

<img class="guide-logo" src="../../assets/logos/whatsapp.svg" alt="WhatsApp">

LeoFlex sendet und empfängt WhatsApp-Nachrichten über die WhatsApp Business Cloud API von Meta. Dafür braucht jedes
Hotel eine **eigene Meta-App** mit einer eigenen WhatsApp-Business-Nummer. In LeoFlex werden fünf Werte aus dieser App
eingetragen; den Webhook für eingehende Nachrichten richtet LeoFlex beim Verbinden selbst ein.

## Voraussetzungen

- Ein Business-Portfolio bei Meta (früher „Business Manager“) und Zugang zu [Meta for Developers](https://developers.facebook.com).
- Eine Telefonnummer für WhatsApp Business, die bei Meta hinzugefügt, bestätigt und für die Cloud API registriert ist.
  Eine Nummer, die noch in der WhatsApp-App auf einem Telefon läuft, lässt sich nicht ohne Weiteres verwenden; Meta
  beschreibt das in [Business phone numbers](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/registration).
- Die Auslastung lässt eine weitere WhatsApp-Verbindung zu, siehe [Einstellungen](settings.md#auslastung).
- Der Benutzer ist Account-Administrator.

## Die fünf Werte und wo sie stehen

| Feld in LeoFlex | Wo bei Meta | Beispiel |
| --- | --- | --- |
| „Telefonnummer-ID“ | App-Dashboard › „Anwendungsfälle“ › „Anpassen“ › „Schritt 2: Produktionseinrichtung“ › „Deine WhatsApp-Telefonnummer registrieren“, unter der Nummer „Telefonnummer-ID“ | `106540352242922` |
| „WhatsApp Business Account (WABA)-ID“ | Dieselbe Stelle, unter dem Namen des WhatsApp-Kontos „Messaging Account ID“ | `102290129340398` |
| „Zugriffstoken“ | Business-Einstellungen › „Systemnutzer“ › „Token generieren“, siehe [Zugriffstoken erzeugen](#zugriffstoken-erzeugen) | beginnt meist mit `EAA` |
| „Meta App-ID“ | App-Dashboard › „App-Einstellungen“ › „Allgemeines“, „App-ID“ | `1234567890123456` |
| „App-Secret“ | Dieselbe Seite, „App-Geheimcode“ › „Anzeigen“ | 32 Zeichen |

Die Telefonnummer-ID ist **nicht** die Telefonnummer selbst, sondern die Nummer, unter der Meta die Telefonnummer
führt. Die Beispiele sind erfunden; die Bilder zeigen ein Demo-Konto „Alpenblick Hotels GmbH“ mit diesen Werten.
Meta zeigt seine Seiten in der Sprache des Meta-Kontos; die Bezeichnungen hier sind die deutschen. Einzelne Stellen
zeigt Meta auch im deutschen Konto auf Englisch, etwa „Messaging Account ID“ oder „Create system user“. Die Bilder
zeigen Meta im November 2026; Meta baut seine Seiten immer wieder um.

## Meta-App einrichten

Die Schritte nach der Anleitung von Meta
([Get started](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started)):

1. [developers.facebook.com/apps](https://developers.facebook.com/apps) öffnen und „App erstellen“ anklicken.
2. Namen und E-Mail-Adresse eingeben, als Anwendungsfall „Über WhatsApp mit deinen Kunden in Kontakt treten“ wählen.
3. Das Business-Portfolio des Hotels wählen und die App anlegen.
4. In der App links „Anwendungsfälle“ öffnen und beim Anwendungsfall „Über WhatsApp mit deinen Kunden in Kontakt
   treten“ „Anpassen“ anklicken.
5. „Schritt 2: Produktionseinrichtung“ öffnen (Rahmen 1) und unter „Deine WhatsApp-Telefonnummer registrieren“ die
   eigene Geschäftsnummer hinzufügen und bestätigen. Die Testnummer unter „Schritt 1: Ausprobieren“ ist nur für
   Versuche gedacht.
6. Unter der Geschäftsnummer die „Telefonnummer-ID“ notieren (Rahmen 2), unter dem Namen des WhatsApp-Kontos die
   „Messaging Account ID“ (Rahmen 3). Die Messaging Account ID ist die WABA-ID.

![„Schritt 2: Produktionseinrichtung“ im App-Dashboard, Abschnitt „Deine WhatsApp-Telefonnummer registrieren“. Rahmen 1 markiert den Eintrag „Schritt 2: Produktionseinrichtung“ in der linken Liste, Rahmen 2 die Geschäftsnummer „+43 512 000000“ mit „Registriert“ und „Telefonnummer-ID: 106540352242922“, Rahmen 3 das WhatsApp-Konto „Alpenblick Hotels“ mit „Messaging Account ID: 102290129340398“.](bilder/meta-phone-number.png)

7. Links „App-Einstellungen“ › „Allgemeines“ öffnen (Rahmen 1).
8. Die „App-ID“ notieren (Rahmen 2). Den „App-Geheimcode“ zeigt Meta erst nach „Anzeigen“ (Rahmen 3); er ist das
   App-Secret.

![„App-Einstellungen“ › „Allgemeines“ im App-Dashboard. Rahmen 1 markiert „Allgemeines“ in der linken Liste, Rahmen 2 das Feld „App-ID“ mit 1234567890123456, Rahmen 3 das Feld „App-Geheimcode“ mit Punkten und der Schaltfläche „Anzeigen“.](bilder/meta-app-basic.png)

Die App sollte nur für LeoFlex verwendet werden: Meta kennt je App eine Webhook-Adresse für WhatsApp, und LeoFlex
setzt sie beim Verbinden auf sich.

## Zugriffstoken erzeugen

Ein Token, das unter „Schritt 1: Ausprobieren“ mit „Token generieren“ erzeugt wird, läuft nach 24 Stunden ab.
LeoFlex braucht ein **dauerhaftes Token eines Systembenutzers**. Nach der Anleitung von Meta
([Access tokens](https://developers.facebook.com/documentation/business-messaging/whatsapp/access-tokens)):

1. [business.facebook.com/settings](https://business.facebook.com/settings) öffnen, unter „Nutzer“ „Systemnutzer“
   wählen (Rahmen 1).
2. „Hinzufügen“ anklicken (Rahmen 2). Im Dialog unter „Name des Systemnutzers“ einen Namen eingeben, zum Beispiel
   „LeoFlex“, als „Systemnutzerrolle“ „Admin“ wählen und „Create system user“ anklicken.
3. Beim Systemnutzer das Menü (drei Punkte) öffnen und „Assets zuweisen“ wählen. Unter „Apps“ die App ankreuzen,
   unter „Uneingeschränkter Zugriff“ „App verwalten“ einschalten und „Assets zuweisen“ anklicken. Danach steht die
   App unter „Apps“ mit „Uneingeschränkter Zugriff“ (Rahmen 3).
4. Ebenso das WhatsApp-Konto des Hotels zuweisen, und zwar zweimal mit „Assets zuweisen“:
   - unter „WhatsApp-Konten“ das Konto ankreuzen und „Nachrichten“ einschalten; „Telefonnummern (nur ansehen)“
     schaltet Meta selbst dazu;
   - unter „Messaging accounts“ › „Linked accounts“ dasselbe Konto ankreuzen und „Nachrichtenvorlagen (ansehen und
     verwalten)“ einschalten.

   Danach steht das Konto unter „WhatsApp accounts“ und unter „Messaging accounts“ (Rahmen 4). Eine kommende Version
   von LeoFlex legt mit dem Recht an den Nachrichtenvorlagen selbst Vorlagen an, um nach Ablauf des Antwortfensters
   um eine Antwort zu bitten. Wer das Recht gleich setzt, muss später nichts ändern.
5. „Token generieren“ anklicken (Rahmen 5). Unter „App auswählen“ die App wählen, „Weiter“, als Gültigkeit „Nie“
   wählen, „Weiter“.
6. Unter „Berechtigungen auswählen“ `whatsapp_business_messaging` und `whatsapp_business_management` ankreuzen, dazu
   `business_management`, wie Meta es empfiehlt. Hat die App den Anwendungsfall WhatsApp, sind die beiden
   WhatsApp-Berechtigungen schon angekreuzt.
7. „Token generieren“ anklicken und das Token kopieren. Meta zeigt es nur dieses eine Mal.

![Die Business-Einstellungen, Seite „Systemnutzer“ mit dem Systemnutzer „LeoFlex“ (Admin-Zugriff). Rahmen 1 markiert „Systemnutzer“ in der linken Liste, Rahmen 2 die Schaltfläche „Hinzufügen“, Rahmen 3 unter „Apps“ die App „Alpenblick LeoFlex“ mit „Uneingeschränkter Zugriff“, Rahmen 4 unter „WhatsApp accounts“ die Konten „Test WhatsApp Business Account“ und „Alpenblick Hotels“ mit „Eingeschränkter Zugriff (Telefonnummern (nur ansehen) and Nachrichten)“ und unter „Messaging accounts“ das Konto „Alpenblick Hotels“ mit „Eingeschränkter Zugriff (Nachrichtenvorlagen (nur ansehen) and Nachrichtenvorlagen (ansehen und verwalten))“, Rahmen 5 die Schaltfläche „Token generieren“.](bilder/meta-system-user.png)

Die Dialoge zu den Schritten 2 bis 7:

![Der Dialog „Create system user“. Rahmen 1 markiert „Name des Systemnutzers“ mit „LeoFlex“, Rahmen 2 „Systemnutzerrolle“ mit „Admin“, Rahmen 3 die Schaltfläche „Create system user“.](bilder/meta-system-user-add.png)

Schritt 2: Name (Rahmen 1), Rolle „Admin“ (Rahmen 2), dann „Create system user“ (Rahmen 3).

![Der Dialog „Zuweisungen verwalten“ der App „Alpenblick LeoFlex“. Rahmen 1 markiert „Uneingeschränkter Zugriff“ mit dem eingeschalteten Schalter „App verwalten“ – „Kann Rollen verwalten, App-Einstellungen ändern, die App testen und Analysen sehen.“](bilder/meta-assign-app.png)

Schritt 3: das Recht an der App, „App verwalten“ (Rahmen 1). Über „Verwalten“ neben der App lässt es sich später
prüfen und ändern.

![Der Dialog „Zuweisungen verwalten“ des WhatsApp-Kontos „+43 512 000000“. Unter „Eingeschränkter Zugriff“ ist „Telefonnummern (nur ansehen)“ ausgegraut eingeschaltet, „Telefonnummern (ansehen und verwalten)“ aus. Rahmen 1 markiert den eingeschalteten Schalter „Nachrichten“ – „Als das WhatsApp-Konto Nachrichten senden und beantworten“. Unter „Uneingeschränkter Zugriff“ ist „Alles“ aus.](bilder/meta-assign-whatsapp.png)

Schritt 4, erster Teil: das Recht am WhatsApp-Konto, „Nachrichten“ (Rahmen 1).

![Der Dialog „Zuweisungen verwalten“ des Messaging-Kontos „Alpenblick Hotels“. Unter „Eingeschränkter Zugriff“ ist „Nachrichtenvorlagen (nur ansehen)“ ausgegraut eingeschaltet. Rahmen 1 markiert den eingeschalteten Schalter „Nachrichtenvorlagen (ansehen und verwalten)“ – „Nachrichtenvorlagen erstellen, bearbeiten und löschen.“ Unter „Uneingeschränkter Zugriff“ ist „Alles“ aus.](bilder/meta-assign-messaging.png)

Schritt 4, zweiter Teil: das Recht am Messaging-Konto, „Nachrichtenvorlagen (ansehen und verwalten)“ (Rahmen 1).

![Der Dialog „Token generieren“, Schritt „Ablaufdatum festlegen“: „Wann soll das Token ablaufen?“. Rahmen 1 markiert die gewählte Option „Nie“, Rahmen 2 die Schaltfläche „Weiter“.](bilder/meta-token-expiry.png)

Schritt 5: Gültigkeit „Nie“ (Rahmen 1), dann „Weiter“ (Rahmen 2).

![Der Dialog „Token generieren“, Schritt „Berechtigungen zuweisen“, Liste „Berechtigungen auswählen“ mit „3 Optionen ausgewählt“. Rahmen 1 markiert die angekreuzten whatsapp_business_management und whatsapp_business_messaging, Rahmen 2 das angekreuzte business_management, Rahmen 3 die Schaltfläche „Token generieren“.](bilder/meta-token-permissions.png)

Schritte 6 und 7: die beiden WhatsApp-Berechtigungen (Rahmen 1), `business_management` (Rahmen 2), dann „Token
generieren“ (Rahmen 3).

LeoFlex braucht beide WhatsApp-Berechtigungen: `whatsapp_business_messaging` zum Senden,
`whatsapp_business_management` für die Prüfung der Nummer und das Abonnement der eingehenden Nachrichten.

## In LeoFlex verbinden

1. Im Kontext „Account“ **Einstellungen › Messaging** öffnen, Reiter „Verbindungen“.
2. „Verbindung hinzufügen“ anklicken und „WhatsApp“ wählen.
3. Unter „Allgemein“ eine „Bezeichnung“ eingeben, zum Beispiel „WhatsApp Alpenblick“, und den „Kontext“ wählen.
4. Unter „WhatsApp Business“ die beiden IDs und das Zugriffstoken eintragen (Rahmen 2).
5. Unter „Meta-App“ „Meta App-ID“ und „App-Secret“ eintragen (Rahmen 3).
6. „Verbinden“ anklicken (Rahmen 5). Die Schaltfläche wird erst aktiv, wenn alle Felder ausgefüllt sind.

![Der Dialog „WhatsApp Business verbinden“, oberer Teil. Rahmen 1 markiert den Einleitungssatz „Diese Werte stammen aus Ihrer Meta-App …“ mit dem Verweis „Schritt-für-Schritt-Anleitung öffnen“, Rahmen 2 den Abschnitt „WhatsApp Business“ mit „Telefonnummer-ID“, „WhatsApp Business Account (WABA)-ID“ und „Zugriffstoken“. Darüber „Bezeichnung“ und „Kontext“ (Gesamtes Konto).](bilder/connection-whatsapp.png)

![Der Dialog „WhatsApp Business verbinden“, unterer Teil. Rahmen 3 markiert „Meta App-ID“ und „App-Secret“, Rahmen 4 den Hinweis „Webhook-Abonnement erforderlich“ mit dem Verweis „Anleitung: WhatsApp Business Cloud API & Webhooks“, Rahmen 5 die Schaltfläche „Verbinden“.](bilder/connection-whatsapp-app.png)

Der Verweis in Rahmen 1 und der in Rahmen 4 führen auf diese Seite.

| Feld | Pflicht | Bedeutung |
| --- | --- | --- |
| „Bezeichnung“ | ja | Frei wählbarer Name in der Verbindungsübersicht und im Posteingang. |
| „Kontext“ | ja | „Gesamtes Konto“ oder ein Hotel, siehe [Kontext einer Verbindung](settings.md#kontext-einer-verbindung). |
| „Telefonnummer-ID“ | ja | Die ID der Geschäftsnummer bei Meta. Eine Nummer gehört zu genau einer Verbindung in LeoFlex. |
| „WhatsApp Business Account (WABA)-ID“ | ja | Das WhatsApp-Konto, zu dem die Nummer gehört. |
| „Zugriffstoken“ | ja | Das dauerhafte Token des Systembenutzers. Wird verschlüsselt gespeichert und nie wieder angezeigt. |
| „Meta App-ID“ | ja | Die App, auf der LeoFlex den Webhook einrichtet. |
| „App-Secret“ | ja | Damit richtet LeoFlex den Webhook ein und prüft, dass eingehende Nachrichten wirklich von Meta kommen. Wird verschlüsselt gespeichert und nie wieder angezeigt. |

## Was beim Verbinden geschieht

LeoFlex prüft die Angaben bei Meta, bevor es die Verbindung speichert:

1. Telefonnummer-ID und Zugriffstoken werden gegen die Nummer geprüft; LeoFlex liest die angezeigte Nummer und den
   Zustand der Nummer.
2. Ist die Nummer bei Meta gesperrt, bricht LeoFlex ab, siehe [Gesperrte Nummer](#gesperrte-nummer).
3. LeoFlex trägt seine Webhook-Adresse in der Meta-App ein. Meta ruft diese Adresse zur Bestätigung einmal auf.
4. LeoFlex abonniert das WhatsApp-Konto für eingehende Nachrichten.

Gelingt alles, steht die Verbindung sofort auf „Aktiv“; eine Test-Nachricht gibt es nicht. Die Karte zeigt unter
„Nummer“ die Telefonnummer, die Meta meldet. Schlägt ein Schritt fehl, legt LeoFlex nichts an und zeigt den Grund.

Danach eine Nachricht vom eigenen Telefon an die Geschäftsnummer senden: Sie erscheint nach wenigen Sekunden im
[Posteingang](inbox.md).

## Webhook

In der Meta-App ist nichts von Hand einzutragen. LeoFlex trägt beim Verbinden und bei jeder Änderung der Verbindung
die Webhook-Adresse, das Feld `messages` und das Abonnement des WhatsApp-Kontos selbst ein. Eine Adresse, die ein
anderes Programm vorher in der App hinterlegt hatte, wird dabei ersetzt.

## Gesperrte Nummer

Meta führt für jede Nummer einen Zustand, ob sie senden darf: verfügbar, eingeschränkt oder gesperrt
([Health status](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/health-status)).
Ist die Nummer, das WhatsApp-Konto, das Unternehmen oder die App gesperrt, aktiviert LeoFlex die Verbindung nicht. Die
Meldung beginnt mit „WhatsApp connection is blocked and was not activated.“ und nennt, was Meta gesperrt hat, mit dem
Code und dem Lösungsvorschlag von Meta.

Abhilfe: die Sperre im WhatsApp Manager von Meta beheben, etwa die Zahlungsmethode oder den Anzeigenamen, danach
erneut „Verbinden“. Eine eingeschränkte Nummer verbindet LeoFlex trotzdem.

## Verbindung bearbeiten

Ein neues Zugriffstoken, ein neues App-Secret oder eine andere Nummer brauchen keine neue Verbindung; die
Unterhaltungen bleiben.

1. Auf der Karte das Menü (drei Punkte) öffnen und „Einstellungen bearbeiten“ wählen.
2. Im Dialog „WhatsApp-Verbindung bearbeiten“ die Werte ändern. Ein gespeichertes Token und App-Secret erscheinen als
   Punkte; zum Ändern das Feld leeren und den neuen Wert eingeben. Ein unverändertes Feld behält den gespeicherten Wert.
3. „Speichern“ anklicken und mit dem Einmalcode bestätigen, siehe [Einmalcode](settings.md#einmalcode).

LeoFlex prüft die neuen Angaben bei Meta und richtet Webhook und Abonnement neu ein, bevor es speichert. Lehnt Meta
ab, bleibt die bisherige Verbindung unverändert.

„Verbindung testen“ im Menü wiederholt die Prüfung mit den gespeicherten Werten. Schlägt sie fehl, steht die Karte
auf „Neu verbinden“ und zeigt „The WhatsApp credentials could not be verified with Meta. Check the access token and
app secret.“; dann über „Einstellungen bearbeiten“ ein neues Token eintragen.

## Antworten nach 24 Stunden

WhatsApp erlaubt eine freie Antwort nur bis 24 Stunden nach der letzten Nachricht des Gastes. Die verbleibende Zeit
steht in den Konversationsdetails unter „Antwortfenster“, siehe [Unterhaltung](conversation.md#gruppen-der-ubersicht).
Danach lässt WhatsApp nur noch freigegebene Vorlagen zu, die LeoFlex nicht sendet.

## Häufige Fehler

Die Meldungen der Prüfung bei Meta erscheinen im Dialog „Es ist ein Fehler aufgetreten“ in englischer Sprache.

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „The WhatsApp phone number id or access token is invalid.“ | Die Telefonnummer-ID ist falsch, das Token abgelaufen oder ohne Zugriff auf die Nummer. | Telefonnummer-ID unter „Schritt 2: Produktionseinrichtung“ prüfen; ein dauerhaftes Token mit beiden WhatsApp-Berechtigungen erzeugen. |
| „WhatsApp connection is blocked and was not activated. …“ | Meta hat Nummer, Konto, Unternehmen oder App gesperrt. | Siehe [Gesperrte Nummer](#gesperrte-nummer). |
| „Meta refused to register the WhatsApp webhook …“ | Meta hat die Webhook-Adresse nicht angenommen, oder App-ID und App-Secret passen nicht zusammen. | App-ID und App-Secret prüfen; in der App muss das Produkt WhatsApp hinzugefügt sein. Hilft das nicht, den LeoFlex-Support fragen: Die Meldung nennt die Adresse, die Meta geprüft hat. |
| „The WhatsApp business account could not be subscribed for incoming messages. …“ | Die WABA-ID ist falsch, oder dem Token fehlt `whatsapp_business_management`. | WABA-ID prüfen; das Token mit beiden WhatsApp-Berechtigungen neu erzeugen. |
| „This WhatsApp number is already connected in LeoFlex. …“ | Die Nummer gehört schon zu einer anderen Verbindung. | Die andere Verbindung trennen oder diese bearbeiten. |
| „The WhatsApp connection limit is reached (…). …“ | Die Auslastung ist voll. | Eine Verbindung trennen oder ein weiteres Hotel aktivieren. |
| Nachrichten des Gastes kommen nicht an | Die Nummer ist bei Meta nicht für die Cloud API registriert, oder der Webhook wurde in der Meta-App geändert. | Registrierung bei Meta prüfen; „Einstellungen bearbeiten“ und speichern richtet den Webhook neu ein. |

## Was diese Funktion nicht tut

- LeoFlex legt keine Meta-App, keine Nummer und kein Token an; es gibt keine Anmeldung mit Facebook.
- LeoFlex registriert keine Nummer für die Cloud API und ändert keinen Anzeigenamen.
- LeoFlex sendet keine WhatsApp-Vorlagen und keine Werbenachrichten.
- Eine Nummer gehört zu genau einer Verbindung; dieselbe Nummer in zwei Accounts ist nicht möglich.

## Verwandte Seiten

- [Einstellungen](settings.md) – Karte, Menü, Kontext, Auslastung, Einmalcode
- [Unterhaltung](conversation.md) – Häkchen, Reaktionen, Medien, Antwortfenster
- [KI-Concierge](ai-concierge.md) – automatische Antworten auf WhatsApp
