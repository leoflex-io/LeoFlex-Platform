---
titel: Supportanfrage senden
kurzfassung: Den LeoFlex-Support aus dem Dashboard anschreiben – über das Hilfe-Menü oder aus dem roten Fehlerdialog, mit markiertem Screenshot – und Anfragen und Antworten auf der Seite „Support“ verfolgen.
description: "Supportanfrage an LeoFlex senden: über das Hilfe-Menü oder den roten Fehlerdialog, mit markiertem Screenshot, und Anfragen auf der Seite „Support“ verfolgen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Supportanfrage senden

Eine Supportanfrage geht aus dem Dashboard direkt in das Ticketsystem des LeoFlex-Supports. Absender ist der angemeldete
Benutzer; Name und E-Mail-Adresse kommen aus der Anmeldung. Ein Screenshot der Seite lässt sich aufnehmen, zuschneiden
und markieren, ohne das Dashboard zu verlassen.

## Voraussetzungen

- Angemeldet im Dashboard, siehe [Anmelden](../getting-started/sign-in.md). Jeder Benutzer kann Anfragen senden.
- Nicht in den Seiten, die LeoFlex in apaleo zeigt: dort gibt es weder das Hilfe-Menü noch „Support erhalten“. Dann im
  Dashboard unter `https://app.leoflex.io` schreiben oder an `support@leoflex.io`.

## Anfrage über das Hilfe-Menü

1. Rechts oben das Fragezeichen anklicken, dann „Support anfragen“. Die Tastenkombination Strg + Alt + S (am Mac
   Cmd + Option + S) öffnet den Dialog von jeder Seite aus.
