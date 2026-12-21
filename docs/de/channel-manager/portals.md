---
titel: Portale verbinden
kurzfassung: Booking.com, Expedia, HRS, HyperGuest und Feratel mit dem Channel Manager verbinden, die Einstellungen eines Portals bearbeiten, es aktivieren, zukünftige Reservierungen abrufen und es wieder herausnehmen.
description: "Portale im Channel Manager verbinden: Booking.com, Expedia, HRS, HyperGuest und Feratel, Einstellungen, Preisanpassung, aktivieren, Reservierungen abrufen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-21
---

# Portale verbinden

Unter Channel Manager › Portale steht jedes Portal, mit dem das Hotel verbunden ist, als Karte. Ein Portal wird in
drei Schritten verkaufsbereit: verbinden, Zimmer und Raten zuordnen ([Mapping](mapping.md)), aktivieren. Airbnb wird
über die Anmeldung bei Airbnb verbunden und hat eine eigene Seite: [Airbnb](airbnb.md).

## Voraussetzungen

- Der Channel Manager ist für das Hotel gebucht und das Hotel im Feld „Kontext“ gewählt.
- Das Hotel hat beim Portal einen Vertrag und kennt seine Hotel-ID dort.
- Channex ist im Extranet des Portals als Channel Manager hinterlegt, siehe
  [Channex beim Portal freischalten](extranet.md). Das gilt für Booking.com, Expedia, HRS, HyperGuest und Feratel;
  Airbnb braucht das nicht.

::: warning Der bisherige Channel Manager wird sofort getrennt
Sobald Channex im Extranet hinterlegt ist, trennt das Portal den bisherigen Channel Manager. Bis das Portal hier
verbunden, zugeordnet und aktiviert ist, bekommt es keine aktuellen Preise und Verfügbarkeiten. Booking.com löscht
sie sogar, bis LeoFlex sie sendet.
:::

## Die Seite „Portale“

![Die Seite „Portale“ von Alpenblick Innsbruck mit vier Karten: Booking.com, Expedia und Airbnb mit „Aktiviert“, HRS mit „Deaktiviert“. Rahmen 1 markiert die Karte von Booking.com, Rahmen 2 ihr Statusfeld „Aktiviert“, Rahmen 3 ihre Menüschaltfläche mit den drei Punkten. Rahmen 4 markiert die Kachel mit dem Plus zum Verbinden eines weiteren Portals.](bilder/portals-overview.png)

