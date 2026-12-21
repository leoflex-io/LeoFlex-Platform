---
titel: Channex beim Portal freischalten
kurzfassung: Bevor LeoFlex ein Portal verbinden kann, hinterlegt das Hotel im Extranet des Portals Channex als Channel Manager – bei Booking.com und Expedia selbst, bei HRS, HyperGuest und Feratel über den Support des Portals.
description: "Channex im Extranet von Booking.com, Expedia, HRS, HyperGuest und Feratel als Channel Manager hinterlegen – die Voraussetzung, um ein Portal zu verbinden."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-21
---

# Channex beim Portal freischalten

LeoFlex verbindet die Portale über Channex. Ein Portal nimmt die Verbindung erst an, wenn das Hotel im Extranet des
Portals Channex als Channel Manager hinterlegt hat. Ohne diese Freischaltung lehnt „Verbinden“ in LeoFlex die
Hotel-ID ab.

::: warning Wichtig: Der bisherige Channel Manager wird sofort getrennt
Channex nimmt die Anfrage des Portals automatisch an. Sobald Channex im Extranet hinterlegt ist, trennt das Portal
die Verbindung zum bisherigen Channel Manager. Ab dann laufen Preise, Verfügbarkeiten und Buchungen nur noch über
LeoFlex – und erst, wenn das Portal in LeoFlex verbunden, zugeordnet und aktiviert ist. Vorher
[Vor dem Wechsel](#vor-dem-wechsel) lesen.
:::

## Überblick

| Portal | Wer schaltet frei | Wo | Hotel-ID für LeoFlex |
| --- | --- | --- | --- |
| Booking.com | Das Hotel selbst | Extranet, „Account“ › „Connectivity provider“ | Die Unterkunfts-ID, nur Ziffern |
| Expedia | Das Hotel selbst | Partner Central, „Rooms and rates“ › „Connectivity settings“ | Die Property ID von Expedia |
| HRS | Der Support von HRS, auf Anfrage des Hotels | Nachricht im Extranet von HRS | Die Hotel-ID von HRS |
| HyperGuest | Der Support von HyperGuest, auf Anfrage des Hotels | Nachricht an HyperGuest | Die Property ID aus der Antwort von HyperGuest |
| Feratel | Der Support von Feratel, auf Anfrage des Hotels | Nachricht im Extranet von Feratel | Die Hotel-ID von Feratel |
| Airbnb | Entfällt | Anmeldung bei Airbnb direkt aus LeoFlex, siehe [Airbnb](airbnb.md) | – |

Die Menünamen der Extranets stehen hier auf Englisch, so wie die Portale sie in ihren Anleitungen nennen; in der
deutschen Ansicht heißen sie ähnlich. Die Extranets gehören den Portalen und ändern sich ohne Ankündigung.

## Voraussetzungen

- Das Hotel hat einen Vertrag mit dem Portal und einen Zugang zu dessen Extranet.
- Der Zugang darf die Verbindungen der Unterkunft verwalten. Booking.com und Expedia verlangen dafür eine
  Anmeldung mit Bestätigungscode auf das Telefon; deshalb schaltet jemand im Hotel frei, nicht LeoFlex.
- Der Channel Manager ist in LeoFlex eingerichtet, siehe [Einrichten](setup.md).

## Vor dem Wechsel

Gilt, wenn das Portal heute über einen anderen Channel Manager läuft.

1. Festlegen, welche Zimmerkategorie und Rate in apaleo zu welchem Zimmer und welcher Rate des Portals gehört. Das
   [Mapping](mapping.md) geht danach in einem Zug.
2. Zimmer und Raten, die das Hotel beim Portal nicht mehr verkauft, im Extranet löschen. LeoFlex aktiviert ein
   Portal erst, wenn jede Rate des Portals zugeordnet ist.
3. Einen ruhigen Zeitpunkt wählen und Freischaltung, Verbinden, Mapping und Aktivieren direkt hintereinander
   erledigen. Was in der Zwischenzeit beim Portal passiert, steht im Ergebnis des jeweiligen Portals.
4. Klären, was mit den Buchungen des bisherigen Channel Managers in apaleo geschieht, siehe
   [Zukünftige Reservierungen abrufen](portals.md#zukunftige-reservierungen-abrufen).

## Booking.com freischalten

1. Unter [admin.booking.com](https://admin.booking.com) anmelden und die Unterkunft wählen.
2. Die Unterkunfts-ID oben in der Navigation notieren. Sie ist die Hotel-ID in LeoFlex.
3. Oben rechts auf das Symbol „Account“ klicken und „Connectivity provider“ wählen.
4. „Search“ anklicken und „Channex“ als ganzes Wort eintragen. Teile des Namens findet die Suche nicht.
5. „Channex.io“ wählen und im Kasten mit der Zusammenfassung „Next“ anklicken.
6. Im „XML Service Agreement“ das Kästchen zum Annehmen der Bedingungen anhaken und „Yes, I accept“ anklicken.
   Weitere Felder dieses Formulars sind nicht nötig.

### Ergebnis

Channex nimmt die Anfrage automatisch an. Booking.com trennt den bisherigen Channel Manager und löscht alle Preise
und Verfügbarkeiten der Unterkunft. Sie kommen erst wieder, wenn das Portal in LeoFlex aktiviert ist und LeoFlex sie
vollständig sendet. Bis dahin ist das Hotel bei Booking.com nicht buchbar. Bestehende Buchungen bei Booking.com
bleiben erhalten.

Als Nächstes das Portal in LeoFlex verbinden, siehe [Ein Portal verbinden](portals.md#ein-portal-verbinden).

Tipp: Booking.com ändert beim Verbinden manchmal Einstellungen abgeleiteter Raten. Nach dem Aktivieren im Extranet
den Mindestaufenthalt und die übrigen Einstellungen der abgeleiteten Raten prüfen.

## Expedia freischalten

1. In [Expedia Partner Central](https://www.expediapartnercentral.com) anmelden und die Unterkunft wählen.
2. Die Property ID notieren. Sie ist die Hotel-ID in LeoFlex.
3. „Rooms and rates“ › „Connectivity settings“ öffnen. Expedia fragt dafür meist einen Bestätigungscode ab.
4. Als Anbieter „Channex“ wählen, und zwar für beide Bereiche: Preise und Verfügbarkeiten („Connectivity“) sowie
   Buchungen („Bookings“). Steht dort schon ein anderer Anbieter, ihn in beiden Bereichen durch „Channex“ ersetzen.
5. Die Auswahl bestätigen.

### Ergebnis

Channex nimmt die Anfrage automatisch an, und Expedia trennt den bisherigen Anbieter. Die zuletzt gesendeten Preise
und Verfügbarkeiten bleiben bei Expedia stehen, ändern sich aber nicht mehr, bis das Portal in LeoFlex aktiviert ist.
In dieser Zeit kann es zu Überbuchungen kommen; deshalb gleich weitermachen.

Als Nächstes das Portal in LeoFlex verbinden, siehe [Ein Portal verbinden](portals.md#ein-portal-verbinden).

## HRS, HyperGuest und Feratel freischalten

Diese Portale schalten Channex selbst frei, auf Anfrage des Hotels.

1. Dem Support des Portals schreiben: bei HRS und Feratel über die Nachrichten im Extranet, bei HyperGuest über den
   Kontakt, den HyperGuest dem Hotel genannt hat.
2. In der Nachricht um die Verbindung mit dem Channel Manager Channex bitten und nach der Hotel-ID fragen. Beispiel:
   „Bitte verbinden Sie unsere Unterkunft mit dem Channel Manager Channex (Channex.io) und nennen Sie uns die
   Hotel-ID für die Verbindung.“
3. Die Antwort abwarten. Sie bestätigt die Freischaltung und nennt die Hotel-ID.
4. Das Portal in LeoFlex verbinden, siehe [Ein Portal verbinden](portals.md#ein-portal-verbinden).

Wann das Portal den bisherigen Channel Manager trennt, entscheidet es mit der Freischaltung; den Zeitpunkt deshalb
mit dem Support abstimmen.

| Portal | Beim Mapping beachten |
| --- | --- |
| HRS | Je Zimmerkategorie nur eine Rate zuordnen. HRS führt die Verfügbarkeit je Rate; mehrere Raten für dasselbe Zimmer können zu Überbuchungen führen. Das Einzelzimmer dem Einzelzimmer von HRS zuordnen. |
| HyperGuest | Die Codes der Zimmer und Raten im Extranet von HyperGuest nach dem Mapping nicht mehr ändern. Ein geänderter Code braucht ein neues Mapping. |
| Feratel | Die Verbindung klappt erst, wenn Feratel die Unterkunft angelegt und Channex für sie freigeschaltet hat. |

## Häufige Fehler

| Meldung oder Lage | Ursache | Abhilfe |
| --- | --- | --- |
| „Mit diesem Hotel kann keine Verbindung hergestellt werden. Aktivieren Sie bitte unter admin.booking.com den Channelmanager "Channex.io".“ | Channex ist bei Booking.com für diese Unterkunft noch nicht hinterlegt. | [Booking.com freischalten](#booking-com-freischalten), dann in LeoFlex erneut verbinden. |
| „Channex rejected the … connection test: …“ | Das Portal hat Channex noch nicht freigeschaltet, oder die Hotel-ID stimmt nicht. | Die Freischaltung prüfen bzw. die Antwort des Supports abwarten; die Hotel-ID vergleichen. |
| Die Suche im Extranet von Booking.com findet Channex nicht. | Nur ein Teil des Namens eingetragen. | „Channex“ als ganzes Wort eintragen. |
| Im Extranet fehlt „Connectivity provider“ bzw. „Connectivity settings“. | Der Zugang darf die Verbindungen nicht verwalten, oder die Unterkunft wird über einen anderen Vertriebspartner geführt. | Mit dem Hauptzugang der Unterkunft anmelden oder den Ansprechpartner beim Portal fragen. |
| „Das Portal kann nicht aktiviert werden. Prüfen Sie, ob das Mapping vollständig ist.“ | Beim Portal stehen Zimmer oder Raten, die nicht zugeordnet sind. | Zuordnen oder im Extranet löschen, siehe [Mapping](mapping.md). |

## Was diese Seite nicht beschreibt

- Verträge mit den Portalen und alle übrigen Einstellungen ihrer Extranets.
- Airbnb: Die Verbindung entsteht über die Anmeldung bei Airbnb, siehe [Airbnb](airbnb.md).

## Verwandte Seiten

- [Portale verbinden](portals.md) – das freigeschaltete Portal in LeoFlex verbinden und aktivieren
- [Mapping](mapping.md) – Zimmer und Raten des Portals zuordnen
- [Zukünftige Reservierungen abrufen](portals.md#zukunftige-reservierungen-abrufen) – Buchungen vom bisherigen Channel Manager übernehmen
