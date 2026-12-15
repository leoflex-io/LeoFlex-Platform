---
titel: Gästemeldung einrichten
kurzfassung: Den Meldeanbieter eines Hotels einrichten – feratel, Neuhold oder myWinTOP –, Gemeinde- und Betriebsnummer, Zugangsdaten, Meldenummernblock, Gästeart und Alter, die Pflichtfelder der Feldmatrix, die Farben und das Sperren der Einstellungen.
description: "Gästemeldung einrichten: feratel, Neuhold oder myWinTOP wählen, Gemeinde- und Betriebsnummer, Zugangsdaten, Meldenummernblock, Feldmatrix, Farben und Sperren."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Gästemeldung einrichten

Bevor LeoFlex Gäste meldet, braucht das Hotel einen Anbieter und die Werte, unter denen es bei Gemeinde oder
Tourismusverband geführt wird. Die Einstellungen gelten je Hotel und haben vier Registerkarten: „Anbieter“,
„Feldmatrix“, „Farben“ und „apaleo-Einbindung“. Die Registerkarte „apaleo-Einbindung“ beschreibt die Seite [In apaleo](apaleo-tab.md).

## Voraussetzungen

- Das Hotel hat die Gästemeldung gebucht. Sein Land in apaleo ist Österreich, Deutschland oder die Schweiz.
- Der Benutzer ist in apaleo Account-Administrator.
- Vom Anbieter bzw. von Gemeinde oder Tourismusverband liegen vor: Gemeindenummer und Betriebsnummer, bei Neuhold
  zusätzlich Benutzername, Passwort und der zugeteilte Meldenummernblock, bei myWinTOP OrtID und HausID.

## Einstellungen öffnen

1. Oben in der Navigation das Hotel als Kontext wählen, z. B. „Alpenblick Innsbruck“.
2. „Einstellungen“ › „Gästemeldungen“ anklicken.

Solange noch kein Anbieter gespeichert ist, steht über der Seite „Die Gästemeldung ist aktiv, aber noch nicht
vollständig konfiguriert.“ Bis dahin meldet LeoFlex nichts.

## Anbieter wählen

![Die Registerkarte „Anbieter“ mit drei Hinweisen oben, darunter Rahmen 1 um den Bereich „Anbieter“ mit den Kacheln „Feratel Deskline“ (gewählt), „Neuhold Datensysteme GmbH“ und „myWinTOP eMeldeschein“ (grau, nur Deutschland), Rahmen 2 um den Bereich „Feratel-Freigabe“ mit dem eingeschalteten Schalter „Ich bestätige, dass die Software LeoFlex (NEO Digital) / Softwarecode LFXDEMO bei der Gemeinde bzw. dem Tourismusverband (TVG) hinterlegt wurde.“](bilder/setup-feratel.png)

1. Die Registerkarte „Anbieter“ öffnen.
2. Unter „Anbieter“ (Rahmen 1) die Kachel des Anbieters anklicken. Kacheln, die für das Land des Hotels nicht gelten,
   sind grau; der Mauszeiger darauf zeigt „Für den Hotelstandort … ist dieser Anbieter nicht verfügbar.“
3. Die Felder des Anbieters ausfüllen, wie in den folgenden Abschnitten beschrieben.
4. „Speichern“ rechts oben anklicken.

Beim Speichern prüft LeoFlex die Verbindung zum Anbieter. Klappt sie, erscheint „Die Einstellungen der Gästemeldung
wurden gespeichert.“ Klappt sie nicht, öffnet sich ein Dialog mit der Antwort, z. B. „Feratel-Verbindung
fehlgeschlagen“; gespeichert ist dann nichts.

Ein Wechsel auf eine andere Kachel leert die Felder des bisherigen Anbieters. Ein Klick zurück auf den gespeicherten
Anbieter stellt seine Werte wieder her.

### Anbieter wechseln

