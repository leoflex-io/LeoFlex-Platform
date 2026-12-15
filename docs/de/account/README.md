---
titel: Account
kurzfassung: Was im Kontext „Account“ eingerichtet wird – Hotels, Module, Gutscheine, Abrechnung, Vertrag, Berechtigungen, Freigaben, Benachrichtigungen, API-Zugang und Webhooks.
description: "Account in LeoFlex: Hotels aus apaleo, Module, Gutscheine, Abrechnung, Vertrag, apaleo-Berechtigungen, Freigaben, Benachrichtigungen, API-Zugang und Webhooks."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-14
---

# Account

Im Kontext „Account“ steht alles, was für das ganze Unternehmen gilt: welche Hotels LeoFlex kennt, welche Module
gebucht sind, wohin die Rechnungen gehen, welcher Vertrag gilt und wer zugreifen darf. Den Kontext wählt das Feld
„Kontext“ oben in der Navigation, siehe [Die Oberfläche](../getting-started/interface.md).

Die meisten Seiten sieht nur, wer in apaleo **Account-Administrator** ist. Andere Benutzer sehen von diesem Kapitel
nur „Hotels“ (die Hotels, die apaleo ihnen zuordnet) und „Benachrichtigungen“.

## Seiten in der Reihenfolge der Arbeit

| Seite | Wofür | Sichtbar für |
| --- | --- | --- |
| [Hotels](hotels.md) | Die Hotels des Accounts aus apaleo ansehen und neue Hotels übernehmen. | alle; Übernehmen nur Admin |
| [Module aktivieren und verwalten](modules.md) | Ein Modul buchen, den Tarif wechseln, pausieren, kündigen; was die Modulliste zeigt. | nur Admin |
| [Gutscheine](coupons.md) | Einen Gutscheincode einlösen oder einen Gutschein über den Anmeldelink hinterlegen. | nur Admin |
| [Rechnungsprofile](billing-profiles.md) | Rechnungsadresse, Firmendaten und Zahlungsmittel hinterlegen. | nur Admin |
| [Rechnungen](invoices.md) | Die monatlichen Rechnungen ansehen und herunterladen. | nur Admin |
| [Vertrag](contract.md) | Den Plattformvertrag lesen, herunterladen und eine neue Fassung bestätigen. | nur Admin |
| [apaleo-Berechtigungen](apaleo-permissions.md) | Die apaleo-App jedes gebuchten Tarifs verbinden und prüfen, ob sie verbunden ist. | nur Admin |
| [Support-Freigaben](support-access.md) | Dem LeoFlex-Support Zugang geben und ihn wieder beenden. | nur Admin |
| [Datenschutz & Tracking](privacy-tracking.md) | Die Einwilligung zur Conversion-Messung erteilen oder widerrufen. | nur Admin |
| [Benachrichtigungen](notifications.md) | Festlegen, welche Ereignisse im Dashboard und per E-Mail gemeldet werden. | alle |
| [API-Zugang](api-access.md) | Zugänge für eigene Programme an der LeoFlex-API anlegen. | nur Admin |
| [Webhook Queue](webhooks.md) | Eingehende Ereignisse aus apaleo und ihre Verarbeitung prüfen. | nur Admin |

„Nur Admin“ heißt: Account-Administrator in apaleo. Die Rolle wird in apaleo vergeben, nicht in LeoFlex. Öffnet
ein anderer Benutzer die Adresse einer solchen Seite direkt, zeigt LeoFlex stattdessen das Dashboard.

## Verwandte Seiten

- [Die Oberfläche](../getting-started/interface.md) – Kontext, Navigation und Kopfleiste
- [Supportanfrage senden](../help/support-request.md) – Hilfe anfordern
