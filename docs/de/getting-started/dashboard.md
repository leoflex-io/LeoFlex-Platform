---
titel: Das Dashboard
kurzfassung: Die Startseite von Account und Hotel – Widgets der Module hinzufügen, anordnen, umbenennen, einstellen und entfernen; welche Widgets es gibt und was sie zeigen.
description: "Das Dashboard von LeoFlex für Account und Hotel: Widgets der Module hinzufügen, anordnen, umbenennen, einstellen, entfernen; welche Widgets es gibt."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Das Dashboard

Das Dashboard ist die erste Seite nach der Anmeldung. Es zeigt Kacheln, die Widgets, mit Zahlen und Listen der aktiven
Module. Welche Widgets dort stehen, legt jeder Benutzer selbst fest: für den Account und für jedes Hotel getrennt.

## Voraussetzungen

- Mindestens ein aktives Modul. Ohne Modul zeigt das Dashboard „Noch keine Module aktiv“ und die Schaltfläche „Neues
  Modul aktivieren“, siehe [Module aktivieren und verwalten](../account/modules.md).
- Ein Widget eines Hotel-Moduls gibt es nur für Hotels, für die das Modul gebucht ist.

## Account und Hotel

| Kontext | Was die Widgets zeigen |
| --- | --- |
| Account | Die Zahlen aller Hotels zusammen oder der Hotels, die im Widget als Datenquelle gewählt sind. Dazu die Widgets der Account-Module, z. B. Messaging. |
| Hotel | Nur die Zahlen dieses Hotels. Die Widgets der Account-Module gibt es hier nicht. |

Das Dashboard des Hotels öffnet sich, wenn im Feld „Kontext“ das Hotel gewählt ist und in der Navigation „Dashboard“
angeklickt wird. Wie der Kontext gewechselt wird: [Die Oberfläche](interface.md).

## Widgets hinzufügen

1. „Widgets hinzufügen“ anklicken: rechts oben (Rahmen 1) oder auf dem leeren Dashboard (Rahmen 2).

   ![Das leere Dashboard im Kontext „Account“: „Dieses Dashboard ist noch leer“. Rahmen 1 markiert „Widgets hinzufügen“ rechts oben, Rahmen 2 dieselbe Schaltfläche in der Mitte.](bilder/dashboard-empty.png)

2. Im Dialog „Widgets verwalten“ das Modul anklicken (Rahmen 1). Neben dem Namen steht die Zahl seiner Widgets, darunter
   der gebuchte Tarif.
3. Mit der Maus auf das Widget zeigen und „Hinzufügen“ anklicken (Rahmen 2). Die Pfeile links und rechts blättern durch
   die Widgets des Moduls.

   ![Der Dialog „Widgets verwalten“ mit den Modulen Automatische Zimmerzuweisung, Channel Manager, Gästemeldung, Messaging und Smart Locks. Rahmen 1 markiert das geöffnete Modul „Channel Manager“ mit „6 Widgets“ und dem Tarif „Communication“, Rahmen 2 das Widget „Buchungsquellen“ mit der Schaltfläche „Hinzufügen“.](bilder/dashboard-widget-library.png)

4. Weitere Widgets hinzufügen, dann den Dialog mit dem Kreuz rechts oben schließen.

Ein hinzugefügtes Widget steht sofort auf dem Dashboard, am ersten freien Platz. Im Dialog trägt es danach die
Schaltfläche „Entfernen“.

## Widgets anordnen und bearbeiten

![Das Dashboard im Kontext „Account“ mit vier Widgets: Buchungsquellen, Kommende Anreisen, Gelesen und ungelesen, Ungelesene Nachrichten. Rahmen 1 markiert den Griff links neben dem Titel „Buchungsquellen“, Rahmen 2 die Schaltfläche mit den drei Punkten rechts im Widget, Rahmen 3 „Widgets hinzufügen“.](bilder/dashboard-widgets.png)

