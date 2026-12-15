---
titel: Einstellungen der Zimmerzuweisung
kurzfassung: Die Regeln der Zimmerzuweisung Plus einstellen – Zeitpunkt, saubere Zimmer am Anreisetag, neue Versuche, ausgenommene Integrationen, Zusatzleistungen mit Zimmermerkmal und die Zimmerreihenfolge.
description: "Zimmerzuweisung Plus einstellen: Zeitpunkt, saubere Zimmer am Anreisetag, ausgenommene Integrationen, Zusatzleistungen mit Zimmermerkmal, Reihenfolge."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Einstellungen der Zimmerzuweisung

Mit dem Tarif Plus legt jedes Hotel fest, wann LeoFlex ein Zimmer zuweist, welche Zimmer dabei in Frage kommen und in
welcher Reihenfolge sie vergeben werden. Die Seite hat drei Registerkarten: „Zuweisung“, „Zusatzleistungen“ und
„Reihenfolge“.

Der Tarif Standard hat keine Einstellungen: dort wählt apaleo das Zimmer. Der Unterschied steht im
[Überblick](./).

## Voraussetzungen

- Das Hotel hat die Zimmerzuweisung im Tarif Plus gebucht.
- Der Benutzer ist in apaleo Account-Administrator.
- Kategorien, Zimmer, Zimmermerkmale und Zusatzleistungen sind in apaleo angelegt. LeoFlex liest sie von dort.

## Einstellungen öffnen

1. Oben in der Navigation das Hotel als Kontext wählen, z. B. „Alpenblick Innsbruck“.
2. „Einstellungen“ › „Automatische Zimmerzuweisung“ anklicken.

Ist für das Hotel nicht Plus gebucht, steht dort nur der Hinweis „Room Assignment Plus ist für dieses Hotel aktuell
nicht aktiv.“

## Registerkarte „Zuweisung“

