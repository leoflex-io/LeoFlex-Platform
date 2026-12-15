---
titel: Rechnungen
kurzfassung: Die monatlichen Rechnungen von LeoFlex ansehen, nach Monat, Hotel und Status filtern, die Zeilen je Modul prüfen und die Rechnung als PDF herunterladen.
description: "Rechnungen von LeoFlex unter „Abrechnung“: Monatsrechnungen nach Monat, Hotel und Status filtern, Beträge je Modul prüfen und als PDF herunterladen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Rechnungen

LeoFlex stellt je Rechnungsprofil und Monat eine Rechnung über die Module aller Hotels. Die Seite „Abrechnung“
listet diese Rechnungen, zeigt je Rechnung die Module mit ihren Beträgen und lädt die Rechnung als PDF herunter.

## Voraussetzungen

- Account-Administrator in apaleo.
- Mindestens ein aktiviertes Modul.

## Die Seite „Abrechnung“

1. In der Navigation „Abrechnung“ aufklappen und „Abrechnung“ anklicken.
2. Den Pfeil links in der Zeile eines Monats anklicken, um seine Module zu sehen.

![Die Seite „Abrechnung“ mit den Rechnungen Dezember (Vorgeschrieben, € 409,20 netto), November (Bezahlt, € 491,04 brutto) und Oktober 2026. Die Zeile November ist aufgeklappt: Rechnungsprofil Alpenblick Hotels GmbH, Hotels, darunter die Module Messaging, Channel Manager, Smart Locks, Automatische Zimmerzuweisung, Gästemeldung und Channel Manager mit Hotel, Betrag netto und Status „Bezahlt“. Rahmen 1 markiert „Filter“, Rahmen 2 den Betrag der Novemberrechnung, Rahmen 3 das Menü mit den drei Punkten, Rahmen 4 das Infosymbol beim ersten Modul.](bilder/invoices-overview.png)

| Nr. | Element | Wofür |
| --- | --- | --- |
| 1 | Rechnungen durchsuchen …, Filter | Die Suche findet Rechnungsprofil, Kostenstelle, Rechnungsnummer, Modul und Hotel. „Filter“ grenzt nach Jahr, Monat, Rechnungsprofil, Hotel und Status ein. |
| 2 | Betrag | Der Rechnungsbetrag. „brutto“ darunter: der Betrag der gestellten Rechnung mit Umsatzsteuer. „netto“: die Summe der Module, solange die Rechnung noch nicht gestellt ist. |
| 3 | Drei Punkte | „Rechnung herunterladen“. |
| 4 | Infosymbol | „Weitere Informationen“: die Buchungsdetails des Moduls. |

### Die Spalten

