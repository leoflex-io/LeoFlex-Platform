---
titel: KI-Concierge
kurzfassung: Den KI-Concierge einrichten – Account-Einstellungen mit Tonfall, Kanälen, Begrüßung, FAQ und erweiterten Einstellungen, dann je Hotel Hotelwissen, Zusatzleistungen mit Buchungszeitraum, Aktionen und Berechtigungen und eigene Anweisungen; zum Schluss sperren.
description: "KI-Concierge von LeoFlex einrichten: Tonfall, Kanäle, Begrüßung, FAQ, dann je Hotel Hotelwissen, Zusatzleistungen, Aktionen, eigene Anweisungen; sperren."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-16
---

# KI-Concierge

Der KI-Concierge beantwortet Nachrichten von Gästen über WhatsApp, E-Mail und die Portale. Er liest Reservierungen,
Verfügbarkeit und Preise live aus apaleo und antwortet aus dem, was das Hotel hinterlegt hat; er erfindet nichts.
Was er nicht selbst klären kann, übergibt er an das Team.

Die Einstellungen liegen an zwei Stellen:

| Ebene | Was dort steht | Wo |
| --- | --- | --- |
| Account | Wie der KI-Concierge schreibt, auf welchen Kanälen er antwortet, Begrüßung, häufige Fragen, was er im ganzen Account darf | Kontext „Account“, **Einstellungen › Messaging**, Reiter „KI-Concierge“ |
| Hotel | Wissen über das Hotel, Zusatzleistungen, Aktionen und Berechtigungen, eigene Anweisungen | Kontext des Hotels, **Einstellungen › KI-Concierge** |

## Voraussetzungen

- Messaging mit dem Tarif „AI Concierge“. Ohne ihn steht im Reiter „Der KI-Concierge ist in diesem Account nicht
  gebucht.“
- Der Benutzer ist Account-Administrator.
- Mindestens eine Verbindung ist eingerichtet, siehe [Einstellungen](settings.md).
- Für Türcodes: das Modul Smart Locks ist für das Hotel aktiv.

## Account-Einstellungen

1. Im Kontext „Account“ **Einstellungen › Messaging** öffnen, Reiter „KI-Concierge“.
2. Den Schalter „KI-Concierge aktiv“ einschalten (Rahmen 1).
3. Die Bereiche öffnen und ausfüllen (Rahmen 2).
4. „Speichern“ anklicken (Rahmen 4). „KI-Einstellungen gespeichert.“ bestätigt es.

![Der Reiter „KI-Concierge“ im Kontext „Account“. Rahmen 1 markiert den Schalter „KI-Concierge aktiv“, Rahmen 2 die Bereiche „Name und Vorstellung“ (geöffnet, mit „Lea“, „Weiblich“ und „Alpenblick Hotels“), „Tonfall“, „Kanäle“, „Begrüßung“, „Häufige Fragen (FAQ)“ und „Erweiterte Einstellungen“, Rahmen 3 die Liste „Hotels“ mit Alpenblick Innsbruck („eingerichtet“) und Alpenblick Salzburg („Standard“), Rahmen 4 die Schaltflächen „Speichern“ und „Einstellungen sperren“.](bilder/ai-account.png)

