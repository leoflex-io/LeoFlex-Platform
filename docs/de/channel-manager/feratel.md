---
titel: Feratel verbinden
kurzfassung: Channex im feratel WebClient unter Schnittstellen-Wartung verbinden oder die Mapping-Codes vom Tourismusverband erstellen lassen, die Hotel-ID eintragen und beim Mapping die Regeln von feratel beachten.
description: "Feratel mit LeoFlex verbinden: Channex im WebClient unter Erweiterte Einstellungen › Schnittstellen-Wartung verbinden, Mapping-Codes, Hotel-ID."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-22
---

# Feratel verbinden

Feratel (Deskline) nimmt die Verbindung erst an, wenn für die Unterkunft eine Schnittstelle zu Channex eingerichtet
ist. Das macht das Hotel selbst im feratel WebClient, oder der Tourismusverband erledigt es; danach wird das Portal in
LeoFlex verbunden, zugeordnet und aktiviert.

::: warning Eine bestehende Schnittstelle abstimmen
Läuft die Unterkunft heute über ein anderes Hotelprogramm oder einen anderen Channel Manager, mit dem
Tourismusverband klären, wann diese Schnittstelle endet. Vorher [Vor dem Wechsel](extranet.md#vor-dem-wechsel) lesen.
:::

## Voraussetzungen

- Die Unterkunft ist in feratel Deskline angelegt, mit allen Zimmern bzw. Appartements und mindestens einer Rate. Neue
  Zimmerkategorien legt meist der Tourismusverband an.
- Ein Zugang zum feratel WebClient (den Link nennt der Tourismusverband).
- Der Channel Manager ist in LeoFlex eingerichtet, siehe [Einrichten](setup.md).

## Channex bei Feratel freischalten

1. Im feratel WebClient anmelden.
2. „Datenwartung“ › „Erweiterte Einstellungen“ › „Schnittstellen-Wartung“ öffnen. Die Seite listet die Programme, die
   eine Schnittstelle zu feratel haben.
3. Bei „Channex“ auf „Verbinden“ klicken.
4. Die Zimmer und Appartements anhaken, die über LeoFlex laufen sollen.
5. Feratel schickt die Mapping-Codes per E-Mail.

Statt der Schritte 2 bis 5 kann das Hotel die Mapping-Codes auch beim Tourismusverband anfordern. Er braucht dafür die
genaue Betriebsadresse und den Namen des Channel Managers: Channex.

Die Hotel-ID der Unterkunft für LeoFlex nennt der Tourismusverband, wenn sie nicht in der E-Mail von feratel steht.

## In LeoFlex verbinden

Das Portal unter Channel Manager › Portale verbinden, siehe [Ein Portal verbinden](portals.md#ein-portal-verbinden).
Als Hotel-ID die Hotel-ID von feratel eintragen. Dann das [Mapping](mapping.md) anlegen und das Portal aktivieren.

## Beim Mapping beachten

- Zimmerkategorien und Raten heißen in feratel und in apaleo am besten gleich; das erleichtert das Zuordnen.
- Bekommt die Unterkunft in feratel eine neue Zimmerkategorie oder Rate, braucht sie einen neuen Mapping-Code und ein
  neues Mapping in LeoFlex.
- Bilder, Texte, Kriterien und Grundeinstellungen pflegt das Hotel weiter im feratel WebClient.

## Häufige Fehler

| Meldung oder Lage | Ursache | Abhilfe |
| --- | --- | --- |
| „Channex rejected the … connection test: …“ | Die Schnittstelle zu Channex ist bei feratel noch nicht eingerichtet, oder die Hotel-ID stimmt nicht. | [Channex bei Feratel freischalten](#channex-bei-feratel-freischalten); die Hotel-ID mit dem Tourismusverband abgleichen. |
| „Channex“ steht nicht in der Schnittstellen-Wartung. | Der Zugang zeigt die Liste nicht, oder die Schnittstelle ist für die Region nicht freigegeben. | Den Tourismusverband bitten, die Mapping-Codes zu erstellen. |
| Für ein Zimmer kommen keine Daten an. | Das Zimmer hat keinen Mapping-Code, etwa weil es neu ist. | In der Schnittstellen-Wartung bzw. beim Tourismusverband einen Code erzeugen und das Mapping ergänzen. |

## Was diese Seite nicht beschreibt

- Den Vertrag mit dem Tourismusverband bzw. feratel und alle übrigen Einstellungen des WebClients.

## Verwandte Seiten

- [Channex beim Portal freischalten](extranet.md) – Überblick über alle Portale und die Vorbereitung eines Wechsels
- [Portale verbinden](portals.md) – das Portal in LeoFlex verbinden und aktivieren
- [Mapping](mapping.md) – Zimmer und Raten zuordnen
