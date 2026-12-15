---
titel: Onboarding
kurzfassung: Den LeoFlex-Account einmal einrichten – Plattformvertrag annehmen, Ansprechpartner, Rechnungsadresse und Kreditkarte hinterlegen, abschließen; danach das erste Modul aktivieren.
description: "Onboarding in LeoFlex: Plattformvertrag annehmen, Ansprechpartner und Rechnungsadresse bestätigen, Kreditkarte hinterlegen, danach das erste Modul aktivieren."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Onboarding

Das Onboarding legt den LeoFlex-Account eines apaleo-Accounts an. Es läuft einmal, beim ersten Anmelden, und dauert
wenige Minuten: Vertrag annehmen, Ansprechpartner und Rechnungsadresse bestätigen, Kreditkarte hinterlegen. Das Konto
kostet nichts; erst ein aktiviertes Modul wird verrechnet.

## Voraussetzungen

- Angemeldet als **Account-Administrator** in apaleo, siehe [Anmelden](sign-in.md).
- Im apaleo-Account gibt es mindestens ein Hotel.
- Die Rechnungsdaten des Unternehmens und eine Kreditkarte liegen bereit.
- Die Person ist berechtigt, das Unternehmen bei einem Vertrag zu vertreten.

Alle Voraussetzungen im Überblick: [Voraussetzungen](requirements.md).

## Ablauf

| Schritt | Inhalt |
| --- | --- |
| Plattformvertrag | Den Vertrag lesen und annehmen. Er liegt über dem Formular, bis er angenommen ist. |
| 1 Willkommen | Zeigt den angemeldeten apaleo-Account. |
| 2 Konto | Den Ansprechpartner bestätigen. |
| 3 Rechnungsadresse | Firma, Adresse und Rechnungs-E-Mail für die LeoFlex-Rechnungen. |
| 4 Zahlung | Die Kreditkarte bei Stripe hinterlegen, optional in die Conversion-Messung einwilligen. |
| 5 Fertig | Bestätigung, weiter zum Dashboard. |

Die Werte kommen vorausgefüllt aus apaleo. Die Leiste oben zeigt den Stand: ein Haken für erledigte Schritte, ein Stift
für den geöffneten. Ein erledigter Schritt lässt sich dort anklicken und ändern.

## Plattformvertrag annehmen

Nach dem ersten Anmelden öffnet LeoFlex das Onboarding und darüber den Dialog „LeoFlex-Plattformvertrag“. Er enthält den
Plattformvertrag und den Auftragsverarbeitungsvertrag, nur auf Deutsch, auch in der englischen Oberfläche. Der Dialog
lässt sich nicht schließen; ohne angenommenen Vertrag geht es nicht weiter.

1. Den Vertrag bis zum Ende lesen. Bis dahin steht über den Schaltflächen der Hinweis „Lesen Sie den Vertrag bis zum
   Ende, dann können Sie ihn bestätigen und annehmen.“ Links springt das Inhaltsverzeichnis „Inhalt“ zu jedem Abschnitt.
2. „Ich habe den Vertrag gelesen und akzeptiere ihn.“ anhaken (Rahmen 1).
3. „Ich bin berechtigt, das Unternehmen bei diesem Vertrag zu vertreten.“ anhaken (Rahmen 2).
4. „Annehmen“ anklicken (Rahmen 3).

![Der Dialog „LeoFlex-Plattformvertrag“, bis zum Ende gelesen: links das Inhaltsverzeichnis, rechts der Vertragstext. Rahmen 1 und 2 markieren die beiden angehakten Bestätigungen, Rahmen 3 die Schaltfläche „Annehmen“. Daneben „Herunterladen“ und „Drucken“.](bilder/onboarding-contract.png)

„Herunterladen“ speichert den Vertrag als PDF, „Drucken“ druckt den Vertragstext. Beides geht auch vor der Annahme.
Die Annahme wird mit dem Abschluss des Onboardings gespeichert, mit Name und E-Mail-Adresse der Person, Datum und
Fassung. Später steht der Vertrag unter Account › Vertrag, siehe [Vertrag](../account/contract.md).

## Schritt 1 – Willkommen

