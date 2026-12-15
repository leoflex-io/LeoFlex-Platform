---
titel: Zimmerzuweisung
kurzfassung: Was die automatische Zimmerzuweisung tut, wie sich die Tarife Standard und Plus unterscheiden und wo Einstellungen und Protokoll stehen.
description: "Zimmerzuweisung in LeoFlex: neue Reservierungen aus apaleo bekommen automatisch ein Zimmer; Tarife Standard und Plus im Vergleich, Einstellungen, Protokoll."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Zimmerzuweisung

Die automatische Zimmerzuweisung gibt jeder neuen Reservierung eines Hotels ein Zimmer aus der gebuchten Kategorie.
Sie arbeitet, sobald apaleo die neue Reservierung an LeoFlex meldet; an der Rezeption muss niemand ein Zimmer von Hand
wählen. Das Modul wird je Hotel gebucht.

## Standard und Plus

| | Standard | Plus |
| --- | --- | --- |
| Wer wählt das Zimmer | apaleo, mit seiner eigenen automatischen Zuweisung | LeoFlex, nach den Regeln des Hotels |
| Zeitpunkt | sobald die Reservierung angelegt ist | sobald die Reservierung angelegt ist oder eine festgelegte Zahl von Stunden vor der Anreise |
| Zimmerreihenfolge | – | eigene Reihenfolge der Zimmer |
| Zustand der Zimmer | – | am Anreisetag zuerst saubere Zimmer, ab einem Zeitpunkt nur noch saubere |
| Zusatzleistungen | – | eine gebuchte Leistung (z. B. Hund) verlangt ein Zimmer mit einem Merkmal (z. B. hundefreundlich) |
| Integrationen ausnehmen | – | Reservierungen z. B. eines Check-in-Terminals bleiben ohne Zimmer von LeoFlex |
| Einstellungen | keine | „Einstellungen“ › „Automatische Zimmerzuweisung“ |
| Protokoll | „Protokolle“ › „Automatische Zimmerzuweisung“ | „Protokolle“ › „Automatische Zimmerzuweisung“ |

Beide Tarife weisen nur Reservierungen mit dem Status „Bestätigt“ (in apaleo `Confirmed`) ein Zimmer zu. Hat eine
Reservierung schon ein Zimmer, ändert das Modul nichts.

Der Tarif wird unter „Module“ gewählt und gewechselt, siehe [Module aktivieren und verwalten](../account/modules.md).

## Wer die Seiten sieht

Einstellungen und Protokoll stehen in der Navigation des Hotels. Sie sind nur für Benutzer sichtbar, die in apaleo
Account-Administrator sind.

## Seiten dieses Kapitels

| Seite | Inhalt |
| --- | --- |
| [Einstellungen](settings.md) | Plus: Zeitpunkt, saubere Zimmer, neue Versuche, ausgenommene Integrationen, Zusatzleistungen und Zimmerreihenfolge |
| [Protokoll](logs.md) | Jede Zuweisung mit Ergebnis, Zimmer und Hinweis, für Standard und Plus |

## Benachrichtigungen und Widgets

- Unter „Account“ › „Benachrichtigungen“ legt jeder Benutzer fest, worüber er bei der Zimmerzuweisung informiert
  wird, z. B. „Fehler bei der Zuweisung“ oder „Kein sauberes Zimmer frei“. Siehe
  [Benachrichtigungen](../account/notifications.md).
- Für das Dashboard gibt es die Widgets „Statistik“, „Zuweisungsverlauf“ und „Zuweisungsliste“. Siehe
  [Das Dashboard](../getting-started/dashboard.md).

## Was dieses Modul nicht tut

- Es ändert kein Zimmer, das eine Reservierung schon hat, und tauscht keine Zimmer zwischen Reservierungen.
- Es legt keine Kategorien, Zimmer, Merkmale oder Leistungen an. Diese werden in apaleo gepflegt.
- Es weist kein Zimmer einer anderen Kategorie zu als der gebuchten.