| Spalte | Inhalt |
| --- | --- |
| Jahr, Monat | Der Monat, den die Rechnung abrechnet. |
| Rechnungsprofil | Das Profil, an das die Rechnung geht; darunter „Kostenstelle …“, wenn das Profil eine hat. |
| Hotels | Die Hotels mit Modulen auf der Rechnung; ab drei Hotels die ersten zwei und „+“ mit der Zahl der übrigen. „Gesamter Account“ steht für Module des ganzen Accounts. |
| Betrag | Siehe Rahmen 2. |
| Status | Siehe [Die Status](#die-status). |

Ist das Fenster schmal, stehen „Rechnungsprofil“ und „Hotels“ in der aufgeklappten Zeile über den Modulen.

Ein Modul, das nach der Rechnung eines Monats gebucht wird, steht nicht mehr auf ihr. Der Monat hat dann eine zweite
Zeile mit dem, was für ihn noch kommt.

### Die Status

| Status | Bedeutung |
| --- | --- |
| Gratiszeitraum | Die Module sind in der Testphase. Beim Darüberfahren steht, bis wann. |
| Vorgeschrieben | Was der Monat voraussichtlich kostet. Die Rechnung ist noch nicht erstellt. |
| Rechnung in Vorbereitung | LeoFlex bereitet die Rechnung vor. |
| Rechnung in Arbeit | Die Rechnung ist erstellt, aber noch nicht versendet. |
| Offen | Die Rechnung ist versendet und noch nicht bezahlt. |
| Bezahlt | Die Rechnung ist bezahlt. |
| Fehlgeschlagen | Die Abbuchung ist gescheitert. |
| Storniert | Die Rechnung wurde storniert. |

## Buchungsdetails eines Moduls

1. Die Zeile des Monats aufklappen.
2. Beim Modul das Infosymbol („Weitere Informationen“) anklicken.

![Der Dialog „Buchungsdetails“ für den Channel Manager, ALPB-INN – Alpenblick Innsbruck, November 2026, Status Bezahlt: Aktiviert am 01.10.2026, Gratiszeitraum bis –, Beendet am –, Rechnungsnummer RE-2026-04512; darunter die Zeile Tarif Communication, Leistungszeitraum 01.11.2026 – 30.11.2026, Menge 42, Betrag € 147,00, aufgeklappt mit Aktive Tage 30/30 und Einzelpreis € 3,50.](bilder/invoices-charge-details.png)

| Angabe | Bedeutung |
| --- | --- |
| Aktiviert am | Der Tag der Aktivierung des Moduls. |
| Gratiszeitraum bis | Das Ende der Testphase, oder „–“. |
| Beendet am | Der Tag, an dem das Modul endete, oder „–“. |
| Rechnungsnummer | Die Nummer der Rechnung, oder „Noch keine Rechnung zugewiesen“. |
| Tarif, Leistungszeitraum | Der Tarif und die Tage, die die Zeile abrechnet. |
| Aktive Tage | Wie viele Tage des Monats das Modul lief, z. B. 22/30. |
| Menge, Einzelpreis, Betrag | Gezählte Menge (z. B. Zimmer), Preis je Einheit und Betrag netto. |

„Aktive Tage“ und „Einzelpreis“ stehen bei schmalem Dialog hinter dem Pfeil links in der Zeile.

## Rechnung herunterladen

1. In der Zeile der Rechnung die drei Punkte anklicken.
2. „Rechnung herunterladen“ anklicken.

Der Browser speichert die Rechnung als PDF; der Dateiname ist die Rechnungsnummer, z. B. `RE-2026-04512.pdf`.
„Rechnung herunterladen“ ist gesperrt, solange die Rechnung noch nicht ausgestellt ist, z. B. bei „Vorgeschrieben“ oder
„Rechnung in Arbeit“.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die Rechnung konnte nicht heruntergeladen werden.“ | Die Rechnung war nicht abrufbar. | Später erneut versuchen; bleibt der Fehler, [Supportanfrage senden](../help/support-request.md). |
| „Diese Rechnung ist noch nicht ausgestellt. …“ | Die Buchhaltung von LeoFlex hat die Rechnung noch nicht ausgestellt. | Später erneut versuchen; bleibt die Meldung, [Supportanfrage senden](../help/support-request.md). |
| „Die Abrechnung konnte nicht geladen werden.“ | Die Liste war nicht abrufbar. | Die Seite neu laden. |
| Status „Fehlgeschlagen“ | Die Karte des Rechnungsprofils wurde abgelehnt. | Unter [Rechnungsprofile](billing-profiles.md) mit „Zahlungsart ändern“ eine gültige Karte hinterlegen. |
| „Noch keine Rechnungen vorhanden. …“ | Es ist noch kein Modul aktiviert. | Ein Modul aktivieren, siehe [Module aktivieren und verwalten](modules.md). |

## Was diese Funktion nicht tut

- Rechnungsadresse oder Zahlungsmittel ändern: siehe [Rechnungsprofile](billing-profiles.md).
- Eine Rechnung korrigieren oder stornieren: dafür eine [Supportanfrage senden](../help/support-request.md).
- Gutschriften für gekündigte Module anzeigen, bevor sie gebucht sind: Die Regeln stehen im [Vertrag](contract.md),
  § 3.

## Verwandte Seiten

- [Rechnungsprofile](billing-profiles.md) – wohin die Rechnung geht und wie sie bezahlt wird
- [Module aktivieren und verwalten](modules.md) – „Abrechnungsdetails“ zeigt die Abrechnung je Modul
