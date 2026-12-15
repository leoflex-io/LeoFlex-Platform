---
titel: Messaging in apaleo
kurzfassung: Messaging in apaleo einblenden – den Posteingang als App „Nachrichten“ im apaleo-Account-Menü und die Konversation als Reiter auf der Reservierung; aktivieren, Zugriff nach apaleo-Rollen, Bedienung in apaleo.
description: "Messaging in apaleo einblenden: Posteingang als App „Nachrichten“ im Account-Menü, Konversation als Reiter auf der Reservierung, Zugriff nach apaleo-Rollen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-14
---

# In apaleo

Die Rezeption arbeitet meist in apaleo. Messaging lässt sich dort an zwei Stellen einblenden, damit niemand für eine
Antwort an den Gast in LeoFlex wechseln muss:

| Einbindung | In apaleo | Inhalt |
| --- | --- | --- |
| „Posteingang im apaleo-Account-Menü“ | App „Nachrichten“ im Account-Menü | Der ganze Posteingang mit den Reitern „Konversationen“ und „Archiv“ |
| „Konversation als Reiter auf der Reservierung“ | Reiter „Nachrichten“ auf jeder Reservierung | Die Unterhaltungen dieser Buchung |

Beide gelten für alle Hotels des Accounts, auch für Hotels, die später dazukommen.

## Voraussetzungen

- Messaging ist für den Account gebucht; der Benutzer ist Account-Administrator in LeoFlex.

## Einbindung aktivieren

1. Im Kontext „Account“ **Einstellungen › Messaging** öffnen, Reiter „apaleo-Einbindung“.
2. Auf der Karte der Einbindung das Menü (drei Punkte) öffnen und „Aktivieren“ wählen.
3. Im Dialog „Zugriff auf …“ die apaleo-Rollen wählen, die die Einbindung sehen, und „Speichern“ anklicken.

![Der Reiter „apaleo-Einbindung“ mit zwei Karten: „Posteingang im apaleo-Account-Menü“ („Aktiv“, „Zugriff: Alle Rollen“) und „Konversation als Reiter auf der Reservierung“ („Aktiv“, „Zugriff: Front Desk, Front Desk Senior, Reservation Manager“), jeweils mit einem Menü aus drei Punkten.](bilder/apaleo-settings.png)

Die Karte zeigt danach „Aktiv“ und unter „Zugriff“, welche Rollen die Einbindung sehen. Eine neue Einbindung erscheint
in apaleo nach dem Neuladen der Seite.

| Eintrag im Menü | Wann | Wirkung |
| --- | --- | --- |
| „Aktivieren“ | Einbindung nicht aktiv | Öffnet den Dialog „Zugriff auf …“ und meldet die Einbindung bei apaleo an. |
| „Zugriff bearbeiten“ | Einbindung aktiv | Ändert die Rollen. |
| „Deaktivieren“ | Einbindung aktiv | Entfernt die Einbindung aus apaleo. Nachrichten und Unterhaltungen bleiben in LeoFlex. |

## Zugriff nach Rollen

![Der Dialog „Zugriff auf Konversation als Reiter auf der Reservierung“ mit dem Hinweis „Legen Sie fest, welche apaleo-Rollen die Einbindung sehen. …“, dem Schalter in der Kopfzeile „Rolle“ (aus) und den Rollen Account Admin, Property Admin, Reservation Manager (an), Front Desk (an), Front Desk Senior (an) und Revenue Manager, darunter „Schließen“ und „Speichern“.](bilder/apaleo-access.png)

| Schalter | Wirkung |
| --- | --- |
| Schalter in der Kopfzeile „Rolle“ | An: Alle Rollen sehen die Einbindung; die Schalter darunter sind dann grau. |
| Schalter einer Rolle | Nur die eingeschalteten Rollen sehen die Einbindung. |