![Der Schritt „Willkommen“: „Sie sind mit Ihrem apaleo-Konto ALPB angemeldet“, darunter die drei Punkte Konto, Rechnungsadresse und Zahlungsmethode. Rahmen 1 markiert „Onboarding starten“, Rahmen 2 die Sprachauswahl „Deutsch“ unter der Karte.](bilder/onboarding-welcome.png)

1. Prüfen, ob der Code des apaleo-Accounts stimmt, hier `ALPB`.
2. „Onboarding starten“ anklicken (Rahmen 1).

Die Sprachauswahl unter der Karte (Rahmen 2) stellt das Onboarding auf Deutsch oder Englisch. Die Wahl wird mit dem
Abschluss als Sprache des Benutzers gespeichert und gilt danach für das Dashboard und die Benachrichtigungen.

## Schritt 2 – Konto

![Der Schritt „Konto“ mit dem Hinweis „Angemeldet mit dem apaleo-Account ALPB (lena.moser@example.com)“. Rahmen 1 markiert das gesperrte Feld „apaleo-Account“ mit ALPB, Rahmen 2 die Felder „Anrede“ (Frau), „Vorname“ (Lena) und „Nachname“ (Moser), Rahmen 3 die Schaltfläche „Weiter“.](bilder/onboarding-account.png)

1. Den Ansprechpartner prüfen (Rahmen 2).
2. „Weiter“ anklicken (Rahmen 3).

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| apaleo-Account | – | nicht änderbar | Code des apaleo-Accounts | Der apaleo-Account, für den LeoFlex eingerichtet wird (Rahmen 1). |
| Anrede | nein | „Keine Angabe“, „Frau“, „Herr“, „Dr.“, „Prof.“, „Andere“ | aus apaleo | Anrede in Schreiben an den Ansprechpartner. |
| Vorname | ja | Text | aus apaleo | Vorname des Ansprechpartners. |
| Nachname | ja | Text | aus apaleo | Nachname des Ansprechpartners. |

Der Ansprechpartner erhält wichtige Mitteilungen zum Account. Vorausgefüllt ist der angemeldete Benutzer; für die
Geschäftsführung oder die Buchhaltung den Namen hier ändern.

## Schritt 3 – Rechnungsadresse

![Der Schritt „Rechnungsadresse“. Rahmen 1 markiert „Firmenname“ (Alpenblick Hotels GmbH), Rahmen 2 die Adresse mit „Land“ (Österreich), „PLZ“ (6020), „Ort“ (Innsbruck), „Straße“ (Maria-Theresien-Straße) und „Hausnummer“ (1), Rahmen 3 „UID / USt-IdNr.“ (ATU12345678) und „Abteilung“, Rahmen 4 „Rechnungs-E-Mail“, Rahmen 5 „Weiter“.](bilder/onboarding-billing.png)

1. Firmenname prüfen (Rahmen 1).
2. Adresse prüfen (Rahmen 2): zuerst „Land“, dann „PLZ“. Für unterstützte Länder schlägt LeoFlex danach den Ort vor und
   ab zwei Buchstaben die Straße. Eine geänderte PLZ leert das Feld „Ort“.
3. Optional UID und Abteilung eintragen (Rahmen 3).
4. Rechnungs-E-Mail prüfen (Rahmen 4).
5. „Weiter“ anklicken (Rahmen 5). LeoFlex prüft die Angaben und bereitet die Zahlung vor.

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| Firmenname | ja | Text | aus apaleo | Rechnungsempfänger, wie er auf der Rechnung steht. |
| Land | ja | Länderliste | aus apaleo | Land der Rechnungsadresse. |
| PLZ | ja | Text | aus apaleo | Postleitzahl. |
| Ort | ja | Text oder Vorschlag | aus apaleo | Ort der Rechnungsadresse. |
| Straße | ja | Text oder Vorschlag | aus apaleo | Straße ohne Hausnummer. |
| Hausnummer | ja | Text, z. B. `12/3/7` | aus apaleo | Hausnummer mit Stiege und Tür, wo nötig. |
| UID / USt-IdNr. | nein | z. B. `ATU12345678` | aus apaleo | Umsatzsteuer-Identifikationsnummer des Unternehmens. |
| Abteilung | nein | Text | leer | Steht zusätzlich in der Adresse, etwa „Buchhaltung“. |
| Rechnungs-E-Mail | ja | E-Mail-Adresse | E-Mail des Benutzers | Empfänger der LeoFlex-Rechnungen. Tipp: eine Sammeladresse der Buchhaltung, z. B. `buchhaltung@example.com`, statt einer persönlichen. |