| Nr. | Bedienelement | Wofür |
| --- | --- | --- |
| 1 | Griff (sechs Punkte) | Das Widget mit gedrückter Maustaste an einen anderen Platz ziehen. Die anderen Widgets weichen aus. |
| 2 | Drei Punkte | Öffnet das Menü des Widgets. Die Schaltfläche erscheint, wenn die Maus über dem Widget steht. |
| 3 | Widgets hinzufügen | Öffnet den Dialog „Widgets verwalten“. |

Das Menü des Widgets:

![Das geöffnete Menü eines Widgets mit „Umbenennen“, „Einstellungen öffnen“ und „Widget ausblenden“.](bilder/dashboard-widget-menu.png)

| Eintrag | Wirkung |
| --- | --- |
| Umbenennen | Öffnet „Widget umbenennen“. Im Feld „Widget-Titel“ einen eigenen Titel eintragen, „Titel speichern“. Ein leeres Feld stellt den Standardtitel wieder her. |
| Einstellungen öffnen | Öffnet „Widget-Einstellungen“, siehe unten. |
| Widgetgröße wechseln | Schaltet zwischen den Größen des Widgets um, z. B. von einer auf zwei Spalten. Nur bei Widgets mit mehreren Größen. |
| Widget ausblenden | Nimmt das Widget vom Dashboard. Über „Widgets hinzufügen“ kommt es wieder dazu, mit den Standardeinstellungen. |

LeoFlex speichert jede Änderung sofort, für den angemeldeten Benutzer und den gewählten Kontext. Andere Benutzer sehen ihr
eigenes Dashboard.

## Widget einstellen

1. Im Menü des Widgets „Einstellungen öffnen“ anklicken.
2. Die Felder einstellen.
3. „Einstellungen speichern“ anklicken. „Schließen“ verwirft die Änderungen.

![Der Dialog „Widget-Einstellungen“ des Widgets Buchungsquellen mit den Feldern „Datenquellen“ (Alpenblick Innsbruck, Alpenblick Salzburg), „Zeitraum“ (Letzte 30 Tage) und dem Schalter „Legende anzeigen“, darunter „Schließen“ und „Einstellungen speichern“.](bilder/dashboard-widget-settings.png)

| Feld | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- |
| Datenquellen | Hotels des Accounts, mehrere wählbar | alle Hotels | Nur im Account: die Hotels, deren Zahlen das Widget zusammenzählt. Die Zeile unter dem Widget nennt die Auswahl, z. B. „Alle 2 Properties“. |
| Zeitraum | „Letzte 7 Tage“, „Letzte 14 Tage“, „Letzte 30 Tage“, „Letzte 180 Tage“, „Letzte 360 Tage“ | je Widget, meist 30 oder 7 Tage | Welcher Zeitraum in die Zahlen eingeht. |
| Datendichte | „Täglich“, „Wöchentlich“, „2-wöchentlich“, „Monatlich“ | „Täglich“ | Nur bei Verlaufs-Widgets: wie viele Tage ein Punkt der Kurve zusammenfasst. |
| Legende anzeigen | ein, aus | je Widget | Zeigt neben dem Diagramm die Einträge mit ihren Zahlen. |

Welche Felder erscheinen, hängt vom Widget ab. Listen-Widgets haben eigene Felder, etwa „Zeitfenster“ und „Maximale
Zeilen“ bei „Kommende Anreisen“.

## Die Widgets der Module

Die Widgets lesen ihre Zahlen alle 15 Sekunden neu. Eine Zeile in einer Liste öffnet mit dem Pfeil rechts den Eintrag im
Modul.

