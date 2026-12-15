---
titel: Datenschutz & Tracking
kurzfassung: Die Einwilligung des Accounts zur server-seitigen Conversion-Messung ansehen, erteilen oder widerrufen; was übermittelt wird und was nicht.
description: "Datenschutz & Tracking in LeoFlex: Einwilligung zur server-seitigen Conversion-Messung erteilen oder widerrufen; was an Google geht und was nicht."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Datenschutz & Tracking

LeoFlex misst den Erfolg seiner eigenen Werbekampagnen nur mit Einwilligung des Accounts. Mit Einwilligung übermittelt
LeoFlex zwei pseudonyme Ereignisse an Google; ohne Einwilligung nichts. Die Seite „Datenschutz & Tracking“ zeigt die
Entscheidung und ändert sie. LeoFlex funktioniert mit und ohne Einwilligung gleich.

## Voraussetzungen

- Account-Administrator in apaleo.
- Die erste Entscheidung fällt im [Onboarding](../getting-started/onboarding.md) oder im Dialog „Einwilligung zur
  Conversion-Messung“ nach der Anmeldung.

## Die Seite

1. In der Navigation „Account“ aufklappen und „Datenschutz & Tracking“ anklicken.

![Die Seite „Datenschutz & Tracking“. Rahmen 1 markiert „Keine Einwilligung (abgelehnt oder widerrufen)“ mit „Entschieden am 18.11.2026, 17:31 · Textversion 2026-07 · Deutsch“, Rahmen 2 den Schalter „Conversion-Messung erlauben“; darunter „Aktueller Status“ und der „Einwilligungstext“.](bilder/privacy-tracking.png)

| Nr. | Bereich | Bedeutung |
| --- | --- | --- |
| 1 | Status | „Einwilligung erteilt“, „Keine Einwilligung (abgelehnt oder widerrufen)“ oder „Noch keine Entscheidung“; daneben Zeitpunkt, Textversion und Sprache der letzten Entscheidung. |
| 2 | Conversion-Messung erlauben | An: Einwilligung erteilt. Aus: keine Einwilligung. |

## Einwilligung erteilen oder widerrufen

1. Den Schalter „Conversion-Messung erlauben“ anklicken.
2. LeoFlex speichert die Entscheidung und meldet „Einwilligung erteilt.“ bzw. „Einwilligung widerrufen.“

Der Schalter springt erst um, wenn LeoFlex die Entscheidung gespeichert hat. Die Entscheidung gilt für den ganzen
Account und wird mit Zeitpunkt, Textversion und Sprache protokolliert. Der Widerruf wirkt für die Zukunft.

## Was übermittelt wird

| Punkt | Inhalt |
| --- | --- |
| Ereignisse | „Onboarding abgeschlossen“ und „Modul erstmals aktiviert“. |
| Mit jedem Ereignis | Eine technische Kennung des Accounts, die Zahl der verbundenen Hotels bzw. die aktivierte Modulgruppe und der gewählte Tarif. |
| Nie | Namen, E-Mail-Adressen, Gästedaten, Zahlungsdaten. |
| Wie | Nur server-seitig. Das Dashboard setzt dafür keine Cookies und lädt kein Tracking-Skript. |
| Empfänger | Google Ireland Limited (Google Analytics 4, Google Ads); Daten können an die Google LLC in die USA gehen. |
| Zweck | Nur die Messung der Werbekampagnen von LeoFlex. |

Der vollständige Text steht auf der Seite unter „Einwilligungstext“: Verantwortlicher, Rechtsgrundlage, Widerruf und
Speicherdauer.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die Entscheidung konnte nicht gespeichert werden.“ | Die Änderung kam nicht an. | Den Schalter erneut anklicken. |
| „Der Einwilligungsstatus konnte nicht geladen werden.“ | Die Seite war nicht abrufbar. | Die Seite neu laden. |

## Was diese Funktion nicht tut

- Cookies oder Tracking im Dashboard steuern: Es gibt keine.
- Für einzelne Benutzer entscheiden: Die Einwilligung gilt für den Account.
- Die Daten der Gäste betreffen: Gästedaten werden nie übermittelt.

## Verwandte Seiten

- [Onboarding](../getting-started/onboarding.md) – die erste Entscheidung
- [Support-Freigaben](support-access.md) – Zugang für den LeoFlex-Support