Die Angaben werden das erste Rechnungsprofil des Accounts. Weitere Profile legt
[Rechnungsprofile](../account/billing-profiles.md) an.

## Schritt 4 – Zahlung

![Der Schritt „Zahlung“: oben „Zahlungsmethode“ mit der Zusammenfassung der Rechnungsadresse. Rahmen 1 markiert das Kartenformular von Stripe mit der Auswahl „Karte“ oder „Google Pay“, „Schnelle und sichere Bezahlvorgänge mit Link“, „Kartennummer“, „Ablaufdatum“, „Sicherheitscode“ und „Land“ (Österreich). Rahmen 2 markiert die Einwilligung „Ich willige in die Conversion-Messung ein (jederzeit widerrufbar)“ mit „Details anzeigen“, Rahmen 3 „Onboarding abschließen“.](bilder/onboarding-payment.png)

1. Die Zusammenfassung „Rechnungsadresse“ prüfen. Der Stift rechts („Rechnungsadresse bearbeiten“) führt zurück zu
   Schritt 3.
2. Die Kreditkarte im Formular von Stripe eingeben (Rahmen 1): Kartennummer, Ablaufdatum, Sicherheitscode und Land. Das
   Formular gehört Stripe; die Kartendaten gehen direkt an Stripe, nicht an LeoFlex. Je nach Browser bietet Stripe
   zusätzlich Google Pay an. „Meine Daten speichern für eine schnellere Kaufabwicklung“ (Link von Stripe) ist
   freiwillig.
3. Optional in die Conversion-Messung einwilligen (Rahmen 2), siehe unten.
4. „Onboarding abschließen“ anklicken (Rahmen 3). Die Schaltfläche ist erst aktiv, wenn die Kartendaten vollständig sind.

Beim Hinterlegen wird die Karte nicht belastet. Fragt die Bank eine Bestätigung ab, etwa in der App der Bank, öffnet
Stripe sie in diesem Schritt.

### Conversion-Messung

Die Einwilligung ist freiwillig und ändert am Onboarding nichts. Mit ihr übermittelt LeoFlex zwei pseudonyme Ereignisse
an Google, damit LeoFlex seine Werbung auswerten kann: ohne Namen, E-Mail-Adressen, Gäste- oder Zahlungsdaten und ohne
Cookies.

| Handlung | Wirkung |
| --- | --- |
| Kästchen angehakt | Einwilligung erteilt. |
| Kästchen leer | Keine Entscheidung. Das Dashboard fragt später noch einmal. |
| „Details anzeigen“, dann „Nicht einwilligen“ | Ausdrücklich abgelehnt. Das Dashboard fragt nicht mehr. |
| „Details anzeigen“, dann „Einwilligen“ | Einwilligung erteilt. |

Widerrufen oder nachholen: [Datenschutz & Tracking](../account/privacy-tracking.md).

## Schritt 5 – Fertig

![Der Schritt „Fertig“ mit grünem Haken und „Onboarding abgeschlossen. Ihr LeoFlex-Konto ist eingerichtet.“ Rahmen 1 markiert die Schaltfläche „Zum Dashboard“.](bilder/onboarding-done.png)

„Zum Dashboard“ anklicken (Rahmen 1).

## Ergebnis

- Der LeoFlex-Account ist angelegt, der Plattformvertrag angenommen.
- LeoFlex hat alle Hotels des apaleo-Accounts übernommen; sie stehen unter [Hotels](../account/hotels.md).
- Das erste Rechnungsprofil mit der Kreditkarte ist gespeichert.
- Der Benutzer ist Account-Administrator in LeoFlex, wie in apaleo. Alle anderen Benutzer des apaleo-Accounts können sich
  ab jetzt anmelden.

## Wie es danach weitergeht

