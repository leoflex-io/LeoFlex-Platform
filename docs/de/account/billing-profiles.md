---
titel: Rechnungsprofile
kurzfassung: Rechnungsprofile anlegen und bearbeiten – jedes Feld erklärt –, eine Kreditkarte über Stripe hinterlegen, das Standardprofil festlegen und Profile löschen.
description: "Rechnungsprofile in LeoFlex anlegen: Firma, Rechnungsadresse, UID und Kostenstelle, Kreditkarte über Stripe, Standardprofil festlegen und Profile löschen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Rechnungsprofile

Ein Rechnungsprofil bestimmt, an wen LeoFlex die Rechnung eines Moduls stellt und wie sie bezahlt wird: Firma,
Rechnungsadresse, UID, Kostenstelle und Zahlungsmittel. Das Onboarding legt das erste Profil an. Weitere Profile
braucht, wer Module getrennt abrechnen will, z. B. je Hotelgesellschaft.

## Voraussetzungen

- Account-Administrator in apaleo.
- Für das Zahlungsmittel eine Kreditkarte.

## Die Seite „Rechnungsprofile“

1. In der Navigation „Abrechnung“ aufklappen und „Rechnungsprofile“ anklicken.

![Die Seite „Rechnungsprofile“ mit dem Profil „Alpenblick Hotels GmbH“, Maria-Theresien-Straße 1, 6020 Innsbruck, Österreich. Rahmen 1 markiert „Neues Abrechnungsprofil“, Rahmen 2 „Stripe hinterlegt“ in der Spalte „Zahlungsmethode“, Rahmen 3 „Standard“, Rahmen 4 das Menü mit den drei Punkten.](bilder/billing-profiles-overview.png)

| Nr. | Element | Bedeutung |
| --- | --- | --- |
| 1 | Neues Abrechnungsprofil | Legt ein weiteres Profil an. |
| 2 | Zahlungsmethode | „Stripe hinterlegt“: eine Karte ist hinterlegt. „Nicht hinterlegt“: es fehlt ein Zahlungsmittel. „Adyen hinterlegt“ erscheint bei Profilen, deren Zahlungsmittel früher über Adyen hinterlegt wurde. |
| 3 | Standard | Das Standardprofil ist im Modul-Assistenten vorgewählt. Genau ein Profil ist Standard. |
| 4 | Drei Punkte | Das Menü des Profils. |

Die Spalte „Aktualisiert“ nennt die letzte Änderung des Profils.

![Das geöffnete Menü des Profils mit „Bearbeiten“, „Zahlungsart ändern“ und dem gesperrten Eintrag „Löschen“.](bilder/billing-profiles-menu.png)

| Eintrag | Wofür |
| --- | --- |
| Bearbeiten | Öffnet „Abrechnungsprofil bearbeiten“ mit allen Feldern. |
| Zahlungsmethode hinterlegen / Zahlungsart ändern | Öffnet das Kartenformular von Stripe. Der Name hängt davon ab, ob schon ein Zahlungsmittel hinterlegt ist. |
| Als Standard | Macht das Profil zum Standardprofil. Fehlt beim Standardprofil selbst. |
| Löschen | Löscht das Profil. Gesperrt beim Standardprofil und solange es nur ein Profil gibt. |

## Ein Profil anlegen oder bearbeiten

1. „Neues Abrechnungsprofil“ anklicken, oder beim Profil die drei Punkte und „Bearbeiten“.
2. Die Felder ausfüllen. Ein Stern markiert Pflichtfelder; zwei Sterne heißen: Nachname **oder** Firmenname.
3. „Als Standardprofil verwenden“ ankreuzen, wenn das Profil im Modul-Assistenten vorgewählt sein soll.
4. Beim neuen Profil „Weiter zur Zahlungsmethode“ anklicken, beim bestehenden „Änderungen speichern“.