| Nr. | Bereich | Wofür |
| --- | --- | --- |
| 1 | „KI-Concierge aktiv“ | Der Hauptschalter. Aus: Die KI antwortet nirgends, gleich was bei den Kanälen steht. Vorgabe: aus. |
| 2 | Bereiche | Die Einstellungen für den ganzen Account, siehe unten. |
| 3 | „Hotels“ | Je Hotel der Zustand und „Einstellungen öffnen“, siehe [Einstellungen eines Hotels](#einstellungen-eines-hotels). |
| 4 | „Speichern“, „Einstellungen sperren“ | Speichert alle Bereiche; sperrt die Einstellungen, siehe [Einstellungen sperren](#einstellungen-sperren). |

Wer den Reiter mit ungespeicherten Änderungen verlässt, wird gefragt, siehe
[Einstellungen](settings.md#ungespeicherte-anderungen).

### Name und Vorstellung

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| „Name des Concierge“ | nein | Text | – | Der Name, mit dem sich die KI vorstellt, zum Beispiel „Lea“. Leer: Sie stellt sich über das Hotel vor. |
| „Geschlecht“ | ja | „Neutral“, „Weiblich“, „Männlich“ | Neutral | Wie die KI im Deutschen von sich spricht: „die virtuelle Assistenz“, „die virtuelle Assistentin“, „der virtuelle Assistent“. |
| „Name des Unternehmens“ | nein | Text | der Account-Name aus apaleo | Gilt, solange eine Unterhaltung keinem Hotel zugeordnet ist. Leer: Die KI nennt kein Unternehmen. |

Der Kasten „So stellt sich die KI vor, solange kein Haus zugeordnet ist“ zeigt den Satz, mit dem die KI sich
vorstellt, zum Beispiel „Guten Tag! Ich bin Lea, die virtuelle Assistentin von Alpenblick Hotels. Wie kann ich
helfen?“. Ist die Unterhaltung einem Hotel zugeordnet, nennt die KI stattdessen den Namen des Hotels.

### Tonfall

![Der Bereich „Tonfall“ mit „Anrede“ (Sie), „Ton“ (Freundlich), „Emojis“ (Sparsam), „Antwortlänge“ (Ausgewogen) und „Standardsprache“ (Deutsch).](bilder/ai-persona.png)

| Feld | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- |
| „Anrede“ | „Sie“, „Du“ | Sie | Wie die KI den Gast anspricht, in Sprachen mit dieser Unterscheidung. |
| „Ton“ | „Sachlich“, „Freundlich“, „Sehr herzlich“ | Freundlich | Wie warm die Antworten klingen. |
| „Emojis“ | „Keine“, „Sparsam“, „Häufig“ | Sparsam | Wie oft die KI Emojis setzt. |
| „Antwortlänge“ | „Kurz“, „Ausgewogen“, „Ausführlich“ | Kurz | Wie ausführlich die Antworten sind. Für WhatsApp passt „Kurz“, für E-Mail „Ausgewogen“. |
| „Standardsprache“ | „Deutsch“, „Englisch“ | Deutsch | Nur der Rückfall, wenn die Sprache des Gastes nicht erkennbar ist. Die KI antwortet sonst immer in der Sprache des Gastes. |

Ehrlichkeit, keine erfundenen Angaben und die Sprache des Gastes sind fest eingebaut und lassen sich nicht abschalten.

### Kanäle

![Der Bereich „Kanäle“: WhatsApp „Automatisch senden“ mit „Signatur senden“ aus, E-Mail und „OTA (Booking.com, Airbnb, …)“ jeweils „Entwurf vorbereiten“ mit „Signatur senden“ an.](bilder/ai-channels.png)

Je Kanal (WhatsApp, E-Mail, „OTA (Booking.com, Airbnb, …)“):

| Feld | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- |
| Antwortmodus | „Automatisch senden“, „Entwurf vorbereiten“, „Nicht antworten“ | Automatisch senden | „Automatisch senden“: Die KI sendet ihre Antwort selbst. „Entwurf vorbereiten“: Die Antwort erscheint in der Unterhaltung als „Antwortvorschlag der KI“ und geht erst nach „Senden“ hinaus, siehe [Unterhaltung](conversation.md#antwortvorschlag-der-ki). „Nicht antworten“: Die KI bleibt auf diesem Kanal still. |
| „Signatur senden“ | an/aus | an | Hängt die Signatur des Reiters „Signatur“ an die Antwort der KI an, auf WhatsApp die WhatsApp-Fassung, sonst die Textfassung, siehe [Signaturen](signatures.md). |

Tipp für den Anfang: E-Mail und Portale auf „Entwurf vorbereiten“ stellen und die Vorschläge einige Tage lesen,
bevor die KI selbst sendet.

### Begrüßung

| Feld | Pflicht | Grenze | Bedeutung |
| --- | --- | --- | --- |
| „Begrüßungstext“ | nein | 1.000 Zeichen | Wie die KI eine neue Unterhaltung eröffnet. Leer: die eingebaute Begrüßung mit Name und Vorstellung. |

### Häufige Fragen (FAQ)

Fertige Antworten für Fragen, die immer wieder kommen. Sie gelten für alle Hotels des Accounts.

1. „Frage hinzufügen“ anklicken.
2. „Frage“ und „Antwort“ eingeben, zum Beispiel „Sind Hunde erlaubt?“ und „Ja, in beiden Häusern, 15 € pro Nacht.“
3. Mit „Nach oben verschieben“ und „Nach unten verschieben“ ordnen: Passen mehrere Einträge, gewinnt der obere.
4. Speichern.

„Frage entfernen“ löscht einen Eintrag. Zeilen ohne Frage oder ohne Antwort verwirft LeoFlex beim Speichern. Ohne
Einträge antwortet die KI allein aus dem Hotelwissen. Gilt eine Antwort nur für ein Hotel, das Hotel in der Antwort
nennen oder sie in das [Hotelwissen](#hotelwissen) dieses Hotels schreiben.

### Erweiterte Einstellungen

Diese Einstellungen ändern, was die KI tun darf. Im Zweifel unverändert lassen.

![Der Bereich „Erweiterte Einstellungen“ mit „Eigene Anweisungen (System-Prompt)“ („Bei Fragen zu Ausflügen den Skibus … nennen. Beschwerden immer an das Team übergeben.“), der Gruppe „Was die KI tun darf“ mit „Zugriff auf die eigene Website erlauben“ und „Erlaubte Seiten“, „Pflichtangaben vor der Reservierung“ (Nachname, Vorname, E-Mail), dem Schalter „apaleo MCP verwenden“, „Erlaubte Link-Domains“ (example.com), „Adressen, an die die KI schreiben darf“ mit zwei Adressen und „Name in der Signatur“ (Name der KI).](bilder/ai-advanced.png)

| Feld | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- |
| „Eigene Anweisungen (System-Prompt)“ | Text, bis 8.000 Zeichen | – | Ergänzt die eingebauten Regeln für alle Hotels. Die Sicherheitsregeln – Preise nur aus apaleo, nur erlaubte Links, das Format des Kanals – lassen sich damit nicht aushebeln. |
| „Zugriff auf die eigene Website erlauben“ | an/aus | aus | Die KI darf die Seiten unter „Erlaubte Seiten“ lesen und daraus antworten, etwa Speisekarte oder Spa-Zeiten. |
| „Erlaubte Seiten“ | vollständige Adressen | – | Nur diese Seiten liest die KI. Eine Adresse eingeben und mit der Eingabetaste übernehmen. |
| „Pflichtangaben vor der Reservierung“ | „Vorname“, „E-Mail“, „Telefon“, „Straße / Hausnummer“, „PLZ“, „Ort“, „Land“, „Geburtsdatum“, „Firma“ | Nachname | Diese Angaben fragt die KI ab, bevor sie eine neue Reservierung anlegt. Fehlt eine, übergibt sie an das Team. Der Nachname ist immer Pflicht, weil apaleo ohne ihn keine Reservierung annimmt; das Alter von Kindern fragt die KI immer. |
| „apaleo MCP verwenden“ | an/aus | an | Live-Zugriff auf Verfügbarkeit, Preise und Reservierungen in apaleo. Aus: Die KI antwortet nur aus dem hinterlegten Wissen und kann nichts buchen. |
| „Erlaubte Link-Domains“ | Domains | – | Zusätzliche Domains, auf die die KI verlinken darf, zum Beispiel die eigene Website. Subdomains sind eingeschlossen. Zahlungslinks und andere Links aus apaleo und den Online-Buchungslink eines Hotels sendet die KI immer. Jeden anderen Link entfernt LeoFlex vor dem Senden und übergibt die Unterhaltung an das Team. |
| „Adressen, an die die KI schreiben darf“ | E-Mail-Adressen | – | Nur an diese Adressen gibt die KI etwas an das Team weiter, etwa einen Zahlungsbeleg zur Prüfung. Leer: Die KI schreibt niemandem; Übergaben laufen nur über die Unterhaltung. |
| „Name in der Signatur“ | „Name der KI“, „Name des Hotels“, „Eigener Text“ | Name der KI | Was in der Signatur für „Name des Nutzers“ steht, wenn die KI antwortet. „E-Mail des Nutzers“ bleibt bei Antworten der KI leer. Mit „Eigener Text“ erscheint „Absendername“ (bis 200 Zeichen), zum Beispiel „Ihr Team vom Alpenblick“. Darunter steht „In der Signatur steht dann: …“. |

Steht beim Schalter „apaleo MCP verwenden“ „apaleo-Zugriff fehlt“, ist der apaleo MCP nicht verbunden. Er wird unter
„Account“ › [„apaleo Berechtigungen“](../account/apaleo-permissions.md#der-apaleo-mcp-ai-concierge) verbunden, in der
Zeile „apaleo MCP – AI Concierge“.

### Hotels

Unter „Hotels“ steht jedes Hotel des Accounts mit seinem Zustand:

| Zustand | Bedeutung |
| --- | --- |
| „eingerichtet“ | Für das Hotel sind eigene Einstellungen gespeichert. |
| „Standard“ | Noch nichts gespeichert; die KI antwortet mit den Account-Einstellungen und dem, was apaleo liefert. |
| „ausgeschaltet“ | „KI-Agent für dieses Hotel aktiv“ ist aus. |

„Einstellungen öffnen“ wechselt in den Kontext des Hotels zu seinen Einstellungen.

## Einstellungen eines Hotels

Was ein Hotel vom anderen unterscheidet, steht im Kontext des Hotels.

1. Oben links unter „Kontext“ das Hotel wählen (Rahmen 1).
2. **Einstellungen › KI-Concierge** öffnen (Rahmen 2).

![Die Navigation im Kontext „Alpenblick Innsbruck“. Rahmen 1 markiert das Feld „Kontext“, Rahmen 2 den Eintrag „KI-Concierge“ unter „Einstellungen“.](bilder/ai-hotel-navigation.png)

![Die Seite „KI-Concierge“ von Alpenblick Innsbruck. Rahmen 1 markiert „Einstellungen von anderem Hotel kopieren“, Rahmen 2 den Schalter „KI-Agent für dieses Hotel aktiv“, Rahmen 3 das Feld „Anzeigename gegenüber Gästen“ (Alpenblick Innsbruck), Rahmen 4 die Bereiche „Hotelwissen“, „Zusatzleistungen“, „Aktionen & Berechtigungen“ und „Erweiterte Einstellungen“. Darüber die Vorstellung „Guten Tag! Ich bin Lea, die virtuelle Assistentin von Alpenblick Innsbruck. …“.](bilder/ai-hotel.png)

| Nr. | Feld | Bedeutung |
| --- | --- | --- |
| 1 | „Einstellungen von anderem Hotel kopieren“ | Übernimmt Anweisungen, Hotelwissen und Schalter eines anderen Hotels, siehe unten. |
| 2 | „KI-Agent für dieses Hotel aktiv“ | Aus: Nachrichten dieses Hotels beantwortet die KI nicht; ein Mitarbeiter übernimmt. Die Einstellungen bleiben erhalten. Vorgabe: an. |
| 3 | „Anzeigename gegenüber Gästen“ | Der Name, mit dem die KI das Hotel nennt. Leer: der Name aus apaleo. |
| 4 | Bereiche | Hotelwissen, Zusatzleistungen, Aktionen & Berechtigungen, Erweiterte Einstellungen, siehe unten. |

Gespeichert wird mit „Speichern“ rechts oben. Ist die Account-Einstellung „KI-Concierge aktiv“ aus, steht oben „Der
KI-Concierge ist auf Account-Ebene ausgeschaltet. Solange er dort aus ist, antwortet er in keinem Hotel.“ mit
„Account-Einstellungen öffnen“.

Fehlt der apaleo-Zugriff, steht über den Bereichen „apaleo-Verbindung erforderlich“: Zusatzleistungen buchen,
Upselling, Zahlungslinks und neue Reservierungen lassen sich dann nicht einschalten. „Zu den erweiterten
Einstellungen“ führt zum Schalter „apaleo MCP verwenden“.

### Von einem anderen Hotel kopieren

1. „Einstellungen von anderem Hotel kopieren“ anklicken.
2. Unter „Von welchem Hotel kopieren?“ das Hotel wählen und „Kopieren“ anklicken.
3. Prüfen und speichern.

| Kopiert | Nicht kopiert |
| --- | --- |
| Anweisungen, Kurzbeschreibung, Check-in, Check-out, Parken, Öffentliche Anreise, Hausordnung, die Schalter unter „Zusatzleistungen“ und „Aktionen & Berechtigungen“, „Name in der Signatur“ | Anzeigename, Telefonnummer für Gäste, die einzelnen Zusatzleistungen, Früh-Check-in und später Check-out, Online-Buchungslink, Link zum Online-Check-in, der Schalter „KI-Agent für dieses Hotel aktiv“ |

Was nicht kopiert wird, gehört zu genau einem Hotel: Die Buchungsseite eines anderen Hotels würde den Gast im falschen
Hotel buchen.

### Hotelwissen

![Der Bereich „Hotelwissen“: oben der Kasten „Aus apaleo“ mit Adresse, Check-in ab 15:00, Check-out bis 11:00, drei Zimmerkategorien und der Alterskategorie „Kind (0–12 Jahre)“, darunter die Felder „Kurzbeschreibung“, „Telefonnummer für Gäste“, „Check-in“, „Check-out“, „Parken“, „Öffentliche Anreise“ und „Hausordnung“, alle ausgefüllt.](bilder/ai-hotel-knowledge.png)

Der Kasten „Aus apaleo“ zeigt, was die KI direkt aus apaleo liest: Adresse, „Check-in ab“, „Check-out bis“,
„Zimmerkategorien“ und „Alterskategorien“. Diese Angaben nicht noch einmal eintragen; eine Änderung gehört in apaleo.

| Feld | Grenze | Bedeutung | Beispiel |
| --- | --- | --- | --- |
| „Kurzbeschreibung“ | 2.000 Zeichen | Lage, Ausstattung, Besonderheiten. Was hier nicht steht, kann die KI einem Gast nicht erzählen. | „Stadthotel in der Altstadt von Innsbruck, 42 Zimmer, Dachterrasse mit Blick auf die Nordkette.“ |
| „Telefonnummer für Gäste“ | Text | Diese Nummer nennt die KI, wenn sie einen Fall an das Team übergibt, etwa wenn kein Türcode gesendet werden kann. | „+43 512 000 00 10“ |
| „Check-in“ | Text | Was über die Uhrzeit aus apaleo hinaus gilt. | „Rezeption rund um die Uhr besetzt.“ |
| „Check-out“ | Text | Ebenso für die Abreise. | „Gepäck kann bis 18:00 Uhr an der Rezeption bleiben.“ |
| „Parken“ | Text | Wo und wie geparkt wird. | „Tiefgarage im Haus, Einfahrt Museumstraße, Höhe max. 2,00 m.“ |
| „Öffentliche Anreise“ | Text | Bahn, Bus, Fußweg. | „Hauptbahnhof 8 Gehminuten, Straßenbahn 1.“ |
| „Hausordnung“ | Text | Rauchen, Ruhezeiten, Haustiere. | „Nichtraucherhaus. Ruhezeit ab 22:00 Uhr.“ |

Tipp: Kurze Sätze mit Tatsachen schreiben, keine Werbung. Preise für Zimmer und Leistungen nicht eintragen; sie
kommen live aus apaleo.

### Zusatzleistungen

Die KI darf Zusatzleistungen zu einer bestehenden Reservierung buchen, etwa Frühstück, Parkplatz oder Skiraum. Die
Liste zeigt jede Leistung des Hotels, die in apaleo für den Direktverkauf (Kanal „IBE“) freigegeben ist.

![Der Bereich „Zusatzleistungen“. Rahmen 1 markiert den Schalter „Zusatzleistungen buchen erlauben“, Rahmen 2 die Leistung „Skiraum mit Schuhtrockner“ (Code SKIR) mit ihrem Schalter, Ziffer 3 die Felder „Buchbar ab“ (01.12.2026) und „Buchbar bis“ (06.04.2027), Ziffer 4 die „Beschreibung (optional)“. Darüber „Frühstücksbuffet“ mit Beschreibung und „Tiefgarage“, darunter „E-Bike-Verleih“ und „Später Check-out“ ausgeschaltet.](bilder/ai-hotel-services.png)

1. „Zusatzleistungen buchen erlauben“ einschalten (Rahmen 1).
2. Bei jeder Leistung, die die KI anbieten darf, den Schalter einschalten (Rahmen 2).
3. Bei Bedarf den Zeitraum eintragen (Ziffer 3) und eine Beschreibung schreiben (Ziffer 4).
4. Speichern.

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| „Zusatzleistungen buchen erlauben“ | – | an/aus | aus | Erlaubt der KI das Buchen von Zusatzleistungen überhaupt. Braucht den apaleo-Zugriff. |
| Schalter der Leistung | – | an/aus | aus | Nur eingeschaltete Leistungen bietet die KI an. „Code“ ist der Code der Leistung in apaleo. |
| „Buchbar ab“ | nein | Datum | leer | Erster Tag, an dem die Leistung verkauft wird. |
| „Buchbar bis“ | nein | Datum | leer | Letzter Tag, an dem die Leistung verkauft wird. |
| „Beschreibung (optional)“ | nein | Text | die Beschreibung aus apaleo | Ersetzt in Antworten an den Gast die Beschreibung aus apaleo. |

#### Der Zeitraum „Buchbar ab“ – „Buchbar bis“

Wozu: Manche Leistungen gibt es nur in einer Saison – Skiraum im Winter, Fahrradverleih im Sommer, Weihnachtsmenü im
Dezember. Ohne Zeitraum würde die KI sie das ganze Jahr anbieten.

| Eingabe | Wirkung |
| --- | --- |
| beide leer | Ganzjährig buchbar. |
| beide gesetzt | Die KI bietet die Leistung an, wenn der Aufenthalt den Zeitraum berührt. Gebucht wird sie nur für die Tage innerhalb des Zeitraums; beide Tage zählen mit. |
| nur „Buchbar ab“ | Ab diesem Tag ohne Ende. |
| nur „Buchbar bis“ | Bis zu diesem Tag. |
| „Buchbar ab“ liegt nach „Buchbar bis“ | Die Leistung wird nie verkauft. |

Beispiel: Skiraum von 01.12.2026 bis 06.04.2027, Aufenthalt vom 28.11. bis 03.12.2026. Die KI bietet den Skiraum an
und bucht ihn für den 1., 2. und 3. Dezember. Liegt der ganze Aufenthalt außerhalb, sagt die KI, dass die Leistung
derzeit nicht zur Verfügung steht. Auch wenn die KI es trotzdem versucht, lehnt LeoFlex die Buchung ab.

Tipps:

- Die Daten sind feste Kalenderdaten mit Jahr. Für die nächste Saison den Zeitraum jedes Jahr neu eintragen.
- Einen Zeitraum nur setzen, wenn die Leistung wirklich nicht ganzjährig verkauft wird.
- Gibt es eine Leistung gar nicht mehr, den Schalter ausschalten statt einen Zeitraum in der Vergangenheit zu setzen.

#### Die Beschreibung

Die KI liest die Beschreibung, wenn sie die Leistung anbietet, und gibt sie dem Gast sinngemäß weiter. Hinein gehört,
was ein Gast vor dem Buchen wissen will:

| Hinein | Nicht hinein |
| --- | --- |
| Zeiten („täglich 7:00 bis 10:30 Uhr, sonntags bis 11:00 Uhr“) | Preise – sie kommen live aus apaleo; ein Preis im Text veraltet |
| Ort („im Untergeschoss“, „Restaurant im Erdgeschoss“) | Zusagen, die das Hotel nicht immer einhalten kann |
| Was enthalten ist („ein Platz je Zimmer“, „Schuhtrockner“) | Werbesprache |
| Bedingungen („auf Nachfrage“, „Zugang mit der Zimmerkarte“) | Angaben zu anderen Leistungen |

Leer: Die KI verwendet die Beschreibung aus apaleo.

#### Was die KI dabei tut

1. Sie bietet nur eingeschaltete Leistungen an, nur innerhalb ihres Zeitraums.
2. Den Preis liest sie live aus apaleo.
3. Sie bucht erst, wenn der Gast zugestimmt hat, und nur zu einer bestehenden Reservierung.

### Aktionen & Berechtigungen

![Der Bereich „Aktionen & Berechtigungen“: oben „Früh-Check-in & später Check-out“ mit „Service für Früh-Check-in“ (leer) und „Service für späten Check-out“ (Später Check-out, „Direkt buchen“), darunter die Schalter „Upselling erlauben“, „Zahlungslinks senden erlauben“ und „Neue Reservierungen erlauben“, das Feld „Online-Buchungslink“ mit den Platzhaltern und einem Beispiel, die Schalter „Türcode senden erlauben“ (an) und „Notfallcode senden erlauben“ (aus) und das Feld „Link zum Online-Check-in“.](bilder/ai-hotel-actions.png)

Jeder Schalter erlaubt der KI eine Handlung. Ist er aus, beantwortet sie die Frage weiterhin; sie handelt nur nicht
selbst.

| Feld | Vorgabe | Bedeutung |
| --- | --- | --- |
| „Service für Früh-Check-in“, „Service für späten Check-out“ | leer | Die Leistung in apaleo, die einen frühen Check-in bzw. späten Check-out darstellt. Sie muss in apaleo angelegt und für den Kanal „IBE“ freigegeben sein. |
| „Früher Check-in“, „Später Check-out“ | Nicht anbieten; mit gewähltem Service „Nur anbieten“ | „Nicht anbieten“: nicht erwähnen. „Nur anbieten“: anbieten, das Interesse an das Team geben. „Direkt buchen“: in apaleo buchen, sobald der Gast zustimmt. „An das Team übergeben“: jede Anfrage an das Team. Erst wählbar, wenn ein Service gewählt ist. |
| „Upselling erlauben“ | aus | Die KI darf von sich aus eine höhere Zimmerkategorie oder passende Zusatzleistungen vorschlagen, wenn es zur Anfrage passt. |
| „Zahlungslinks senden erlauben“ | aus | Die KI darf einen Zahlungslink aus apaleo senden. Zahlungslinks aus apaleo sendet LeoFlex unabhängig von den erlaubten Link-Domains. |
| „Neue Reservierungen erlauben“ | aus | Die KI darf bei Direktanfragen eine neue Reservierung in apaleo anlegen, mit den Pflichtangaben aus den [Erweiterten Einstellungen](#erweiterte-einstellungen). In Unterhaltungen über Portale nie: Eine Buchung am Portal vorbei verletzt den Vertrag mit dem Portal. |
| „Online-Buchungslink“ | leer | Die Buchungsseite des Hotels. Die KI bietet sie Gästen an, die selbst buchen wollen, und sendet sie, wenn kein Angebot passt oder eine Buchung nicht klappt – mit den bekannten Angaben ausgefüllt. Leer: Die KI sucht die Buchungsseite auf der Website, wenn sie die Website lesen darf. |
| „Türcode senden erlauben“ | an | Die KI darf den Zimmercode herausgeben, nur an den Gast der Reservierung und erst ab dem Anreisetag. Nur mit dem Modul Smart Locks für dieses Hotel. |
| „Notfallcode senden erlauben“ | an | Der Notfallcode öffnet auch außerhalb des Aufenthalts. Im Zweifel ausschalten. Nur mit Smart Locks. |
| „Link zum Online-Check-in“ | leer | Diesen Link sendet die KI, wenn ein Gast vor dem Online-Check-in nach dem Türcode fragt. |

Upselling, Zahlungslinks, neue Reservierungen, Früh-Check-in und später Check-out brauchen den apaleo-Zugriff; ohne
ihn sind die Schalter grau. Ohne Smart Locks steht bei den Türcodes „Benötigt ein aktives SmartLock-Modul für dieses
Hotel. Ohne Modul kann die KI keine Codes senden.“

#### Online-Buchungslink

Der Link enthält Platzhalter, die die KI je Anfrage ausfüllt. Ein Platzhalter wird mit den Schaltflächen unter
„Platzhalter einfügen:“ an der Stelle der Eingabemarke eingefügt.

| Schaltfläche | Platzhalter | Wird ersetzt durch |
| --- | --- | --- |
| „Anreise“, „Abreise“ | <code v-pre>{{arrival:…}}</code>, <code v-pre>{{departure:…}}</code> | Das Datum im Format, das der Dialog „Datumsformat für die Anreise“ bzw. „… für die Abreise“ festlegt, zum Beispiel `dd.MM.yyyy` für 27.12.2026 |
| „Nächte“ | <code v-pre>{{nights}}</code> | Die Zahl der Nächte |
| „Zimmer“ | <code v-pre>{{rooms}}</code> | Die Zahl der Zimmer |
| „Erwachsene“ | <code v-pre>{{adults}}</code> | Die Zahl der Erwachsenen |
| „Kinder“ | <code v-pre>{{children}}</code> | Die Zahl der Kinder |
| „Alter der Kinder“ | <code v-pre>{{childrenAges}}</code> | Das Alter der Kinder; nur in den Parametern der Adresse möglich |
| „Personen“ | <code v-pre>{{persons}}</code> | Erwachsene und Kinder zusammen |
| „Sprache“ | <code v-pre>{{language}}</code> | Die Sprache des Gastes, zum Beispiel `de` |

Beispiel:

```text
https://booking.example.com/alpenblick-innsbruck?arrival={{arrival:dd.MM.yyyy}}&departure={{departure:dd.MM.yyyy}}&adults={{adults}}
```

Unter dem Feld steht „Beispiel:“ mit dem Link für einen Beispielaufenthalt; „Beispiel öffnen“ öffnet ihn. Damit prüfen,
ob die eigene Buchungsseite die Angaben richtig übernimmt. Welche Parameter die Buchungsseite erwartet, weiß ihr
Anbieter.

Grenzen: nur `https://`, höchstens 1.000 Zeichen, keine Leerzeichen, Platzhalter erst nach der Domain.

#### Link zum Online-Check-in

Platzhalter unter „Platzhalter anfügen:“: „Reservierungsnummer“ (<code v-pre>{{reservationId}}</code>), „Buchungsnummer“
(<code v-pre>{{bookingId}}</code>), „Externe Buchungsnummer“ (<code v-pre>{{externalCode}}</code>). Nur `https://`-Adressen.

### Erweiterte Einstellungen eines Hotels

![Der Bereich „Erweiterte Einstellungen“ von Alpenblick Innsbruck mit „Anweisungen nur für dieses Haus“ („Gäste mit Hund bekommen ein Zimmer im Erdgeschoss. Gruppen ab vier Zimmern immer an das Team weitergeben.“) und „Name in der Signatur“ (Kontoeinstellung übernehmen).](bilder/ai-hotel-instructions.png)

| Feld | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- |
| „Anweisungen nur für dieses Haus“ | Text, bis 4.000 Zeichen | – | Gilt zusätzlich zu den Anweisungen des Accounts, sobald die Unterhaltung diesem Hotel zugeordnet ist. Bei Widerspruch gewinnt diese Anweisung. |
| „Name in der Signatur“ | „Kontoeinstellung übernehmen“, „Name der KI“, „Name des Hotels“, „Eigener Text“ | Kontoeinstellung übernehmen | Ersetzt die Account-Einstellung nur für dieses Hotel. |

Was in die Anweisungen eines Hotels gehört:

| Gut | Besser woanders |
| --- | --- |
| Regeln dieses Hotels: „Gäste mit Hund bekommen ein Zimmer im Erdgeschoss.“ | Tatsachen über das Hotel – in das [Hotelwissen](#hotelwissen) |
| Wann übergeben wird: „Gruppen ab vier Zimmern immer an das Team weitergeben.“ | Regeln für alle Hotels – in die Anweisungen des Accounts |
| Zusagen, die die KI nie machen soll: „Nie einen Check-in vor 13:00 Uhr zusagen.“ | Preise – sie kommen aus apaleo |
| Hinweise für besondere Zeiten: „Das Spa ist bis 15.01.2027 geschlossen.“ | Antworten auf häufige Fragen – in die [FAQ](#haufige-fragen-faq) |

Die Anweisungen sind Hinweise an die KI, keine Programmierung. Eine Regel, die sicher gelten muss, gehört zusätzlich
in die Schalter oben.

## Wann die KI antwortet

Die KI antwortet auf eine Nachricht nur, wenn alles zutrifft:

1. „KI-Concierge aktiv“ ist im Account an.
2. Ist die Unterhaltung einem Hotel zugeordnet: „KI-Agent für dieses Hotel aktiv“ ist an.
3. Der Kanal steht nicht auf „Nicht antworten“.
4. Kein Mitarbeiter hat die Unterhaltung übernommen, siehe [Unterhaltung](conversation.md#ohne-ki-antworten).

Ist die Unterhaltung keinem Hotel zugeordnet, antwortet die KI mit den Account-Einstellungen und ohne Hotelwissen.

## Einstellungen sperren

Sind die Einstellungen fertig, lassen sie sich sperren. Gesperrt sind alle Einstellungen des KI-Concierge: die des
Accounts und die aller Hotels. Die KI antwortet weiter; gesperrt ist nur das Ändern. Verbindungen sind nicht
betroffen; jede Änderung an ihnen braucht einen eigenen [Einmalcode](settings.md#einmalcode).

1. „Einstellungen sperren“ rechts oben anklicken. Ungespeicherte Änderungen speichert LeoFlex vorher.
2. „Die Einstellungen sind gesperrt.“ bestätigt es. Rechts oben steht nun „Entsperren“.

Entsperren:

1. „Entsperren“ rechts oben anklicken.
2. Im Dialog „KI-Concierge-Einstellungen entsperren“ „Code anfordern“ anklicken. LeoFlex sendet einen sechsstelligen
   Code an die E-Mail-Adresse des angemeldeten Benutzers.
3. Den Code unter „Einmalcode“ eingeben und „Jetzt entsperren“ anklicken.

Die Einstellungen bleiben entsperrt, bis jemand wieder „Einstellungen sperren“ anklickt.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Der KI-Concierge ist in diesem Account nicht gebucht.“ | Messaging hat nicht den Tarif „AI Concierge“. | Den Tarif buchen, siehe [Module aktivieren und verwalten](../account/modules.md). |
| „Die KI-Einstellungen konnten nicht gespeichert werden.“ | Speichern fehlgeschlagen, etwa weil die Einstellungen inzwischen gesperrt sind. | Seite neu laden; gegebenenfalls entsperren. |
| „Die apaleo-Leistungen konnten nicht geladen werden. Bitte apaleo verbinden bzw. die Berechtigung prüfen.“ | apaleo hat die Leistungen nicht geliefert. | Später erneut öffnen; bleibt es, unter „Account“ › [„apaleo Berechtigungen“](../account/apaleo-permissions.md) prüfen, ob die App des Messaging-Tarifs verbunden ist. |
| „Für dieses Hotel sind in apaleo keine für den Direktverkauf (Ibe) freigegebenen Leistungen hinterlegt.“ | In apaleo ist keine Leistung für den Kanal „IBE“ freigegeben. | In apaleo die Leistung für den Kanal „IBE“ freigeben. |
| „Türcodes wurden für „…“ nicht aktiviert: Das Smart-Locks-Modul ist für dieses Haus nicht aktiv. …“ | Türcode erlaubt, aber Smart Locks fehlt im Hotel. | Smart Locks für das Hotel buchen oder den Schalter ausschalten. |
| „Der Online-Buchungslink ist nicht gültig. …“ | Der Link verletzt eine Regel; die Meldung am Feld nennt sie. | Den Link nach der Meldung korrigieren, Platzhalter nur über die Schaltflächen einfügen. |
| „Der Link zum Online-Check-in muss eine gültige Adresse sein und mit https:// beginnen.“ | Die Adresse beginnt nicht mit `https://`. | Vollständige Adresse eingeben. |
| Ein Link fehlt in der Antwort der KI | Die Domain steht nicht unter „Erlaubte Link-Domains“. | Die Domain eintragen. |

## Was diese Funktion nicht tut

- Die KI ändert keine Preise und keine Raten in apaleo.
- Die KI legt in Unterhaltungen über Portale keine Reservierung an.
- Die KI antwortet nicht nach WhatsApp-Vorlagen; nach 24 Stunden Stille des Gastes kann auch sie nicht mehr frei
  antworten, siehe [WhatsApp](whatsapp.md#antworten-nach-24-stunden).
- Die Anweisungen heben die eingebauten Sicherheitsregeln nicht auf.

## Verwandte Seiten

- [Unterhaltung](conversation.md) – Antwortvorschlag der KI, Übernahme durch das Team
- [Reservierungen](reservations.md) – was die KI in apaleo gebucht hat
- [Signaturen](signatures.md) – was „Signatur senden“ anhängt
- [Protokoll](log.md) – die Aufträge der KI