Das Dashboard ist zunächst leer: „Noch keine Module aktiv“.

![Das Dashboard im Kontext „Account“ ohne Module: „Noch keine Module aktiv“. Rahmen 1 markiert die Schaltfläche „Neues Modul aktivieren“; dieselbe Schaltfläche steht rechts oben.](bilder/dashboard-no-modules.png)

1. „Neues Modul aktivieren“ anklicken (Rahmen 1).
2. Modul und Tarif wählen und aktivieren, beschrieben in [Module aktivieren und verwalten](../account/modules.md).
3. Das Modul einrichten; jedes Modul hat dafür ein eigenes Kapitel.
4. Die Widgets des Moduls auf das Dashboard legen, siehe [Das Dashboard](dashboard.md).

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die Onboarding-Session konnte nicht wiederhergestellt werden“ | Das Onboarding war mehr als 30 Minuten unberührt oder ist älter als 4 Stunden (`E114`). | „Onboarding neu starten“ anklicken und neu bei apaleo anmelden. Die Felder kommen dann wieder aus apaleo; eigene Änderungen neu eintragen. |
| „Mindestens ein apaleo Objekt muss für das Onboarding ausgewählt werden.“ | Der apaleo-Account hat kein Hotel, auf das der Benutzer zugreifen darf. | Das Hotel in apaleo anlegen bzw. den Zugriff erteilen, dann das Onboarding neu starten. |
| „Firmenname ist erforderlich.“, „PLZ ist erforderlich.“ usw. | Ein Pflichtfeld ist leer. | Das Feld ausfüllen; „Weiter“ ist bis dahin grau. |
| „Bitte eine gültige E-Mail-Adresse angeben.“ | Die Rechnungs-E-Mail hat kein gültiges Format. | Adresse korrigieren, z. B. `buchhaltung@example.com`. |
| Eine Meldung von Stripe im Kartenformular, z. B. zur Kartennummer | Stripe hat die Karte abgelehnt oder die Bestätigung der Bank fehlt. | Daten prüfen oder eine andere Karte nehmen. Bei Ablehnung ohne Grund hilft die Bank. |
| „Inzwischen gibt es eine neue Fassung des Vertrags. Bitte lesen Sie sie und nehmen Sie sie an.“ | Während des Onboardings ist eine neue Fassung des Vertrags erschienen. | Die neue Fassung lesen und annehmen, dann erneut „Onboarding abschließen“. |
| „Dieser Account ist gesperrt.“ | LeoFlex hat den Account gesperrt (`E107`). | An `support@leoflex.io` schreiben. |
| „Die Anmeldung ist fehlgeschlagen“ mit `E115` | Der Benutzer ist in apaleo kein Account-Administrator. | Einen Account-Administrator das Onboarding durchführen lassen, siehe [Anmelden](sign-in.md). |

Lädt die Seite neu, behält der Browser die Eingaben der Schritte 2 und 3. Der Vertrag erscheint wieder und wird noch
einmal angenommen. Aus Schritt 4 führt ein Neuladen zurück zu Schritt 3; die Kartendaten werden neu eingegeben.

## Was diese Funktion nicht tut

- Kein Modul aktivieren und nichts verrechnen: das Onboarding legt nur den Account an.
- Keine Hotels auswählen: LeoFlex übernimmt alle Hotels des apaleo-Accounts. Neue Hotels aus apaleo kommen über
  [Hotels](../account/hotels.md) dazu.
- Kein zweites Mal laufen: ist der Account eingerichtet, führt jede Anmeldung ins Dashboard. Rechnungsdaten und
  Zahlungsmittel ändert danach [Rechnungsprofile](../account/billing-profiles.md).

## Verwandte Seiten

- [Voraussetzungen](requirements.md) – was vor dem Onboarding vorliegen muss
- [Module aktivieren und verwalten](../account/modules.md) – der nächste Schritt
- [Vertrag](../account/contract.md) – der angenommene Vertrag und neue Fassungen
- [Rechnungsprofile](../account/billing-profiles.md) – Rechnungsadressen und Zahlungsmittel ändern
- [Supportanfrage senden](../help/support-request.md) – Hilfe bei Fragen zur Einrichtung, auch an `support@leoflex.io`