2. „Betreff“ ausfüllen (Rahmen 1).
3. „Nachricht“ ausfüllen (Rahmen 2).
4. Bei Bedarf Dateien anhängen oder einen Screenshot aufnehmen (Rahmen 3), siehe [Screenshot aufnehmen und markieren](#screenshot-aufnehmen-und-markieren).
5. Die Anhänge prüfen (Rahmen 4). Das Kreuz am Anhang entfernt ihn wieder.
6. „Bestätigen“ anklicken (Rahmen 5).

![Der Dialog „Support anfragen“ mit ausgefülltem Betreff „Channel Manager: Verfügbarkeit bei Airbnb fehlt“ (Rahmen 1) und Nachricht (Rahmen 2). Rahmen 3 markiert „Dateien auswählen“ und „Screenshot aufnehmen“, Rahmen 4 den angehängten Screenshot „leoflex-support-1795770960000.png“, Rahmen 5 „Bestätigen“. Darunter der Hinweis zu Sprachen, Erreichbarkeit und Speicherort.](bilder/support-dialog.png)

| Feld | Pflicht | Werte | Bedeutung |
| --- | --- | --- | --- |
| Betreff | ja | Text | Wird der Titel des Tickets. Tipp: Modul und Thema, z. B. „Channel Manager: Verfügbarkeit bei Airbnb fehlt“. |
| Nachricht | ja | Text, mehrzeilig | Was geschehen ist. Tipp: Hotel, Reservierungs- oder Buchungsnummer, Uhrzeit, was erwartet wurde und was stattdessen geschah. |
| Dateien auswählen | nein | beliebige Dateien, mehrere | Hängt Dateien vom Computer an, etwa ein PDF der Buchungsbestätigung. |
| Screenshot aufnehmen | nein | – | Nimmt die geöffnete Seite auf, siehe unten. |

„Bestätigen“ ist grau, solange Betreff oder Nachricht leer sind.

## Screenshot aufnehmen und markieren

1. Im Dialog „Screenshot aufnehmen“ anklicken. Der Dialog tritt zurück, LeoFlex nimmt die geöffnete Seite auf und zeigt
   „Bildbereich auswählen“ (Rahmen 1).
2. Mit gedrückter Maustaste den Bereich aufziehen, den der Support sehen soll. Beim Loslassen übernimmt LeoFlex den
   Ausschnitt. „Auswahl abbrechen“ (Rahmen 2) führt ohne Screenshot zurück.

   ![Die aufgenommene Seite „Module“, abgedunkelt, darüber „Bildbereich auswählen – Ziehen Sie mit der Maus den Bereich auf, der als Screenshot in den Support-Fall übernommen werden soll.“ Rahmen 1 markiert diese Überschrift, Rahmen 2 „Auswahl abbrechen“ rechts oben.](bilder/support-screenshot-area.png)

3. Im Dialog „Screenshot prüfen und markieren“ ein Werkzeug wählen (Rahmen 1) und die Stelle markieren.
4. „Screenshot übernehmen“ anklicken (Rahmen 3). Der Screenshot hängt mit den Markierungen am Dialog „Support anfragen“.
   „Neu auswählen“ (Rahmen 2) nimmt die Seite noch einmal auf.

   ![Der Dialog „Screenshot prüfen und markieren“ mit dem Ausschnitt der Modulliste. Die Zeile „Channel Manager – Alpenblick Salzburg“ ist mit dem Werkzeug „Rahmen“ rot gestrichelt umrandet. Rahmen 1 markiert die Werkzeuge Auswahl, Stift, Pfeil, Rahmen und Text, Rahmen 2 „Neu auswählen“, Rahmen 3 „Screenshot übernehmen“.](bilder/support-screenshot-mark.png)

| Werkzeug | Wirkung |
| --- | --- |
| Auswahl | Eine Markierung anklicken, verschieben oder an den Punkten in der Größe ändern. |
| Stift | Freihand zeichnen. |
| Pfeil | Einen Pfeil auf die Stelle ziehen. |
| Rahmen | Einen Rahmen um die Stelle ziehen. |
| Text | Einen Text in das Bild schreiben. |
| Lupe mit Minus und Plus | „Verkleinern“ und „Vergrößern“ der Ansicht; das Bild selbst bleibt gleich. |
| Pfeile nach links und rechts | „Zurück“ und „Wiederholen“ des letzten Schritts. |
| Radierer | „Löschen“ der gewählten Markierung. |

Der Screenshot zeigt, was auf der Seite steht, auch Namen von Gästen. Nur den Bereich auswählen, den der Support für die
Frage braucht.

## Anfrage aus dem roten Fehlerdialog

Meldet LeoFlex einen Fehler im roten Dialog „Es ist ein Fehler aufgetreten“, schickt „Support erhalten“ die Angaben des
Fehlers gleich mit.

1. Im Fehlerdialog „Support erhalten“ anklicken. Was der Dialog zeigt: [Fehlercodes](error-codes.md).
2. Der Dialog „Support anfragen“ öffnet sich ausgefüllt: Betreff mit dem Fehlercode (Rahmen 1), in der Nachricht
   Meldung, Code, Endpunkt, Sitzungscode und Status (Rahmen 2), als Anhang ein Bild des Fehlerdialogs (Rahmen 3).
3. In der Nachricht ergänzen, was vor dem Fehler getan wurde, z. B. „Tarif gespeichert“.
4. „Bestätigen“ anklicken.

![Der Dialog „Support anfragen“, aus dem Fehlerdialog geöffnet. Rahmen 1 markiert den Betreff „Es ist ein Fehler aufgetreten: E203“, Rahmen 2 die Nachricht mit Meldung, Code E203, Endpunkt, Sitzungscode und Status 502, Rahmen 3 den Anhang „leoflex-api-error-1795770960000.png“.](bilder/support-from-error.png)

## Ergebnis

Nach „Bestätigen“ zeigt der Dialog „Vielen Dank für Ihre Anfrage.“ und die Ticket-Nummer. „Schließen“ beendet den Dialog.

![Der Dialog „Support anfragen“ nach dem Senden: grüner Haken, „Vielen Dank für Ihre Anfrage. Ihre Anfrage wurde der Ticket-Nummer 26126 zugewiesen.“ und die Schaltfläche „Schließen“.](bilder/support-submitted.png)

Das Ticket liegt im Ticketsystem Zammad des LeoFlex-Supports, auf Servern in Österreich. Es erscheint auf der Seite
„Support“. Antwortet der Support, meldet die Glocke „Antwort auf Support-Ticket“; welche Benachrichtigungen ankommen,
regelt [Benachrichtigungen](../account/notifications.md).

## Die Seite „Support“

In der Navigation des Accounts „Support“ anklicken. Die Seite zeigt alle Supportanfragen des Accounts, auch die anderer
Benutzer.

![Die Seite „Support“ mit drei Tickets. Rahmen 1 markiert die Registerkarten „Offen“ und „Geschlossen“, Rahmen 2 die Liste mit dem Suchfeld „Tickets durchsuchen“ und den Tickets #26121 (Neu) und #26114 (In Bearbeitung), Rahmen 3 den Verlauf des Tickets #26114 mit dem Anhang und der Antwort von LeoFlex Support, Rahmen 4 das Antwortfeld „Nachricht“ mit „Dateien auswählen“ und „Antwort senden“, Rahmen 5 die Schaltfläche „Neuer Supportfall“.](bilder/support-page.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Offen, Geschlossen | Filtert die Liste nach dem Status der Tickets. Die Zahl neben „Support“ nennt alle Tickets. |
| 2 | Ticketliste | Betreff, Nummer, die letzte Nachricht, Status und Zeit. „Tickets durchsuchen“ filtert nach Text. Ein Klick öffnet das Ticket. |
| 3 | Verlauf | Alle Nachrichten des Tickets mit Absender und Zeit. Ein Bild im Anhang zeigt eine Vorschau; der Pfeil nach unten lädt den Anhang herunter. Wo angeboten, übersetzt „Übersetzen“ eine Nachricht in die Sprache des Dashboards; „Original anzeigen“ stellt sie wieder her. |
| 4 | Antwort | „Nachricht“ ausfüllen, bei Bedarf „Dateien auswählen“, dann „Antwort senden“. Die Antwort landet im selben Ticket. |
| 5 | Neuer Supportfall | Öffnet den Dialog „Support anfragen“ für ein neues Ticket. |

| Status | Bedeutung |
| --- | --- |
| Neu | Das Ticket ist eingegangen, noch nicht bearbeitet. |
| In Bearbeitung | Der Support arbeitet daran oder wartet auf eine Antwort. |
| Geschlossen | Das Ticket ist erledigt. Es lässt sich nicht mehr beantworten: „Dieses Ticket ist bereits geschlossen. Neue Antworten sind hier nicht mehr möglich.“ Für eine neue Frage „Neuer Supportfall“. |

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die Support-Anfrage konnte nicht gesendet werden. Bitte versuchen Sie es erneut.“ | Das Ticketsystem war nicht erreichbar. Der Text bleibt im Dialog stehen. | Erneut „Bestätigen“. Hilft das nicht, den Text kopieren und an `support@leoflex.io` schreiben. |
| „Der Screenshot der aktuellen Ansicht konnte nicht erstellt werden.“ | Der Browser konnte die Seite nicht aufnehmen. | Die Seite neu laden und noch einmal versuchen, oder ein Bildschirmfoto des Computers über „Dateien auswählen“ anhängen. |
| „Die Ticketliste konnte nicht geladen werden.“ | Das Ticketsystem war nicht erreichbar. | Später erneut öffnen. Den Zustand zeigt [status.leoflex.io](https://status.leoflex.io). |

## Was diese Funktion nicht tut

- Kein Ticket schließen: das erledigt der Support.
- Keinen Zugang für den Support freigeben. Soll der Support im Account nachsehen, erteilt ein Account-Administrator dafür
  eine Freigabe, siehe [Support-Freigaben](../account/support-access.md).
- Keine Antwort in Echtzeit: der Support antwortet im Ticket, Montag bis Freitag von 08:00 bis 21:00 Uhr (MEZ).

## Verwandte Seiten

- [Fehlercodes](error-codes.md) – was die Angaben im roten Fehlerdialog bedeuten
- [Support-Freigaben](../account/support-access.md) – dem Support Einblick in den Account geben
- [Die Oberfläche](../getting-started/interface.md) – das Hilfe-Menü in der Kopfleiste