![Die Registerkarte „Zuweisung“ der Seite „Automatische Zimmerzuweisung“. Rahmen 1 markiert die Registerkarten „Zuweisung“, „Zusatzleistungen“ und „Reihenfolge“, Rahmen 2 den Bereich „Zeitpunkt der Zuweisung“ mit „Vor der Anreise“ und 7 Stunden, Rahmen 3 den Bereich „Saubere Zimmer am Anreisetag“ mit 6 Stunden, „Alle 30 Minuten“ und „30 Minuten vorher“, Rahmen 4 den Bereich „Integrationen ohne automatische Zuweisung“ mit der Integration ALPB-SP-KIOSK, Rahmen 5 die „Vorschau“ mit Anreise 15:00 Uhr, Zuweisung 08:00 Uhr und letztem Versuch 14:30 Uhr.](bilder/settings-assignment.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Registerkarten | Wechseln zwischen „Zuweisung“, „Zusatzleistungen“ und „Reihenfolge“. |
| 2 | Zeitpunkt der Zuweisung | Wann eine Reservierung ihr Zimmer bekommt. |
| 3 | Saubere Zimmer am Anreisetag | Ab wann nur noch saubere Zimmer vergeben werden und wie oft LeoFlex es erneut versucht. |
| 4 | Integrationen ohne automatische Zuweisung | Reservierungen dieser Programme bekommen von LeoFlex kein Zimmer. |
| 5 | Vorschau | Was die Werte für eine Anreise zur Check-in-Zeit des Hotels bedeuten, in Uhrzeiten. |

### Felder

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| Zeitpunkt der Zuweisung | ja | „Bei Eingang der Reservierung“, „Vor der Anreise“ | „Bei Eingang der Reservierung“ | „Bei Eingang der Reservierung“: das Zimmer wird zugewiesen, sobald die Reservierung in apaleo angelegt ist. „Vor der Anreise“: erst eine festgelegte Zahl von Stunden vor der Anreise. |
| Stunden vor Anreise | ja, bei „Vor der Anreise“ | 1 bis 336 | 7 | Gezählt ab der Anreisezeit der Reservierung in apaleo. LeoFlex prüft alle 15 Minuten, welche Reservierungen fällig sind; das Zimmer kommt deshalb bis zu 15 Minuten später, nie früher. Reservierungen, die erst nach diesem Zeitpunkt eingehen, bekommen sofort ein Zimmer. |
| Nur saubere Zimmer: Stunden vor Anreise | ja | 0 bis 24 | 6 | Ab diesem Zeitpunkt vergibt LeoFlex nur Zimmer, die sauber, nicht belegt und für den ganzen Aufenthalt frei sind. 0 heißt: erst ab der Anreisezeit. |
| Kein passendes Zimmer frei – neuer Versuch | ja | „Kein automatischer Versuch“, „Alle 15 Minuten“, „Alle 30 Minuten“, „Jede Stunde“, „Alle 2 Stunden“, „Alle 3 Stunden“ | „Alle 15 Minuten“ | Ist ab dem Zeitpunkt „nur saubere Zimmer“ keines frei, gilt die Reservierung als zurückgestellt, nicht als fehlgeschlagen. LeoFlex versucht es in diesem Abstand erneut. |
| Letzter Versuch vor Anreise | ja | „Kein letzter Versuch“, „15 Minuten vorher“, „30 Minuten vorher“, „1 Stunde vorher“ | „30 Minuten vorher“ | Ein letzter Versuch so viele Minuten vor der Anreisezeit; die neuen Versuche laufen nie später. |
| Integrationen | nein | Integrationen aus der Liste oder eingetippte Client-IDs, höchstens 50 | keine | Legt eine dieser Integrationen in apaleo eine Reservierung an, weist LeoFlex ihr kein Zimmer zu. |

Beim ersten Fehlschlag wird das Team benachrichtigt („Kein sauberes Zimmer frei“). Die weiteren Versuche laufen ohne
neue Benachrichtigung und enden, sobald ein Zimmer zugewiesen ist – auch wenn es jemand von Hand in apaleo zuweist –
oder der Gast abgereist ist.

### Wie LeoFlex das Zimmer wählt

In Frage kommen nur Zimmer der gebuchten Kategorie, die apaleo für den ganzen Aufenthalt als frei meldet. Danach
entscheidet die Phase:

| Phase | Wann | Welches Zimmer |
| --- | --- | --- |
| Nur Reihenfolge | vor dem Anreisetag | das erste freie Zimmer der eigenen Reihenfolge |
| Zustand zuerst | am Anreisetag, bis der Zeitpunkt „nur saubere Zimmer“ erreicht ist | zuerst saubere, dann zu prüfende, dann schmutzige, belegte zuletzt; innerhalb jeder Stufe die eigene Reihenfolge |
| Nur saubere Zimmer | ab „Nur saubere Zimmer: Stunden vor Anreise“ | nur saubere und nicht belegte Zimmer, in der eigenen Reihenfolge |

Der Anreisetag ist der Kalendertag des Hotels.

### Vorschau

Die Vorschau rechnet die Werte für eine Anreise zur Standard-Check-in-Zeit des Hotels in apaleo um, z. B.:

| Zeile | Beispiel | Bedeutung |
| --- | --- | --- |
| Anreise laut apaleo | 15:00 Uhr | Die Check-in-Zeit des Hotels in apaleo. |
| Zuweisung | 08:00 Uhr | 7 Stunden vor 15:00 Uhr. Bei „Bei Eingang der Reservierung“ steht „bei Eingang“. |
| Saubere Zimmer bevorzugt | bis 09:00 Uhr | Phase „Zustand zuerst“; „entfällt“, wenn keine Zuweisung in diese Phase fallen kann. |
| Nur saubere Zimmer | ab 09:00 Uhr | 6 Stunden vor 15:00 Uhr. |
| Neuer Versuch | alle 30 Min. | „aus“ bei „Kein automatischer Versuch“. |
| Letzter Versuch | 14:30 Uhr | „aus“ bei „Kein letzter Versuch“. |

Liegt ein Zeitpunkt vor dem Anreisetag, zeigt die Vorschau „Vortag“ oder „… Tage vorher“. Reservierungen mit einer
anderen Anreisezeit, z. B. aus einem Tarif mit späterem Check-in, rechnen mit ihrer eigenen Anreisezeit.

> **Tipp:** Ein Hotel mit Check-in 15:00 Uhr und Reinigung ab 08:00 Uhr fährt gut mit „Vor der Anreise“, 7 Stunden,
> und „nur saubere Zimmer“ 6 Stunden vor Anreise: die Zimmer werden um 08:00 Uhr vergeben, solange noch die eigene
> Reihenfolge und der Zustand zählen; ab 09:00 Uhr nur noch, was schon sauber ist.

### Integrationen ausnehmen

Die Liste bietet die Integrationen an, die in den letzten 30 Tagen Reservierungen in diesem Hotel angelegt haben, mit
der Zahl ihrer Reservierungen. Weitere Client-IDs lassen sich eintippen und mit der Eingabetaste übernehmen. Das
Kreuz an einer Integration entfernt sie wieder.

Typisch ist ein Check-in-Terminal, das Laufkunden anlegt und ihnen das Zimmer selbst zuweist. Für eine ausgenommene
Reservierung schreibt LeoFlex nur einen Eintrag mit dem Ergebnis „Warnung“ ins Protokoll und sendet keine
Benachrichtigung. Entschieden wird beim Anlegen der Reservierung: eine Reservierung, die vor dem Ausnehmen einging und
noch auf ihren Zeitpunkt wartet, bekommt ihr Zimmer trotzdem.

## Registerkarte „Zusatzleistungen“

Eine gebuchte Zusatzleistung kann ein Zimmer mit einem bestimmten Merkmal verlangen: wer den Hund mitbringt, bekommt
ein hundefreundliches Zimmer. Leistungen und Zimmermerkmale kommen aus apaleo; LeoFlex ordnet sie einander zu.

![Die Registerkarte „Zusatzleistungen“. Rahmen 1 markiert den Hinweis zur Wirkung der Zuordnung, Rahmen 2 die Zuordnungen „Hund“ zu „Hundefreundlich“ (4 Zimmer: 101, 102, 103, 104) und „Babybett“ zu „Platz für Babybett“ (8 Zimmer), Rahmen 3 die Schaltflächen „Zeile hinzufügen“ und „Alle Zuordnungen entfernen“, Rahmen 4 den Bereich „Wenn kein Zimmer mit dem Merkmal frei ist“ mit der gewählten Option „Kein Zimmer zuweisen und das Team benachrichtigen“.](bilder/settings-services.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Hinweis | Ist eine zugeordnete Leistung gebucht, kommen nur Zimmer mit dem Merkmal in Frage. Bei mehreren gebuchten Leistungen muss das Zimmer alle Merkmale haben. |
| 2 | Zuordnungen | Je Zeile eine Leistung und ein Merkmal. Darunter die Zimmer, die das Merkmal in apaleo tragen. |
| 3 | Schaltflächen | „Zeile hinzufügen“ fügt eine leere Zeile an; „Alle Zuordnungen entfernen“ leert die Liste nach einer Rückfrage. |
| 4 | Wenn kein Zimmer mit dem Merkmal frei ist | Was geschieht, wenn kein Zimmer mit dem Merkmal frei ist. |

### Zuordnung anlegen

1. „Zeile hinzufügen“ anklicken, wenn keine leere Zeile da ist.
2. Unter „Zusatzleistung (apaleo)“ die Leistung wählen, z. B. „Hund“.
3. Unter „Zimmermerkmal (apaleo)“ das Merkmal wählen, z. B. „Hundefreundlich“.
4. Unter der Zeile prüfen, welche Zimmer das Merkmal haben („4 Zimmer mit diesem Merkmal: 101, 102, 103, 104“).
5. „Speichern“ rechts oben anklicken.

Das rote Minus am Ende einer Zeile („Zuordnung entfernen“) löscht sie. Auch diese Änderung gilt erst nach „Speichern“.

### Felder

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| Zusatzleistung (apaleo) | ja, sobald die Zeile ein Merkmal hat | die Leistungen des Hotels in apaleo, mit Code | leer | Die Leistung, die das Merkmal verlangt. |
| Zimmermerkmal (apaleo) | ja, sobald die Zeile eine Leistung hat | die Zimmermerkmale in apaleo, mit Zahl der Zimmer | leer | Das Merkmal, das ein Zimmer für diese Leistung haben muss. |
| Wenn kein Zimmer mit dem Merkmal frei ist | ja | „Ein anderes Zimmer derselben Kategorie zuweisen, ohne das Merkmal“, „Kein Zimmer zuweisen und das Team benachrichtigen“ | „Kein Zimmer zuweisen und das Team benachrichtigen“ | Die erste Option weist ein Zimmer der gebuchten Kategorie ohne das Merkmal zu und vermerkt es im Protokoll. Die zweite weist nichts zu und benachrichtigt das Team („Kein Zimmer mit passendem Merkmal“). |

Höchstens 50 Zuordnungen. Eine ganz leere Zeile wird beim Speichern übergangen, eine doppelte nur einmal gespeichert.
Die eigene Zimmerreihenfolge gilt in beiden Fällen. Ist ein Zimmer mit dem Merkmal frei, aber noch nicht sauber, wartet
LeoFlex auf die Reinigung, statt auszuweichen.

> **Tipp:** Übliche Zuordnungen sind „Hund“ zu einem Merkmal für hundefreundliche Zimmer, „Babybett“ zu den Zimmern,
> in die ein Babybett passt, und eine Leistung für barrierefreie Zimmer zum Merkmal „Barrierefrei“. Steht unter der
> Zeile „Kein Zimmer hat dieses Merkmal in apaleo.“, würde jede Reservierung mit dieser Leistung kein passendes Zimmer
> finden: zuerst in apaleo das Merkmal den Zimmern zuweisen.

### In apaleo gelöschte Leistungen und Merkmale

Wird eine zugeordnete Leistung oder ein Merkmal in apaleo gelöscht, bleibt die Zeile mit dem gespeicherten Namen
stehen, ist rot markiert und trägt „In apaleo gelöscht“.

| Hinweis unter der Zeile | Bedeutung | Was tun |
| --- | --- | --- |
| „Das Merkmal „…“ gibt es in apaleo nicht mehr. …“ | Kein Zimmer hat das Merkmal mehr; jede Reservierung mit der Leistung findet kein passendes Zimmer. LeoFlex benachrichtigt das Team je Reservierung („Zugeordnetes Merkmal in apaleo gelöscht“). | Ein anderes Merkmal wählen oder die Zeile entfernen, dann „Speichern“. |
| „Die Leistung „…“ gibt es in apaleo nicht mehr. …“ | Die Leistung kann nicht mehr gebucht werden; die Zeile wirkt nicht mehr. | Die Zeile entfernen. |
| „Leistung und Merkmal gibt es in apaleo nicht mehr. …“ | Die Zeile wirkt nicht mehr. | Die Zeile entfernen. |

## Speichern

Die Registerkarten „Zuweisung“ und „Zusatzleistungen“ speichern gemeinsam mit „Speichern“ rechts oben. Die Schaltfläche
ist aktiv, sobald sich etwas geändert hat. Danach erscheint „Die Einstellungen der Zimmerzuweisung wurden gespeichert.“
Die neuen Regeln gelten für jede Zuweisung ab diesem Moment.

## Registerkarte „Reihenfolge“

Die Reihenfolge bestimmt, welches freie Zimmer einer Kategorie zuerst vergeben wird. Sie gilt in jeder Phase innerhalb
der jeweiligen Stufe.

![Die Registerkarte „Reihenfolge“ mit dem Hinweis „Sortierung einfach erklärt“ und vier Kategorien. Die Kategorie „Doppelzimmer Superior“ (12 Zimmer) ist geöffnet und zeigt die Zimmer 207 bis 212, dann 201 bis 206. Rahmen 1 markiert den Griff zum Verschieben der Kategorie, Rahmen 2 die Schaltflächen zum aufsteigenden und absteigenden Sortieren, Rahmen 3 die Zimmer der Kategorie, Rahmen 4 die Schaltfläche „Reihenfolge speichern“.](bilder/settings-order.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | Griff | Kategorie mit der Maus nach oben oder unten ziehen. |
| 2 | Sortieren | „Zimmernamen aufsteigend sortieren“ bzw. „absteigend“: ordnet die Zimmer der Kategorie nach ihrem Namen. |
| 3 | Zimmer | Die Zimmer der geöffneten Kategorie in ihrer Reihenfolge, zu lesen von links nach rechts und von oben nach unten. |
| 4 | Reihenfolge speichern | Speichert die Reihenfolge. |

### Reihenfolge festlegen

1. Die Registerkarte „Reihenfolge“ anklicken.
2. Eine Kategorie anklicken, um sie zu öffnen. Es ist immer nur eine Kategorie geöffnet.
3. Die Zimmer mit der Maus an ihre Stelle ziehen oder mit den Sortier-Schaltflächen ordnen.
4. „Reihenfolge speichern“ rechts oben anklicken.

Die Meldung „Die Zimmerreihenfolge wurde gespeichert.“ bestätigt es. Die Reihenfolge speichert unabhängig von den
anderen beiden Registerkarten. Zimmer, die noch nie eingeordnet wurden, etwa ein neues Zimmer in apaleo, folgen den
eingeordneten nach ihrem Namen. Jede gespeicherte Änderung löst die Benachrichtigung „Sortierung geändert“ aus.

> **Tipp:** Zimmer, die das Hotel bevorzugt vergeben will – ruhige Hofseite, frisch renoviert –, kommen nach vorn;
> Zimmer, die für Spätbucher frei bleiben sollen, nach hinten.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Room Assignment Plus ist für dieses Hotel aktuell nicht aktiv.“ | Das Hotel hat den Tarif Standard oder das Modul ist nicht aktiv. | Unter „Module“ den Tarif Plus buchen, siehe [Module aktivieren und verwalten](../account/modules.md). |
| „Die Einstellungen der Zimmerzuweisung konnten nicht geladen werden.“ | LeoFlex hat apaleo nicht erreicht. | Seite neu laden. Bleibt die Meldung, [Supportanfrage senden](../help/support-request.md). |
| „Die Einstellungen der Zimmerzuweisung konnten nicht gespeichert werden.“ | Die Werte wurden nicht übernommen, z. B. weil apaleo eine Leistung oder ein Merkmal nicht kennt. | Leistungen und Merkmale prüfen und erneut speichern. |
| „Bitte wählen Sie Zusatzleistung und Zimmermerkmal.“ | Eine Zeile hat nur eine der beiden Angaben. Beim Speichern wechselt die Seite deshalb zu „Zusatzleistungen“ und markiert die Zeile. | Die fehlende Angabe wählen oder die Zeile entfernen. |
| „In apaleo ist für dieses Hotel keine Check-in-Zeit hinterlegt.“ | Die Vorschau hat keine Uhrzeit zum Rechnen. Die Zuweisung arbeitet trotzdem, mit der Anreisezeit jeder Reservierung. | In apaleo die Check-in-Zeit des Hotels pflegen. |
| „Für dieses Hotel wurden aktuell keine Zimmer aus apaleo geladen.“ | apaleo meldet für das Hotel keine Zimmer. | In apaleo prüfen, ob Zimmer angelegt sind. |
| „Die Zimmerreihenfolge konnte nicht gespeichert werden.“ | Die Reihenfolge wurde nicht übernommen. | Erneut speichern; bleibt die Meldung, Seite neu laden. |

## Was diese Funktion nicht tut

- Sie weist einzelnen Reservierungen kein Zimmer von Hand zu. Das geschieht in apaleo.
- Sie legt keine Zimmermerkmale, Leistungen oder Check-in-Zeiten an.
- Sie bevorzugt keine Kategorie gegenüber einer anderen: vergeben wird immer die gebuchte Kategorie.
- Die Regeln gelten nicht rückwirkend für Reservierungen, die schon ein Zimmer haben.

## Verwandte Seiten

- [Protokoll](logs.md) – jede Zuweisung mit Ergebnis und Hinweis
- [Benachrichtigungen](../account/notifications.md) – wer über Warnungen und Fehler informiert wird
- [Module aktivieren und verwalten](../account/modules.md) – Tarif Standard oder Plus buchen
