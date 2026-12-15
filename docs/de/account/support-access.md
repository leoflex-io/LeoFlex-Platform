---
titel: Support-Freigaben
kurzfassung: Eine Anfrage des LeoFlex-Supports freigeben, ablehnen oder eine laufende Freigabe beenden; was der Support mit Support-Zugang und mit Datenfreigabe sieht und darf.
description: "Support-Freigaben in LeoFlex: Anfragen des Supports freigeben, ablehnen oder beenden; was der Support mit Support-Zugang und mit Datenfreigabe sieht und darf."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Support-Freigaben

Der LeoFlex-Support arbeitet im Account nur mit Freigabe. Er fragt per E-Mail an, ein Account-Administrator gibt auf
der Seite „Support-Freigaben“ frei. Es gibt zwei Freigaben: den **Support-Zugang** (Gästedaten bleiben anonymisiert)
und die **Datenfreigabe** (mit Gästedaten). Beide laufen nach einer festen Zahl von Stunden ab und lassen sich jederzeit
vorher beenden.

## Voraussetzungen

- Account-Administrator in apaleo.
- Eine Anfrage des Supports. Sie kommt per E-Mail an die Account-Administratoren; ohne Anfrage gibt es nichts
  freizugeben.

## Die Seite

1. In der Navigation „Account“ aufklappen und „Support-Freigaben“ anklicken.

![Die Seite „Support-Freigaben“ mit dem Abschnitt „Support-Zugang“ (Status „Angefragt“, angefragt von Paul Huber am 27.11.2026, 09:50, beantwortbar bis 04.12.2026, 09:50, gilt 48 Stunden ab Ihrer Freigabe) und dem Abschnitt „Datenfreigabe“ mit „Keine Anfrage“. Rahmen 1 markiert den Status der Anfrage, Rahmen 2 „Freigeben“ und „Ablehnen“, Rahmen 3 den Abschnitt „Datenfreigabe“.](bilder/support-access-requested.png)

| Nr. | Bereich | Bedeutung |
| --- | --- | --- |
| 1 | Status | Wer angefragt hat, bis wann die Anfrage beantwortet werden kann und wie lange die Freigabe gilt. |
| 2 | Freigeben, Ablehnen | Die Antwort auf die Anfrage. |
| 3 | Datenfreigabe | Die zweite Freigabe, mit eigenem Status. |

| Status | Bedeutung |
| --- | --- |
| Keine Anfrage | Der Support hat nicht angefragt. |
| Angefragt | Eine Anfrage wartet auf Antwort. Unbeantwortet läuft sie nach sieben Tagen ab. |
| Freigegeben | Die Freigabe läuft; daneben steht, wer freigegeben hat und bis wann sie läuft. |
| Abgelehnt | Die Anfrage wurde abgelehnt. |
| Beendet | Die Freigabe wurde vorzeitig beendet. |
| Abgelaufen | Die Freigabe ist abgelaufen, oder die Anfrage blieb unbeantwortet. |

Die Seite zeigt je Freigabe nur die neueste Anfrage.

## Was der Support sieht und darf

| | Support-Zugang | Datenfreigabe |
| --- | --- | --- |
| Dashboard ansehen wie der Kunde | ja | ja |
| Einstellungen ändern und Aktionen ausführen, z. B. ein Hotel verbinden, ein Mapping anpassen, synchronisieren, eine Gästemeldung senden | ja | ja |
| Namen, E-Mail-Adressen, Telefonnummern, Ausweisdaten und Nachrichten der Gäste | anonymisiert, nicht änderbar | sichtbar, korrigierbar |
| Gästedateien öffnen (Anhänge, Ausweisdokumente, Meldeschein-PDFs) | nein | ja |
| Module bestellen, bezahlen, API-Zugänge verwalten, Freigaben beantworten | nein | nein |

Jede Änderung, die der Support macht, protokolliert LeoFlex mit seinem Namen. Eine Anfrage aus der Zeit vor dem
18.10.2026 erlaubt nur das Ansehen; die Seite sagt das im Text des Abschnitts.

Die Datenfreigabe nur erteilen, wenn der Support darum bittet, etwa weil ein Fehler nur an einer bestimmten Buchung
oder Nachricht sichtbar ist.

## Freigeben

1. Beim Abschnitt mit der Anfrage „Freigeben“ anklicken.
2. Der Dialog „Support-Zugang freigeben?“ bzw. „Datenfreigabe erteilen?“ nennt die Dauer und was der Support darf.
   „Freigeben“ anklicken.

![Der Dialog „Support-Zugang freigeben?“: Der LeoFlex-Support kann 48 Stunden lang Ihr Dashboard ansehen und für Sie Einstellungen ändern und Aktionen ausführen; Gästedaten bleiben anonymisiert; darunter „Abbrechen“ und „Freigeben“.](bilder/support-access-confirm.png)

LeoFlex meldet „Die Freigabe ist erteilt.“ Die Dauer zählt ab der Freigabe.

## Ablehnen

„Ablehnen“ anklicken. Es gibt keine Rückfrage; LeoFlex meldet „Die Anfrage ist abgelehnt.“

## Eine laufende Freigabe beenden

1. Beim Abschnitt mit „Freigegeben“ auf „Jetzt beenden“ klicken (Rahmen 1).
2. Den Dialog „Support-Zugang beenden?“ bzw. „Datenfreigabe beenden?“ mit „Beenden“ bestätigen.

![Der Abschnitt „Support-Zugang“ mit Status „Freigegeben“, „Freigegeben von Lena Moser am 27.11.2026, 10:05 · läuft bis 29.11.2026, 10:05“ und „Jetzt beenden“ (Rahmen 1).](bilder/support-access-granted.png)

Eine laufende Support-Sitzung endet sofort. Für einen neuen Zugang muss der Support erneut anfragen.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die Anfrage wurde inzwischen beantwortet oder durch eine neue ersetzt. Die Seite zeigt den aktuellen Stand.“ | Ein anderer Account-Administrator hat geantwortet, oder der Support hat neu angefragt. | Den angezeigten Stand prüfen und bei Bedarf erneut antworten. |
| „Die Support-Freigaben konnten nicht geladen werden.“ | Die Seite war nicht abrufbar. | Die Seite neu laden. |
| Die Schaltflächen sind gesperrt, oben steht „Sie sind in einer Support-Sitzung. …“ | Die Seite ist in einer Sitzung des Supports geöffnet. | Nur der Kunde beantwortet Anfragen. |

## Was diese Funktion nicht tut

- Den Support von sich aus einladen: Die Anfrage kommt vom Support. Wer Hilfe braucht, sendet eine
  [Supportanfrage](../help/support-request.md).
- Die Dauer einer Freigabe ändern: Sie steht in der Anfrage.
- Einzelne Seiten freigeben: Eine Freigabe gilt für den ganzen Account.

## Verwandte Seiten

- [Supportanfrage senden](../help/support-request.md) – Hilfe anfordern
- [Datenschutz & Tracking](privacy-tracking.md) – die Einwilligung zur Conversion-Messung