| Nr. | Bereich | Bedeutung |
| --- | --- | --- |
| 1 | Karte | Ein verbundenes Portal mit Logo und Name der Verbindung. |
| 2 | Status | „Aktiviert“: Das Portal erhält Preise und Verfügbarkeiten und sendet Buchungen. „Deaktiviert“: Es verkauft nichts. |
| 3 | Menü | Alle Aktionen des Portals, siehe [Das Menü einer Karte](#das-menu-einer-karte). |
| 4 | Plus | Ein weiteres Portal verbinden. |

Jede Karte nennt:

| Angabe | Bedeutung |
| --- | --- |
| Portal | Das Portal, etwa Booking.com. |
| Hotel-ID | Die Nummer, unter der das Portal das Hotel führt. Bei Airbnb steht dort „Airbnb-Konto“ mit der Nummer des Airbnb-Kontos. |
| Verbindungs-ID | Die Nummer der Verbindung bei Channex. Der Support fragt bei Rückfragen danach. |
| Letzte Sync | Wann LeoFlex die Verbindung zuletzt vollständig abgeglichen hat. |
| Mappings | Wie viele Raten des Portals zugeordnet sind; bei Airbnb die zugeordneten Inserate. |
| „Globale Preisanpassung“ oder „Portal-Preisanpassung“ | Welche Preisanpassung gilt: nur die globale aus den Einstellungen oder zusätzlich eine eigene des Portals. |

Meldet ein Portal einen Fehler, steht der Text rot unten auf der Karte.

## Ein Portal verbinden

1. Auf der Seite „Portale“ die Kachel mit dem Plus anklicken. Ohne Portal steht in der Mitte „Portal erstellen“.
2. Im Dialog „Portal verbinden“ das Portal anklicken.

   ![Der Dialog „Portal verbinden“ mit den sechs Portalen Booking.com, Airbnb, Expedia, HRS, HyperGuest und Feratel, jedes mit Logo und Pfeil.](bilder/portal-select.png)

3. Im Dialog „Booking.com verbinden“ (bei den anderen Portalen mit deren Namen) den Namen prüfen und die Hotel-ID
   eintragen (Rahmen 1).
4. „Verbinden“ anklicken (Rahmen 2).

![Der Dialog „Booking.com verbinden“. Unter dem Einleitungstext der Verweis „Wie wird Channex bei Booking.com freigeschaltet?“, darunter das Feld „Name“ mit „Booking.com - Alpenblick Innsbruck“. Rahmen 1 markiert das Feld „Hotel-ID“ mit 1234567, Rahmen 2 die Schaltfläche „Verbinden“.](bilder/portal-connect-booking.png)

LeoFlex prüft mit „Verbinden“ sofort, ob das Portal die Hotel-ID annimmt. Der Verweis unter dem Einleitungstext, etwa
„Wie wird Channex bei Booking.com freigeschaltet?“, öffnet die Schritte dieses Portals unter
[Channex beim Portal freischalten](extranet.md); bei Airbnb fehlt er.

| Feld | Pflicht | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| Name | ja | Text | „Portal - Hotel“, etwa „Booking.com - Alpenblick Innsbruck“ | Der Name der Verbindung auf der Karte, in Listen und Benachrichtigungen. |
| Hotel-ID | ja | Booking.com: nur Ziffern; sonst Buchstaben, Ziffern, Bindestrich, Unterstrich | leer | Die Nummer des Hotels beim Portal, aus dem Extranet des Portals. Eine Hotel-ID lässt sich in LeoFlex nur einmal verbinden. |

Tipp: Hat das Hotel bei einem Portal zwei Verträge (zwei Hotel-IDs), für jede eine eigene Verbindung anlegen. Der
Name unterscheidet sie, etwa „Booking.com - Alpenblick Innsbruck Gruppen“.

### Ergebnis

Die Meldung „Die Portalverbindung wurde erstellt.“ erscheint. Das Portal steht als Karte mit „Deaktiviert“ auf der
Seite, und die Einstellungen des Portals öffnen sich rechts. Als Nächstes das [Mapping](mapping.md) anlegen.

### Die Portale im Vergleich

| Portal | Verbindung | Zahlung des Portals verbuchen | Virtuelle Kreditkarte | Gästenachrichten | No-Show melden |
| --- | --- | --- | --- | --- | --- |
| <img class="guide-logo" src="../../assets/logos/booking.svg" alt="Booking.com"> | Hotel-ID, nur Ziffern | ja | ja | ja | ja |
| <img class="guide-logo" src="../../assets/logos/expedia.svg" alt="Expedia"> | Hotel-ID | ja | ja | ja | nein |
| <img class="guide-logo" src="../../assets/logos/airbnb.svg" alt="Airbnb"> | Anmeldung bei Airbnb, siehe [Airbnb](airbnb.md) | ja (Auszahlung) | nein | ja | nein |
| <img class="guide-logo" src="../../assets/logos/hrs.svg" alt="HRS"> | Hotel-ID | nein | nein | nein | nein |
| <img class="guide-logo" src="../../assets/logos/hyperguest.svg" alt="HyperGuest"> | Hotel-ID | nein | nein | nein | nein |
| <img class="guide-logo" src="../../assets/logos/feratel.svg" alt="Feratel"> | Hotel-ID | nein | nein | nein | nein |

„Zahlung des Portals verbuchen“ und „Virtuelle Kreditkarte“ erklärt [Zahlungen](payments.md). Gästenachrichten gibt
es nur im Tarif Communication. „No-Show melden“ steht unter [Buchungen](bookings.md#no-show-melden).

## Die Einstellungen eines Portals

Im Menü der Karte „Bearbeiten“ anklicken. Rechts öffnen sich die Einstellungen mit den Reitern „Konfiguration“,
„Mapping“, „Zusatzleistungen“ und „Preisanpassung“; bei Airbnb zusätzlich „Einträge“.

![Die Einstellungen von „Booking.com - Alpenblick Innsbruck“, Reiter „Konfiguration“. Rahmen 1 markiert die Reiter, Rahmen 2 das gesperrte Feld „Hotel-ID“ mit 1234567, Rahmen 3 den Schalter „Zahlungen dieses Portals automatisch verbuchen“, Rahmen 4 den Schalter „Stornos & No-Shows automatisch bearbeiten“, Rahmen 5 die Schaltfläche „Speichern“.](bilder/portal-drawer-configuration.png)

| Nr. | Feld | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- | --- |
| – | Name | Text | wie beim Verbinden | Der Name der Verbindung. |
| 2 | Hotel-ID | gesperrt | – | Die Hotel-ID lässt sich nicht ändern. Für eine andere Hotel-ID das Portal trennen und neu verbinden. |
| 3 | Zahlungen dieses Portals automatisch verbuchen | an, aus | an | Nur bei Booking.com, Expedia und Airbnb. Verbucht die Zahlung, die das Portal vom Gast kassiert hat, auf der Rechnung in apaleo. Wirkt nur, wenn in den Einstellungen „Überweisungen automatisch verarbeiten“ an ist. |
| 4 | Stornos & No-Shows automatisch bearbeiten | an, aus | an | Bucht bei Storno oder No-Show die Gebühr, die das Portal meldet, und erstattet den Rest. Aus: LeoFlex erfasst das Storno nur; Gebühr und Erstattung macht das Hotel. |

„Speichern“ (Rahmen 5) übernimmt die Reiter „Konfiguration“ und „Preisanpassung“. Was die Schalter 3 und 4 im
Einzelnen tun, steht unter [Zahlungen](payments.md).

### Preisanpassung eines Portals

Die Preisanpassung eines Portals rechnet auf den Preis nach der globalen Preisanpassung (Einstellungen ›
Channel Manager › Preisanpassung). Sie gilt nur für dieses Portal.

![Der Reiter „Preisanpassung“ von „Expedia - Alpenblick Innsbruck“. Oben der Hinweis, dass die Anpassungen auf den Preis nach der globalen Preisanpassung aufgerechnet werden. Rahmen 1 markiert die Zeile „Aufschlag – Prozent – 3.00“, Rahmen 2 die Vorschau: Ausgangspreis 117.00, nach 3 % 120.51, Ergebnis 120.51.](bilder/portal-price-adjustment.png)

Die Zeilen bedienen sich wie die globale Preisanpassung, siehe [Einrichten](setup.md#preisanpassung). Der
Ausgangspreis der Vorschau ist das Ergebnis der globalen Preisanpassung für 100.00, hier 117.00. Hat ein Portal
eigene Zeilen, steht auf seiner Karte „Portal-Preisanpassung“.

Tipp: Eine eigene Preisanpassung lohnt sich für ein Portal mit höherer Provision. Die globale Anpassung bleibt für
alle anderen Portale gleich.

Die Reiter „Mapping“ und „Zusatzleistungen“ beschreibt [Mapping](mapping.md).

## Das Menü einer Karte

![Das geöffnete Menü der Karte von Booking.com mit „Bearbeiten“, „Vollsynchronisation“, „Zukünftige Reservierungen abrufen“, darunter in Rot „Mapping entfernen“, gesperrt „Portal deaktivieren“ mit dem Hinweis „Erst das Mapping entfernen“ und gesperrt „Trennen“ mit dem Hinweis „Erst das Portal deaktivieren“.](bilder/portal-card-menu.png)

| Eintrag | Wann sichtbar | Was er tut |
| --- | --- | --- |
| Aktivieren | Portal deaktiviert | Schaltet das Portal ein. Gesperrt, solange das Mapping nicht vollständig ist. |
| Bearbeiten | immer | Öffnet die Einstellungen des Portals. |
| Vollsynchronisation | Portal aktiviert | Sendet Einstellungen, Mapping und Preisanpassung des Portals neu und gleicht den Status ab. |
| Performance Dashboard | Airbnb, aktiviert | Siehe [Airbnb](airbnb.md#performance-dashboard). |
| Neu authentifizieren | Airbnb | Siehe [Airbnb](airbnb.md#neu-authentifizieren). |
| Zukünftige Reservierungen abrufen | Portal aktiviert | Holt alle zukünftigen Buchungen des Portals nach apaleo, siehe unten. |
| Mapping entfernen | Portal hat ein Mapping | Löscht alle Zuordnungen des Portals, in LeoFlex und bei Channex. |
| Portal deaktivieren | Portal aktiviert | Schaltet das Portal aus. Gesperrt, solange es ein Mapping hat („Erst das Mapping entfernen“). |
| Trennen | immer | Löscht die Verbindung. Gesperrt, solange das Portal aktiviert ist („Erst das Portal deaktivieren“). |

## Ein Portal aktivieren

1. Das Mapping vollständig anlegen und speichern, siehe [Mapping](mapping.md).
2. Im Dialog „Jetzt aktivieren?“ „Ja“ anklicken. Später geht es über den Eintrag „Aktivieren“ im Menü der Karte.

Die Meldung „Die Portalverbindung wurde aktiviert.“ erscheint, und die Karte zeigt „Aktiviert“. Ab jetzt sendet
LeoFlex Preise und Verfügbarkeiten an das Portal, und das Portal sendet Buchungen.

## Zukünftige Reservierungen abrufen

Beim Wechsel von einem anderen Channel Manager stehen die schon gebuchten Aufenthalte des Portals oft bereits in
apaleo. „Zukünftige Reservierungen abrufen“ holt alle zukünftigen Buchungen des Portals und legt jede als neue
Buchung in apaleo an.

1. In apaleo alle zukünftigen Buchungen dieses Portals stornieren, die der bisherige Channel Manager angelegt hat.
   Sonst stehen sie doppelt in apaleo.
2. Im Menü der Karte „Zukünftige Reservierungen abrufen“ anklicken.
3. Den Hinweis lesen und „Import starten“ anklicken.

![Der Dialog „Zukünftige Reservierungen abrufen“ mit der Warnung, dass alle zukünftigen Buchungen des Portals als neue Buchungen zu apaleo übertragen werden, dass vorher die Buchungen des bisherigen Channel Managers in apaleo zu stornieren sind und dass der Vorgang nicht rückgängig gemacht werden kann. Unten „Abbrechen“ und „Import starten“.](bilder/portal-future-reservations.png)

Die Meldung „Der Import der zukünftigen Reservierungen wurde gestartet.“ erscheint. Die Buchungen kommen nach und
nach unter Channel Manager › Buchungen an. Der Vorgang lässt sich nicht rückgängig machen.

Wer die Buchungen des bisherigen Channel Managers in apaleo behalten will, ruft sie nicht ab. LeoFlex verknüpft dann
jede Änderung oder jedes Storno einzeln mit der vorhandenen Buchung, siehe
[Buchungen](bookings.md#buchung-zuordnen).

## Ein Portal herausnehmen

Ein Portal wird in drei Schritten herausgenommen, in dieser Reihenfolge. Jeder Schritt fragt vorher nach.

1. **Mapping entfernen:** Im Menü „Mapping entfernen“, dann im Dialog „Mapping entfernen?“ „Mapping entfernen“
   anklicken. Ohne Mapping verkauft das Portal nichts mehr.
2. **Deaktivieren:** Im Menü „Portal deaktivieren“, dann im Dialog „Portal deaktivieren?“ „Portal deaktivieren“
   anklicken. LeoFlex sendet keine Preise und Verfügbarkeiten mehr, und es kommen keine neuen Buchungen.
3. **Trennen:** Im Menü „Trennen“. Im Dialog „Trennung bestätigen“ „Code anfordern“ anklicken, den sechsstelligen
   Einmalcode aus der E-Mail eintragen und „Löschen“ anklicken.

Nach dem Trennen ist die Verbindung bei LeoFlex und bei Channex gelöscht. Die Buchungen bleiben in apaleo und in der
Buchungsübersicht.

## Verlorene Verbindung

Löscht jemand die Verbindung außerhalb von LeoFlex, erscheint beim Öffnen der Seite der Dialog
„Portalverbindung verloren“: „Der Channel Manager hat die Portalverbindung … verloren. Möchten Sie das Portal jetzt
löschen?“

| Schaltfläche | Wirkung |
| --- | --- |
| Ja | Entfernt die Karte. Danach das Portal neu verbinden. |
| Nein | Schließt den Dialog; er erscheint beim nächsten Öffnen wieder. |
| Support erhalten | Öffnet eine Supportanfrage mit dem Namen und der Verbindungs-ID des Portals. |

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Mit diesem Hotel kann keine Verbindung hergestellt werden. Aktivieren Sie bitte unter admin.booking.com den Channelmanager "Channex.io".“ | Booking.com kennt Channex für dieses Hotel noch nicht. | Channex im Extranet von Booking.com hinterlegen, siehe [Booking.com freischalten](extranet.md#booking-com-freischalten), dann erneut verbinden. |
| „Channex rejected the … connection test: …“ | Das Portal hat die Hotel-ID abgelehnt oder das Hotel ist dort noch nicht freigeschaltet. | Hotel-ID prüfen; die Freischaltung prüfen, siehe [Channex beim Portal freischalten](extranet.md). |
| „This … hotel is already connected in LeoFlex. A hotel can belong to one connection only; remove the other connection first.“ | Diese Hotel-ID ist schon mit einer Verbindung in LeoFlex verbunden, auch in einem anderen Hotel oder Account. | Die andere Verbindung trennen oder die Hotel-ID prüfen. |
| „… trades in USD for this hotel, but the property books in EUR. …“ | Das Portal führt das Hotel in einer anderen Währung als apaleo. | Die Währung beim Portal auf die des Hotels umstellen lassen. |
| „Für Booking.com sind in der Hotel-ID aktuell nur Ziffern zulässig.“ | Die Hotel-ID enthält Buchstaben oder Zeichen. | Nur die Ziffern der Hotel-ID eintragen. |
| „Das Portal kann nicht aktiviert werden. Prüfen Sie, ob das Mapping vollständig ist.“ | Mindestens eine Rate des Portals ist nicht zugeordnet. | Das [Mapping](mapping.md) vervollständigen und speichern. |

Die englischen Meldungen kommen so aus dem System.

## Was diese Seite nicht beschreibt

- Airbnb: Anmeldung, Inserate, geteilte Verbindungen, siehe [Airbnb](airbnb.md).
- Die Verträge und Extranets der Portale selbst: sie gehören dem Portal.

## Verwandte Seiten

- [Channex beim Portal freischalten](extranet.md) – die Voraussetzung im Extranet des Portals
- [Mapping](mapping.md) – Zimmer und Raten zuordnen
- [Zahlungen](payments.md) – was die Zahlungsschalter bewirken
- [Buchungen](bookings.md) – was nach dem Aktivieren ankommt
