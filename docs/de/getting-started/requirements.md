---
titel: Voraussetzungen
kurzfassung: Was ein Hotel braucht, bevor es mit LeoFlex beginnt – apaleo-Account, Account-Administrator, mindestens ein Hotel, Rechnungsdaten, Kreditkarte und ein aktueller Browser.
description: "Voraussetzungen für LeoFlex: apaleo-Account, Account-Administrator in apaleo, mindestens ein Hotel, Rechnungsdaten, Kreditkarte und ein aktueller Browser."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Voraussetzungen

LeoFlex ergänzt apaleo und arbeitet mit den Daten des apaleo-Accounts. Ohne apaleo-Account gibt es keine Anmeldung.
Das LeoFlex-Konto selbst ist kostenlos; Kosten entstehen erst mit einem aktivierten Modul.

## Für das Onboarding

Das Onboarding richtet den LeoFlex-Account einmal ein. Es braucht:

| Voraussetzung | Warum | Wenn sie fehlt |
| --- | --- | --- |
| Ein apaleo-Account, der nicht gesperrt ist | LeoFlex meldet über apaleo an und liest dort Hotels, Reservierungen und Benutzer. | Die Anmeldeseite meldet „Dieser Account ist gesperrt.“ |
| Ein Benutzer mit der Rolle **Account-Administrator** in apaleo | Nur ein Account-Administrator kann LeoFlex die Berechtigungen für den Account erteilen und den Vertrag schließen. | Die Anmeldeseite meldet E115: „Nur ein apaleo Account-Admin kann das LeoFlex-Onboarding durchführen“. |
| Mindestens ein Hotel im apaleo-Account | LeoFlex übernimmt die Hotels des Accounts; ohne Hotel lässt sich das Onboarding nicht abschließen. | Der Schritt „Rechnungsadresse“ meldet „Mindestens ein apaleo Objekt muss für das Onboarding ausgewählt werden.“ |
| Die Berechtigung, das Unternehmen zu vertreten | Das Onboarding schließt den Plattformvertrag mit Auftragsverarbeitungsvertrag; die Person bestätigt, dass sie dazu berechtigt ist. | Ohne diese Bestätigung lässt sich der Vertrag nicht annehmen. |
| Rechnungsdaten: Firmenname, Adresse, Rechnungs-E-Mail; die UID ist freiwillig | Sie stehen auf den LeoFlex-Rechnungen. | Der Schritt „Rechnungsadresse“ lässt sich nicht abschließen. |
| Eine Kreditkarte | LeoFlex rechnet die Module über Stripe ab. Beim Onboarding wird die Karte nur hinterlegt, nicht belastet. | Das Onboarding lässt sich nicht abschließen. |

Den Account-Administrator vergibt apaleo, nicht LeoFlex: in apaleo unter der Benutzerverwaltung des Accounts.

## Für die tägliche Arbeit

| Voraussetzung | Bedeutung |
| --- | --- |
| Ein Benutzer in apaleo | Jeder Benutzer des apaleo-Accounts kann sich nach dem Onboarding anmelden. Er sieht die Hotels, auf die er in apaleo Zugriff hat. |
| Ein aktueller Browser | Chrome, Edge, Firefox oder Safari in einer aktuellen Version. Cookies für `app.leoflex.io` und `api.leoflex.io` müssen erlaubt sein; die Anmeldung liegt in einem Cookie. |
| Die Rolle Account-Administrator für Verwaltungsaufgaben | Module aktivieren, Abrechnung, Vertrag, Berechtigungen, API-Zugang und Support-Freigaben sieht nur ein Account-Administrator. Siehe [Die Oberfläche](interface.md). |

## Für die Module

Jedes Modul hat eigene Voraussetzungen, etwa ein Konto beim Schlosshersteller für Smart Locks oder ein WhatsApp-Business-Konto
für Messaging. Sie stehen im Kapitel des Moduls, z. B. [Channel Manager einrichten](../channel-manager/setup.md) oder
[Smart Locks einrichten](../smart-locks/setup.md).

## Was diese Seite nicht beschreibt

- Wie Benutzer und Rollen in apaleo angelegt werden: das regelt apaleo.
- Die Preise der Module: sie stehen beim Aktivieren eines Moduls, siehe [Module aktivieren und verwalten](../account/modules.md).

## Verwandte Seiten

- [Anmelden](sign-in.md) – mit dem apaleo-Konto ins Dashboard
- [Onboarding](onboarding.md) – die erste Einrichtung mit Vertrag
