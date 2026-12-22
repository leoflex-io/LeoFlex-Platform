---
titel: Channex beim Portal freischalten
kurzfassung: Bevor LeoFlex ein Portal verbinden kann, hinterlegt das Hotel beim Portal Channex als Channel Manager. Überblick über alle Portale mit eigener Seite je Portal und die Vorbereitung eines Wechsels.
description: "Channex bei Booking.com, Expedia, HRS, HyperGuest und Feratel als Channel Manager hinterlegen – Überblick je Portal und Vorbereitung eines Wechsels."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-22
---

# Channex beim Portal freischalten

LeoFlex verbindet die Portale über Channex. Ein Portal nimmt die Verbindung erst an, wenn das Hotel dort Channex als
Channel Manager hinterlegt hat. Ohne diese Freischaltung lehnt „Verbinden“ in LeoFlex die Hotel-ID ab. Wie es geht,
steht für jedes Portal auf seiner eigenen Seite.

::: warning Wichtig: Der bisherige Channel Manager wird sofort getrennt
Channex nimmt die Anfrage des Portals automatisch an. Sobald Channex beim Portal hinterlegt ist, trennt das Portal die
Verbindung zum bisherigen Channel Manager. Ab dann laufen Preise, Verfügbarkeiten und Buchungen nur noch über
LeoFlex – und erst, wenn das Portal in LeoFlex verbunden, zugeordnet und aktiviert ist.
:::

## Die Portale

| Portal | Wo das Hotel freischaltet | Hotel-ID für LeoFlex | Anleitung |
| --- | --- | --- | --- |
| Booking.com | Extranet, „Account“ › „Connectivity provider“ | Unterkunfts-ID | [Booking.com verbinden](booking-com.md) |
| Expedia | Partner Central, „Rooms and rates“ › „Connectivity settings“ | Property ID | [Expedia verbinden](expedia.md) |
| HRS | Hotel Service Portal, „Hotel Self-Administration“ › „Channel Manager“ | HRS-Hotelnummer | [HRS verbinden](hrs.md) |
| HyperGuest | Extranet von HyperGuest, Channex als ARI-Quelle | Property ID | [HyperGuest verbinden](hyperguest.md) |
| Feratel | feratel WebClient, „Erweiterte Einstellungen“ › „Schnittstellen-Wartung“ | Hotel-ID von feratel | [Feratel verbinden](feratel.md) |
| Airbnb | Entfällt – Anmeldung bei Airbnb direkt aus LeoFlex | – | [Airbnb](airbnb.md) |

Die Extranets gehören den Portalen und ändern sich ohne Ankündigung; die Menünamen stehen so, wie die Portale sie
nennen.

## Vor dem Wechsel

Gilt, wenn das Portal heute über einen anderen Channel Manager läuft.

1. Festlegen, welche Zimmerkategorie und Rate in apaleo zu welchem Zimmer und welcher Rate des Portals gehört. Das
   [Mapping](mapping.md) geht danach in einem Zug.
2. Zimmer und Raten, die das Hotel beim Portal nicht mehr verkauft, beim Portal löschen. LeoFlex aktiviert ein Portal
   erst, wenn jede Rate des Portals zugeordnet ist.
3. Einen ruhigen Zeitpunkt wählen und Freischaltung, Verbinden, Mapping und Aktivieren direkt hintereinander
   erledigen. Was in der Zwischenzeit beim Portal passiert, steht auf der Seite des Portals.
4. Klären, was mit den Buchungen des bisherigen Channel Managers in apaleo geschieht, siehe
   [Zukünftige Reservierungen abrufen](portals.md#zukunftige-reservierungen-abrufen).

## Was diese Seite nicht beschreibt

- Die Schritte je Portal: Sie stehen auf den Seiten der Portale.
- Verträge mit den Portalen und alle übrigen Einstellungen ihrer Extranets.

## Verwandte Seiten

- [Portale verbinden](portals.md) – das freigeschaltete Portal in LeoFlex verbinden und aktivieren
- [Mapping](mapping.md) – Zimmer und Raten des Portals zuordnen
- [Zukünftige Reservierungen abrufen](portals.md#zukunftige-reservierungen-abrufen) – Buchungen vom bisherigen Channel Manager übernehmen
