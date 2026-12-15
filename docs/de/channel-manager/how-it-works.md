---
titel: So funktioniert der Channel Manager
kurzfassung: Was der Channel Manager zwischen apaleo, Channex und den Portalen überträgt – Verfügbarkeiten, Preise und Restriktionen hinaus, Buchungen und Zahlungen herein – und was er nicht tut.
description: "So funktioniert der Channel Manager zwischen apaleo, Channex und Portalen: Verfügbarkeiten, Preise, Restriktionen hinaus, Buchungen und Zahlungen herein."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# So funktioniert der Channel Manager

apaleo bleibt der einzige Ort, an dem das Hotel Zimmer, Preise und Reservierungen pflegt. Der Channel Manager trägt
diese Daten zu den Portalen und bringt die Buchungen der Portale zurück nach apaleo. Dazwischen steht Channex, ein
Dienst, der die Verbindung zu jedem einzelnen Portal hält.

## Die Beteiligten

| Wer | Rolle |
| --- | --- |
| apaleo | Die Hotelsoftware. Hier stehen Zimmerkategorien, Raten, Preise, Verfügbarkeiten, Restriktionen, Reservierungen und Rechnungen. |
| LeoFlex | Liest aus apaleo, sendet an Channex, schreibt die Buchungen nach apaleo und verbucht die Zahlungen. |
| Channex | Der Verteiler zwischen LeoFlex und den Portalen. Das Hotel hat mit Channex nichts zu tun; LeoFlex richtet alles ein. |
| Portale | Booking.com, Expedia, Airbnb, HRS, HyperGuest, Feratel. Dort buchen die Gäste. |

## Was hinausgeht: von apaleo zu den Portalen

| Daten | Was genau |
| --- | --- |
| Verfügbarkeit | Wie viele Zimmer einer Kategorie in einer Nacht noch frei sind. |
| Preise | Der Preis jeder Rate je Nacht und, wo das Portal danach fragt, je Personenzahl. |
| Restriktionen | Mindestaufenthalt, Höchstaufenthalt, keine Anreise, keine Abreise und Verkaufsstopp – so, wie sie in apaleo gesetzt sind. |

Auf dem Weg rechnet LeoFlex die Preisanpassungen ein: zuerst die globale aus den Einstellungen, dann die des Portals.
Siehe [Einrichten](setup.md#preisanpassung) und [Portale verbinden](portals.md#preisanpassung-eines-portals).

### Wann LeoFlex sendet

| Anlass | Was passiert |
| --- | --- |
| Eine Änderung in apaleo | apaleo meldet geänderte Preise, Verfügbarkeiten oder Restriktionen mit kurzer Verzögerung; LeoFlex sendet sie sofort weiter. |
| Jede Nacht | LeoFlex gleicht alle Preise, Verfügbarkeiten und Restriktionen vollständig ab. |
| Speichern der Einstellungen | Nach jedem Speichern der Einstellungen sendet LeoFlex alles neu, weil sich Preisformat oder Preisanpassung geändert haben können. |
| „Preise und Verfügbarkeiten aktualisieren“ | Dasselbe von Hand, unter Einstellungen › Channel Manager. |
| „Stammdaten synchronisieren“ | Neue Zimmerkategorien und Raten aus apaleo werden übernommen und stehen danach im Mapping zur Auswahl. |

Ein Portal verkauft nur, was im [Mapping](mapping.md) einer Zimmerkategorie und Rate in apaleo zugeordnet ist.

## Was hereinkommt: von den Portalen nach apaleo

| Ereignis am Portal | Was LeoFlex in apaleo tut |
| --- | --- |
| Neue Buchung | Legt eine Buchung an, je Zimmer eine Reservierung. Gast, Zeitraum, Rate, Preise je Nacht und Zusatzleistungen kommen vom Portal. Die Buchungsnummer des Portals steht als externe Nummer an der Reservierung. |
| Änderung | Bringt die Buchung auf den Stand des Portals: Zeitraum, Personen, Preise, hinzugekommene oder entfernte Zimmer. Nach dem Check-in ändert LeoFlex nur noch, was apaleo dann noch zulässt, siehe [Buchungen](bookings.md#anderungen-nach-dem-check-in). |
| Storno | Storniert die Reservierungen. Kommt das Storno nach dem Anreisetag, setzt LeoFlex sie auf No-Show. Die Gebühr, die das Portal meldet, bucht LeoFlex auf die Rechnung, solange beim Portal „Stornos & No-Shows automatisch bearbeiten“ an ist. |
| Zahlung | Verbucht die Zahlung des Portals oder belastet die virtuelle Kreditkarte, siehe [Zahlungen](payments.md). |
| Nachricht eines Gastes | Nur im Tarif Communication: Die Nachricht erscheint im [Posteingang](../messaging/inbox.md) des Moduls Messaging. |

Die Buchungen stehen danach unter Channel Manager › Buchungen, siehe [Buchungen](bookings.md).

## Was der Channel Manager nicht tut

- Er pflegt keine eigenen Preise oder Verfügbarkeiten. Was das Portal zeigt, kommt aus apaleo.
- Er rechnet keine Währung um. Portal und Hotel müssen in derselben Währung arbeiten; eine Buchung in einer anderen
  Währung schreibt LeoFlex nicht nach apaleo.
- Er kann eine Buchung, die das Hotel in apaleo storniert, nicht beim Portal stornieren. Das Hotel storniert dann auch
  im Extranet des Portals.
- Er bewahrt keine Kopie der Gästedaten oder Kreditkarten auf. Die Daten stehen in apaleo; LeoFlex speichert den
  Verweis auf die Reservierung.

## Verwandte Seiten

- [Einrichten](setup.md) – die Reihenfolge der Einrichtung und alle Einstellungen
- [Mapping](mapping.md) – was ein Portal verkaufen darf
- [Zahlungen](payments.md) – virtuelle Kreditkarten, Überweisungen, Erstattungen
