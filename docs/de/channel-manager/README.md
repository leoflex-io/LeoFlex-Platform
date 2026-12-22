---
titel: Channel Manager – Überblick
kurzfassung: Was der Channel Manager tut, wo er im Dashboard steht und welche Seite welchen Arbeitsschritt beschreibt – von der Einrichtung über Portale und Mapping bis zu Buchungen, Zahlungen und Protokoll.
description: "Channel Manager von LeoFlex: Verfügbarkeiten, Preise und Restriktionen aus apaleo an Portale wie Booking.com oder Airbnb, Buchungen zurück; Tarife und Seiten."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-22
---

# Channel Manager

Der Channel Manager verkauft die Zimmer eines Hotels über Buchungsportale wie Booking.com, Expedia oder Airbnb. Er
sendet Verfügbarkeiten, Preise und Restriktionen aus apaleo an die Portale und schreibt die Buchungen der Portale als
Reservierungen nach apaleo. Er wird je Hotel gebucht.

## Seiten dieses Kapitels

| Seite | Inhalt |
| --- | --- |
| [So funktioniert es](how-it-works.md) | Was zwischen apaleo, Channex und den Portalen hin- und hergeht und wann. |
| [Einrichten](setup.md) | Die Reihenfolge der Einrichtung und jedes Feld der Seite „Einstellungen“ des Channel Managers. |
| [Channex beim Portal freischalten](extranet.md) | Überblick: wo jedes Portal Channex freischaltet, und die Vorbereitung eines Wechsels. |
| [Booking.com verbinden](booking-com.md) | Channex im Extranet von Booking.com hinterlegen und das Portal verbinden. |
| [Expedia verbinden](expedia.md) | Channex in Expedia Partner Central wählen oder den Anbieter wechseln und das Portal verbinden. |
| [HRS verbinden](hrs.md) | Channex im Hotel Service Portal autorisieren, das Portal verbinden und die Mapping-Regeln von HRS. |
| [HyperGuest verbinden](hyperguest.md) | Channex bei HyperGuest als ARI-Quelle wählen und das Portal verbinden. |
| [Feratel verbinden](feratel.md) | Die Schnittstelle zu Channex im feratel WebClient einrichten und das Portal verbinden. |
| [Portale verbinden](portals.md) | Booking.com, Expedia, HRS, HyperGuest und Feratel verbinden, bearbeiten, deaktivieren und trennen. |
| [Mapping](mapping.md) | Die Zimmer und Raten eines Portals den Zimmerkategorien und Raten in apaleo zuordnen. |
| [Buchungen](bookings.md) | Die Buchungsübersicht, die Zimmer einer Buchung, Zuordnung, Storno und No-Show. |
| [Zahlungen](payments.md) | Virtuelle Kreditkarten, Zahlungen der Portale, Erstattungen – was LeoFlex tut und was das Hotel tut. |
| [Airbnb](airbnb.md) | Airbnb über die Anmeldung verbinden, Inserate zuordnen, Verbindung teilen, Performance Dashboard. |
| [Protokoll und Aufträge](logs.md) | Die Aufgabenqueue und das Protokoll des Channel Managers. |

## Wo der Channel Manager im Dashboard steht

Alle Seiten liegen im Kontext eines Hotels (Feld „Kontext“, siehe [Die Oberfläche](../getting-started/interface.md)).

| Navigation | Seite |
| --- | --- |
| Channel Manager › Portale | Die verbundenen Portale des Hotels |
| Channel Manager › Buchungen | Die Buchungen, die von den Portalen kamen |
| Channel Manager › Aufgabenqueue | Die Aufträge, die LeoFlex im Hintergrund ausführt |
| Protokolle › Channel Manager | Das Protokoll des Channel Managers |
| Einstellungen › Channel Manager | Preisformat, Zahlungen, Preisanpassung |

Die Seiten sieht nur, wer in apaleo Account-Administrator ist.

## Tarife

| Tarif | Umfang |
| --- | --- |
| Basic | Portale verbinden, Mapping, Verfügbarkeiten und Preise senden, Buchungen nach apaleo schreiben, Zahlungen verbuchen, Protokoll |
| Communication | Basic und zusätzlich die Nachrichten der Gäste aus den Portalen. Sie stehen im Posteingang des Moduls Messaging, siehe [Posteingang](../messaging/inbox.md). |

Den Tarif wählt man beim Aktivieren des Moduls, siehe [Module aktivieren und verwalten](../account/modules.md).

## Verwandte Seiten

- [Module aktivieren und verwalten](../account/modules.md) – den Channel Manager für ein Hotel buchen
- [Benachrichtigungen](../account/notifications.md) – welche Ereignisse des Channel Managers eine Benachrichtigung auslösen