Ein Anbieterwechsel ist nur möglich, solange in den letzten 14 Tagen keine Meldung offen ist. Offen ist eine Meldung
mit „Grunddaten gesendet“, „Voranmeldung gesendet“ oder „Daten nicht aktuell“, und jede mit Meldeblatt-Nummer, die
weder „Meldung erfolgreich“ noch „Storniert“ ist. Sonst erscheint „Anbieterwechsel nicht möglich“. Zuerst die offenen
Meldungen abschließen oder stornieren, siehe [Gästemeldungen](status.md).

Nach dem Wechsel verlieren alle nicht abgeschlossenen Meldungen ihre Meldeblatt-Nummer des alten Anbieters.

## Feratel Deskline

### Software freigeben lassen

feratel nimmt Meldungen nur von einer Software an, die Gemeinde oder Tourismusverband für den Betrieb hinterlegt haben.
Der gelbe Hinweis oben auf der Seite nennt Name und Softwarecode von LeoFlex; im Bild stehen Beispielwerte.

1. Gemeinde oder Tourismusverband (TVG) mitteilen, dass der Betrieb die Software mit dem angezeigten Namen und
   Softwarecode verwendet.
2. Nach der Freigabe unter „Feratel-Freigabe“ (Rahmen 2) den Schalter „Ich bestätige, dass die Software … bei der
   Gemeinde bzw. dem Tourismusverband (TVG) hinterlegt wurde.“ einschalten.

Erst danach zeigt die Seite die übrigen Felder.

### Werte eintragen

![Die Bereiche der feratel-Einstellungen. Rahmen 1 markiert „Meldedaten“ mit „Gemeindenummer“ 70199, „Betriebsnummer“ 4711, dem leeren Feld „Betriebsnummer alphanumerisch“ und den Schaltern „Datenfreigabe für Gästekarten“ (ein) und „Signaturformular aktivieren“ (aus), Rahmen 2 „Meldeblatt-Nummernbereich“ mit 120001, 120246 und 125000, Rahmen 3 „Gästeart und Alter“ mit „P – Pflicht“, „F – Frei“, „ab 15. Geburtstag“ und „Zuletzt mit Feratel synchronisiert“.](bilder/setup-feratel-values.png)

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| Gemeindenummer | ja | höchstens 11 Zeichen | leer | Die Nummer der Gemeinde im Meldesystem. |
| Betriebsnummer | ja, wenn keine alphanumerische eingetragen ist | Ziffern, höchstens 20 | leer | Die Nummer des Betriebs im Meldesystem. |
| Betriebsnummer alphanumerisch | nein | Buchstaben und Ziffern, höchstens 10 | leer | Für Betriebe, deren Nummer Buchstaben enthält. Ist sie eingetragen, ist „Betriebsnummer“ gesperrt und wird als 0 gesendet; umgekehrt genauso. |
| Datenfreigabe für Gästekarten | nein | ein, aus | aus | Meldet jeden Gast mit der Zustimmung, dass seine Daten für die Gästekarte der Region verwendet werden. Nur wenn die Freigabe eingeschaltet ist und bereits eine gültige feratel-Meldung oder Voranmeldung vorliegt, steht „Gästekarte drucken“ zur Verfügung. Der Meldeblattdruck und das Signaturformular sind davon unabhängig. |
| Signaturformular aktivieren | nein | ein, aus | aus | Bietet bei jeder gesendeten Meldung „Formular öffnen“ an: das Formular von feratel, auf dem der Gast unterschreibt. Muss von Gemeinde oder Tourismusverband freigeschaltet sein. |
| Meldenummer ab, Nächste Meldenummer, Meldenummer bis | – | von feratel | – | Der Meldenummernblock bei feratel. Nur zur Anzeige; LeoFlex fragt ihn vor jeder neuen Meldung bei feratel ab. |
| Gästetyp Erwachsene | – | „P“ Pflicht, „N“ Normal | von feratel | Die Gästeart, mit der Erwachsene gemeldet werden. Nur zur Anzeige. |
| Gästetyp Kinder | – | „F“ Frei, „K“ Kind | von feratel | Die Gästeart, mit der Kinder gemeldet werden. Nur zur Anzeige. |
| Erwachsen ab | – | ab dem 12. bis 19. Geburtstag | von feratel | Ab diesem Alter gilt ein Gast als erwachsen. Nur zur Anzeige. |

