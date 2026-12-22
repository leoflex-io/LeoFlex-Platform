---
titel: HyperGuest verbinden
kurzfassung: Die Unterkunft bei HyperGuest anlegen lassen, Channex im Extranet von HyperGuest als ARI-Quelle wählen, die Property ID als Hotel-ID eintragen und beim Mapping die Codes stabil halten.
description: "HyperGuest mit LeoFlex verbinden: Unterkunft anlegen lassen, Channex im Extranet als ARI-Quelle wählen, Property ID als Hotel-ID, Mapping, Fehler."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-22
---

# HyperGuest verbinden

HyperGuest nimmt die Verbindung erst an, wenn Channex im Extranet von HyperGuest als Quelle für Verfügbarkeiten, Preise
und Restriktionen („ARI source“) gewählt ist. Das macht das Hotel selbst oder der Account Manager von HyperGuest;
danach wird das Portal in LeoFlex verbunden, zugeordnet und aktiviert.

::: warning Die bisherige Quelle wird abgelöst
HyperGuest nimmt Daten nur von der gewählten Quelle an. Sobald Channex gewählt ist, kommen Preise und Verfügbarkeiten
nur noch über LeoFlex – und erst, wenn das Portal hier aktiviert ist. Vorher
[Vor dem Wechsel](extranet.md#vor-dem-wechsel) lesen.
:::

## Voraussetzungen

- Die Unterkunft ist bei HyperGuest angelegt. Ist sie neu, legt das Onboarding von HyperGuest sie an
  (onboarding@hyperguest.com) und nennt die Property ID.
- Ein Zugang zum Extranet von HyperGuest.
- Der Channel Manager ist in LeoFlex eingerichtet, siehe [Einrichten](setup.md).

## Channex bei HyperGuest freischalten

1. Im Extranet von HyperGuest anmelden.
2. Channex als ARI-Quelle („ARI source“) der Unterkunft wählen.
3. Die Property ID der Unterkunft notieren. Sie ist die Hotel-ID in LeoFlex.

Findet das Hotel die Einstellung nicht, stellt sie der Account Manager von HyperGuest um; Anfragen an
support@hyperguest.com.

## Ergebnis

Channex ist die Quelle der Unterkunft bei HyperGuest. Bestehende Buchungen bleiben erhalten.

## In LeoFlex verbinden

Gleich danach das Portal unter Channel Manager › Portale verbinden, siehe
[Ein Portal verbinden](portals.md#ein-portal-verbinden). Als Hotel-ID die Property ID eintragen. Dann das
[Mapping](mapping.md) anlegen und das Portal aktivieren.

## Beim Mapping beachten

- Die Codes der Zimmer und Raten legt das Hotel im Extranet von HyperGuest selbst fest. Lesbare Codes wählen, etwa
  „DBL“ für das Doppelzimmer und „BAR“ für den Standardpreis.
- Die Codes nach dem Mapping nicht mehr ändern. Ein geänderter Code braucht ein neues Mapping.

## Häufige Fehler

| Meldung oder Lage | Ursache | Abhilfe |
| --- | --- | --- |
| „Channex rejected the … connection test: …“ | Channex ist bei HyperGuest noch nicht als Quelle gewählt, oder die Property ID stimmt nicht. | [Channex bei HyperGuest freischalten](#channex-bei-hyperguest-freischalten); die Property ID vergleichen. |
| Nach einer Änderung bei HyperGuest kommen für ein Zimmer keine Daten mehr an. | Der Code des Zimmers oder der Rate wurde geändert. | Das Mapping in LeoFlex neu anlegen, siehe [Mapping](mapping.md). |

## Was diese Seite nicht beschreibt

- Den Vertrag mit HyperGuest und alle übrigen Einstellungen des Extranets.

## Verwandte Seiten

- [Channex beim Portal freischalten](extranet.md) – Überblick über alle Portale und die Vorbereitung eines Wechsels
- [Portale verbinden](portals.md) – das Portal in LeoFlex verbinden und aktivieren
- [Mapping](mapping.md) – Zimmer und Raten zuordnen
