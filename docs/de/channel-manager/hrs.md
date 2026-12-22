---
titel: HRS verbinden
kurzfassung: Channex im Hotel Service Portal von HRS unter Hotel Self-Administration › Channel Manager autorisieren, die HRS-Hotelnummer als Hotel-ID eintragen und beim Mapping die Besonderheiten von HRS beachten.
description: "HRS mit LeoFlex verbinden: Channex im Hotel Service Portal unter HSA › Channel Manager autorisieren, HRS-Hotelnummer als Hotel-ID, Mapping, Fehler."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-22
---

# HRS verbinden

HRS nimmt die Verbindung erst an, wenn das Hotel im Hotel Service Portal von HRS Channex als Channel Manager
autorisiert hat. Das macht das Hotel selbst, ohne den Support von HRS; danach wird das Portal in LeoFlex verbunden,
zugeordnet und aktiviert.

::: warning Der bisherige Channel Manager wird sofort getrennt
Sobald Channex in der Hotel Self-Administration gewählt ist, ist der Wechsel abgeschlossen: HRS nimmt ab dann nur noch
Daten von Channex an. Bis das Portal in LeoFlex aktiviert ist, bekommt HRS keine aktuellen Preise und Verfügbarkeiten.
Vorher [Vor dem Wechsel](extranet.md#vor-dem-wechsel) lesen.
:::

## Voraussetzungen

- Ein Vertrag mit HRS und ein Zugang zum [Hotel Service Portal](https://hotelservice.hrs.com/portal/).
- Der Channel Manager ist in LeoFlex eingerichtet, siehe [Einrichten](setup.md).

## Channex bei HRS freischalten

1. Im Hotel Service Portal anmelden.
2. Die HRS-Hotelnummer oben rechts notieren. Sie ist die Hotel-ID in LeoFlex.
3. „Hotel Self-Administration“ (HSA) öffnen; sie steht unter „Prices & Availability“.
4. Oben das Menü „Channel Manager“ öffnen.
5. In der Liste bei „Channex“ auf den Stift klicken, Channex als Channel Manager autorisieren und die
   Teilnahmebedingungen akzeptieren.

Die Menünamen stehen hier so, wie HRS sie auf Englisch zeigt; in der deutschen Ansicht heißen sie ähnlich.

## Ergebnis

Channex ist der Channel Manager der Unterkunft bei HRS; der bisherige ist abgelöst. Eine Wechselmail an HRS ist nicht
nötig. Entfernt wird ein Channel Manager später im selben Menü über den Papierkorb und „Revoke“.

## In LeoFlex verbinden

Gleich danach das Portal unter Channel Manager › Portale verbinden, siehe
[Ein Portal verbinden](portals.md#ein-portal-verbinden). Als Hotel-ID die HRS-Hotelnummer aus Schritt 2 eintragen.
Dann das [Mapping](mapping.md) anlegen und das Portal aktivieren.

## Beim Mapping beachten

- HRS führt die Verfügbarkeit je Rate, nicht je Zimmer. Je Zimmerkategorie nur eine Rate zuordnen; mehrere Raten für
  dasselbe Zimmer können zu Überbuchungen führen.
- Das Einzelzimmer dem Einzelzimmer von HRS zuordnen.
- Ändert das Hotel bei HRS Ratentypen oder Kategorien, das Mapping in LeoFlex nachziehen.

## Häufige Fehler

| Meldung oder Lage | Ursache | Abhilfe |
| --- | --- | --- |
| „Channex rejected the … connection test: …“ | Channex ist in der HSA noch nicht autorisiert, oder die Hotel-ID ist nicht die HRS-Hotelnummer. | [Channex bei HRS freischalten](#channex-bei-hrs-freischalten); die Hotelnummer vergleichen. |
| Preise oder Verfügbarkeiten kommen bei HRS nicht an, obwohl das Portal aktiv ist. | Jemand ist gleichzeitig in der Hotel Self-Administration angemeldet; solange nimmt HRS keine Aktualisierungen an. | Aus der HSA abmelden; die nächste Übertragung kommt an. |
| „Das Portal kann nicht aktiviert werden. Prüfen Sie, ob das Mapping vollständig ist.“ | Bei HRS stehen Raten, die nicht zugeordnet sind. | Zuordnen, siehe [Mapping](mapping.md). |

## Was diese Seite nicht beschreibt

- Den Vertrag mit HRS und alle übrigen Einstellungen des Hotel Service Portals.
- HRS Destination Solutions: ein anderes Angebot als HRS, das hier nicht verbunden wird.

## Verwandte Seiten

- [Channex beim Portal freischalten](extranet.md) – Überblick über alle Portale und die Vorbereitung eines Wechsels
- [Portale verbinden](portals.md) – das Portal in LeoFlex verbinden und aktivieren
- [Mapping](mapping.md) – Zimmer und Raten zuordnen
