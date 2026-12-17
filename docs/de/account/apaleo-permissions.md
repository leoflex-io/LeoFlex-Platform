---
titel: apaleo-Berechtigungen
kurzfassung: Wie die apaleo-App jedes gebuchten Tarifs und für den AI Concierge der apaleo MCP verbunden werden, was „Verbunden“, „Nicht verbunden“ und „Noch keine App“ bedeuten, was der rote Hinweis über jeder Seite sagt, was geschieht, wenn alle Apps verbunden sind, und was bei einer fehlgeschlagenen Verbindung zu tun ist.
description: "apaleo-Berechtigungen: die apaleo-App jedes gebuchten Tarifs verbinden, den Status „Verbunden“ verstehen und Fehlermeldungen beheben, wenn es nicht klappt."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-16
---

# apaleo-Berechtigungen

Die Seite „apaleo Berechtigungen“ zeigt je gebuchtem Tarif die eigene apaleo-App und ob sie in apaleo bestätigt ist.
Jede App hat genau die Rechte, die ihr Tarif braucht. Ein Tarif wird erst aktiviert, wenn seine App verbunden ist.
Verbunden wird eine App von einem Account-Administrator. Ist der AI Concierge gebucht, steht darunter zusätzlich der
apaleo MCP, über den der AI Concierge live auf apaleo zugreift (siehe [Der apaleo MCP](#der-apaleo-mcp-ai-concierge)).

## Voraussetzungen

- Account-Administrator in LeoFlex.
- Für die Bestätigung in apaleo: Account-Administrator im apaleo-Konto dieses Hotels.

## Die Seite

1. In der Navigation „Account“ aufklappen und „apaleo Berechtigungen“ anklicken.

![Der Abschnitt „Apps je Tarif“ mit drei Tarifen und der Zeile „apaleo MCP – AI Concierge“, darüber der rote Hinweis mit drei offenen Verbindungen. Rahmen 1 markiert „Verbunden“ bei Channel Manager · Basic, Rahmen 2 „Nicht verbunden“ bei Messaging · AI Concierge, Rahmen 3 „Verbinden“ in derselben Zeile, Rahmen 4 „Nicht verbunden“ beim apaleo MCP.](bilder/apaleo-permissions.png)

| Status | Bedeutung |
| --- | --- |
| Verbunden | Die App des Tarifs ist in apaleo bestätigt. Darunter steht, wann („Verbunden am …“). |
| Nicht verbunden | Die App ist bereit, aber noch nicht in apaleo bestätigt. Verbinden wie unter [Eine App verbinden](#eine-app-verbinden). |
| Noch keine App | LeoFlex bietet für diesen Tarif keine eigene App an. Nichts zu tun. |

Ist noch kein Tarif gebucht, zeigt die Seite nur „Es ist noch kein Tarif gebucht.“ Dann ist nichts zu tun.

## Der rote Hinweis über jeder Seite

Ist die App eines gebuchten Tarifs noch nicht verbunden, steht über jeder Seite der rote Hinweis „Nicht alle
apaleo-Apps Ihrer gebuchten Tarife sind verbunden“ mit der Zahl der offenen Apps. Er bleibt, bis alle Apps verbunden
sind. Tarife mit „Noch keine App“ zählen nicht mit; ein nicht verbundener apaleo MCP zählt mit.

![Der rote Hinweis über der Seite: „Nicht alle apaleo-Apps Ihrer gebuchten Tarife sind verbunden (3 offen). Bitte verbinden Sie die fehlenden Apps.“ Der Knopf „Apps verbinden“ ist rot umrandet.](bilder/apaleo-apps-banner.png)

1. Im Hinweis „Apps verbinden“ anklicken.
2. Die Seite „apaleo Berechtigungen“ öffnet sich. Jede App mit „Nicht verbunden“ wie unter
   [Eine App verbinden](#eine-app-verbinden) verbinden.

Auf der Seite „apaleo Berechtigungen“ selbst nennt der Hinweis nur die Zahl; verbunden wird in den Zeilen der Tarife.
Den Hinweis sehen nur Account-Administratoren. In einer Support-Sitzung erscheint er nicht, denn der Support kann keine
App in apaleo bestätigen.

## Eine App verbinden

1. In der Zeile des Tarifs „Verbinden“ anklicken (Rahmen 3).
2. apaleo öffnet die Seite der App. Mit dem apaleo-Konto eines Account-Administrators anmelden, falls apaleo danach
   fragt, den Account dieses Hotels wählen und die App bestätigen. Die Anfrage gilt 10 Minuten.
3. apaleo leitet zurück auf diese Seite.

### Ergebnis

LeoFlex meldet „apaleo-App verbunden“, und der Tarif steht auf „Verbunden“. Tarife, die sich eine App teilen, sind
damit gemeinsam verbunden. Ist danach keine App mehr offen, verschwindet der rote Hinweis.

## Der apaleo MCP (AI Concierge)

Der AI Concierge greift über den apaleo MCP live auf apaleo zu: Verfügbarkeit, Preise, Reservierungen, Zusatzleistungen
und Zahlungslinks. Der apaleo MCP nimmt die App des Tarifs nicht an, sondern braucht eine eigene Anmeldung. Solange der
AI Concierge gebucht ist, steht er deshalb als eigene Zeile „apaleo MCP – AI Concierge“ unter den Tarifen (Rahmen 4),
mit denselben Status wie eine App.

### Zusammen mit der App des AI Concierge

1. In der Zeile „Messaging · AI Concierge“ „Verbinden“ anklicken und die App in apaleo bestätigen, wie unter
   [Eine App verbinden](#eine-app-verbinden).
2. apaleo führt danach direkt zur Anmeldung beim apaleo MCP. Mit dem apaleo-Konto eines Account-Administrators
   anmelden, falls apaleo danach fragt, den Account dieses Hotels wählen und den Zugriff erlauben. Die Anmeldung gilt
   10 Minuten.
3. apaleo leitet zurück auf diese Seite.

LeoFlex meldet „apaleo MCP verbunden“. Beide Zeilen stehen auf „Verbunden“. Lässt sich die Anmeldung beim apaleo MCP
nicht starten, meldet LeoFlex „apaleo-App verbunden“ und „apaleo MCP nicht verbunden“; dann den apaleo MCP wie unten
allein verbinden.

### Den apaleo MCP allein verbinden

Ist die App des AI Concierge verbunden, der apaleo MCP aber nicht, etwa weil die Anmeldung abgebrochen wurde, steht
seine Zeile auf „Nicht verbunden“.

1. In der Zeile „apaleo MCP – AI Concierge“ „Verbinden“ anklicken.
2. Bei apaleo anmelden, den Account dieses Hotels wählen und den Zugriff erlauben.
3. apaleo leitet zurück auf diese Seite. LeoFlex meldet „apaleo MCP verbunden“.

Der apaleo MCP wird einmal je Account verbunden und gilt für alle Hotels des Accounts.

### Bei einer Kündigung

Wird der AI Concierge gekündigt, beendet LeoFlex die Verbindung zum apaleo MCP mit der App des Tarifs und meldet sie
bei apaleo ab. Wer den AI Concierge später erneut bucht, verbindet App und apaleo MCP wieder wie oben.

## Wenn alle Apps verbunden sind

Sind die Apps aller gebuchten Tarife verbunden, greifen die Module nur noch über ihre Apps auf apaleo zu. Was noch an
der Freigabe aus der ersten Anmeldung des Accounts hängt (siehe [Anmelden](../getting-started/sign-in.md#schritte)),
überträgt LeoFlex auf die Apps. Die Module laufen ohne Unterbrechung weiter.

## Eine App in apaleo trennen

Wird eine App in apaleo getrennt, erreicht das Modul apaleo nicht mehr. LeoFlex kündigt die Tarife dieser App deshalb
sofort, wie bei einer Kündigung unter [Module aktivieren und verwalten](modules.md), und schickt eine Benachrichtigung
„Modul nach Trennung in apaleo gekündigt“. Wer das Modul weiter nutzen möchte, bucht es erneut und verbindet seine App.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „apaleo-App nicht verbunden“ / „Die Anfrage ist abgelaufen. …“ | Die App wurde nicht innerhalb von 10 Minuten bestätigt. | „Verbinden“ erneut anklicken und die App gleich bestätigen. |
| „apaleo-App nicht verbunden“ / „Die App wurde in einem anderen apaleo-Account bestätigt als dem, mit dem LeoFlex verbunden ist. …“ | In apaleo war ein anderer Account gewählt. LeoFlex hat nichts gespeichert. | In apaleo den Account dieses Hotels wählen und „Verbinden“ erneut anklicken. |
| „apaleo-App nicht verbunden“ / „apaleo hat die Verbindung nicht bestätigt. …“ | apaleo hat die App nicht freigegeben, z. B. weil die Bestätigung abgebrochen wurde. | „Verbinden“ erneut anklicken. Bleibt es dabei, den LeoFlex-Support kontaktieren. |
| „apaleo MCP nicht verbunden“ / „Die Anmeldung ist abgelaufen. …“ | Die Anmeldung beim apaleo MCP wurde nicht innerhalb von 10 Minuten abgeschlossen. | In der Zeile „apaleo MCP – AI Concierge“ „Verbinden“ anklicken und gleich anmelden. |
| „apaleo MCP nicht verbunden“ / „Die Anmeldung erfolgte in einem anderen apaleo-Account als dem, mit dem LeoFlex verbunden ist. …“ | Bei der Anmeldung war ein anderer apaleo-Account gewählt. LeoFlex hat nichts gespeichert. | Bei der Anmeldung den Account dieses Hotels wählen und „Verbinden“ erneut anklicken. |
| „apaleo MCP nicht verbunden“ / „apaleo hat keine dauerhafte Verbindung bestätigt. …“ | apaleo hat den Zugriff nicht dauerhaft freigegeben, z. B. weil die Anmeldung abgebrochen wurde. | „Verbinden“ erneut anklicken. Bleibt es dabei, den LeoFlex-Support kontaktieren. |
| apaleo verweigert die Bestätigung | Das apaleo-Konto ist kein Account-Administrator. | Die Bestätigung von einem Account-Administrator in apaleo erteilen lassen. |
| „Die apaleo-Freigabe deckt diese Buchung noch nicht ab, daher wurde nichts aktiviert. …“ (im Modul-Assistenten) | Die App des Tarifs ist noch nicht verbunden, oder sie erreicht ein gebuchtes Hotel nicht. | Im Assistenten „Nächster Schritt“ anklicken und die Bestätigung in apaleo durchführen, dabei das im Hinweis „apaleo-Freigabe erforderlich“ genannte Hotel oder alle Hotels auswählen. |

## Was diese Funktion nicht tut

- Einzelne Rechte einer App an- oder abwählen: Jede App hat die Rechte ihres Tarifs fest.
- Benutzerrechte in apaleo vergeben: Wer in LeoFlex Account-Administrator ist, bestimmt apaleo.

## Verwandte Seiten

- [Module aktivieren und verwalten](modules.md) – „Nächster Schritt“ bei fehlenden Rechten
- [Anmelden](../getting-started/sign-in.md) – die erste Verbindung mit apaleo
- [KI-Concierge](../messaging/ai-concierge.md) – was der AI Concierge über den apaleo MCP tut
