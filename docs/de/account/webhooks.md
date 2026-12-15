---
titel: Webhook Queue
kurzfassung: Die Ereignisse prüfen, die apaleo an LeoFlex meldet, fehlgeschlagene neu starten oder fertigmelden und die Webhooks des Accounts mit apaleo abgleichen.
description: "Webhook Queue in LeoFlex: Meldungen von apaleo prüfen, fehlerhafte Einträge neu starten oder fertigmelden, die Webhooks des Accounts mit apaleo abgleichen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Webhook Queue

apaleo meldet jede Änderung, die ein Modul betrifft – eine neue Reservierung, ein Check-in, ein geschlossenes Folio –,
als Webhook an LeoFlex. Die „Webhook Queue“ zeigt diese Meldungen und ob LeoFlex sie verarbeitet hat. Sie hilft bei der
Fehlersuche: Ein fehlerhafter Eintrag erklärt, warum ein Modul auf eine Reservierung nicht reagiert hat.

## Voraussetzungen

- Account-Administrator in apaleo.
- Für den Account sind Webhooks in apaleo eingerichtet. Sonst fehlt der Eintrag in der Navigation.

## Die Seite

1. In der Navigation „Webhook Queue“ anklicken.

![Die Seite „Webhook Queue“ mit sechs Einträgen vom 27.11.2026, z. B. Reservation/reservation-created für Alpenblick Innsbruck mit Status „Abgeschlossen“ und Reservation/reservation-checked-in mit Status „Fehlerhaft“. Rahmen 1 markiert „Webhooks abgleichen“ und „Aktualisieren“, Rahmen 2 den Status „Fehlerhaft“, Rahmen 3 das Menü mit den drei Punkten in dieser Zeile.](bilder/webhooks-overview.png)

| Spalte | Bedeutung |
| --- | --- |
| Zeitpunkt | Wann die Meldung eintraf; die Liste ist nach Zeitpunkt sortiert, neueste zuerst. |
| Webhook | Bereich und Ereignis, z. B. `Reservation/reservation-created`, darunter der Absender (apaleo). |
| Hotel | Das Hotel der Meldung, oder „Accountweit“. |
| Modul | Das Modul, das die Meldung verarbeitet, oder „Core“. |
| Signatur | „Signiert“, „Unsigniert“ oder „Signaturfehler“: ob die Meldung die Signatur von LeoFlex trug. |
| Status | „neu“ (wartet), „In Arbeit“, „Abgeschlossen“ oder „Fehlerhaft“. Beim Darüberfahren über „Fehlerhaft“ steht der Grund. |

Bei schmalem Fenster stehen „Modul“ und „Signatur“ hinter dem Pfeil links in der Zeile. Neue Meldungen erscheinen
von selbst; „Aktualisieren“ lädt die Liste neu. Die Suche und „Filter“ (Status, Provider, Hotel) grenzen die Liste
ein.

## Einen fehlerhaften Eintrag behandeln

1. In der Zeile die drei Punkte anklicken (Rahmen 3).
2. „Payload anzeigen“ zeigt die Meldung, wie apaleo sie gesendet hat: Provider, Event, externe Event-ID und Inhalt.
3. „Neu starten“ stellt den Eintrag wieder in die Warteschlange; LeoFlex verarbeitet ihn erneut.
4. „Fertigmelden“ schließt einen Eintrag ab, der nicht mehr verarbeitet werden soll, z. B. weil die Reservierung
   inzwischen von Hand bearbeitet wurde. Der Dialog „Webhook fertigmelden“ fragt nach; „Jetzt fertigmelden“ ist
   endgültig.

![Das Menü eines fehlerhaften Eintrags mit „Payload anzeigen“, „Neu starten“ und „Fertigmelden“.](bilder/webhooks-row-menu.png)

„Neu starten“ und „Fertigmelden“ gibt es nur bei „Fehlerhaft“. Bei Einträgen der Zimmerzuweisung führt „Zum
Protokoll“ in das Protokoll der Zimmerzuweisung mit dieser Reservierung.

## Webhooks abgleichen

„Webhooks abgleichen“ (Rahmen 1) prüft die Webhooks des Accounts in apaleo: Fehlende legt LeoFlex an, nicht mehr
benötigte entfernt es, die übrigen signiert es für künftige Meldungen. LeoFlex meldet danach „Die apaleo-Webhooks
wurden abgeglichen: …“.

Den Abgleich anstoßen, wenn Einträge „Unsigniert“ oder „Signaturfehler“ zeigen oder ein Modul auf Reservierungen nicht
reagiert und in der Liste keine Meldungen dazu eintreffen.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Der Webhook konnte nicht erneut gestartet werden.“ | Der Eintrag ließ sich nicht neu einreihen. | Später erneut versuchen. |
| „Die apaleo-Webhooks konnten nicht abgeglichen werden.“ | apaleo war nicht erreichbar, oder es fehlen Rechte. | [apaleo-Berechtigungen](apaleo-permissions.md) prüfen und erneut abgleichen. |
| „Für diesen Webhook ist kein Payload gespeichert.“ | Der Inhalt der Meldung ist nicht mehr gespeichert. | Nichts zu tun; Status und Grund bleiben sichtbar. |
| Ein Eintrag bleibt „Fehlerhaft“ nach „Neu starten“ | Die Ursache besteht weiter, z. B. eine fehlende Einstellung im Modul. | Den Grund beim Darüberfahren lesen und im Modul beheben; sonst [Supportanfrage senden](../help/support-request.md). |

## Was diese Funktion nicht tut

- Webhooks in apaleo von Hand anlegen: das übernimmt „Webhooks abgleichen“.
- Die Reservierung selbst ändern: dafür apaleo.

## Verwandte Seiten

- [apaleo-Berechtigungen](apaleo-permissions.md) – die Rechte, die LeoFlex in apaleo braucht
- [Benachrichtigungen](notifications.md) – Meldungen bei unsignierten Webhooks
