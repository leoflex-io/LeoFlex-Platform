---
titel: Protokoll der Zimmerzuweisung
kurzfassung: Das Protokoll der automatischen Zimmerzuweisung lesen, durchsuchen und filtern – Ergebnis, Tarif, Reservierung, Zimmer und Hinweis jeder Zuweisung.
description: "Protokoll der Zimmerzuweisung: jeden Versuch mit Ergebnis, Tarif, Reservierung, Zimmer und Hinweis lesen und filtern; Einträge bleiben 60 Tage nach Abreise."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Protokoll der Zimmerzuweisung

Das Protokoll zeigt jeden Versuch der automatischen Zimmerzuweisung eines Hotels: welche Reservierung welches Zimmer
bekam, und wenn nicht, warum. Es gilt für die Tarife Standard und Plus.

## Voraussetzungen

- Das Hotel hat die Zimmerzuweisung gebucht, Standard oder Plus.
- Der Benutzer ist in apaleo Account-Administrator.

## Protokoll öffnen

1. Oben in der Navigation das Hotel als Kontext wählen.
2. „Protokolle“ › „Automatische Zimmerzuweisung“ anklicken.

Die neuesten Einträge stehen oben.

![Das Protokoll „Automatische Zimmerzuweisung“ von Alpenblick Innsbruck mit acht Einträgen vom 26. und 27.11.2026. Rahmen 1 markiert das Suchfeld „Protokolle durchsuchen“ und die Schaltfläche „Filter“, Rahmen 2 das Ergebnis „Warnung“ einer Reservierung, Rahmen 3 das zugewiesene Zimmer „209 (ALPB-INN-209)“ der Kategorie „Doppelzimmer Superior“, Rahmen 4 den auf zwei Zeilen gekürzten Hinweis „No clean and vacant unit is currently available …“.](bilder/logs-overview.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Suche und Filter | Einträge nach Reservierungsnummer, Zimmer, Kategorie oder Hinweis suchen; nach Ergebnis und Modus filtern. |
| 2 | Ergebnis | „Zugewiesen“, „Warnung“ oder „Fehlgeschlagen“. |
| 3 | Zimmer | Das zugewiesene Zimmer mit seiner Kennung in apaleo, darunter die Kategorie. |
| 4 | Hinweis | Was bei der Zuweisung geschah. Ein langer Hinweis ist gekürzt. |

## Spalten

| Spalte | Inhalt |
| --- | --- |
| Zeitpunkt | Datum und Uhrzeit des Versuchs, in der Zeitzone des Browsers. |
| Ergebnis | „Zugewiesen“: das Zimmer steht an der Reservierung. „Warnung“: kein Zimmer zugewiesen, aus einem bekannten Grund, oft mit neuem Versuch. „Fehlgeschlagen“: der Versuch brach mit einem Fehler ab. |
| Modus | „Standard“ oder „Plus“: der Tarif, mit dem zugewiesen wurde. |
| Reservierung | Die Reservierungsnummer in apaleo. |
| Zimmer | Zimmername und Kennung, darunter Kategorie und Kennung. „Nicht gesetzt“, wenn kein Zimmer zugewiesen wurde. |
| Hinweis | Der Hinweis der Verarbeitung; „Kein zusätzlicher Hinweis“ bei einer Zuweisung ohne Besonderheit. |

## Hinweis vollständig lesen

1. Den Mauszeiger auf einen gekürzten Hinweis bewegen.
2. „Mehr“ anklicken.

![Der Dialog „Hinweis“ mit dem vollständigen Text „No clean and vacant unit is currently available for the arrival; a retry is scheduled.“](bilder/logs-note-dialog.png)

Der Dialog „Hinweis“ zeigt den ganzen Text. Das Kreuz rechts oben schließt ihn.

## Häufige Hinweise

Die Hinweise schreibt die Verarbeitung auf Englisch, auch in der deutschen Oberfläche.

| Hinweis (Anfang) | Ergebnis | Bedeutung | Was tun |
| --- | --- | --- | --- |
| „No clean and vacant unit is currently available for the arrival; a retry is scheduled.“ | Warnung | Plus: ab dem Zeitpunkt „nur saubere Zimmer“ war kein sauberes, freies Zimmer da. Ein neuer Versuch ist geplant. | Nichts, oder die Reinigung des Zimmers vorziehen. |
| „… no automatic retry is set.“ | Warnung | Wie oben, aber ohne neuen Versuch. | Zimmer in apaleo zuweisen oder in den [Einstellungen](settings.md) neue Versuche einschalten. |
| „The reservation was created by the integration '…', which is excluded …“ | Warnung | Plus: die Reservierung kam von einer ausgenommenen Integration. Nichts wurde geändert. | Nichts. |
| „No unit with the attribute the booked services (…) ask for is free for the stay; no unit was assigned.“ | Warnung | Plus: für die gebuchte Zusatzleistung war kein Zimmer mit dem Merkmal frei. | Zimmer in apaleo zuweisen. |
| „No unit with the attribute … was free for the stay; another unit of the same category was assigned.“ | Zugewiesen | Plus: kein Zimmer mit dem Merkmal frei; nach der Einstellung wurde ein Zimmer derselben Kategorie ohne Merkmal zugewiesen. | Prüfen, ob der Gast informiert werden muss. |
| „The unit attribute … no longer exists in apaleo …“ | Warnung oder Zugewiesen | Plus: das zugeordnete Merkmal wurde in apaleo gelöscht. | In den [Einstellungen](settings.md) die Zuordnung korrigieren. |
| „Reservation status '…' is not assigned …“ | Warnung | Die Reservierung war nicht „Bestätigt“, z. B. schon storniert. Nichts wurde geändert. | Nichts. |
| „unit already assigned“ | Warnung | Die Reservierung hatte schon ein Zimmer. | Nichts. |

Bei „Fehlgeschlagen“ steht im Hinweis die Fehlermeldung der Verarbeitung, z. B. wenn apaleo nicht antwortete. Das
Zimmer dann in apaleo von Hand zuweisen. Tritt der Fehler wiederholt auf, eine
[Supportanfrage senden](../help/support-request.md).

## Suchen und filtern

1. In „Protokolle durchsuchen“ eine Reservierungsnummer, einen Zimmer- oder Kategorienamen oder ein Wort des Hinweises
   eintippen.
2. Für Filter „Filter“ anklicken und „Status“ oder „Modus“ wählen.
3. Die gewünschten Werte anklicken. „Alles auswählen“ und „Auswahl löschen“ wirken auf den geöffneten Filter.

Jeder aktive Filter steht als Chip unter der Suche; das Kreuz am Chip entfernt ihn, „Alle Filter entfernen“ alle. Die
Filter stehen in der Adresse der Seite; ein kopierter Link öffnet das Protokoll mit denselben Filtern.

| Filter | Werte |
| --- | --- |
| Status | „Zugewiesen“, „Warnung“, „Fehlgeschlagen“ |
| Modus | „Standard“, „Plus“ |

## Aufbewahrung

Ein Eintrag bleibt 60 Tage nach der Abreise des Gastes im Protokoll, danach löscht LeoFlex ihn. Die Zahlen der Widgets
bleiben davon unberührt.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Für dieses Hotel ist aktuell keine aktive automatische Zimmerzuweisung vorhanden.“ | Das Modul ist für das Hotel nicht aktiv. | Unter „Module“ prüfen, siehe [Module aktivieren und verwalten](../account/modules.md). |
| „Die Protokolle konnten nicht geladen werden.“ | LeoFlex war nicht erreichbar. | „Erneut versuchen“ anklicken. |
| „Keine Protokolle passen zum aktuellen Filter.“ | Die Filter schließen alle Einträge aus. | „Alle Filter entfernen“ anklicken. |

## Was diese Funktion nicht tut

- Das Protokoll ändert nichts: eine Zuweisung lässt sich von hier nicht wiederholen oder rückgängig machen.
- Es zeigt keine Zuweisungen, die jemand von Hand in apaleo vorgenommen hat.

## Verwandte Seiten

- [Einstellungen](settings.md) – die Regeln der Zimmerzuweisung Plus
- [Benachrichtigungen](../account/notifications.md) – über Warnungen und Fehler informiert werden
