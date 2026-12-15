---
titel: API-Zugang
kurzfassung: Zugänge für eigene Programme an der LeoFlex-API anlegen, Berechtigungen und Laufzeit wählen, das Secret sichern, Zugänge sperren, prüfen und löschen.
description: "API-Zugang für eigene Programme anlegen: Client ID und Secret der LeoFlex-API, Scopes und Laufzeit, Secret sichern, Zugänge sperren, prüfen und löschen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# API-Zugang

Ein API-Zugang erlaubt einem eigenen Programm – etwa einem Reporting oder einem Check-in-Terminal –, die LeoFlex-API
zu nutzen. Jeder Zugang hat eine Client ID, ein Secret, eine Laufzeit und eine Liste von Berechtigungen (Scopes).
Diese Seite ist für Kunden mit eigener Technik; die Schnittstelle selbst beschreibt die „API Dokumentation“ im
Hilfe-Menü.

## Voraussetzungen

- Account-Administrator in apaleo.

## Die Seite

1. In der Navigation „API Zugang“ anklicken.

![Die Seite „API Zugang“ mit den Zugängen „Revenue-Reporting“ (aktiv, Ablauf 27.05.2027) und „Check-in-Terminal Lobby“ (inaktiv). Rahmen 1 markiert „Neuen API Zugang“, Rahmen 2 den Schalter „Aktiv“, Rahmen 3 das Menü mit den drei Punkten.](bilder/api-access-overview.png)

| Spalte | Bedeutung |
| --- | --- |
| API Zugang | Name des Zugangs, darunter die Client ID. |
| Berechtigungen | Die Scopes des Zugangs. |
| Zuletzt genutzt | Wann das Programm den Zugang zuletzt genutzt hat, oder „Noch nie genutzt“. |
| Ablauf | Ab diesem Tag gibt LeoFlex keine Tokens mehr aus; danach steht „Abgelaufen“. |
| Aktiv | Der Schalter sperrt den Zugang vorübergehend (Rahmen 2). |

Bei schmalem Fenster stehen „Berechtigungen“ und „Zuletzt genutzt“ hinter dem Pfeil links in der Zeile. Das Menü
(Rahmen 3) bietet „Bearbeiten“ (Name und Scopes), „Protokoll“ und „Löschen“.

## Einen Zugang anlegen

1. „Neuen API Zugang“ anklicken (Rahmen 1).
2. „Name“ eintragen, z. B. den Namen des Programms.
3. „Gültigkeit“ wählen: 90, 180, 360 oder 720 Tage.
4. Unter „Scopes“ die Berechtigungen ankreuzen. Nur so viele wie das Programm braucht.
5. „Ich bestätige, diese Zugangsdaten nicht an Dritte weiterzugeben.“ ankreuzen und „API Zugang anlegen“ anklicken.

![Der Dialog „Neuen API Zugang anlegen“ mit dem Hinweis, dass das Secret nur einmal angezeigt wird, den Feldern „Name“ und „Gültigkeit“ (90 Tage), der aufgeklappten Gruppe „Core API“ mit den Scopes billing.read, modules.read, offline_access und platform.read, unten die Bestätigung und „API Zugang anlegen“.](bilder/api-access-create.png)

| Gruppe | Scope | Erlaubt |
| --- | --- | --- |
| Core API | `platform.read` | Lesen, zu welchem API-Zugang das Token gehört. |
| Core API | `properties.read` | Die Properties des Kontos lesen. |
| Core API | `billing.read` | Rechnungen, Gutschriften, Zahlungen und die Abrechnungsübersicht lesen. |
| Core API | `modules.read` | Lesen, welche Module im Konto und je Property aktiv sind. |
| Module API | `module:channelmanager.read` | Buchungen und Status des Channel Managers lesen. |
| Module API | `module:guestregistration.read` | Meldungen, Gästedaten, Vorschauen und Meldescheine lesen. |
| Module API | `module:guestregistration.manage` | Gästedaten schreiben, Meldungen senden, korrigieren und stornieren. |
| Module API | `module:roomassignment.read` | Das Protokoll der Zimmerzuweisung lesen. |
| Module API | `module:smartlocks.read` | Zugangscodes, Gastcode, Housekeeping-Code, Zimmer mit Notfallcodes und Protokoll lesen. |
| Module API | `module:smartlocks.manage` | Den Gastcode einer Reservierung schreiben, zeitlich ändern und löschen; einen Notfall-PIN abrufen. |
| Module API | `module:messaging.read` | Gästegespräche und E-Mail-Gespräche mit Anhängen lesen. |
| Module API | `module:messaging.manage` | In Gästegesprächen antworten und neue E-Mails senden. |

