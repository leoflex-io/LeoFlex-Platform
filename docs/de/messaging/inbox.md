---
titel: Posteingang
kurzfassung: Der Posteingang von Messaging – alle Unterhaltungen aus E-Mail, WhatsApp und den Portalen, Archiv, Suche, Hotel-Zuordnung, neue E-Mail und der Postfach-Explorer.
description: "Posteingang von Messaging: Unterhaltungen aus E-Mail, WhatsApp und Portalen, Archiv, ältere E-Mails laden, Hotel zuordnen, neue E-Mail und Postfach-Explorer."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Posteingang

Der Posteingang zeigt links alle Unterhaltungen des Accounts, die neueste oben, und rechts die geöffnete
Unterhaltung. Er liegt im Kontext „Account“ unter **Messaging › Postfach**.

## Voraussetzungen

- Das Modul Messaging ist für den Account gebucht.
- Mindestens eine Verbindung ist eingerichtet, siehe [Einstellungen](settings.md). Ohne Verbindung bleibt die Liste
  leer: „Es wurden noch keine Nachrichten erfasst.“
- Der Benutzer ist in apaleo Account-Administrator.

## Aufbau

![Der Posteingang mit der geöffneten WhatsApp-Unterhaltung mit Sophie Martin. Rahmen 1 markiert die Reiter „Konversationen“, „Archiv“ und „Postfach-Explorer“, Rahmen 2 das Suchfeld, Rahmen 3 die Zeile von Max Mustermann mit dem Hotel „Alpenblick Innsbruck“ und der Zahl 1, Rahmen 4 den Kopf der Unterhaltung, Rahmen 5 das Antwortfeld.](bilder/inbox-overview.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Reiter | „Konversationen“ zeigt die offenen Unterhaltungen, „Archiv“ die archivierten, „Postfach-Explorer“ die Ordner der verbundenen Postfächer. |
| 2 | Suche | „Konversationen durchsuchen“ filtert nach Name, Betreff und Nachrichtentext; Treffer sind hervorgehoben. |
| 3 | Zeile einer Unterhaltung | Kanal, Name, zweite Zeile, Vorschau, Zeitpunkt, Hotel und Zahl der ungelesenen Nachrichten. |
| 4 | Kopf der Unterhaltung | Name, Kanal und Absender, Info-Symbol, Hotel, Aktionen. Siehe [Unterhaltung](conversation.md). |
| 5 | Antwortfeld | Text, Anhänge, Übersetzen, KI-Schreibhilfe, Senden. Siehe [Unterhaltung](conversation.md#antworten). |

## Die Zeile einer Unterhaltung

| Teil | Bedeutung |
| --- | --- |
| Symbol links | Der Kanal: WhatsApp, Microsoft 365, IMAP oder das Portal (zum Beispiel „B.“ für Booking.com). Ein kleines Roboter-Zeichen am Symbol heißt: Der KI-Concierge beantwortet diese Unterhaltung gerade (nur Tarif „AI Concierge“). |
| Name | Der Gast, bei E-Mail der Absender. |
| Zweite Zeile | Bei WhatsApp und Portalen der Kanal, bei E-Mail die Bezeichnung der Verbindung, über die die Mail kam. |
| Dritte Zeile | Der Anfang der letzten Nachricht. |
| Zeitpunkt | Datum und Uhrzeit der letzten Nachricht. |
| Hotel | Das Hotel, dem die Unterhaltung zugeordnet ist. Fehlt es, gehört die Unterhaltung dem ganzen Account. |
| Zahl | Ungelesene Nachrichten, ab 100 als „99+“. Eine Zeile mit ungelesenen Nachrichten trägt links einen farbigen Rand. |

Eine Unterhaltung öffnen: die Zeile anklicken. Beim Öffnen gilt sie als gelesen.

## Archiv

„Konversation archivieren“ im Kopf einer Unterhaltung verschiebt sie in den Reiter „Archiv“.

| Kanal | Was „archivieren“ bewirkt | Zurückholen |
| --- | --- | --- |
| WhatsApp | Die Unterhaltung wird geschlossen. | Schreibt der Gast innerhalb des „Zeitfensters einer Konversation“ erneut, ist sie wieder offen. Danach beginnt eine neue Unterhaltung. |
| Portal | Die Unterhaltung wird geschlossen. | – |
| E-Mail | Nach der Rückfrage „Konversation archivieren?“ wandern die Mails in den Archivordner des Postfachs. | „Konversation aktivieren“ im Archiv |

Im Archiv bietet eine E-Mail-Unterhaltung zusätzlich „In den Papierkorb verschieben“, eine WhatsApp-Unterhaltung
„Konversation löschen“. Archivierte Unterhaltungen sind nur zu lesen; das Antwortfeld fehlt.

„Konversation löschen“ entfernt eine WhatsApp-Unterhaltung mit allen Nachrichten und Medien aus LeoFlex.
Innerhalb von 7 Tagen kann der LeoFlex-Support sie auf Anfrage wiederherstellen; danach ist sie endgültig gelöscht.
Beim Gast bleibt sie in WhatsApp bestehen.

WhatsApp-Unterhaltungen, die länger als das „Zeitfenster einer Konversation“ ruhen, wandern von selbst ins
Archiv, siehe [Einstellungen](settings.md#zeitfenster-einer-konversation).

## Ältere E-Mails laden

E-Mails liest LeoFlex bei jedem Öffnen direkt aus dem Postfach, nicht aus einer Kopie. Gelesen wird zunächst der
Zeitraum des „Zeitfensters einer Konversation“. Am Ende der Liste steht dann „Ältere laden“ mit dem Datum, bis zu
dem gelesen wurde; ein Klick oder das Scrollen bis zum Ende liest die nächsten vier Wochen. Ist der Anfang des
Postfachs erreicht, steht dort „Anfang des Postfachs erreicht“.

## Unterhaltung einem Hotel zuordnen

Eine Unterhaltung über eine Verbindung des ganzen Accounts gehört zunächst keinem Hotel. Die Zuordnung bestimmt,
welche Hotelangaben die [Signatur](signatures.md) füllt und welches Hotelwissen der KI-Concierge verwendet.

1. Die Unterhaltung öffnen.
2. Im Kopf auf die Hotel-Schaltfläche klicken. Ohne Zuordnung heißt sie „Hotel zuordnen“.
3. Das Hotel wählen, oder „Kontoweit (kein Hotel)“, um die Zuordnung zu lösen.

Portal-Unterhaltungen gehören immer zum Hotel ihres Channel Managers; ihr Hotel ist nur angezeigt, nicht wählbar.
Kommt eine Nachricht über eine Verbindung, die einem Hotel gehört, ist sie diesem Hotel sofort zugeordnet.

Wer einer nicht zugeordneten E-Mail- oder WhatsApp-Unterhaltung antwortet, sieht vor dem Senden die Frage
„Konversation einem Hotel zuordnen?“:

| Schaltfläche | Wirkung |
| --- | --- |
| „Zuordnen & senden“ | Ordnet die Unterhaltung dem gewählten Hotel zu und sendet. |
| „Ohne Zuordnung senden“ | Sendet kontoweit. |
| „Nicht mehr anzeigen“ | Die Frage erscheint in diesem Browser nicht mehr. |

## Neue E-Mail schreiben

1. Unten in der Liste „Neue E-Mail“ anklicken. Die Schaltfläche erscheint, sobald eine E-Mail-Verbindung aktiv ist.
2. Unter „Absender“ das Postfach wählen. Postfächer, die nicht aktiv sind, stehen ausgegraut mit ihrem Status da.
3. „Empfänger“ und „Betreff“ ausfüllen, bei Bedarf „CC-Empfänger“; „BCC“ blendet „BCC-Empfänger“ ein.
4. Den Text schreiben. Die Signatur steht schon darunter.
5. Unter „Anhänge“ Dateien hineinziehen oder auswählen: höchstens 5 Dateien, je höchstens 3 MB.
6. „Senden“ anklicken.

![Der Dialog „Neue E-Mail“ mit dem Feld „Absender“ (rezeption.innsbruck@example.com), den Feldern „Empfänger“, „CC-Empfänger“ mit der Schaltfläche „BCC“ und „Betreff“, dem Texteditor mit vorbelegter Signatur von Lena Moser für Alpenblick Innsbruck und dem Bereich „Anhänge“.](bilder/compose-email.png)

Die Mail erscheint danach als neue Unterhaltung im Posteingang.

## Postfach-Explorer

Der Reiter „Postfach-Explorer“ zeigt die verbundenen Postfächer wie ein E-Mail-Programm: links die Ordner
(„Posteingang“, „Entwürfe“, „Gesendet“, „Archiv“, „Junk-E-Mail“, „Gelöschte Elemente“ und eigene Ordner), daneben
die Nachrichten des Ordners, rechts die geöffnete Nachricht. Dort lassen sich Nachrichten verschieben, löschen,
als gelesen markieren und markieren. Der Reiter erscheint nur, wenn ein IMAP- oder Microsoft-365-Postfach verbunden
ist, und nicht in der Ansicht in apaleo.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Es wurden noch keine Nachrichten erfasst.“ | Keine Verbindung oder noch keine Nachricht. | Eine Verbindung einrichten, siehe [Einstellungen](settings.md). |
| „Keine Konversationen mit „…“ gefunden.“ | Der Suchbegriff passt auf keine Unterhaltung. | Suchbegriff kürzen; E-Mails werden im ganzen Postfach gesucht, WhatsApp und Portale in LeoFlex. |
| „Die Nachricht konnte nicht gesendet werden.“ | Der Kanal hat den Versand abgelehnt. | Die Verbindung unter [Einstellungen](settings.md) testen. |
| „Die Zuordnung ist fehlgeschlagen.“ | Die Zuordnung zum Hotel wurde nicht gespeichert. | Erneut versuchen; bleibt der Fehler, eine [Supportanfrage senden](../help/support-request.md). |

## Was diese Funktion nicht tut

- Der Posteingang speichert keine E-Mails. Sie bleiben im Postfach; eine Mail, die dort gelöscht wird, fehlt auch hier.
- Portal-Nachrichten lassen sich hier nicht löschen; ihr Verlauf liegt beim Portal.
- Unterhaltungen anderer Accounts erscheinen nie, auch nicht bei gleicher E-Mail-Adresse.

## Verwandte Seiten

- [Unterhaltung](conversation.md) – lesen, antworten, Status und Details
- [Einstellungen](settings.md) – Verbindungen und Zeitfenster
- [In apaleo](apaleo-tab.md) – der Posteingang als App in apaleo
