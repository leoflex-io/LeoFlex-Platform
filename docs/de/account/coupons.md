---
titel: Gutscheine
kurzfassung: Einen Gutscheincode beim Aktivieren eines Moduls einlösen oder einen Kontogutschein über den Anmeldelink hinterlegen; was der Gutschein bewirkt und wo er danach steht.
description: "Gutscheine in LeoFlex: Code beim Aktivieren eines Moduls einlösen, Kontogutschein über den Anmeldelink hinterlegen, Rabatt, Laufzeit und wo er danach steht."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Gutscheine

Ein Gutschein senkt den Monatspreis eines Moduls um einen Prozentsatz oder einen festen Betrag, für eine bestimmte
Zahl abgerechneter Monate oder unbefristet. LeoFlex kennt zwei Arten:

| Art | Wie er ins Konto kommt | Wofür er gilt |
| --- | --- | --- |
| Gutschein der Buchung | Der Code wird beim Aktivieren eines Moduls im Feld „Gutscheincode“ eingetragen. | Für das Modul, mit dem er eingelöst wird. |
| Kontogutschein | Über den Anmeldelink mit Gutschein, beim ersten Anmelden. | Für alle Module des Accounts, auch für später aktivierte; ein Gutschein kann auf bestimmte Module beschränkt sein. Ohne Code. |

Ein Account hat höchstens einen Kontogutschein.

## Voraussetzungen

- Account-Administrator in apaleo.
- Ein Gutscheincode von LeoFlex im Format `XXXXX-XXXXX-XXXXX-XXXXX` (Buchstaben und Ziffern).

## Gutscheincode beim Aktivieren einlösen

1. Den Modul-Assistenten öffnen und Modul, Tarif und Hotels wählen, siehe
   [Module aktivieren und verwalten](modules.md).
2. Unter „Rechnung und Gutschein“ den Code in „Gutscheincode“ eintragen (Rahmen 1). Großschreibung und Bindestriche
   setzt das Feld selbst.
3. Sobald der Code vollständig ist, prüft LeoFlex ihn („Gutschein wird geprüft …“).
4. Gilt der Gutschein, erscheint darunter seine Karte (Rahmen 2), und die Preisübersicht zieht den Rabatt ab
   (Rahmen 3). „Rabatt läuft“ nennt, bis wann (Rahmen 4).
5. Die Aktivierung wie gewohnt abschließen.

![Der Modul-Assistent mit dem Gutscheincode WINTE-RSTAR-T2026-ALPEN. Rahmen 1 markiert das Feld „Gutscheincode“, Rahmen 2 die grüne Karte „Winterstart“ mit Rabatt 20 % auf den Modulpreis, gilt für alle Module, Laufzeit 3 Monate bis 31.03.2027, einlösbar bis 31.01.2027, Rahmen 3 die Zeile „Gutschein „Winterstart“ (−20 %)“ mit −35,00 € in der Preisübersicht, Rahmen 4 „Rabatt läuft bis 31.03.2027“.](bilder/coupon-applied.png)

| Angabe auf der Karte | Bedeutung |
| --- | --- |
| Rabatt | Prozent auf den Modulpreis, oder ein Betrag pro Monat. |
| Gilt für | Die Module, für die der Gutschein gilt, oder „alle Module“. |
| Laufzeit | Wie viele abgerechnete Monate der Rabatt läuft, oder „dauerhaft, solange das Modul aktiv ist“, oder „im ersten abgerechneten Monat“. |
| Einlösbar | Bis wann der Code eingelöst werden kann. |

Die Laufzeit zählt ab der ersten echten Rechnung. Die Testphase ist kostenlos und zählt nicht mit.

### Wenn der Gutschein nicht gilt

Gilt der Code nicht, steht der Grund rot unter dem Feld; die Preisübersicht rechnet ohne Rabatt.

![Das Feld „Gutscheincode“ mit HERBS-TAKTI-ON202-6ABCD, rot umrandet, darunter „Alle Plätze dieses Gutscheins sind bereits vergeben.“ Rahmen 1 markiert Feld und Meldung.](bilder/coupon-rejected.png)

| Meldung | Ursache |
| --- | --- |
| „Bitte vervollständigen Sie den Gutscheincode im Format XXXXX-XXXXX-XXXXX-XXXXX.“ | Der Code ist unvollständig. Solange er unvollständig ist, lässt sich das Modul nicht aktivieren; den Code ergänzen oder das Feld leeren. |
| „Der Gutscheincode ist ungültig oder für dieses Angebot nicht verwendbar.“ | Den Code gibt es nicht, oder er passt nicht zu dieser Bestellung. |
| „Dieser Gutschein ist nicht mehr aktiv.“ | LeoFlex hat den Gutschein beendet. |
| „Dieser Gutschein gilt für ein anderes Konto.“ | Der Gutschein ist an einen anderen Account gebunden. |
| „Dieser Gutschein gilt nicht für dieses Modul.“ | Er gilt nur für andere Module. |
| „Dieser Gutschein ist noch nicht gültig.“ / „Dieser Gutschein ist abgelaufen.“ | Der Einlösezeitraum hat noch nicht begonnen bzw. ist vorbei. |
| „Alle Plätze dieses Gutscheins sind bereits vergeben.“ | Der Gutschein ist für eine Zahl von Accounts begrenzt, und sie ist erreicht. |
| „Ihr Konto hat diesen Gutschein bereits eingelöst.“ | Jeder Gutschein gilt je Account einmal. |
| „In Ihrem Konto ist bereits ein anderer Kontogutschein hinterlegt.“ | Ein Account hat höchstens einen Kontogutschein. |
| „Für dieses Modul gilt bereits der Gutschein Ihres Kontos.“ | Der Kontogutschein gilt schon; ein zweiter Rabatt kommt nicht dazu. |
| „Dieser Gutschein wird beim Aktivieren eines Moduls eingelöst.“ | Der Code ist ein Gutschein der Buchung und kein Kontogutschein. |