Beim neuen Profil öffnet sich danach gleich das Kartenformular, siehe
[Zahlungsmittel hinterlegen](#zahlungsmittel-hinterlegen).

![Der Dialog „Abrechnungsprofil bearbeiten“, oberer Teil: Hinweise, darunter „Persönliche Informationen“ mit Anrede Frau, Vorname Lena, Nachname Moser; „Firmeninformation“ mit Firmenname Alpenblick Hotels GmbH, Abteilung leer, UID ATU12345678, Firmenbuchnummer FN 123456a; „Verrechnungsinformationen“ mit Rechnungs-E-Mail buchhaltung@example.com und Kostenstelle leer; unten „Als Standardprofil verwenden“ und „Änderungen speichern“.](bilder/billing-profile-form.png)

![Der Dialog „Abrechnungsprofil bearbeiten“, weiter unten: „Verrechnungsinformationen“ und „Adresse“ mit Land Österreich, Postleitzahl 6020, Stadt Innsbruck, Straße Maria-Theresien-Straße, Hausnummer 1 und Adresszusatz.](bilder/billing-profile-form-address.png)

### Die Felder

| Feld | Pflicht | Werte | Bedeutung |
| --- | --- | --- | --- |
| Anrede | nein | Keine Angabe, Herr, Frau, Dr., Prof., Andere | Anrede der Ansprechperson auf der Rechnung. |
| Vorname | nein | Text | Vorname der Ansprechperson. |
| Nachname | ja, wenn kein Firmenname | Text | Nachname der Ansprechperson. Ohne Firmenname wird die Rechnung auf diese Person gestellt. |
| Firmenname | ja, wenn kein Nachname | Text | Die Firma, an die die Rechnung geht. Unter diesem Namen steht das Profil in den Listen und im Modul-Assistenten. |
| Abteilung | nein | Text | Abteilung der Firma, als Teil der Rechnungsanschrift. Beispiel: „Buchhaltung“. |
| UID / USt-IdNr. | nein | z. B. `ATU12345678` | Umsatzsteuer-Identifikationsnummer. Mit gültiger UID stellt LeoFlex Unternehmen in der EU außerhalb Österreichs ohne Umsatzsteuer in Rechnung (Umkehr der Steuerschuld). LeoFlex prüft die UID beim Speichern. |
| Firmenbuchnummer | nein | z. B. `FN 123456a` | Die Nummer der Firma im Firmenbuch bzw. Handelsregister. |
| Rechnungs-E-Mail | ja | gültige E-Mail-Adresse | Die E-Mail-Adresse für Rechnungen, z. B. die der Buchhaltung. |
| Kostenstelle | nein | Text | Wird auf der Rechnung gedruckt und in der Rechnungsliste neben dem Profil gezeigt. Beispiel: „Hotel Innsbruck“ oder eine interne Nummer. |
| Land | ja | Länderliste | Land der Rechnungsadresse. Bestimmt mit der UID die Umsatzsteuer. |
| Postleitzahl | ja | Text | Eine neue Postleitzahl leert „Stadt“; LeoFlex schlägt die passenden Orte vor. |
| Stadt | ja | Text oder Vorschlag | Ort der Rechnungsadresse. |
| Straße | ja | Text oder Vorschlag | LeoFlex schlägt Straßen des Orts vor. |
| Hausnummer | nein | Text | |
| Adresszusatz | nein | Text | z. B. Stiege, Top, Postfach. |
| Als Standardprofil verwenden | – | an/aus | Macht das Profil zum Standardprofil. Beim Standardprofil selbst und beim ersten Profil gesperrt. |

Die Vorschläge für Stadt und Straße gibt es für die Länder, für die LeoFlex Ortsdaten hat; sonst wird frei
eingetragen.

## Zahlungsmittel hinterlegen

LeoFlex bucht die Monatsrechnungen von der Karte des Rechnungsprofils ab. Die Kartendaten gibt der Kunde direkt bei
Stripe ein; LeoFlex speichert nur den Verweis, den Stripe zurückgibt.

1. Beim Profil die drei Punkte anklicken, dann „Zahlungsmethode hinterlegen“ bzw. „Zahlungsart ändern“.
2. Firmenname und Rechnungs-E-Mail zur Kontrolle prüfen; sie lassen sich hier nicht ändern.
3. Unter den beiden Feldern lädt Stripe das Kartenformular. Die Kartendaten dort eintragen. Je nach Browser bietet
   Stripe zusätzlich Google Pay an; das Speichern der Daten bei Link von Stripe ist freiwillig.
4. „Zahlungsmethode speichern“ anklicken. Verlangt die Bank eine Bestätigung (z. B. per App), zeigt Stripe sie an;
   danach speichert LeoFlex die Karte.

![Der Dialog „Zahlungsmethode für „Alpenblick Hotels GmbH““ mit dem Hinweis, dass Kartendaten direkt über Stripe erfasst werden, den gesperrten Feldern Firmenname und Rechnungs-E-Mail darunter das Kartenformular von Stripe mit der Auswahl „Karte“ oder „Google Pay“, „Schnelle und sichere Bezahlvorgänge mit Link“, „Kartennummer“, „Ablaufdatum“, „Sicherheitscode“ und „Land“ (Österreich), unten die Schaltfläche „Zahlungsmethode speichern“.](bilder/billing-profile-payment.png)

Das Bild zeigt den Dialog ohne das Kartenformular: Es kommt von Stripe und wird für die Bilder dieser Anleitung
nicht geladen. Im Dashboard steht es zwischen den beiden Feldern und der Schaltfläche. „Zahlungsmethode speichern“
lässt sich anklicken, sobald das Formular geladen ist.

### Ergebnis

In der Spalte „Zahlungsmethode“ steht „Stripe hinterlegt“. Eine neue Karte ersetzt die bisherige.

## Ein Profil löschen

1. Zuerst ein anderes Profil zum Standard machen, falls das zu löschende Standard ist.
2. Beim Profil die drei Punkte anklicken, dann „Löschen“.
3. Im Dialog „Abrechnungsprofil löschen“ auf „Löschen“ klicken.

Bereits gestellte Rechnungen bleiben erhalten; für neue Abrechnungen lässt sich das Profil nicht mehr verwenden.
Module, die über das Profil laufen, vorher unter [Module](modules.md) mit „Rechnungsprofil ändern“ auf ein anderes
Profil legen.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Bitte füllen Sie Nachname oder Firmenname aus.“ | Beide Felder sind leer. | Eines davon ausfüllen. |
| „Bitte eine gültige E-Mail-Adresse angeben.“ | „Rechnungs-E-Mail“ fehlt oder ist keine E-Mail-Adresse. | Die Adresse prüfen. |
| „Bitte prüfen Sie die USt-Id / Tax ID.“ | Die UID ist ungültig. | Die UID mit dem Länderkürzel am Anfang eintragen, z. B. `ATU12345678`, oder das Feld leeren. |
| „Bitte füllen Sie die vollständige Rechnungsadresse aus.“ | Land, Postleitzahl, Stadt oder Straße fehlen. | Die Adresse vervollständigen. |
| „Standard-Zahlungsprofile können nicht gelöscht werden. …“ | Das Profil ist Standard. | Erst ein anderes Profil „Als Standard“ setzen. |
| „Mindestens ein Zahlungsprofil muss erhalten bleiben.“ | Es ist das einzige Profil. | Ein weiteres Profil anlegen. |
| „Das aktuelle Standardprofil kann nicht direkt abgewählt werden. …“ | Beim Standardprofil wurde „Als Standardprofil verwenden“ abgewählt. | Ein anderes Profil zum Standard machen. |
| „Die Stripe-Zahlungsmethode konnte nicht vorbereitet werden.“ | Stripe war nicht erreichbar. | Den Dialog schließen und später erneut öffnen. |
| „Die Zahlungsmethode konnte nicht gespeichert werden.“ | Stripe oder LeoFlex hat die Karte nicht angenommen. | Die Kartendaten prüfen und erneut versuchen; bleibt der Fehler, eine andere Karte verwenden. |
| Das Kartenformular erscheint nicht, „Zahlungsmethode speichern“ bleibt grau | Der Browser konnte Stripe nicht laden, z. B. wegen eines Skriptblockers. | Blocker für app.leoflex.io abschalten und den Dialog neu öffnen. |

## Was diese Funktion nicht tut

- Rechnungen zeigen: siehe [Rechnungen](invoices.md).
- Die Rechnungsadresse eines bestehenden Monats ändern: Änderungen gelten für künftige Rechnungen.
- Andere Zahlungsarten als die Kreditkarte anbieten.

## Verwandte Seiten

- [Rechnungen](invoices.md) – die Monatsrechnungen je Rechnungsprofil
- [Module aktivieren und verwalten](modules.md) – welches Profil ein Modul bezahlt