Nummernbereich, Gästeart und Alter liefert feratel beim Speichern. Bis zum ersten erfolgreichen Speichern sind diese
Bereiche grau. Danach steht darunter „Zuletzt mit Feratel synchronisiert: …“; ändern sich Gemeinde- oder
Betriebsnummer, werden sie beim nächsten Speichern neu abgerufen.

Bei feratel lässt sich eine Reservierung vor der Anreise voranmelden („Voranmeldung“), siehe
[Gästemeldungen](status.md).

## Neuhold Datensysteme GmbH

![Die Registerkarte „Anbieter“ mit dem gewählten Anbieter „Neuhold Datensysteme GmbH“. Rahmen 1 markiert „Meldedaten“ mit Gemeindenummer 70199 und Betriebsnummer 4711, Rahmen 2 „Verbindung“ mit dem Benutzernamen „alpenblick-innsbruck“ und dem verdeckten Passwort, Rahmen 3 „Meldeblatt-Nummernbereich“ mit „Meldenummer ab“ 5001, „Nächste Meldenummer“ 5248 und „Meldenummer bis“ 6000, Rahmen 4 „Gästealter“ mit „Erwachsen ab“ „ab 15. Geburtstag“.](bilder/setup-neuhold.png)

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| Gemeindenummer | ja | höchstens 11 Zeichen | leer | Die Nummer der Gemeinde. |
| Betriebsnummer | ja | Ziffern, höchstens 20 | leer | Die Nummer des Betriebs. |
| Benutzername | ja | Text | leer | Der Zugang des Betriebs bei Neuhold. |
| Passwort | ja, beim ersten Speichern | Text | leer | Ein gespeichertes Passwort steht verdeckt im Feld und wird nur überschrieben, wenn ein neues eingetragen wird. |
| Meldenummer ab | ja | ganze Zahl | leer | Erste Nummer des Meldenummernblocks, den Gemeinde oder Neuhold zugeteilt haben. |
| Nächste Meldenummer | – | – | – | Die Nummer, die LeoFlex als nächste vergibt. LeoFlex zählt sie selbst weiter; sie lässt sich nicht eintragen. |
| Meldenummer bis | ja | ganze Zahl, nicht kleiner als „ab“ | leer | Letzte Nummer des Blocks. |
| Erwachsen ab | ja | ab dem 12. bis 19. Geburtstag | ab 16. Geburtstag | Ab diesem Alter gilt ein Gast als erwachsen. Erwachsene meldet LeoFlex mit „P“, Kinder mit „F“. |

Geht der Block zur Neige, benachrichtigt LeoFlex bei 100, 50, 25 und 5 freien Nummern („Meldenummernblock fast
erschöpft“). Eine stornierte Nummer wird nicht wieder vergeben.

## myWinTOP eMeldeschein

Für Hotels in Deutschland.

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| OrtID | ja | Ziffern | leer | Die Kennung des Ortes bei myWinTOP. |
| HausID | ja | Ziffern | leer | Die Kennung des Betriebs bei myWinTOP. |
| Subsource | nein | Text | leer | Optionaler Zusatzwert je Hotel, wenn myWinTOP ihn vorgibt. |

Beim Speichern übernimmt LeoFlex von myWinTOP die Gästeklassen und die Pflichtangaben des Ortes; diese stehen danach in
der Feldmatrix als gesperrte Pflichtfelder. Einen Meldenummernblock gibt es bei myWinTOP nicht: die Nummer vergibt
myWinTOP. Liefert myWinTOP einen Meldeschein als PDF, lässt er sich später unter „Gästemeldungen“ herunterladen.