Mit einem abgelehnten Code lässt sich das Modul trotzdem aktivieren, dann ohne Rabatt.

## Kontogutschein über den Anmeldelink

Ein Link von LeoFlex zur Registrierung kann einen Gutschein tragen (z. B. „Konto erstellen“ auf der Website mit
Gutschein). LeoFlex merkt sich den Code beim Öffnen des Links und entfernt ihn aus der Adresse.

1. Den Link öffnen und mit dem apaleo-Konto anmelden.
2. Das [Onboarding](../getting-started/onboarding.md) abschließen: Vertrag annehmen, über die Conversion-Messung
   entscheiden.
3. Im Dashboard hinterlegt LeoFlex den Gutschein im Account und zeigt den Dialog „Gutschein im Konto hinterlegt“.
4. „Verstanden“ schließt ihn; „Zu den Modulen“ öffnet die Seite „Module“.

![Der Dialog „Gutschein im Konto hinterlegt“: Ihr Gutschein „Willkommensrabatt“ ist jetzt in Ihrem Konto hinterlegt und gilt für alle Module, auch für später aktivierte; Rabatt 10 % auf jede Monatsrechnung, Dauer Unbefristet, Beginn mit der ersten Rechnung eines Moduls; darunter „Zu den Modulen“ und „Verstanden“.](bilder/coupon-account-link.png)

Der Code wird nur in diesem Browser-Tab gemerkt, bis der Account besteht. Wer den Tab vorher schließt, öffnet den
Link noch einmal. Kann LeoFlex den Gutschein nicht hinterlegen, heißt der Dialog „Gutschein nicht hinterlegt“ und
nennt den Grund aus der Tabelle oben, oder „Diesen Gutscheincode gibt es nicht.“

### Der Kontogutschein im Modul-Assistenten

Hat der Account einen Kontogutschein, der für das gewählte Modul gilt, wendet der Modul-Assistent ihn ohne Code an.
Statt des Felds „Gutscheincode“ steht die Karte mit „Kontogutschein – in Ihrem Konto hinterlegt und automatisch
angewendet“ (Rahmen 1); die Preisübersicht zieht den Rabatt ab (Rahmen 2).

![Der Modul-Assistent mit der Karte „Willkommensrabatt – Kontogutschein – in Ihrem Konto hinterlegt und automatisch angewendet“, Rabatt 10 % auf den Modulpreis, gilt für alle Module, Laufzeit dauerhaft, solange das Modul aktiv ist (Rahmen 1), und der Zeile „Gutschein „Willkommensrabatt“ (−10 %)“ mit −17,50 € in der Preisübersicht (Rahmen 2).](bilder/coupon-account-checkout.png)

## Wo der Gutschein danach steht

| Ort | Anzeige |
| --- | --- |
| Seite „Module“, Spalte „Abrechnung“ | Ein grünes Etikett mit dem Rabatt, z. B. „−10 %“. Beim Darüberfahren: Name und Laufzeit, z. B. „Gutschein „Willkommensrabatt“, unbefristet“, und bei einem späteren Beginn „ab der Rechnung Dezember 2026“. |
| „Abrechnungsdetails“ des Moduls | Der Gutschein mit Art („Kontogutschein“ oder „Gutschein der Buchung“), Beginn, Laufzeit und Stand („Läuft“, „Beginnt“, „Abgelaufen“); in den Monaten die Abzugszeile. |
| [Rechnungen](invoices.md) | Die Rechnung enthält den Abzug. |

![Der Dialog „Abrechnungsdetails · Channel Manager“ mit dem Kontogutschein. Rahmen 1 markiert „Willkommensrabatt · 10 %“ mit „Kontogutschein · ab der Rechnung Dezember 2026 · unbefristet“ und dem Stand „Beginnt“, Rahmen 2 die Abzugszeile „Gutschein „Willkommensrabatt“ −10 %“ in der nächsten Rechnung Dezember 2026.](bilder/coupon-billing-details.png)

## Was diese Funktion nicht tut

- Einen Gutscheincode nachträglich für ein laufendes Modul einlösen: Ein Gutschein der Buchung wird beim Aktivieren
  eingetragen, beim Tarifwechsel gibt es kein Feld „Gutscheincode“. Nur ein Kontogutschein gilt auch für Module, die
  schon laufen.
- Zwei Rabatte zusammenrechnen: Gilt der Kontogutschein, nimmt das Modul keinen weiteren Gutschein.
- Die Testphase verlängern: Ein Gutschein senkt den Preis, nicht die Dauer der Testphase.

## Verwandte Seiten

- [Module aktivieren und verwalten](modules.md) – der Modul-Assistent Schritt für Schritt
- [Rechnungen](invoices.md) – die Monatsrechnungen mit dem Abzug