Die Liste zeigt die Rollen, die es im apaleo-Account gibt. Typisch: den Reiter auf der Reservierung für Front Desk,
Front Desk Senior und Reservation Manager, den ganzen Posteingang für alle, die Gästen antworten.

## In apaleo: Posteingang

In apaleo das Account-Menü öffnen und die App „Nachrichten“ wählen.

![Die App „Nachrichten“ in apaleo mit den Reitern „Konversationen“ und „Archiv“, dem Suchfeld „Konversationen durchsuchen“, der Liste der Unterhaltungen (Sophie Martin, Max Mustermann, Jan Novák, James Miller, Giulia Rossi, Erika Musterfrau) mit Kanal, Hotel und Zahl der ungelesenen Nachrichten und unten „Neue E-Mail“. Rechts „Wählen Sie links eine Konversation, um die Nachrichten anzuzeigen.“](bilder/apaleo-account-menu.png)

Die App ist der [Posteingang](inbox.md) von LeoFlex ohne den Reiter „Postfach-Explorer“. Antworten, Archivieren,
Buchung verbinden und neue E-Mail funktionieren wie dort, siehe [Unterhaltung](conversation.md).

## In apaleo: Reiter auf der Reservierung

In apaleo eine Reservierung öffnen und den Reiter „Nachrichten“ wählen.

![Der Reiter auf der Reservierung von Sophie Martin: oben links der Pfeil zum Aufklappen der Liste, daneben „Sophie Martin“ mit „WhatsApp (WhatsApp Alpenblick) · +43 660 000 00 10“, rechts das Hotel „Alpenblick Innsbruck“ und „Konversation archivieren“. Darunter der Verlauf mit der Frage des Gastes und zwei Antworten von Lena Moser und unten das Antwortfeld mit „KI einschalten“, „Anhänge hinzufügen“ und „Antwort senden“.](bilder/apaleo-reservation-tab.png)

Der Reiter zeigt nur die Unterhaltungen der Buchung, zu der die Reservierung gehört: die des Gastes und die
E-Mail-Unterhaltungen, die ein Mitarbeiter mit der Buchung verbunden hat. Die neueste öffnet sich sofort. Der Pfeil
oben links klappt die Liste aller Unterhaltungen dieser Buchung auf.

Hat der Gast nie geschrieben, steht „Keine Konversation“ mit „Zu dieser Reservierung hat der Gast bisher nicht
geschrieben.“ Das ist der Normalfall, kein Fehler.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die Integration konnte nicht aktiviert werden.“ | apaleo hat die Anmeldung abgelehnt. | Später erneut versuchen; bleibt es, unter „Account“ › [„apaleo Berechtigungen“](../account/apaleo-permissions.md) prüfen, ob die App des Tarifs verbunden ist. |
| „Die apaleo-Sitzung passt nicht zum angemeldeten LeoFlex-Konto. Bitte in apaleo neu laden.“ | apaleo und LeoFlex gehören zu unterschiedlichen Accounts, oder die Sitzung ist abgelaufen. | Die Seite in apaleo neu laden. |
| „Die Nachrichten konnten nicht geladen werden.“ | LeoFlex war kurz nicht erreichbar. | Die Seite in apaleo neu laden. |
| „Zu diesem Aufruf wurde keine Reservierung übergeben.“ | apaleo hat die Einbindung ohne Reservierung geöffnet. | Die Reservierung in apaleo erneut öffnen. |
| Die App oder der Reiter fehlt in apaleo | Die Einbindung ist nicht aktiv, die Rolle des Benutzers ist nicht freigegeben, oder apaleo wurde seither nicht neu geladen. | Karte und Zugriff prüfen, apaleo neu laden. |

## Was diese Funktion nicht tut

- Die Einbindung zeigt keine Einstellungen von Messaging; die bleiben in LeoFlex.
- Eine Einbindung lässt sich nicht auf einzelne Hotels beschränken.

## Verwandte Seiten

- [Posteingang](inbox.md)
- [Unterhaltung](conversation.md)
- [Einstellungen](settings.md)