`offline_access` ist immer dabei. Welcher Aufruf welchen Scope braucht, steht in der „API Dokumentation“ bei jedem
Aufruf.

Was die Verwaltung des Kontos betrifft – Module buchen oder kündigen, Abrechnungsdaten ändern, API-Zugänge anlegen –,
geht nur hier im Dashboard. Ein API-Zugang bekommt dafür keine Berechtigung; die API lehnt solche Aufrufe mit 403 ab.

Danach zeigt LeoFlex den Dialog „API Zugang sicher speichern“ mit Name, „Client ID“, „Client Secret“ und
„Token-Endpunkt“. **Das Secret wird nur dieses eine Mal angezeigt.** Mit dem Symbol im Feld kopieren und sicher
ablegen, dann „Ich habe die Zugangsdaten sicher gespeichert.“ ankreuzen und „Sicher gespeichert“ anklicken.

Das Programm holt am Token-Endpunkt per POST mit `grant_type=client_credentials`, `client_id`, `client_secret` und
`scope` (die benötigten Scopes, durch Leerzeichen getrennt) ein Token und sendet es bei jedem Aufruf als Bearer-Token
im Header `Authorization`.

## Zugang ändern, sperren, prüfen, löschen

| Aufgabe | Weg |
| --- | --- |
| Name oder Scopes ändern | Drei Punkte › „Bearbeiten“ › „Scopes speichern“. Ablauf und Status bleiben. |
| Vorübergehend sperren | Den Schalter „Aktiv“ ausschalten. |
| Zugriffe prüfen | Drei Punkte › „Protokoll“: jeder Abruf mit Zeitpunkt, Ereignis, Anfrage, Herkunft und Client. |
| Löschen | Drei Punkte › „Löschen“ › bestätigen. Danach gibt LeoFlex für den Zugang keine Tokens mehr aus. |

Ein verlorenes Secret lässt sich nicht wieder anzeigen: einen neuen Zugang anlegen und den alten löschen.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die verfügbaren Berechtigungen konnten nicht geladen werden. …“ | Die Scopes waren nicht abrufbar. | Die Seite neu laden. |
| „Der API Zugang konnte nicht angelegt werden.“ | Name, Gültigkeit oder Scopes fehlen, oder die API hat abgelehnt. | Die Angaben prüfen und erneut anlegen. |
| Das Programm bekommt kein Token | Der Zugang ist abgelaufen, gesperrt oder gelöscht. | Status und Ablauf in der Liste prüfen. |
| Token-Anfrage mit `invalid_scope` abgelehnt | `scope` fehlt oder nennt einen Scope, den der Zugang nicht hat. | Unter „Bearbeiten“ die Scopes prüfen und in `scope` nur diese anfordern. |
| Aufruf mit 403 abgelehnt | Dem Token fehlt der Scope des Aufrufs, oder der Aufruf gehört nicht zur API für Kunden. | Den Scope in der „API Dokumentation“ nachsehen; Kontoverwaltung im Dashboard erledigen. |

## Was diese Funktion nicht tut

- Den Zugang an einen Benutzer binden: Er gehört dem Account.
- Module buchen oder kündigen, Abrechnungsdaten ändern oder weitere API-Zugänge anlegen: Das geht nur im Dashboard.
- Ein Secret später anzeigen.
- Die Laufzeit eines bestehenden Zugangs verlängern: einen neuen Zugang anlegen.

## Verwandte Seiten

- [Benachrichtigungen](notifications.md) – Meldungen bei angelegten, geänderten und gelöschten Zugängen
- [Webhook Queue](webhooks.md) – eingehende Ereignisse aus apaleo
