---
titel: Protokoll der Smart Locks
kurzfassung: Unter „Protokolle“ › „Smart Locks“ jeden Vorgang an einem Schloss nachlesen – wer oder was ihn auslöste, mit welchem Ergebnis und welchem Fehlertext – und nach Auftrag, Hersteller oder Ergebnis filtern.
description: "Protokoll der Smart Locks: jeder Vorgang mit Auslöser, Ergebnis und Fehlertext, auch angezeigte Notfallcodes; nach Auftrag, Hersteller oder Ergebnis filtern."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Protokoll der Smart Locks

Das Protokoll hält jeden Schritt fest, den LeoFlex an einem Schloss ausführt: Auftrag angelegt, Ausführung gestartet,
Code erstellt, Code gelöscht, Fehler. Auch jede Anzeige eines Notfallcodes steht darin, mit dem Namen des Benutzers.
Es beantwortet die Frage, warum ein Code fehlt oder wer einen Notfallcode gesehen hat.

## Voraussetzungen

- Smart Locks ist für das Hotel gebucht.
- Der Benutzer ist in apaleo Account-Administrator.

## Schritte

1. Im Kontext des Hotels „Protokolle“ › „Smart Locks“ öffnen.
2. Im Suchfeld „Suche nach Reservierung, Gerät oder Ereignis“ (Rahmen 1) eine Reservierungsnummer oder einen
   Schlossnamen eingeben.
3. Über „Filter“ (Rahmen 2) nach „Provider“ (NUKI, Tedee) oder „Ergebnis“ („Erfolgreich“, „Fehler“) einschränken.

![Das Protokoll der Smart Locks. Rahmen 1 markiert das Suchfeld, Rahmen 2 die Schaltfläche „Filter“, Rahmen 3 das Ergebnis „Fehler“ des neuesten Eintrags für den Skiraum. Weitere Einträge: Zimmer 109 „Fehler“, Zimmer 103 „Erfolgreich“ mit „Ausgelöst von Lena Moser“, Codes erstellt und gelöscht für Zimmer 101, 103 und 107.](bilder/logs-overview.png)

Der neueste Eintrag steht oben. Das Ergebnis (Rahmen 3) ist „Erfolgreich“ oder „Fehler“.

## Spalten

| Spalte | Inhalt |
| --- | --- |
| Zeitpunkt | Datum und Uhrzeit des Vorgangs. |
| Ziel | Das Schloss, darunter der Hersteller. |
| Vorgang | Was geschah, siehe Tabelle unten. |
| Job | Die gekürzte Kennung des Auftrags aus der [Aufgabenqueue](status.md), darunter der Lauf („Run …“). Ein Auftrag mit mehreren Versuchen hat mehrere Läufe. |
| Reservierung | Die Reservierungsnummer aus apaleo, darunter die Kennung des Zimmers. |
| Ergebnis | „Erfolgreich“ oder „Fehler“. |
| Details | Der Hinweis des Systems, oft auf Englisch und mit dem Fehlertext des Herstellers. Hat eine Person den Vorgang ausgelöst, steht darunter „Ausgelöst von …“. Ein langer Text öffnet sich über die Schaltfläche mit der Lupe im Dialog „Details“. |

„Vorgang“, „Job“ und „Reservierung“ klappt bei üblicher Fensterbreite der Pfeil links in der Zeile auf.

![Die aufgeklappte Zeile des Eintrags für Zimmer 109 mit Ergebnis „Fehler“ und dem Text „Queued job execution failed. Tedee: 428 Lock is disconnected.“; darunter „Vorgang: Ausführung fehlgeschlagen“, „Job“ mit gekürzter Kennung und Lauf, „Reservierung: MUSTER07-1“ mit „INN-109“.](bilder/logs-row-detail.png)

## Vorgänge

