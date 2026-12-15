---
titel: Vertrag
kurzfassung: Den LeoFlex-Plattformvertrag lesen, herunterladen und drucken, die Annahmen nachsehen und eine neue Vertragsfassung mit ihren Änderungen bestätigen.
description: "LeoFlex-Plattformvertrag mit Auftragsverarbeitungsvertrag: geltende Fassung und Annahmen ansehen, als PDF herunterladen, drucken, neue Fassung bestätigen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Vertrag

Für jeden Account gilt der LeoFlex-Plattformvertrag einschließlich Auftragsverarbeitungsvertrag. Die Seite „Vertrag“
zeigt, welche Fassung gilt, wer sie wann angenommen hat, und den ganzen Vertragstext. Erscheint eine neue Fassung,
nennt die Seite die geänderten Abschnitte; bestätigt wird sie mit der nächsten Modulbestellung.

## Voraussetzungen

- Account-Administrator in apaleo. Nur er kann den Vertrag für das Unternehmen annehmen.

## Die Seite „Vertrag“

1. In der Navigation „Account“ aufklappen und „Vertrag“ anklicken.

![Die Seite „Vertrag“. Rahmen 1 markiert „Angenommen“ mit „Angenommen am 18.11.2026, 17:30 von Lena Moser · Fassung LF-2026-11-18“, Rahmen 2 „Herunterladen“ und „Drucken“, Rahmen 3 die Tabelle „Annahmen“ mit der Annahme des Plattformvertrags; darunter „Vertragstext“ mit Inhaltsverzeichnis und Text.](bilder/contract-overview.png)

| Nr. | Bereich | Bedeutung |
| --- | --- | --- |
| 1 | Status | „Angenommen“ mit Zeitpunkt, Person und Fassung. „Noch nicht angenommen“, solange der Account keine Fassung angenommen hat. |
| 2 | Herunterladen, Drucken | „Herunterladen“ speichert die aktuelle Fassung als PDF; „Drucken“ druckt den Vertragstext. |
| 3 | Annahmen | Jede Annahme mit Zeitpunkt, Anlass, Person und Fassung. Das Symbol am Zeilenende lädt genau die Fassung herunter, die damals galt. |

| Anlass | Wann er entsteht |
| --- | --- |
| Annahme des Plattformvertrags | Beim Onboarding oder im Annahmedialog. |
| Aktivierung: Modul (Hotels) | Mit jeder Modulaktivierung: Sie bestätigt den Vertrag in der aktuellen Fassung. |

Unter „Vertragstext“ steht der ganze Vertrag. „Inhalt“ links springt zu einem Abschnitt;
„Inhaltsverzeichnis ausblenden“ gibt dem Text mehr Platz.

## Den Vertrag annehmen

| Situation | Wie die Annahme läuft |
| --- | --- |
| Neuer Account | Im Onboarding, vor der ersten Eingabe, siehe [Onboarding](../getting-started/onboarding.md). |
| Account ohne angenommenen Vertrag | Nach der Anmeldung öffnet sich der Vertrag in einem Dialog, siehe unten. |
| Neue Fassung | Mit der nächsten Modulaktivierung, siehe [Eine neue Fassung bestätigen](#eine-neue-fassung-bestatigen). |

Im Dialog nach der Anmeldung:

1. Den Vertrag bis zum Ende lesen. Erst dann lassen sich die Kästchen ankreuzen („Lesen Sie den Vertrag bis zum Ende,
   dann können Sie ihn bestätigen und annehmen.“).
2. „Ich habe den Vertrag gelesen und akzeptiere ihn.“ ankreuzen.
3. „Ich bin berechtigt, das Unternehmen bei diesem Vertrag zu vertreten.“ ankreuzen.
4. „Annehmen“ anklicken.

Der Dialog erscheint nur Account-Administratoren. Erscheint während des Lesens eine neue Fassung, meldet er
„Inzwischen gibt es eine neue Fassung des Vertrags. Bitte lesen Sie sie und nehmen Sie sie an.“ und zeigt sie.

## Eine neue Fassung bestätigen

Veröffentlicht LeoFlex eine neue Fassung, gilt für den Account weiter die angenommene, bis die neue bestätigt ist.

![Die Seite „Vertrag“ mit dem Kasten „Neuerungen in Fassung LF-2026-11-26“ (Rahmen 1): Für Ihr Konto gilt Fassung LF-2026-11-18; die neue Fassung ändert die Abschnitte 2 Leistungsumfang (geändert), 18 Gästedatenbank (neu) und Anlage 2 – Dienstleister und Empfänger (geändert).](bilder/contract-changes.png)

Der Kasten „Neuerungen in Fassung …“ (Rahmen 1) listet jeden geänderten Abschnitt mit „neu“, „geändert“ oder
„entfallen“. Im Vertragstext darunter tragen dieselben Abschnitte die Marke „Neu“ bzw. „Geändert“.

Bestätigt wird die neue Fassung mit der nächsten Modulaktivierung:

1. Im Modul-Assistenten ein Modul wählen, siehe [Module aktivieren und verwalten](modules.md).
2. Unter „Bestätigen“ steht der Kasten „Neue Vertragsfassung …“ mit den geänderten Abschnitten (Rahmen 1).
3. Das Kästchen des Vertrags ankreuzen (Rahmen 2). Es sagt: Diese Fassung gilt damit für das gesamte Konto, auch für
   bereits laufende Module.
4. „Vertrag öffnen“ zeigt den Text mit den markierten Abschnitten.

![Der Abschnitt „Bestätigen“ im Modul-Assistenten mit dem Kasten „Neue Vertragsfassung LF-2026-11-26“ (Rahmen 1) und dem Kästchen „Ich bestätige den LeoFlex-Plattformvertrag (Fassung LF-2026-11-26) einschließlich Auftragsverarbeitungsvertrag und Anlagen. Diese Fassung gilt damit für unser gesamtes Konto, auch für bereits laufende Module.“ (Rahmen 2).](bilder/checkout-contract-changes.png)

### Ergebnis

Nach der Aktivierung steht in „Annahmen“ eine neue Zeile „Aktivierung: …“ mit der neuen Fassung, und der Kasten
„Neuerungen in Fassung …“ verschwindet.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Der Vertrag konnte nicht geladen werden.“ | Der Vertrag war nicht abrufbar. | Die Seite neu laden. |
| „Der Vertragstext konnte nicht heruntergeladen werden.“ | Das PDF war nicht abrufbar. | Später erneut versuchen. |
| „Der Plattformvertrag konnte nicht geladen werden. Bitte versuchen Sie es erneut.“ (im Modul-Assistenten) | Ohne Vertrag lässt sich kein Modul aktivieren. | Den Assistenten schließen und neu öffnen. |
| Die Kästchen im Annahmedialog lassen sich nicht ankreuzen | Der Vertrag ist noch nicht bis zum Ende gelesen. | Bis zum Ende scrollen. |

## Was diese Funktion nicht tut

- Den Vertrag ändern oder einzelne Abschnitte abwählen: Es gilt der ganze Vertrag in einer Fassung.
- Eine neue Fassung ohne Modulbestellung bestätigen: Das Dashboard bestätigt sie mit der nächsten Aktivierung.
- Den Vertrag kündigen: wie das geht, steht im Vertragstext selbst.

## Verwandte Seiten

- [Onboarding](../getting-started/onboarding.md) – die erste Annahme des Vertrags
- [Module aktivieren und verwalten](modules.md) – jede Aktivierung bestätigt den Vertrag
