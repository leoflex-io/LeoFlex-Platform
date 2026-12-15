---
titel: Module aktivieren und verwalten
kurzfassung: Ein Modul im Modul-Assistenten buchen – Tarif, Hotels, Rechnungsprofil, Gutschein, Bestätigungen –, danach Tarif wechseln, pausieren, kündigen und die Spalten der Modulliste lesen.
description: "Module in LeoFlex buchen: Modul-Assistent mit Tarif, Hotels, Rechnungsprofil und Gutschein, Testphase, Abrechnung, Tarif wechseln, pausieren und kündigen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-14
---

# Module aktivieren und verwalten

Ein Modul wird im **Modul-Assistenten** gebucht: Modul wählen, Tarif, Hotels, Rechnungsprofil, auf Wunsch ein
Gutscheincode, drei Bestätigungen, „Modul aktivieren“. Danach steht das Modul in der Seite „Module“; dort wird der
Tarif gewechselt, das Modul pausiert oder gekündigt.

## Voraussetzungen

- Account-Administrator in apaleo. Andere Benutzer sehen weder die Seite „Module“ noch den Modul-Assistenten.
- Ein [Rechnungsprofil](billing-profiles.md). Das Onboarding legt das erste an.
- Das Hotel ist in LeoFlex bekannt, siehe [Hotels](hotels.md).
- Die Gästemeldung lässt sich nur für Hotels in Österreich, Deutschland oder der Schweiz aktivieren.

## Wo der Modul-Assistent beginnt

