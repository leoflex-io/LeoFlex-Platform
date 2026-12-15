---
titel: Unterhaltung
kurzfassung: Eine Unterhaltung lesen und beantworten – Verlauf, Häkchen für Zustell- und Lesestatus, Reaktionen, Nachrichtendetails, Konversationsdetails, Buchung verbinden, Antworten ohne KI, Anhänge und Übersetzen.
description: "Unterhaltung in Messaging: Verlauf, Häkchen für Zustell- und Lesestatus, Reaktionen, Buchung verbinden, ohne KI antworten, Anhänge, Übersetzen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Unterhaltung

Rechts im [Posteingang](inbox.md) steht die geöffnete Unterhaltung: oben ihr Kopf, darunter der Verlauf aller
Nachrichten, unten das Antwortfeld. Alle Kanäle – E-Mail, WhatsApp und Portale – sehen gleich aus; was ein Kanal
nicht kann, bietet die Unterhaltung nicht an.

## Der Kopf

| Teil | Bedeutung |
| --- | --- |
| Kanal-Symbol und Name | Wer schreibt: der Gast bzw. der Absender der E-Mail. |
| Zeile darunter | Der Kanal mit der Bezeichnung der Verbindung und der Nummer bzw. dem Betreff. |
| Info-Symbol (i) | Öffnet die [Konversationsdetails](#konversationsdetails). |
| Hotel-Schaltfläche | Das zugeordnete Hotel; ändern siehe [Posteingang](inbox.md#unterhaltung-einem-hotel-zuordnen). |
| „Konversation archivieren“ | Schließt die Unterhaltung, siehe [Archiv](inbox.md#archiv). |
| „Buchung öffnen“ | Öffnet die verbundene Buchung in apaleo. Erscheint, sobald eine Buchung verbunden ist. |

Bei schmalem Fenster stehen die Aktionen als runde Symbole, auf dem Telefon in einem Menü mit drei Punkten.

## Der Verlauf

Der Verlauf zeigt jede Nachricht in einer eigenen Blase, die ältesten oben. Über jedem Tag steht ein Trenner:
„Heute“, „Gestern“ oder das Datum.

![Der Verlauf der WhatsApp-Unterhaltung mit Sophie Martin. Rahmen 1 markiert „AI Concierge“ als Absender einer Antwort von gestern, Rahmen 2 die Reaktion „Daumen hoch“ unter einer Nachricht des Gastes, Rahmen 3 zwei blaue Häkchen, Rahmen 4 zwei graue Häkchen, Rahmen 5 ein graues Häkchen.](bilder/conversation-history.png)

| Teil einer Blase | Bedeutung |
| --- | --- |
| Lage | Links schreibt der Gast, rechts das Hotel. |
| Symbol vor dem Namen | Person: der Gast. Gebäude: ein Mitarbeiter. Roboter: der KI-Concierge. |
| Name | Der Gast, der Mitarbeiter, der gesendet hat, oder „AI Concierge“ (Rahmen 1). |
| Zeitpunkt | Datum und Uhrzeit, zu der die Nachricht gesendet wurde. |
| „Übersetzen“ | Übersetzt die Nachricht, siehe [Übersetzen](#ubersetzen). |
| Häkchen | Nur bei eigenen WhatsApp-Nachrichten: wie weit die Nachricht gekommen ist (Rahmen 3 bis 5). |
| Reaktion | Ein Emoji unter der Blase (Rahmen 2), siehe [Reaktionen](#reaktionen). |

Eine lange Nachricht ist gekürzt; „Nachricht anzeigen“ öffnet sie ganz im Fenster „Vollständige Nachricht“.
Eine E-Mail steht als Text in der Blase, ohne den zitierten Verlauf darunter; „Als HTML anzeigen“ zeigt sie so, wie
sie gestaltet wurde.

### Zustell- und Lesestatus (Häkchen)

Die Häkchen stehen rechts unten an jeder Nachricht, die das Hotel oder der KI-Concierge über **WhatsApp** gesendet
hat. Sie bedeuten dasselbe wie in der WhatsApp-App: WhatsApp meldet jede Stufe an LeoFlex zurück. Mit der Maus über
dem Häkchen erscheint die Stufe als Text.

| Zeichen | Text | Bedeutung |
| --- | --- | --- |
| Uhr | „Wird gesendet …“ | LeoFlex übergibt die Nachricht gerade an WhatsApp. |
| ein graues Häkchen (Rahmen 5) | „Gesendet“ | WhatsApp hat die Nachricht angenommen. Auf dem Telefon des Gastes ist sie noch nicht angekommen, zum Beispiel weil es ausgeschaltet ist. |
| zwei graue Häkchen (Rahmen 4) | „Zugestellt“ | Die Nachricht ist auf dem Telefon des Gastes angekommen. Gelesen hat er sie noch nicht. |
| zwei blaue Häkchen (Rahmen 3) | „Gelesen“ | Der Gast hat die Nachricht geöffnet. |
| rotes Ausrufezeichen | „Nachricht konnte nicht zugestellt werden.“ | Die Nachricht ist nicht angekommen. Das Zeichen erscheint bei jedem Kanal. |

Hat ein Gast in WhatsApp die Lesebestätigungen ausgeschaltet, bleibt es bei zwei grauen Häkchen, auch wenn er
gelesen hat. E-Mail und Portale melden keine Zustellung; dort steht kein Häkchen.

Wann genau eine Nachricht zugestellt und gelesen wurde, zeigen die [Nachrichtendetails](#nachrichtendetails).

### Das Nachrichtenmenü

Mit der Maus über einer Blase erscheinen daneben zwei Symbole: der Smiley für Reaktionen und der Pfeil nach unten
für das Nachrichtenmenü. Ein Rechtsklick auf die Blase (auf dem Telefon: lange drücken) öffnet beides an derselben
Stelle.

![Das geöffnete Nachrichtenmenü einer Nachricht von Sophie Martin mit den Einträgen „Antworten“, „Kopieren“, „Nachrichtendetails anzeigen“ und „Löschen“.](bilder/message-menu.png)

| Eintrag | Kanal | Wirkung |
| --- | --- | --- |
| „Antworten“ | WhatsApp, Portal | Setzt die Nachricht als Zitat über das Antwortfeld. In WhatsApp sieht der Gast das Zitat über der Antwort. Gesperrt, solange der KI-Concierge die Unterhaltung führt. |
| „Kopieren“ | alle, nur Textnachrichten | Kopiert den Text in die Zwischenablage. |
| „Nachrichtendetails anzeigen“ | WhatsApp | Öffnet die [Nachrichtendetails](#nachrichtendetails). |
| „Kopfdaten anzeigen“ | E-Mail | Zeigt die Kopfzeilen der E-Mail (Absender, Empfänger, Weg der Mail) im Fenster „Kopfdaten der Nachricht“. |
| „Löschen“ | WhatsApp | Entfernt die Nachricht mit allen Medien aus LeoFlex, nach der Rückfrage „Nachricht löschen?“. Beim Gast bleibt sie bestehen. Innerhalb von sieben Tagen kann der Support sie wiederherstellen. |

Ein Zitat über dem Antwortfeld entfernt das Kreuz daneben („Zitat entfernen“). Ein Klick auf ein Zitat im Verlauf
springt zur zitierten Nachricht.

### Reaktionen

Auf eine WhatsApp-Nachricht lässt sich mit einem Emoji reagieren, wie in der WhatsApp-App.

1. Mit der Maus über die Nachricht fahren.
2. Den Smiley neben der Blase anklicken.
3. Ein Emoji wählen. „+“ am Ende der Reihe öffnet alle Emojis.

![Die Reihe der Schnellreaktionen über einer Nachricht von Sophie Martin: Daumen hoch, Herz, lachendes Gesicht, staunendes Gesicht, weinendes Gesicht, gefaltete Hände und „+“.](bilder/message-reactions.png)

Die Reaktion steht sofort unter der Blase und geht an den Gast. Dasselbe Emoji noch einmal wählen nimmt die
Reaktion zurück; ein anderes Emoji ersetzt sie. Reagiert der Gast selbst, steht seine Reaktion ebenso unter der
Blase. Lehnt WhatsApp die Reaktion ab, verschwindet sie wieder mit der Meldung „Die Reaktion konnte nicht gesendet
werden.“

E-Mail und Portale kennen keine Reaktionen; dort fehlt der Smiley.

### Nachrichtendetails

„Nachrichtendetails anzeigen“ im Nachrichtenmenü einer WhatsApp-Nachricht öffnet das Fenster „Kopfdaten der
Nachricht“.

1. Mit der Maus über die Nachricht fahren.
2. Den Pfeil nach unten anklicken.
3. „Nachrichtendetails anzeigen“ wählen.

![Das Fenster „Kopfdaten der Nachricht“ zu einer Nachricht von Lena Moser: WhatsApp, 27.11.2026, 09:52, ausgehend; unter „Zustellung“ die Zeilen „Gesendet“ 09:52, „Zugestellt“ 09:52 und „Gelesen“ 09:54, jeweils mit grünem Haken; darunter der Hinweis, dass WhatsApp keine Kopfzeilen liefert.](bilder/message-details.png)

| Teil | Inhalt |
| --- | --- |
| Kopf | Wer geschrieben hat, der Kanal, Datum und Uhrzeit, „ausgehend“ oder „eingegangen“. |
| „Zustellung“ bei eigenen Nachrichten | „Gesendet“, „Zugestellt“ und „Gelesen“, jede Stufe mit dem Zeitpunkt, zu dem WhatsApp sie gemeldet hat. Eine Stufe, die noch nicht erreicht ist, steht ohne Haken und ohne Zeit. Kam die Nachricht nicht an, steht dort nur „Nachricht konnte nicht zugestellt werden.“ |
| „Zustellung“ bei Nachrichten des Gastes | „Eingegangen“ mit dem Zeitpunkt. |
| Hinweis | „WhatsApp liefert keine Kopfzeilen — sichtbar sind nur die Zustellzustände.“ |

Die Konversationsdetails öffnen dasselbe Fenster für die letzte Nachricht: das Info-Symbol neben „Letzte Nachricht“.

## Konversationsdetails

Das Info-Symbol (i) im Kopf öffnet rechts die „Konversationsdetails“: alles, was über die Unterhaltung bekannt ist.
Das Kreuz oben rechts schließt sie wieder; ein Klick daneben schließt sie nicht.

![Die geöffneten Konversationsdetails der Unterhaltung mit Sophie Martin. Rahmen 1 markiert die Reiter „Übersicht“, „Medien“ und „Protokoll“, Rahmen 2 die Gruppe „Kontakt“ mit Profilname, Telefonnummer, Erkannte Sprache „Deutsch · 94 %“, Zeitzone „Europe/Vienna (UTC+1) · 85 %“ und Buchung „nicht verbunden“; ein Pfeil zeigt auf das Symbol „Buchung verbinden“ am Ende dieser Zeile; Rahmen 3 markiert die Gruppe „Konversation“ mit Unterkunft, Letzte Nachricht, Antwortfenster „noch 23 Std. 46 Min.“ und KI-Concierge „inaktiv“.](bilder/conversation-details.png)

Rahmen 1 markiert die Reiter, Rahmen 2 die Gruppe „Kontakt“, der Pfeil das Symbol „Buchung verbinden“, Rahmen 3 die
Gruppe „Konversation“.

### Reiter

| Reiter | Kanal | Inhalt |
| --- | --- | --- |
| „Übersicht“ | alle | Die Gruppen unten. |
| „Medien“ | WhatsApp | Alle Bilder, Videos, Sprachnachrichten, Audiodateien und Dokumente der Unterhaltung, nach Monat; mit Suche und Filter „Alle“, „Bilder“, „Videos“, „Audio“, „Dokumente“. |
| „Bilder“ | Portal | Die Bilder der Unterhaltung, nach Tag, mit „Alle herunterladen“. Portale erlauben nur Bilder als Anhang. |
| „Anhänge“ | E-Mail | Die Anhänge aller Mails der Unterhaltung, mit „Alle herunterladen“. |
| „Protokoll“ | WhatsApp, Portal | Was in der Unterhaltung geschah, mit Zeitpunkt. |

### Gruppen der Übersicht

| Gruppe | Zeile | Bedeutung |
| --- | --- | --- |
| Kontakt (Portal: Gast) | „Profilname“, „Anzeigename“, „Name“ | Der Name, den der Gast in WhatsApp, in seiner E-Mail oder beim Portal führt. |
| | „Telefonnummer“, „E-Mail“ | Nummer bzw. Adresse, unter der der Gast schreibt. Das Symbol am Ende kopiert sie. |
| | „Erkannte Sprache“ | Die Sprache der Unterhaltung mit der Sicherheit in Prozent. Die letzten Nachrichten des Gastes zählen je eine Stimme, eine verbundene Buchung drei. In dieser Sprache antwortet der KI-Concierge und wird die Signatur gewählt. |
| | „Zeitzone“ | Wo der Gast zu Hause ist, geschlossen aus der Vorwahl seiner Nummer oder dem Wohnland seiner Buchung, mit der Sicherheit in Prozent. Sie dient nur der Begrüßung („Guten Morgen“). Ein Warnzeichen heißt: zu unsicher – der KI-Concierge grüßt dann neutral. |
| | „Buchung“ | Die verbundene Buchung oder „nicht verbunden“, siehe [Buchung verbinden](#buchung-verbinden). |
| Konversation | „Unterkunft“ | Das zugeordnete Hotel. |
| | „Thema“, „Nachrichten“ | Bei E-Mail: Betreff und Zahl der Mails. |
| | „Letzte Nachricht“ | Zeitpunkt der letzten Nachricht; das Info-Symbol öffnet ihre Nachrichtendetails. |
| | „Antwortfenster“ | Nur WhatsApp: wie lange noch frei geantwortet werden kann, zum Beispiel „noch 23 Std. 46 Min.“. WhatsApp erlaubt eine freie Antwort nur bis 24 Stunden nach der letzten Nachricht des Gastes. Danach steht „abgelaufen — nur noch mit Vorlage“. |
| | „KI-Concierge“ | Grün „aktiv“: der KI-Concierge antwortet. Rot „inaktiv“: ein Mitarbeiter antwortet. Nur mit Tarif „AI Concierge“. |
| | „Anhänge“ | Bei E-Mail: Zahl und Größe der Anhänge. |
| Buchung (nur Portal) | „Zeitraum“, „Zimmer“, „Status“, „Unterkunft“ | Aufenthalt der verbundenen Buchung; Zimmer und Status nur, wenn sie aus einer Reservierung besteht. |
| Verbindung | „Absendernummer“, „Postfach“, „Kanal“, „Typ“ | Über welche eigene Nummer, welches Postfach oder welches Portal die Unterhaltung läuft. |

Das Uhr-Symbol am Kopf einer Gruppe („Protokoll anzeigen“) wechselt zum Reiter „Protokoll“.

## Buchung verbinden

Eine Unterhaltung lässt sich mit einer Buchung in apaleo verbinden. Verbunden wird immer die ganze **Buchung**,
auch wenn sie aus mehreren Reservierungen besteht. Danach

- steht die Buchung in den Konversationsdetails und „Buchung öffnen“ im Kopf öffnet sie in apaleo,
- zählt sie bei der erkannten Sprache dreifach und liefert das Wohnland für die Zeitzone,
- erscheint die Unterhaltung in apaleo auf jeder Reservierung dieser Buchung, siehe [In apaleo](apaleo-tab.md).

Portal-Unterhaltungen sind mit ihrer Buchung schon verbunden, sobald der Channel Manager sie kennt.

### Schritte

1. Das Info-Symbol (i) im Kopf der Unterhaltung anklicken.
2. Mit der Maus über die Zeile „Buchung“ fahren; am Ende erscheint das Symbol „Buchung verbinden“. Anklicken.
3. Der Dialog „Buchung verbinden“ sucht sofort mit der Telefonnummer bzw. E-Mail-Adresse des Gastes. Treffer, bei
   denen sie übereinstimmen, stehen oben.
4. Passt keiner, in „Buchung suchen“ Buchungs- oder Reservierungsnummer, Name des Hauptgastes oder Zimmernummer
   eingeben. Gesucht wird ab drei Zeichen, eineinhalb Sekunden nach dem letzten Tastendruck.
5. Die Buchung anklicken.
6. „Verbinden“ anklicken.

![Der Dialog „Buchung verbinden“. Rahmen 1 markiert das Feld „Buchung suchen“, Rahmen 2 das Kästchen „Auch ältere suchen“ mit dem Hinweis, Rahmen 3 die gewählte Buchung DEMOSOPH von Sophie Martin, 27.11.2026 – 30.11.2026, 3 Nächte, Alpenblick Innsbruck, mit der Reservierung DEMOSOPH-1, Zimmer 312, „Bestätigt“; darunter ausgegraut eine beendete Buchung; Rahmen 4 markiert „Verbinden“.](bilder/link-booking.png)

Die Meldung „Buchung verbunden.“ bestätigt die Verbindung.

| Feld | Bedeutung |
| --- | --- |
| „Buchung suchen“ (Rahmen 1) | Freitext, ab drei Zeichen. Ist die Unterhaltung einem Hotel zugeordnet, wird nur in diesem Hotel gesucht, sonst in allen Hotels des Accounts. |
| „Auch ältere suchen“ (Rahmen 2) | Ohne Häkchen findet die Suche nur Aufenthalte mit Anreise ab zwei Wochen vor heute. Mit Häkchen auch frühere. |
| Treffer (Rahmen 3) | Je Buchung eine Zeile: Buchungsnummer, Hauptgast, Zeitraum, Nächte, Hotel. Darunter ihre Reservierungen mit Nummer, Zeitraum, Zimmer und Status. |
| ausgegraute Treffer | „Aufenthalt beendet — nicht mehr verbindbar“: Keine Reservierung der Buchung ist bestätigt oder im Haus. |

### Verbindung lösen

1. Das Info-Symbol (i) im Kopf anklicken.
2. Mit der Maus über die Zeile „Buchung“ fahren und „Verbindung lösen“ anklicken.

Die Meldung „Verbindung zur Buchung gelöst.“ bestätigt es.

## Antworten

Das Antwortfeld steht unter dem Verlauf. Wie es aussieht, hängt vom Kanal ab: E-Mail mit allen
Formatierungen, Links und CC/BCC; WhatsApp mit fett, kursiv, durchgestrichen, Listen und Code; Portale mit fett,
kursiv und unterstrichen.

![Das Antwortfeld einer WhatsApp-Unterhaltung. Rahmen 1 markiert das Symbol „KI-Schreibhilfe“, Rahmen 2 das Symbol „Übersetzungsoptionen“, Rahmen 3 die Schaltfläche „KI einschalten“, Rahmen 4 „Anhänge hinzufügen“, Rahmen 5 „Antwort senden“; links unten der Hinweis zu den erlaubten Anhängen.](bilder/composer.png)

### Ohne KI antworten

1. Die Unterhaltung öffnen.
2. Führt der KI-Concierge die Unterhaltung, steht statt des Antwortfelds die Leiste „Die KI beantwortet die
   Gästeanfragen“. „Jetzt abschalten“ anklicken; das Antwortfeld erscheint.
3. Den Text schreiben.
4. „Antwort senden“ anklicken.

![Die Unterhaltung mit Jan Novák, die der KI-Concierge führt: unten die Leiste „Die KI beantwortet die Gästeanfragen“; Rahmen 1 markiert die Schaltfläche „Jetzt abschalten“.](bilder/ai-handover.png)

Nach „Jetzt abschalten“ antwortet in dieser Unterhaltung nur noch ein Mensch. „KI einschalten“ im Antwortfeld
(Rahmen 3 im Bild oben) gibt sie an den KI-Concierge zurück. Die Leiste und die Schaltfläche gibt es nur mit dem
Tarif „AI Concierge“; ohne ihn ist das Antwortfeld immer da. Die Einstellungen, wann der KI-Concierge überhaupt
antwortet, stehen unter [KI-Concierge](ai-concierge.md#kanale).

### Antwortvorschlag der KI

Steht ein Kanal auf „Entwurf vorbereiten“, schreibt der KI-Concierge die Antwort, sendet sie aber nicht. Über dem
Antwortfeld erscheint die Karte „Antwortvorschlag der KI“.

| Teil | Wirkung |
| --- | --- |
| „Antwort“ | Der vorgeschlagene Text; frei änderbar. |
| „Hinweis der KI“ | Was der KI-Concierge vor dem Senden mitteilt, zum Beispiel eine Angabe, die er nicht prüfen konnte. |
| „Senden“ | Sendet den Text, wie er jetzt dasteht. |
| „Verwerfen“ | Löscht den Vorschlag; der Gast erhält nichts. |

### Signatur in der Antwort

Bei E-Mail steht die [Signatur](signatures.md) schon im Antwortfeld, in der Sprache der Unterhaltung und mit den
Angaben des zugeordneten Hotels. Gibt es die Signatur in mehreren Sprachen, wechselt sie das Übersetzungsmenü unter
„Signatursprache“. In WhatsApp- und Portal-Antworten eines Mitarbeiters setzt der Posteingang keine Signatur ein;
die Varianten „WhatsApp“ und „Text (OTA)“ verwendet der KI-Concierge.

### Anhänge senden

1. „Anhänge hinzufügen“ anklicken und Dateien wählen, oder Dateien irgendwo auf die Seite ziehen („Dateien hier
   ablegen“ bzw. „Bilder hier ablegen“).
2. Die Dateien stehen als Chips über dem Antwortfeld; das Kreuz entfernt eine.
3. „Antwort senden“ anklicken.

| Kanal | Grenzen |
| --- | --- |
| WhatsApp, Portal | Der Hinweis links unten nennt, was der Kanal annimmt: „Erlaubte Anhänge: Dateitypen · max. Größe · bis zu Anzahl Dateien“. Portale nehmen nur Bilder an. |
| E-Mail | Höchstens 5 Dateien je E-Mail, je höchstens 3 MB. |

Eine Datei außerhalb der Grenzen wird mit „Upload nicht möglich: …“ abgewiesen.

### KI-Schreibhilfe

Das Symbol mit den Sternen („KI-Schreibhilfe“, Rahmen 1) öffnet einen Dialog: „Was soll die Antwort sagen?“
beschreiben, zum Beispiel „Freundlich absagen: Am Anreisetag ist kein früherer Check-in möglich“, dann „Vorschläge
erstellen“. Die KI schlägt drei Texte in der Sprache der Unterhaltung vor; „Übernehmen“ setzt einen ins Antwortfeld.
„Meinen bisherigen Entwurf berücksichtigen“ bezieht den schon geschriebenen Text ein. Gesendet wird erst mit
„Antwort senden“. Die Schreibhilfe gibt es in jedem Tarif.

## Übersetzen

Übersetzen steht zur Verfügung, wenn LeoFlex einen Übersetzungsdienst bereitstellt; sonst fehlen die Schaltflächen.

| Was | Schritte |
| --- | --- |
| Eine Nachricht des Gastes lesen | „Übersetzen“ unter der Blase anklicken. Die Übersetzung ersetzt den Text; „Original anzeigen“ stellt ihn wieder her. |
| Eine eigene Antwort übersetzen | Das Symbol „Übersetzungsoptionen“ (Rahmen 2) anklicken, „Text übersetzen“ wählen. „Ausgangssprache“ und „Zielsprache“ wählen („Automatisch“ nimmt die Sprache des Gastes), „Übersetzen“ und dann „Übernehmen“ anklicken. |

## Nachrichten mit Medien

| Art | Darstellung |
| --- | --- |
| Bild, Album | Vorschau in der Blase; ein Klick öffnet das Bild groß, mit Blättern und Herunterladen. |
| Video | Abspielbar in der Blase. |
| Sprachnachricht, Audiodatei | Abspielbar; darunter die Abschrift, wenn es eine gibt. |
| Dokument | Karte mit Name, Größe und Vorschau; ein Klick öffnet es. |
| Standort | Kartenausschnitt mit Adresse. |
| Kontakt | Visitenkarte mit „Als vCard speichern“. |

Unter einem Bild oder Dokument kann ein Satz mit Roboter-Zeichen stehen: was die KI darin gelesen hat. Medien
älter als 180 Tage löscht LeoFlex automatisch („Nach 180 Tagen automatisch gelöscht“); die Abschrift und der Satz
der KI bleiben. Einen einzelnen WhatsApp-Anhang löscht „Anhang löschen“ (Papierkorb neben dem Anhang), etwa das
Foto eines Ausweises; innerhalb von 7 Tagen stellt der Support ihn auf Anfrage wieder her.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Der Gast hat seit über 24 Stunden nicht geantwortet. WhatsApp lässt jetzt nur noch eine freigegebene Vorlage zu — eine freie Antwort wird nicht mehr zugestellt.“ | Das Antwortfenster von WhatsApp ist abgelaufen. | Warten, bis der Gast wieder schreibt, oder ihn auf einem anderen Weg erreichen. |
| „Die Nachricht konnte nicht gesendet werden.“ | Der Kanal hat abgelehnt oder ist nicht erreichbar. | Die Verbindung unter [Einstellungen](settings.md) testen. |
| „Die Buchung konnte nicht verbunden werden.“ | Die Buchung ist beendet oder apaleo hat abgelehnt. | Eine laufende Buchung wählen; sonst eine [Supportanfrage senden](../help/support-request.md). |
| „Die Buchungen konnten nicht gesucht werden.“ | apaleo hat nicht geantwortet. | Später erneut versuchen. |
| „Die Reaktion konnte nicht gesendet werden.“ | WhatsApp hat die Reaktion abgelehnt. | Erneut versuchen. |

## Was diese Funktion nicht tut

- LeoFlex sendet keine WhatsApp-Vorlagen. Nach Ablauf des Antwortfensters kann erst wieder geantwortet werden, wenn
  der Gast schreibt.
- E-Mail und Portale melden weder Zustellung noch Lesen; dafür gibt es keine Häkchen.
- Eine in LeoFlex gelöschte WhatsApp-Nachricht verschwindet nicht beim Gast.
- Eine E-Mail lässt sich nicht als Zitat beantworten; „Antworten“ fehlt im Menü einer E-Mail.

## Verwandte Seiten

- [Posteingang](inbox.md) – Liste, Archiv, Hotel zuordnen
- [Signaturen](signatures.md) – was unter einer Antwort steht
- [KI-Concierge](ai-concierge.md) – wann die KI antwortet
- [WhatsApp](whatsapp.md) – die Verbindung zu Meta