## Feldmatrix

Die Feldmatrix legt fest, welche Angaben eine Meldung braucht. Fehlt eine Pflichtangabe, meldet LeoFlex die
Reservierung nicht und zeigt „Daten unvollständig“.

![Die Registerkarte „Feldmatrix“. Rahmen 1 markiert den Hinweis zu Pflichtfeldern, Rahmen 2 die Spalten „Hauptgast“, Rahmen 3 die Spalten „Mitreisende“, jeweils mit „Inlandsgast (Österreich)“ und „Auslandsgast“; Rahmen 4 die Zeile „Nachname“, deren Schalter gesperrt sind. Darunter die Zeilen „Straße“, „Hausnummer“, „PLZ“, „Ort“, „Land“, „Geb.-Datum“ und „Telefon“.](bilder/setup-field-matrix.png)

1. Die Registerkarte „Feldmatrix“ öffnen.
2. Je Feld und Spalte den Schalter ein- oder ausschalten.
3. „Speichern“ rechts oben anklicken.

| Spalte | Gilt für |
| --- | --- |
| Hauptgast – Inlandsgast (Land) | den Hauptgast der Reservierung aus dem Land des Hotels |
| Hauptgast – Auslandsgast | den Hauptgast aus einem anderen Land |
| Mitreisende – Inlandsgast (Land) | die weiteren Gäste aus dem Land des Hotels |
| Mitreisende – Auslandsgast | die weiteren Gäste aus einem anderen Land |

Die Felder sind „Titel“, „Vorname“, „Nachname“, „Straße“, „Hausnummer“, „PLZ“, „Ort“, „Land“, „Geb.-Datum“,
„Telefon“, „E-Mail“, „Geschlecht“, „Ausweisart“, „Ausweisnummer“, „Ausgestellt am“, „Gültig bis“ und „Nationalität“.

LeoFlex lädt die Vorlage des Landes, in dem das Hotel liegt. Ein heller, nicht schaltbarer Schalter ist von Gesetz
oder Anbieter vorgegeben, z. B. „Nachname“ in allen Spalten; er lässt sich nicht ausschalten.

> **Tipp:** Nur einschalten, was Gemeinde oder Anbieter wirklich verlangen. Jedes zusätzliche Pflichtfeld muss die
> Rezeption vor dem Check-in in apaleo oder in der Registerkarte „Gästemeldung“ ergänzen.

## Farben

![Die Registerkarte „Farben“ mit acht Meldestatus, von „Meldung erfolgreich“ bis „Bereit“. Rahmen 1 markiert die Farbprobe „Meldung erfolgreich“, Rahmen 2 das Farbfeld daneben.](bilder/setup-colors.png)

Die Registerkarte „Farben“ legt die Farbe jedes Meldestatus fest. Die Farben gelten in der Übersicht
„Gästemeldungen“ und in den Widgets.

1. Das Farbfeld neben dem Meldestatus anklicken (Rahmen 2).
2. Die Farbe wählen und „OK“ anklicken. Die Farbe gilt sofort.

„Zurücksetzen“ stellt die Farbe von LeoFlex wieder her; es ist nur aktiv, wenn eine eigene Farbe gesetzt ist. Die
Registerkarte hat kein „Speichern“ und ist von der Sperre nicht betroffen.

## Einstellungen sperren

Eine falsche Änderung an Anbieter oder Feldmatrix würde jede folgende Meldung mit falscher Nummer oder falschen Daten
senden. Deshalb lassen sich diese beiden Registerkarten sperren, sobald alles eingerichtet ist.

![Die Schaltflächen rechts oben: „Speichern“ (grau, nichts geändert) und „Einstellungen sperren“.](bilder/setup-titlebar-detail.png)

1. Alles speichern.
2. „Einstellungen sperren“ rechts oben anklicken.