| Ausgangspunkt | Schaltfläche | Wann |
| --- | --- | --- |
| Account › „Dashboard“ | „Neues Modul aktivieren“ | Solange der Account noch kein Modul hat. Die Seite „Module“ erscheint in der Navigation erst mit dem ersten Modul. |
| Account › „Module“ | „Neues Modul“ | Für weitere Module und weitere Hotels. |
| Hotel › „Module“ | „Neues Modul“ | Für ein Modul nur in diesem Hotel, siehe [Im Hotel aktivieren](#im-hotel-aktivieren). |

## Ein Modul aktivieren

Das Beispiel bucht den Channel Manager für beide Hotels des Accounts.

### 1. Modul wählen

1. „Neues Modul aktivieren“ bzw. „Neues Modul“ anklicken. Der Modul-Assistent zeigt den Katalog „Entdecken Sie
   unsere Module“.
2. Bei Bedarf „Details“ anklicken (Rahmen 1): Oben steht die Beschreibung der Modulgruppe. Darunter stehen je
   Variante die in der Modulverwaltung gepflegte Beschreibung und der aktuelle Tarifpreis. Eine Mindestgebühr steht
   separat beim Preis, falls sie für diesen Tarif gilt. Fehlt die Beschreibung einer Variante, bleibt ihr Preis sichtbar.
3. Beim gewünschten Modul „Auswählen“ anklicken (Rahmen 2).

![Der Modul-Assistent mit dem Katalog: Karten für Automatische Zimmerzuweisung, Channel Manager, Gästemeldung, Messaging und Smart Locks, jede mit „Details“ und „Auswählen“. Rahmen 1 markiert „Details“, Rahmen 2 „Auswählen“ beim Channel Manager.](bilder/modules-catalog.png)

Jede Karte nennt den Namen und den niedrigsten Einzelpreis des Moduls mit seiner Einheit, etwa „ab € 2,50 netto / Zimmer“.
Wie der Preis gerechnet wird, zeigen „Details“ und der nächste Schritt. Eine Karte mit „Aktiv“ läuft im
Account bereits. „Nicht verfügbar“ über einer Karte nennt den Grund, z. B. „Das Modul „Gästemeldung“ ist derzeit nur
für Hotels in Österreich, Deutschland oder der Schweiz verfügbar.“

![Der Dialog „Channel Manager“ mit der Beschreibung des Moduls und den Tarifen Basic und Communication, jeweils mit Beschreibung, Preis je Zimmer und Mindestgebühr, darunter „Auswählen“.](bilder/modules-details.png)

### 2. Tarif und Hotels

![Der Modul-Assistent für den Channel Manager. Rahmen 1 markiert den Abschnitt „Paket“ mit den Tarifen Basic (gewählt) und Communication, Rahmen 2 den Abschnitt „Hotels“ mit „Alpenblick Innsbruck“ und „Alpenblick Salzburg“ im Feld „Properties auswählen“, Rahmen 3 die „Preisübersicht“ mit beiden Hotels, Netto-Zwischensumme, 20 % USt. und Brutto-Gesamtpreis.](bilder/checkout-plan-hotels.png)

1. Unter „Paket“ (Rahmen 1) den Tarif anklicken. Die Karte nennt den Preis netto je Einheit und die Mindestgebühr;
   das Symbol „i“ öffnet die Details.
2. Unter „Hotels“ (Rahmen 2) im Feld „Properties auswählen“ die Hotels ankreuzen, für die das Modul gelten soll.
3. Die „Preisübersicht“ (Rahmen 3) rechnet mit: je Hotel eine Zeile, darunter die Summen.

Was unter „Hotels“ steht, hängt vom Modul ab:

| Modul | Anzeige unter „Hotels“ |
| --- | --- |
| Channel Manager, Zimmerzuweisung, Gästemeldung, Smart Locks | Das Feld „Properties auswählen“: ein oder mehrere Hotels. |
| Messaging Basic | „Gilt für den ganzen Account – ein Preis für alle Hotels.“ |
| Messaging AI Concierge | „Gilt für alle … Hotels des Accounts – berechnet nach den Zimmern aller Hotels.“ |
| jedes Modul, im Hotel gebucht | „Für“ und der Name des Hotels. |

### 3. Rechnungsprofil und Gutschein

![Der Modul-Assistent, weiter unten. Rahmen 1 markiert das Feld „Rechnungsprofil“ mit „Alpenblick Hotels GmbH - buchhaltung@example.com“, Rahmen 2 das Feld „Gutscheincode“, Rahmen 3 den Abschnitt „Bestätigen“ mit drei angekreuzten Kästchen und „Vertrag öffnen“, Rahmen 4 „Testphase endet am 27.12.2026“ und „Erste Abrechnung am 05.01.2027“, Rahmen 5 die Schaltfläche „Modul aktivieren“.](bilder/checkout-billing-confirm.png)

1. Unter „Rechnung und Gutschein“ im Feld „Rechnungsprofil“ (Rahmen 1) das Profil wählen, über das das Modul
   abgerechnet wird. Vorgewählt ist das Standardprofil.
2. Wer einen Gutscheincode hat, trägt ihn in „Gutscheincode“ ein (Rahmen 2). Siehe [Gutscheine](coupons.md).

Liegt die Rechnungsadresse außerhalb Österreichs und fehlt im Rechnungsprofil die UID, erscheint der Hinweis „Keine
UID hinterlegt. Mit UID entfällt für Unternehmen in der EU die Umsatzsteuer (Umkehr der Steuerschuld).“ Die UID wird
im [Rechnungsprofil](billing-profiles.md) nachgetragen.

### 4. Bestätigen und aktivieren

1. Unter „Bestätigen“ (Rahmen 3) alle drei Kästchen ankreuzen:
   - „Ich bestätige die angezeigten Preise, die ausgewählten Hotels und die 30-tägige Testphase.“
   - „Ich stimme der monatlichen Abrechnung und der Abbuchung jeweils am 5. des Monats zu.“
   - „Ich bestätige den LeoFlex-Plattformvertrag (Fassung …) einschließlich Auftragsverarbeitungsvertrag und
     Anlagen.“ „Vertrag öffnen“ zeigt den Vertragstext.
2. Die Termine unter der Preisübersicht prüfen (Rahmen 4).
3. „Modul aktivieren“ anklicken (Rahmen 5).

„Modul aktivieren“ lässt sich erst anklicken, wenn ein Tarif, mindestens ein Hotel (bei Hotelmodulen) und ein
Rechnungsprofil gewählt sind, ein begonnener Gutscheincode vollständig ist, die Preisübersicht berechnet ist und alle
drei Kästchen angekreuzt sind. Was noch fehlt, nennt ein Hinweis über den Terminen, zum Beispiel „Bitte bestätigen Sie
die angezeigten Preise und die Zielauswahl.“

Jeder Tarif, der auf apaleo zugreift, hat eine eigene apaleo-App. Sie muss verbunden sein und jedes Hotel erreichen,
für das das Modul gebucht wird. Ist sie noch nicht verbunden oder fehlt ihr ein Hotel, steht in der Preisübersicht
„apaleo-Freigabe erforderlich“, bei einem fehlenden Hotel mit dessen Namen (Rahmen 1), und die Schaltfläche heißt
„Nächster Schritt“ (Rahmen 2). Sie öffnet apaleo: die App bestätigen und dabei das genannte Hotel oder alle Hotels
auswählen. Ist die App verbunden und erreicht sie alle gewählten Hotels, entfällt der Schritt.

![Der Modul-Assistent für den Channel Manager mit Alpenblick Innsbruck und Alpenblick Salzburg. Rahmen 1 markiert in der Preisübersicht den Hinweis „apaleo-Freigabe erforderlich“: Die apaleo-App dieses Tarifs hat noch keine Freigabe für Alpenblick Salzburg. Rahmen 2 markiert die Schaltfläche „Nächster Schritt“.](bilder/checkout-apaleo-hotel.png)

Zurück im Dashboard prüft LeoFlex noch einmal, ob die App jedes gebuchte Hotel erreicht, bei einem neuen Modul
ebenso wie bei einem weiteren Hotel, und schließt die Aktivierung dann selbst ab. Wurde das Hotel in apaleo nicht
ausgewählt oder ist es dort nicht aktiv, wird nichts aktiviert, auch nicht für die übrigen Hotels. Der Assistent
öffnet sich wieder mit „Aktivierung konnte nicht abgeschlossen werden“, den gewählten Angaben und dem Hinweis, welches
Hotel fehlt. „Nächster Schritt“ öffnet apaleo erneut, bis das Hotel ausgewählt ist. Scheitert die Aktivierung aus
einem anderen Grund, nennt der Assistent diesen Grund.

### Ergebnis

![Der Dialog „Modul wurde aktiviert“: Das Modul Channel Manager wurde für mehrere Hotels aktiviert, darunter das Feld „Hotel auswählen“ mit „ALPB-INN – Alpenblick Innsbruck“ und die Schaltflächen „Schließen“ und „Zu den Einstellungen“.](bilder/modules-activated.png)

Nach der Aktivierung aus dem Dashboard oder einem Hotel öffnet sich „Modul wurde aktiviert“. „Zu den Einstellungen“
öffnet die Einstellungen des Moduls; bei mehreren Hotels zuerst das Hotel in „Hotel auswählen“ wählen. Aus der Seite
„Module“ des Accounts heraus meldet LeoFlex unten „Die Moduländerung wurde übernommen und steht jetzt für das
Dashboard bereit.“

Das Modul steht danach in der Seite „Module“, und die Navigation zeigt seine Seiten. Die Einrichtung jedes Moduls
beschreibt sein eigenes Kapitel.

## Testphase und Abrechnung

| Punkt | Regel |
| --- | --- |
| Testphase | Die Preisübersicht nennt ihr Ende unter „Testphase endet am“. In der Testphase entstehen keine Kosten. LeoFlex gewährt sie einmal je Account und Modul; ein erneut gebuchtes Modul hat keine neue Testphase. |
| Erste Abrechnung | „Erste Abrechnung am“: der erste 5. eines Monats nach dem Ende der Testphase. |
| Abbuchung | Monatlich, jeweils am 5. |
| Preise | Netto. Die Preisübersicht zeigt die Umsatzsteuer des Rechnungsprofils: „20% USt. (AT)“, „0% USt. (Reverse Charge)“ oder „0% USt. (Drittland)“. |
| Smart Locks | Der Preis richtet sich nach der Zahl der verbundenen Schlösser und wird laufend nachgezählt; es gilt mindestens die Mindestgebühr. Der Assistent sagt das im gelben Hinweis unter der Preisübersicht. |
| Messaging AI Concierge | Der Preis richtet sich nach den Zimmern aller Hotels des Accounts laut apaleo und wird laufend nachgezählt; es gilt mindestens die Mindestgebühr je Account. Liegen die Zimmer darunter, zeigt die Preisübersicht „… Zimmer · Mindestgebühr …“. |

Die aktuellen Preise nennt der Modul-Assistent. Die Bilder dieser Seite zeigen Beispiele.

## Die Seite „Module“

1. Im Kontext „Account“ in der Navigation „Module“ anklicken.

![Die Seite „Module“ mit sechs Modulen: Messaging für den Account, Automatische Zimmerzuweisung, Channel Manager, Gästemeldung und Smart Locks für Alpenblick Innsbruck, Channel Manager für Alpenblick Salzburg. Rahmen 1 markiert „Neues Modul“, Rahmen 2 Suche und „Filter“, Rahmen 3 den Pfeil links in der ersten Zeile, Rahmen 4 „In Verrechnung“, Rahmen 5 den Schalter in der Spalte „Status“.](bilder/modules-overview.png)

| Nr. | Element | Wofür |
| --- | --- | --- |
| 1 | Neues Modul | Öffnet den Modul-Assistenten. |
| 2 | Module suchen, Filter | Sucht nach Modul- und Hotelname oder -code; „Filter“ zeigt nur aktive oder inaktive Module oder ein Hotel. |
| 3 | Pfeil | Klappt die Spalten auf, die bei schmalem Fenster ausgeblendet sind. |
| 4 | Abrechnung | Ob das Modul in der Testphase ist oder abgerechnet wird. |
| 5 | Status | Schaltet das Modul vorübergehend ab und wieder an, siehe [Pausieren](#pausieren). |

![Die aufgeklappte Zeile der Automatischen Zimmerzuweisung: Berechnungsart Zimmer, Menge 42, Aktiv seit 01.10.2026.](bilder/modules-row-detail.png)

### Die Spalten

| Spalte | Bedeutung |
| --- | --- |
| Name | Das Modul, darunter seine Kennung mit Tarif, z. B. `channel-manager.communication`. „Wird gekündigt …“ steht hier, solange eine Kündigung läuft. |
| Hotel | Das Hotel mit Code. „Account“ steht bei Modulen, die für den ganzen Account gelten (Messaging). |
| Berechnungsart | Wonach der Preis gerechnet wird: „Zimmer“ (die Zimmer des Hotels laut apaleo, beim AI Concierge die Zimmer aller Hotels des Accounts; laufend gezählt), „Properties“ (aktive Hotels des Accounts), „Smart Locks“ (verbundene Schlösser), „Einheiten“ oder „Fixpreis“. |
| Menge | Die zuletzt gezählte Menge der Berechnungsart, z. B. 42 Zimmer. „–“, solange nichts gezählt ist. |
| Monatsbetrag | Menge mal Einzelpreis, mindestens die Mindestgebühr; bei „Fixpreis“ der feste Preis. Netto, ohne Gutschein. |
| Aktiv seit | Der Tag der Aktivierung. |
| Abrechnung | „Gratiszeitraum“ während der Testphase (der Hinweis beim Darüberfahren nennt ihr Ende), sonst „In Verrechnung“. Ein grünes Etikett wie „−10 %“ zeigt einen Gutschein, siehe [Gutscheine](coupons.md). |
| Rechnungsprofil | Über welches Profil das Modul abgerechnet wird. Die Spalte erscheint erst ab zwei Rechnungsprofilen. |
| Status | Der Schalter: an = aktiv, aus = pausiert. |

Ist das Fenster schmal, stehen „Berechnungsart“, „Menge“, „Aktiv seit“ und „Rechnungsprofil“ in der aufgeklappten
Zeile (Pfeil links).

### Das Menü einer Zeile

Die drei Punkte rechts in einer Zeile öffnen das Menü des Moduls.

![Das geöffnete Menü in der Zeile Channel Manager für Alpenblick Innsbruck mit „Einstellungen“, „Abrechnungsdetails“, „Tarif wechseln“ und „Modul kündigen“.](bilder/modules-row-menu.png)

| Eintrag | Wofür | Wann vorhanden |
| --- | --- | --- |
| Einstellungen | Öffnet die Einstellungen des Moduls. | Aktives Modul mit Einstellungen. |
| Abrechnungsdetails | Zeigt, wie das Modul Monat für Monat abgerechnet wird. | Immer. |
| Tarif wechseln | Öffnet den Modul-Assistenten zum Tarifwechsel. | Aktives Modul mit mehr als einem Tarif. |
| Rechnungsprofil ändern | Rechnet das Modul ab der nächsten Rechnung über ein anderes Profil ab. | Ab zwei Rechnungsprofilen. |
| Modul kündigen | Kündigt das Modul endgültig. | Immer. |

## Tarif wechseln

1. In der Zeile des Moduls die drei Punkte anklicken, dann „Tarif wechseln“.
2. Unter „Paket“ den neuen Tarif anklicken (Rahmen 1). Der laufende Tarif ist grau und lässt sich nicht wählen.
3. Unter „Hotels“ (Rahmen 2) steht das Hotel des Moduls.
4. Unter „Bestätigen“ alle drei Kästchen ankreuzen: den Tarifwechsel, die taggenaue Abrechnung und den Vertrag.
5. „Tarifwechsel ausführen“ anklicken (Rahmen 4).

![Der Modul-Assistent beim Tarifwechsel des Channel Managers für Alpenblick Innsbruck. Rahmen 1 markiert „Paket“ mit Basic gewählt und Communication grau, Rahmen 2 „Für Alpenblick Innsbruck“, Rahmen 3 „Wirksam ab 27.11.2026“, Rahmen 4 „Tarifwechsel ausführen“.](bilder/modules-plan-change.png)

| Punkt | Regel |
| --- | --- |
| Wirksam ab | Sofort (Rahmen 3). |
| Abrechnung | Taggenau anteilig bis zur nächsten Monatsabrechnung. |
| Testphase | Ein Tarifwechsel beginnt keine neue Testphase. Läuft die Testphase noch, behält das Modul ihr Ende. |
| Gutschein | Beim Tarifwechsel gibt es kein Feld „Gutscheincode“. |
| Hotels | Ein Tarifwechsel gilt für ein Hotel. Für mehrere Hotels je Hotel einzeln wechseln. |

Der Tarifwechsel lässt sich auch im Katalog starten: Im Kontext eines Hotels zeigt die Karte eines laufenden Moduls
„Tarifwechsel“.

## Pausieren

Pausieren schaltet ein Modul vorübergehend ab, ohne es zu kündigen.

1. In der Zeile des Moduls den Schalter in der Spalte „Status“ anklicken.
2. Im Dialog „Modul temporär deaktivieren“ auf „Temporär deaktivieren“ klicken.

![Der Dialog „Modul temporär deaktivieren“: Das Modul Automatische Zimmerzuweisung · Plus bleibt installiert, behält Einstellungen und Webhooks, verarbeitet aber vorübergehend keine eingehenden Ereignisse mehr. Darunter „Abbrechen“ und „Temporär deaktivieren“.](bilder/modules-suspend.png)

Das pausierte Modul behält Einstellungen und Webhooks, verarbeitet aber keine eingehenden Ereignisse aus apaleo,
solange es pausiert ist. Den Schalter wieder anklicken, um das Modul fortzusetzen; LeoFlex meldet „Das Modul wurde
wieder aktiviert.“

Ein pausiertes Modul wird weiter abgerechnet. Wer nicht mehr zahlen will, kündigt das Modul.

## Kündigen

Die Kündigung entfernt das Modul endgültig. Sie wird mit einem Code aus einer E-Mail bestätigt.

1. In der Zeile des Moduls die drei Punkte anklicken, dann „Modul kündigen“.
2. Der Dialog „Modul endgültig kündigen“ nennt, was die Kündigung bewirkt. „Endgültig kündigen“ anklicken.
3. Der Dialog „Kündigung bestätigen“ fragt noch einmal. „Code anfordern“ anklicken. LeoFlex sendet einen
   sechsstelligen Code an die E-Mail-Adresse des angemeldeten Benutzers.
4. Den Code eingeben und „Endgültig kündigen“ anklicken.

![Der Dialog „Modul endgültig kündigen“ für Channel Manager · Basic mit dem Warnhinweis, dass alle verbundenen Portale getrennt und die Synchronisierung mit apaleo beendet werden, darunter „Abbrechen“ und „Endgültig kündigen“.](bilder/modules-cancel.png)

![Der Dialog „Kündigung bestätigen“: Ein sechsstelliger Code wurde an l***.m***@example.com gesendet; sechs Felder für den Code, „Noch 14:28 gültig.“, „Keinen Code erhalten?“ mit der Wartezeit für einen neuen Code, darunter „Abbrechen“ und „Endgültig kündigen“.](bilder/modules-cancel-code.png)

Wie lange der Code gilt, steht unter den Feldern. Unter „Keinen Code erhalten?“ erscheint nach einer Wartezeit
„Neuen Code anfordern“.

### Was eine Kündigung bewirkt

| Modul | Folge |
| --- | --- |
| Channel Manager | Alle verbundenen Portale (z. B. Booking.com, Airbnb) werden getrennt, die Synchronisierung mit apaleo endet. |
| Smart Locks | Alle Schlossverbindungen werden getrennt, die von LeoFlex verwalteten Zugangscodes von den Schlössern entfernt. |
| Messaging | Alle Verbindungen werden getrennt; Konversationen, Nachrichten, Medien und KI-Daten werden gelöscht. Innerhalb von 30 Tagen kann der LeoFlex-Support die Kündigung samt Daten auf Anfrage rückgängig machen; danach sind die Daten samt Anhängen endgültig gelöscht. |

### Ergebnis

LeoFlex meldet „Die Kündigung wurde bestätigt und wird jetzt im Hintergrund abgeschlossen.“ Bis dahin steht das Modul
blass mit „Wird gekündigt …“ in der Liste; Schalter und Menü sind gesperrt. Ist die Kündigung abgeschlossen,
verschwindet die Zeile. Bereits im Voraus berechnete Tage gutschreibt LeoFlex anteilig; die Regeln stehen im
[Vertrag](contract.md), § 3.

## Abrechnungsdetails

„Abrechnungsdetails“ im Menü einer Zeile zeigt, wie das Modul abgerechnet wird.

![Der Dialog „Abrechnungsdetails · Channel Manager“: Hotel Alpenblick Innsbruck (ALPB-INN), Preis € 147,00 · Zimmer, Rechnungsprofil Alpenblick Hotels GmbH, Aktiv seit 01.10.2026, Gratiszeitraum keiner, Erste Rechnung Oktober 2026; „Für dieses Modul ist kein Gutschein hinterlegt.“; unter „Monat für Monat“ Dezember 2026 als „Nächste Rechnung“, November und Oktober 2026 mit Rechnungsnummer.](bilder/modules-billing-details.png)

| Angabe | Bedeutung |
| --- | --- |
| Hotel | Das Hotel des Moduls; „Ganzes Konto“ bei Account-Modulen. |
| Preis | Der Monatsbetrag und die Berechnungsart. |
| Rechnungsprofil | Das Profil, über das abgerechnet wird. |
| Aktiv seit | Der Tag der Aktivierung. |
| Gratiszeitraum | Von–bis der Testphase, oder „keiner“. |
| Erste Rechnung | Der erste Monat, der in Rechnung gestellt wird. |
| Gutschein | Der Gutschein des Moduls mit Laufzeit, oder „Für dieses Modul ist kein Gutschein hinterlegt.“ |
| Monat für Monat | Die nächste Rechnung als Vorschau („Nächste Rechnung“), darunter die Rechnungen der letzten zwölf Monate mit ihren Zeilen. |

Die Vorschau rechnet mit den heutigen Daten. Gezählte Mengen, Kündigungen und Tarifwechsel bis zur Rechnung ändern
den Betrag.

## Rechnungsprofil eines Moduls ändern

Der Eintrag „Rechnungsprofil ändern“ erscheint ab zwei Rechnungsprofilen.

1. In der Zeile des Moduls die drei Punkte anklicken, dann „Rechnungsprofil ändern“.
2. Im Feld „Rechnungsprofil“ das neue Profil wählen und „Übernehmen“ anklicken.

Die Änderung gilt ab der nächsten Rechnung; bereits erstellte Rechnungen bleiben unverändert, ein vereinbarter
Gutschein bleibt erhalten.

## Im Hotel aktivieren

Jedes Hotel hat seine eigene Seite „Module“ mit den Modulen dieses Hauses.

1. Im Feld „Kontext“ das Hotel wählen (Rahmen 1).
2. In der Navigation „Module“ anklicken.
3. „Neues Modul“ anklicken (Rahmen 2). Der Katalog zeigt nur Module, die je Hotel gebucht werden; Messaging gilt
   für den ganzen Account und wird im Kontext „Account“ gebucht.
4. Beim Modul „Auswählen“ anklicken und die Schritte wie oben durchgehen. Unter „Hotels“ steht „Für“ und der Name des
   Hotels (Rahmen 1 im zweiten Bild), die Preisübersicht hat eine Zeile (Rahmen 2).

![Die Seite „Module“ im Kontext „Alpenblick Salzburg“ mit dem Channel Manager Basic. Rahmen 1 markiert das Feld „Kontext“, Rahmen 2 „Neues Modul“.](bilder/hotel-modules.png)

![Der Modul-Assistent für die Automatische Zimmerzuweisung im Hotel Alpenblick Salzburg. Rahmen 1 markiert „Für Alpenblick Salzburg“ unter „Hotels“, Rahmen 2 die Zeile des Hotels in der Preisübersicht.](bilder/hotel-checkout.png)

Die Liste im Hotel hat dieselben Spalten und dasselbe Menü wie im Account, ohne die Spalte „Hotel“. Ist das Hotel in
apaleo archiviert, bietet die Seite keine Schaltflächen an.

## Häufige Fehler

| Meldung oder Zustand | Ursache | Abhilfe |
| --- | --- | --- |
| „Modul aktivieren“ bleibt grau | Eine Angabe fehlt: Hotel, Rechnungsprofil, ein Kästchen unter „Bestätigen“, oder der Gutscheincode ist unvollständig. Unter der Preisübersicht steht, was fehlt. | Die genannte Angabe ergänzen. |
| „Modul aktivieren“ bleibt grau, obwohl alles ausgefüllt ist | LeoFlex konnte das Angebot nicht berechnen; unter der Preisübersicht steht der Grund. | Den genannten Grund beheben. Bleibt es so, [Supportanfrage senden](../help/support-request.md). |
| „Nicht verfügbar“ auf der Karte der Gästemeldung | Kein Hotel des Accounts liegt in Österreich, Deutschland oder der Schweiz. | Die Anschrift des Hotels in apaleo prüfen. |
| „Aktivierung konnte nicht abgeschlossen werden“ | Nach der Freigabe in apaleo scheiterte die Aktivierung. | Die Angaben im Assistenten prüfen und erneut „Modul aktivieren“ anklicken. |
| „apaleo-Freigabe erforderlich“ im Assistenten | Die apaleo-App des Tarifs erreicht ein gebuchtes Hotel nicht: In apaleo wurde es nicht ausgewählt, oder es ist dort nicht aktiv. | „Nächster Schritt“ anklicken und in apaleo das genannte Hotel oder alle Hotels auswählen. Ein Hotel, das in apaleo nicht aktiv ist, zuerst dort aktivieren. |
| „Die apaleo-Freigabe deckt diese Buchung noch nicht ab, daher wurde nichts aktiviert. …“ | Nach der Rückkehr aus apaleo war die App des Tarifs nicht verbunden, oder ihr fehlte die Freigabe für ein gebuchtes Hotel. | „Nächster Schritt“ anklicken und in apaleo freigeben, dabei das im Hinweis genannte Hotel auswählen, oder [apaleo-Berechtigungen](apaleo-permissions.md). |
| „Das Modul konnte nicht temporär deaktiviert werden.“ / „… nicht reaktiviert werden.“ | Die Änderung wurde nicht gespeichert. | Seite neu laden und erneut versuchen; bleibt der Fehler, [Supportanfrage senden](../help/support-request.md). |
| „Der Code ist abgelaufen. Fordern Sie einen neuen Code an.“ | Die Gültigkeit des Codes ist abgelaufen. | „Neuen Code anfordern“ anklicken. |
| Die Seite „Module“ fehlt in der Navigation | Der Benutzer ist kein Account-Administrator, oder der Account hat noch kein Modul. | Das erste Modul über „Neues Modul aktivieren“ im Dashboard buchen. |

## Was diese Funktion nicht tut

- Das Modul einrichten: Portale, Schlösser, Postfächer usw. werden in den Einstellungen des Moduls verbunden, siehe
  das Kapitel des Moduls.
- Ein pausiertes Modul von der Abrechnung ausnehmen: Pausieren ist keine Kündigung.
- Eine Kündigung rückgängig machen: Das geht nicht im Dashboard; bei Messaging innerhalb von 30 Tagen über den
  [Support](../help/support-request.md).

## Verwandte Seiten

- [Gutscheine](coupons.md) – Rabatt beim Aktivieren oder für den ganzen Account
- [Rechnungsprofile](billing-profiles.md) – wohin die Rechnung geht und wie bezahlt wird
- [Rechnungen](invoices.md) – die monatlichen Rechnungen der Module
- [Vertrag](contract.md) – der Vertrag, den jede Aktivierung bestätigt
