---
titel: Protokoll von Messaging
kurzfassung: Das Protokoll von Messaging – die Aufgabenqueue mit den Aufträgen des KI-Concierge, ihrem Status und den Versuchen, und das Protokoll der Ereignisse mit Schweregrad und Ergebnis; Suche und Filter.
description: "Protokoll von Messaging: Aufgabenqueue mit den Aufträgen des KI-Concierge, Status und Versuchen, Ereignisse mit Schweregrad und Ergebnis, Suche und Filter."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Protokoll

Das Protokoll zeigt, was der KI-Concierge im Hintergrund erledigt hat und was dabei schiefging. Es liegt im Kontext
„Account“ unter **Protokolle › Messaging** und hat zwei Reiter: „Aufgabenqueue“ und „Protokoll“.

## Voraussetzungen

- Messaging ist gebucht; der Benutzer ist Account-Administrator.
- Aufträge entstehen nur mit dem Tarif „AI Concierge“.

## Reiter „Aufgabenqueue“

Jede Antwort und jede Storno-Abwicklung der KI ist ein Auftrag. Er wartet, läuft und endet mit einem Status.

![Der Reiter „Aufgabenqueue“ mit vier Aufträgen: „KI-Antwort (Hotel)“ für Alpenblick Salzburg „Abgeschlossen“ mit „Antwort an Jan Novák (WhatsApp)“, „KI-Antwort (Account)“ „Wiederholung geplant“ in Versuch 2 von 5 mit „apaleo hat die Verfügbarkeit nicht rechtzeitig geliefert.“, eine weitere „KI-Antwort (Hotel)“ und eine „Storno-Abwicklung“, beide „Abgeschlossen“. Oben das Suchfeld „Jobs suchen“, „Filter“ und „Aktualisieren“.](bilder/log.png)

| Spalte | Bedeutung |
| --- | --- |
| „Zeitpunkt“ | Wann sich der Auftrag zuletzt geändert hat. |
| „Hotel“ | Das Hotel der Unterhaltung; „Account“, wenn sie keinem Hotel zugeordnet ist. |
| „Jobtyp“ | Was der Auftrag tut, darunter „Versuch … von …“. |
| „Status“ | Wo der Auftrag steht, siehe unten. |
| „Details“ | Was erledigt wurde oder warum es scheiterte. |

| Jobtyp | Bedeutung |
| --- | --- |
| „KI-Antwort (Hotel)“ | Die KI beantwortet eine Nachricht in einer Unterhaltung, die einem Hotel zugeordnet ist. |
| „KI-Antwort (Account)“ | Ebenso für eine Unterhaltung ohne Hotel. |
| „Storno-Abwicklung“ | Ein Gast hat bei der KI eine Stornierung mit Gebühr bestätigt. Der Auftrag prüft, ob die Gebühr bezahlt ist, und storniert dann die Reservierung in apaleo. |

| Status | Bedeutung |
| --- | --- |
| „Ausstehend“ | Wartet auf die Bearbeitung. |
| „In Bearbeitung“ | Läuft gerade. |
| „✦ KI-Analyse“ | Die KI arbeitet an der Antwort. |
| „Wiederholung geplant“ | Ein Versuch scheiterte, etwa weil apaleo nicht rechtzeitig antwortete; LeoFlex versucht es später erneut. |
| „Abgeschlossen“ | Erledigt. |
| „Abgeschlossen (Warnung)“ | Erledigt, mit einem Hinweis in „Details“. |
| „Fehlgeschlagen“ | Alle Versuche scheiterten. Den Gast im Posteingang selbst beantworten. |
| „Abgebrochen“ | Der Auftrag wurde nicht zu Ende geführt, weil er nicht mehr nötig war. |

## Reiter „Protokoll“

Das Protokoll hält die Ereignisse fest, die bei den Aufträgen anfallen.

![Der Reiter „Protokoll“ mit drei Einträgen: „concierge.reply.sent“ für Alpenblick Salzburg, „Information“, „Erfolgreich“, „Die KI hat Jan Novák über WhatsApp geantwortet.“; „concierge.reply.retry“ für Account, „Warnung“, „Fehlgeschlagen“, „E203 – Antwort an James Miller verschoben: apaleo hat nicht rechtzeitig geantwortet.“; ein weiteres „concierge.reply.sent“ für Alpenblick Innsbruck.](bilder/log-entries.png)

| Spalte | Bedeutung |
| --- | --- |
| „Zeitpunkt“ | Wann das Ereignis eintrat. |
| „Hotel“ | Wie in der Aufgabenqueue. |
| „Ereignis“ | Die technische Bezeichnung des Ereignisses, zum Beispiel `concierge.reply.sent` für eine gesendete Antwort. |
| „Schweregrad“ | „Information“, „Warnung“ oder „Fehler“. |
| „Ergebnis“ | „Erfolgreich“ oder „Fehlgeschlagen“. |
| „Details“ | Die Meldung, bei einem Fehler mit Fehlercode voran, zum Beispiel „E203 – …“. |

## Suchen und filtern

Das Suchfeld („Jobs suchen“ bzw. „Protokoll durchsuchen“) sucht im Text der Einträge. „Filter“ öffnet je Reiter:

| Reiter | Filter |
| --- | --- |
| „Aufgabenqueue“ | „Status“, „Jobtyp“, „Zeitraum“ |
| „Protokoll“ | „Schweregrad“, „Ergebnis“, „Zeitraum“ |

Gesetzte Filter stehen als Chips über der Tabelle; das Kreuz am Chip entfernt einen, „Alle Filter entfernen“ alle.
„Aktualisieren“ rechts oben lädt die Liste neu.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Das Messaging-Protokoll konnte nicht geladen werden.“ | LeoFlex war kurz nicht erreichbar. | „Aktualisieren“ anklicken. |
| „Es wurden noch keine Messaging-Jobs eingereiht.“ | Die KI hat noch nichts beantwortet. | Kein Fehler; siehe [Wann die KI antwortet](ai-concierge.md#wann-die-ki-antwortet). |
| „Für die aktuellen Filter wurden keine Jobs gefunden.“ | Die Filter schließen alles aus. | „Alle Filter entfernen“. |
| Viele Aufträge „Fehlgeschlagen“ | Die KI erreicht apaleo nicht, oder eine Verbindung sendet nicht. | Den apaleo-Zugriff in den [Erweiterten Einstellungen](ai-concierge.md#erweiterte-einstellungen) und die [Verbindungen](settings.md) prüfen; die betroffenen Gäste im Posteingang selbst beantworten. |

## Was diese Funktion nicht tut

- Das Protokoll zeigt keine Nachrichten; die stehen im [Posteingang](inbox.md).
- Ein Auftrag lässt sich hier weder neu starten noch abbrechen.
- Antworten von Mitarbeitern erscheinen hier nicht.

## Verwandte Seiten

- [KI-Concierge](ai-concierge.md)
- [Reservierungen](reservations.md)
- [Posteingang](inbox.md)
