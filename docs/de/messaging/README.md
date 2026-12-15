---
titel: Messaging
kurzfassung: Überblick über das Messaging-Modul – ein Posteingang für E-Mail, WhatsApp und die Portale aller Hotels des Accounts, wahlweise mit KI-Concierge.
description: "Messaging in LeoFlex: ein Posteingang für E-Mail, Microsoft 365, WhatsApp und Portalnachrichten aller Hotels; Tarife Basic und AI Concierge mit KI-Concierge."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Messaging

Messaging sammelt die Nachrichten der Gäste aus allen Kanälen in einem Posteingang: E-Mail (Microsoft 365 oder
IMAP), WhatsApp und die Nachrichten der Portale, die der Channel Manager liefert. Das Modul gilt für den ganzen
Account; jede Unterhaltung lässt sich einem Hotel zuordnen. Mit dem Tarif „AI Concierge“ beantwortet ein
KI-Assistent die Anfragen selbst oder schreibt Entwürfe, die ein Mitarbeiter freigibt.

## Kanäle

| | Kanal | Verbindung | Seite |
| --- | --- | --- | --- |
| <img class="guide-logo" src="../../assets/logos/ms365.svg" alt="Microsoft 365"> | Microsoft 365 | Anmeldung mit dem Microsoft-Konto, keine eigene App | [Microsoft 365](microsoft-365.md) |
| <img class="guide-logo" src="../../assets/logos/imap.svg" alt="IMAP"> | E-Mail über IMAP/SMTP | E-Mail-Adresse und Kennwort | [E-Mail verbinden](connect-email.md) |
| <img class="guide-logo" src="../../assets/logos/whatsapp.svg" alt="WhatsApp"> | WhatsApp Business | eigene Meta-App mit fünf Schlüsseln | [WhatsApp](whatsapp.md) |
| <img class="guide-logo" src="../../assets/logos/booking.svg" alt="Booking.com"> | Portale (Booking.com, Airbnb …) | über den Channel Manager des Hotels | [Channel Manager](../channel-manager/) |

Google Workspace ist in Vorbereitung und noch nicht verfügbar.

## Seiten dieses Kapitels

| Seite | Inhalt |
| --- | --- |
| [Posteingang](inbox.md) | Die Liste der Unterhaltungen, Archiv, Suche, Hotel-Kennzeichen, neue E-Mail. |
| [Unterhaltung](conversation.md) | Verlauf, Zustell- und Lesestatus, Reaktionen, Nachrichtendetails, Antworten, Anhänge, Übersetzen. |
| [Reservierungen](reservations.md) | Die Buchungen, die der KI-Concierge in apaleo angelegt hat, mit Zahlungsstand. |
| [Signaturen](signatures.md) | Eine Signatur je Sprache anlegen, mit Platzhaltern und Bedingungen. |
| [Einstellungen](settings.md) | Verbindungen, Zeitfenster einer Konversation, Auslastung, Einmalcodes. |
| [E-Mail verbinden](connect-email.md) | IMAP-Postfach anbinden, Servereinstellungen, Test-E-Mail. |
| [Microsoft 365](microsoft-365.md) | Anmeldung, Administratorzustimmung, Berechtigungen, Absender-Postfach, geteilte Postfächer. |
| [WhatsApp](whatsapp.md) | Die eigene Meta-App, jeder Schlüssel und wo er steht, Webhook, gesperrte Nummern. |
| [KI-Concierge](ai-concierge.md) | Alle Einstellungen des KI-Assistenten im Account und je Hotel, Zusatzleistungen mit Zeitraum. |
| [In apaleo](apaleo-tab.md) | Posteingang und Unterhaltung direkt in apaleo einblenden, Zugriff nach Rollen. |
| [Protokoll](log.md) | Die Aufträge des KI-Concierge und die Ereignisse dabei. |

## Wo Messaging in der Navigation steht

Messaging ist ein Modul des **Accounts**, nicht eines Hotels. Die Einträge stehen im Kontext „Account“:

| Eintrag | Seite |
| --- | --- |
| Messaging › Postfach | Der Posteingang |
| Messaging › Buchungen | Die Buchungen des KI-Concierge (nur Tarif „AI Concierge“) |
| Protokolle › Messaging | Aufgaben und Protokoll |
| Einstellungen › Messaging | Verbindungen, Signatur, KI-Concierge, apaleo-Einbindung |

Im Kontext eines Hotels steht unter „Einstellungen“ zusätzlich „KI-Concierge“: die Einstellungen der KI für
dieses Hotel (nur Tarif „AI Concierge“).

Alle Seiten des Moduls sieht nur, wer in apaleo Account-Administrator ist.

## Tarife

| Tarif | Enthält |
| --- | --- |
| Basic | Posteingang, alle Kanäle, Signaturen, Übersetzen, KI-Schreibhilfe |
| AI Concierge | alles aus Basic, dazu der KI-Concierge, der antwortet, bucht und Zahlungslinks sendet, und die Seite „Buchungen“ |

Ein Modul aktivieren: [Module aktivieren und verwalten](../account/modules.md).

## Verwandte Seiten

- [Die Oberfläche](../getting-started/interface.md) – Kontext, Navigation und Kopfleiste
- [Channel Manager](../channel-manager/) – woher die Nachrichten der Portale kommen
