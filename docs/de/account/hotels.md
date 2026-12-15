---
titel: Hotels
kurzfassung: Die Hotels des Accounts aus apaleo ansehen, filtern, öffnen und neue Hotels aus apaleo übernehmen.
description: "Hotels des LeoFlex-Accounts: Liste aus apaleo ansehen, filtern und öffnen, Hoteldaten nur zur Ansicht, neue Hotels mit „Synchronisieren“ übernehmen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Hotels

Die Seite „Hotels“ listet die Hotels des Accounts, wie LeoFlex sie aus apaleo übernommen hat. Name, Adresse und
Status kommen aus apaleo und werden dort gepflegt; LeoFlex zeigt sie nur an. Neue Hotels, die in apaleo angelegt
wurden, übernimmt „Synchronisieren“.

## Voraussetzungen

- Angemeldet im Kontext „Account“.
- Die Liste sehen alle Benutzer. Account-Administratoren sehen alle Hotels des Accounts, andere Benutzer nur die
  Hotels, die apaleo ihnen zuordnet.
- „Synchronisieren“ sehen nur Account-Administratoren.

## Die Liste

1. In der Navigation „Hotels“ anklicken.

![Die Seite „Hotels“ mit den Hotels „Alpenblick Innsbruck“ und „Alpenblick Salzburg“, beide mit Status „Live“. Rahmen 1 markiert „Synchronisieren“, Rahmen 2 „Filter“, Rahmen 3 das Menü mit den drei Punkten, Rahmen 4 den Pfeil zum Öffnen des Hotels.](bilder/hotels-overview.png)

| Nr. | Element | Wofür |
| --- | --- | --- |
| 1 | Synchronisieren | Sucht in apaleo nach Hotels, die LeoFlex noch nicht kennt. |
| 2 | Filter | Zeigt nur Hotels mit einem Status („Live“, „Test“) oder in einem Land. |
| 3 | Drei Punkte | Öffnet das Menü mit „Information“. |
| 4 | Pfeil | „Hotel öffnen“: wechselt in den Kontext des Hotels und zeigt sein Dashboard. |

| Spalte | Inhalt |
| --- | --- |
| Hotels | Name des Hotels, darunter Straße, Postleitzahl, Ort und Land aus apaleo. |
| Status | „Live“ für ein Hotel im Betrieb, „Test“ für ein Testhotel in apaleo. |

## Hoteldaten ansehen

1. In der Zeile des Hotels die drei Punkte anklicken.
2. „Information“ anklicken.

![Der Dialog „Alpenblick Innsbruck“ mit dem Hinweis, dass die Daten in apaleo bearbeitet werden, und den Feldern Name, Code, Status, Straße und Hausnummer, Adresszusatz, Postleitzahl, Stadt und Land.](bilder/hotels-information.png)

| Feld | Bedeutung |
| --- | --- |
| Name | Der Name des Hotels in apaleo. |
| Code | Die Kennung des Hotels in apaleo, z. B. `ALPB-INN`. Sie steht auch in der Adresse der Hotelseiten im Dashboard. |
| Status | „Live“ oder „Test“, wie in apaleo. |
| Straße und Hausnummer, Adresszusatz, Postleitzahl, Stadt, Land | Die Anschrift des Hotels in apaleo. |

Alle Felder sind gesperrt. Der Dialog sagt: „Diese Daten sind hier nur zur Ansicht verfügbar und müssen direkt in
apaleo bearbeitet werden.“

## Neue Hotels aus apaleo übernehmen

Ein Hotel, das nach dem Onboarding in apaleo angelegt wurde, kennt LeoFlex erst nach der Übernahme. Erst dann lässt
sich ein Modul dafür aktivieren.

1. Rechts oben „Synchronisieren“ anklicken.
2. Findet LeoFlex keine neuen Hotels, erscheint unten die Meldung „Aktuell sind keine neuen Properties aus apaleo
   verfügbar.“ Dann ist nichts weiter zu tun.
3. Findet LeoFlex neue Hotels, öffnet sich der Dialog „Neue Properties importieren“ mit Name und Status jedes
   gefundenen Hotels. „Properties importieren“ anklicken.

„Properties importieren“ gleicht dabei alle Hotels des Accounts mit apaleo ab: Die neuen kommen dazu, Name und
Anschrift der bekannten werden aus apaleo übernommen. Ein Hotel, das in apaleo archiviert ist, bleibt in der Liste;
seine Module werden pausiert.

Den Dialog „Neue Properties importieren“ zeigt LeoFlex einem Account-Administrator auch von selbst, einmal nach der
Anmeldung, wenn es in apaleo neue Hotels gibt. „Schließen“ verschiebt die Übernahme; „Synchronisieren“ holt sie
jederzeit nach.

## Ergebnis

Nach der Übernahme meldet LeoFlex „Der Property-Bestand wurde erfolgreich synchronisiert.“ Die neuen Hotels stehen in
der Liste und in der Auswahl „Kontext“.

## Was diese Seite nicht tut

- Hotels anlegen, umbenennen oder löschen: das geschieht in apaleo.
- Benutzern Hotels zuordnen: das geschieht in apaleo über die Rechte des Benutzers.
- Module eines Hotels verwalten: das geschieht unter [Module aktivieren und verwalten](modules.md).

## Verwandte Seiten

- [Module aktivieren und verwalten](modules.md) – ein Modul für ein Hotel buchen
- [Die Oberfläche](../getting-started/interface.md) – zwischen Account und Hotel wechseln