| Modul | Widget | Zeigt | Kontext |
| --- | --- | --- | --- |
| Channel Manager | Buchungsquellen | Über welche Portale die Buchungen im Zeitraum kamen, als Ring. | Account, Hotel |
| Channel Manager | Buchungsverlauf | Eingegangene Buchungen je Portal im Verlauf. | Account, Hotel |
| Channel Manager | Kommende Anreisen | Buchungen, die in den nächsten Tagen anreisen, nach Anreisedatum. | Account, Hotel |
| Channel Manager | Buchungsverarbeitung | Wie die Buchungen der Portale verarbeitet wurden: erfolgreich, mit Warnung, fehlgeschlagen. | Account, Hotel |
| Channel Manager | VCC-Belastungen | Wie die virtuellen Kreditkarten der Portale belastet wurden: erfolgreich, wartend, erfolglos. | Account, Hotel |
| Channel Manager | Erfolglose VCC-Belastungen | Buchungen, deren letzte Kartenbelastung endgültig abgelehnt wurde. | Account, Hotel |
| Messaging | Gelesen und ungelesen | Wie viele Gästenachrichten beantwortet sind und wie viele noch warten. | Account |
| Messaging | Kanäle | Über welche Kanäle die Gästenachrichten kamen. | Account |
| Messaging | Nachrichtenverlauf | Gästenachrichten je Kanal im Verlauf: Portale, WhatsApp, Microsoft 365, E-Mail. | Account |
| Messaging | Ungelesene Nachrichten | Unterhaltungen, in denen eine Gästenachricht auf Antwort wartet. | Account |
| Messaging | Übergaben der KI | Unterhaltungen, die der KI-Concierge an das Team übergeben hat. | Account |
| Smart Locks | PIN-Status | Erfolgreiche und fehlgeschlagene PIN-Erstellungen und PIN-Löschungen. | Account, Hotel |
| Smart Locks | PIN-Aktivität | Erzeugte, geänderte, gelöschte und fehlgeschlagene PINs im Verlauf. | Account, Hotel |
| Smart Locks | PIN-Code-Liste | Die neuesten aktiven PIN-Codes der Reservierungen. | Account, Hotel |
| Gästemeldung | Meldestatus | Wie sich die Gästemeldungen im Zeitraum auf ihre Status verteilen. | Account, Hotel |
| Gästemeldung | Meldestatistik | Finalmeldungen, Erstmeldungen, Vorregistrierungen, Stornos und Fehler im Verlauf. | Account, Hotel |
| Gästemeldung | Offene Meldungen | Offene, fehlerhafte oder nicht aktuelle Gästemeldungen. | Account, Hotel |
| Zimmerzuweisung | Statistik | Welche Zimmerkategorien am häufigsten zugewiesen wurden. | Account, Hotel |
| Zimmerzuweisung | Zuweisungsverlauf | Erfolgreiche Zuweisungen je Zimmerkategorie im Verlauf. | Account, Hotel |
| Zimmerzuweisung | Zuweisungsliste | Die letzten Zimmerzuweisungen. | Account, Hotel |

Was die Zahlen im Einzelnen bedeuten, erklärt das Kapitel des Moduls.

## Häufige Fehler

| Beobachtung | Ursache | Abhilfe |
| --- | --- | --- |
| Der Dialog „Widgets verwalten“ zeigt ein Modul nicht. | Das Modul ist nicht aktiv, oder es ist im Hotel nicht gebucht. | Das Modul aktivieren, siehe [Module aktivieren und verwalten](../account/modules.md). |
| Ein Messaging-Widget fehlt im Hotel. | Messaging gilt für den ganzen Account. | Im Kontext „Account“ hinzufügen. |
| Ein Widget zeigt keine Zahlen. | Im Zeitraum gab es keine Daten, oder unter „Datenquellen“ ist ein Hotel ohne das Modul gewählt. | „Zeitraum“ verlängern oder die Datenquellen prüfen. |
| Der rote Dialog „Es ist ein Fehler aufgetreten“ | Die Zahlen ließen sich nicht laden, etwa weil die Internetverbindung abbrach. | Internetverbindung prüfen; hält es an, über „Support erhalten“ melden, siehe [Fehlercodes](../help/error-codes.md). |

## Was diese Funktion nicht tut

- Kein gemeinsames Dashboard für alle: jeder Benutzer hat sein eigenes.
- Keine Bearbeitung von Daten: die Widgets zeigen, gearbeitet wird in den Modulen.

## Verwandte Seiten

- [Die Oberfläche](interface.md) – Kontext und Navigation
- [Module aktivieren und verwalten](../account/modules.md) – ohne aktives Modul keine Widgets
- [Onboarding](onboarding.md) – was vor dem ersten Dashboard geschieht