Ungespeicherte Änderungen speichert LeoFlex vor dem Sperren. Die Meldung „Die Einstellungen sind gesperrt.“ bestätigt
es. Die Meldungen laufen weiter; gesperrt ist nur das Ändern.

![Gesperrte Einstellungen. Rahmen 1 markiert den Hinweis „Diese Einstellungen sind gesperrt und lassen sich nicht bearbeiten. …“, Rahmen 2 die Schaltfläche „Entsperren“.](bilder/setup-locked.png)

### Entsperren

1. „Entsperren“ rechts oben anklicken (Rahmen 2).
2. Im Dialog „Einstellungen der Gästemeldung entsperren“ „Code anfordern“ anklicken. LeoFlex sendet einen
   sechsstelligen Code an die E-Mail-Adresse des angemeldeten Benutzers.
3. Den Code unter „Einmalcode“ eintragen und „Jetzt entsperren“ anklicken.

Die Einstellungen bleiben entsperrt, bis jemand wieder „Einstellungen sperren“ anklickt. Kommt kein Code an, bietet
der Dialog nach kurzer Wartezeit „Neuen Code anfordern“ an. Ein abgelaufener Code oder fünf falsche Eingaben lassen die
Einstellungen gesperrt.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Bitte bestätigen Sie zuerst, dass die Feratel-Software bei der Gemeinde bzw. dem Tourismusverband (TVG) hinterlegt wurde.“ | Der Schalter unter „Feratel-Freigabe“ ist aus. | Freigabe einholen, dann den Schalter einschalten. |
| „Die Verbindung zu Feratel konnte nicht hergestellt oder bestätigt werden. …“ | Gemeinde- oder Betriebsnummer stimmt nicht, oder die Software ist noch nicht freigeschaltet. | Beide Nummern prüfen; bei Gemeinde oder Tourismusverband nachfragen, ob Name und Softwarecode von LeoFlex hinterlegt sind. |
| Dialog „Neuhold-Verbindung fehlgeschlagen“ oder „myWinTop-Verbindung fehlgeschlagen“ | Der Anbieter hat die Zugangsdaten bzw. OrtID und HausID abgelehnt. | Die Werte mit dem Anbieter abgleichen. |
| „Bitte füllen Sie alle Pflichtfelder aus.“ | Ein Feld mit Stern ist leer. | Das rot markierte Feld ausfüllen. |
| „Bitte prüfen Sie den konfigurierten Meldenummernblock.“ | „Meldenummer ab“ fehlt oder ist größer als „Meldenummer bis“. | Den Block so eintragen, wie er zugeteilt wurde. |
| „… ist für den Hotelstandort … nicht verfügbar. Bitte wählen Sie einen passenden Anbieter.“ | Der gewählte Anbieter gilt nicht im Land des Hotels. | Einen Anbieter des Landes wählen. Stimmt das Land nicht, es in apaleo korrigieren. |
| „Anbieterwechsel nicht möglich“ | Es gibt offene Meldungen der letzten 14 Tage. | Offene Meldungen abschließen oder stornieren, dann erneut wechseln. |
| „Die Einstellungen der Gästemeldung konnten nicht geladen werden.“ | LeoFlex war nicht erreichbar. | Seite neu laden. |

## Was diese Funktion nicht tut

- Sie legt keinen Zugang beim Anbieter an und beantragt keinen Meldenummernblock.
- Sie prüft nicht, ob die eingetragenen Pflichtfelder den Vorgaben der Gemeinde entsprechen; das liegt beim Betrieb.
- Sie ändert keine Gästedaten in apaleo.

## Verwandte Seiten

- [Gästemeldungen](status.md) – den Meldestatus prüfen und Meldungen von Hand senden
- [In apaleo](apaleo-tab.md) – die Registerkarte „Gästemeldung“ in apaleo aktivieren
- [Protokoll](logs.md) – jede Übermittlung mit der Antwort des Anbieters