| Vorgang | Bedeutung |
| --- | --- |
| Job erstellt | LeoFlex hat einen Auftrag angelegt, etwa nach einer neuen Reservierung. |
| Ausführung gestartet | Ein Versuch des Auftrags beginnt. |
| Ausführung abgeschlossen | Der Versuch ist gelungen. |
| Ausführung fehlgeschlagen | Der Versuch ist gescheitert; die Details nennen den Grund. |
| Wiederholung geplant | Nach dem Fehlschlag ist der nächste Versuch geplant. |
| Job abgebrochen | Der Auftrag wurde abgebrochen, etwa weil die Reservierung storniert ist oder das Schloss ausgeschaltet wurde. |
| Verbindung nicht gefunden | Die Verbindung des Schlosses besteht nicht mehr. |
| Code erstellt, Code aktualisiert, Code gelöscht | Das Schloss hat den Code angenommen, geändert oder entfernt. |
| Code-Löschung übersprungen | Der Code war schon weg oder ist gegen Löschen geschützt. |
| Notfall-Code angezeigt | Jemand hat einen Notfallcode angezeigt; „Ausgelöst von“ nennt den Benutzer. |
| Code-Löschung angefordert | LeoFlex hat das Schloss angewiesen, den Code zu löschen; die Prüfung folgt. |
| Code-Löschung fehlgeschlagen | Das Löschen ließ sich auch nach mehreren Prüfungen nicht bestätigen. |
| Code mit dem Schloss abgeglichen | Das Schloss hatte eine Änderung nicht bestätigt; LeoFlex hat den Code am Schloss gefunden und angeglichen. |
| Gastcode angefragt, vorbereitet, freigegeben, zugestellt | Die Schritte, mit denen der KI-Concierge einem geprüften Gast seinen Code schickt. |
| Gastcode abgelehnt, Versand des Gastcodes abgelehnt | Der KI-Concierge durfte den Code nicht herausgeben, etwa weil der Gast nicht geprüft ist. |
| Zustellung des Gastcodes fehlgeschlagen | Der Kanal hat die Nachricht mit dem Code nicht angenommen. |
| Hilfe bei nicht funktionierendem Code begonnen, Ersatzcode angefordert, Ersatzcode eingerichtet, Notfall-Code für den Gast abgerufen | Ein Gast meldet, dass sein Code nicht funktioniert; der KI-Concierge gibt ihm einen Notfallcode oder einen neuen Code. |
| An das Team übergeben | Der KI-Concierge hat den Fall an das Team übergeben. |

## Vom Auftrag ins Protokoll

In der [Aufgabenqueue](status.md) führt „Zum Protokoll“ im Menü eines Auftrags hierher. Das Protokoll zeigt dann nur
die Einträge dieses Auftrags; über der Tabelle steht der Filter als Chip „Job: …“. Das Kreuz am Chip hebt ihn auf.

## Aufbewahrung

Einträge bleiben eine begrenzte Zeit im Protokoll. Erfolgreiche Einträge löscht LeoFlex früher als Fehler. Die Fristen
legt LeoFlex fest.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Noch keine Einträge vorhanden.“ | Noch kein Vorgang an einem Schloss. | – |
| „Keine Protokolleinträge für die aktuellen Filter gefunden.“ | Suche oder Filter schließen alles aus. | „Alle Filter entfernen“. |
| „Protokoll konnte nicht geladen werden.“ | Die Verbindung zu LeoFlex ist unterbrochen. | „Erneut versuchen“. |

## Was diese Funktion nicht tut

- Sie zeigt keine PIN-Codes, auch nicht bei „Notfall-Code angezeigt“.
- Sie protokolliert keine Öffnungen der Tür durch den Gast; die stehen in der App des Herstellers.
- Einträge lassen sich nicht ändern oder löschen.

## Verwandte Seiten

- [Status](status.md) – die Aufträge hinter den Einträgen
- [Codes](codes.md) – Reservierungs-, Notfall- und Housekeeping-Codes
