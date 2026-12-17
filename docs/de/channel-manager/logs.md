---
titel: Protokoll und Aufträge des Channel Managers
kurzfassung: Die Aufgabenqueue (Aufträge, die LeoFlex im Hintergrund ausführt) und das Protokoll des Channel Managers – Spalten, Status, Auftragsarten, Suche, Filter, Wiederholen und Abbrechen.
description: "Aufgabenqueue und Protokoll des Channel Managers: Aufträge im Hintergrund mit Status und Auftragsart, Suche und Filter, Job erneut einreihen oder abbrechen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-16
---

# Protokoll und Aufträge

LeoFlex erledigt die Arbeit des Channel Managers im Hintergrund: Buchungen nach apaleo schreiben, Preise senden,
Karten belasten. Jeder dieser Aufträge steht in der Aufgabenqueue (Channel Manager › Aufgabenqueue). Was dabei
geschehen ist, schreibt LeoFlex ins Protokoll (Protokolle › Channel Manager). Beide Seiten helfen, wenn eine Buchung
nicht in apaleo ankommt oder ein Preis nicht stimmt.

## Die Aufgabenqueue

![Die Aufgabenqueue von Alpenblick Innsbruck. Rahmen 1 markiert das Suchfeld „Jobs suchen“ und „Filter“, Rahmen 2 den Hinweis „Erfolgreiche Jobs bleiben 7 Tage hier sichtbar, fehlgeschlagene 30 Tage. Danach werden sie automatisch gelöscht.“ Darunter die Aufträge mit Zeitpunkt, Jobtyp, Status und Details, oben eine VCC-Belastung mit „Geplant“ (Rahmen 3) und ihrem Menü (Rahmen 4). Weiter unten Buchungsimporte mit Schild-Symbol, einer davon „Fehlgeschlagen“.](bilder/jobs-overview.png)

| Nr. | Bereich | Bedeutung |
| --- | --- | --- |
| 1 | Suche und Filter | Sucht im Text der Spalte „Details“; filtert nach Status, Jobtyp und Zeitpunkt. |
| 2 | Aufbewahrung | Wie lange LeoFlex erledigte und fehlgeschlagene Aufträge zeigt. Die Fristen legt LeoFlex fest. |
| 3 | Status | Der Stand des Auftrags, siehe unten. |
| 4 | Menü | „Payload anzeigen“, „Job erneut einreihen“, „Job abbrechen“, je nach Stand. Grau, wenn nichts davon möglich ist. |

| Spalte | Inhalt |
| --- | --- |
| Zeitpunkt | Wann sich der Auftrag zuletzt geändert hat. |
| Jobtyp | Die Art des Auftrags, siehe unten. Ein Schild davor heißt: Der Auftrag verarbeitet Kartendaten und läuft im abgeschirmten Dienst („PCI-Worker erforderlich“). |
| Status | Siehe unten. Bei „Geplant“ nennt der Hinweis beim Darüberfahren die Zeit, etwa „Geplante Ausführung: 12.12.2026, 06:00“. |
| Details | Was der Auftrag getan hat oder woran er gescheitert ist. Der Text kommt aus dem System und ist englisch. Ist er länger, zeigt „Mehr“ beim Darüberfahren den ganzen Text. |

Die Liste ist nach der geplanten Ausführung sortiert, die späteste zuerst. Ein Auftrag für einen Tag in der Zukunft,
etwa die Belastung einer virtuellen Karte, steht deshalb oben.

### Status eines Auftrags

| Status | Bedeutung |
| --- | --- |
| Ausstehend | Wartet auf seine Ausführung. |
| Geplant | Läuft zu einer bestimmten Zeit in der Zukunft. |
| In Bearbeitung | Läuft gerade. |
| Wiederholung geplant | Ist gescheitert; LeoFlex versucht es noch einmal. |
| ✦ KI-Analyse | Die KI bearbeitet den Auftrag gerade. Der Status gehört zu den Aufträgen des KI-Concierge, die im Modul Messaging stehen; er steht im Filter, kommt hier aber kaum vor. |
| Abgeschlossen | Erledigt. |
| Abgeschlossen (Warnung) | Erledigt, aber ein Teil ging nicht, etwa eine Änderung nach dem Check-in. Der Grund steht unter „Details“. |
| Fehlgeschlagen | Alle Versuche sind gescheitert. Der Grund steht unter „Details“. |
| Abgebrochen | Von Hand abgebrochen, oder beendet, weil das Hotel einen fehlgeschlagenen Import gelöscht hat. |

LeoFlex wiederholt einen gescheiterten Auftrag selbst. „Fehlgeschlagen“ steht erst da, wenn alle Versuche aufgebraucht
sind.

### Arten von Aufträgen

| Jobtyp | Was der Auftrag tut |
| --- | --- |
| Buchungsimport | Schreibt eine neue oder geänderte Buchung eines Portals nach apaleo. |
| VCC-Belastung | Belastet eine virtuelle Kreditkarte, siehe [Zahlungen](payments.md#virtuelle-kreditkarten). |
| VCC-Zahlungsstatus prüfen | Fragt bei apaleo den Stand einer bereits angestoßenen Belastung ab. Die Prüfung löst keine weitere Belastung aus. |
| Zusatzleistungen nachtragen | Ergänzt fehlende Zusatzleistungen einer Buchung. |
| Buchungszahlung | Verbucht eine Zahlung zu einer Buchung. |
| Buchungsrückerstattung | Erstattet nach Storno, No-Show oder niedrigerem Betrag. |
| ARI-Webhook-Verarbeitung | Sendet geänderte Preise, Verfügbarkeiten und Restriktionen aus apaleo an die Portale. |
| Vollständige Synchronisierung | Sendet alle Preise, Verfügbarkeiten und Restriktionen neu, etwa jede Nacht. |
| Portal-Synchronisierung | Die „Vollsynchronisation“ eines Portals. |
| ARI-Subscription-Synchronisierung | Richtet bei apaleo ein, dass apaleo Änderungen an LeoFlex meldet. |
| Property-Import | Überträgt Zimmerkategorien und Raten aus apaleo. |
| apaleo-Verbindungsprüfung | Prüft den Zugriff auf apaleo. |
| Nachrichten-Synchronisierung | Holt Gästenachrichten der Portale (Tarif Communication). |
| Webhook-Verarbeitung | Verarbeitet eine Meldung von apaleo oder einem Portal. |
| Folio-Abschluss nach Erstattung | Schließt die Folios einer Buchung, sobald apaleo eine Erstattung auf die virtuelle Kreditkarte verbucht hat. |

Unter einer „Portal-Synchronisierung“ steht die interne Nummer der Verbindung.

### Suchen und filtern

1. Im Feld „Jobs suchen“ einen Text aus der Spalte „Details“ eingeben, etwa eine Buchungsnummer.
2. „Filter“ anklicken und „Status“, „Jobtyp“ oder „Zeitpunkt“ wählen.

### Das Menü eines Auftrags

![Das Menü des fehlgeschlagenen Buchungsimports vom 24.11.2026 mit den Einträgen „Payload anzeigen“ und „Job erneut einreihen“.](bilder/job-menu.png)

| Eintrag | Wann | Wirkung |
| --- | --- | --- |
| Payload anzeigen | Der Auftrag hat technische Angaben gespeichert. | Zeigt sie im Fenster „Job-Payload“. Der Support fragt bei Rückfragen danach. Kartendaten stehen dort nie. |
| Job erneut einreihen | „Fehlgeschlagen“ oder „Wiederholung geplant“ | Führt den Auftrag sofort noch einmal aus. Meldung: „Der Job wurde erneut in die Aufgabenqueue eingeordnet.“ |
| Job abbrechen | „Ausstehend“, „Geplant“ oder „Wiederholung geplant“ | Bricht den Auftrag ab; er läuft nicht mehr. Meldung: „Der Job wurde in der Aufgabenqueue abgebrochen.“ |

Tipp: Vor „Job erneut einreihen“ den Grund unter „Details“ beheben. Ein Buchungsimport, der an der Währung des Portals
scheiterte, scheitert sonst wieder. Für eine fehlgeschlagene Buchung ist „Import erneut ausführen“ unter
[Buchungen](bookings.md#import-fehlgeschlagen) der kürzere Weg.

Vorsicht bei „Job abbrechen“ für eine VCC-Belastung: Die Karte wird dann nicht belastet; das Hotel zieht die Zahlung
selbst ein.

## Das Protokoll

Protokolle › Channel Manager listet die Ereignisse des Channel Managers, das neueste zuerst.

![Das Protokoll des Channel Managers von Alpenblick Innsbruck mit den Spalten Zeitpunkt, Ereignis (Rahmen 1), Status (Rahmen 2), Details und Ergebnis (Rahmen 3). Einträge wie „channelmanager.portal.synced“ mit „Information“ und „Erfolgreich“ oder „channelmanager.ari.unresolvedReferences“ mit „Warnung“ und „Fehlgeschlagen“.](bilder/logs-overview.png)

| Nr. | Spalte | Inhalt |
| --- | --- | --- |
| – | Zeitpunkt | Wann das Ereignis geschah. |
| 1 | Ereignis | Der technische Name des Ereignisses, etwa `channelmanager.portal.synced`. |
| 2 | Status | „Information“, „Warnung“ oder „Fehler“. |
| – | Details | Der Fehlercode oder die Beschreibung, englisch. |
| 3 | Ergebnis | „Erfolgreich“ oder „Fehlgeschlagen“. Unabhängig vom Status: auch eine Information kann ein gescheitertes Ergebnis melden. |
| – | Korrelation | Eine Nummer, die zusammengehörige Einträge verbindet. Steht im aufgeklappten Bereich der Zeile; der Support fragt danach. |

Häufige Ereignisse:

| Ereignis | Bedeutung |
| --- | --- |
| `channelmanager.webhook.bookingImportQueued` | Eine Buchung eines Portals ist eingegangen; der Import ist geplant. |
| `channelmanager.booking.assignmentRequired` | Eine Änderung oder ein Storno wartet auf die [Zuordnung](bookings.md#buchung-zuordnen). |
| `channelmanager.vcc.chargeScheduled` | Die Belastung einer virtuellen Karte ist geplant. |
| `channelmanager.vcc.chargeAttempt` | Ein Versuch, eine virtuelle Karte zu belasten, mit Ergebnis. Ohne Kartendaten und ohne Betrag. |
| `channelmanager.booking.refund` | Eine Erstattung ist gelaufen. |
| `channelmanager.reservation.cancelledInApaleo` | Eine Reservierung wurde direkt in apaleo storniert oder auf No-Show gesetzt. |
| `channelmanager.reservation.noShowReportFailed` | Ein No-Show ließ sich nicht an das Portal melden; das Hotel meldet ihn im Extranet. |
| `channelmanager.portal.activated`, `channelmanager.portal.deactivated` | Ein Portal wurde aktiviert oder deaktiviert. |
| `channelmanager.portal.mappingsUpdated` | Das Mapping eines Portals wurde gespeichert. |
| `channelmanager.portal.synced` | Die Vollsynchronisation eines Portals ist gelaufen. |
| `channelmanager.ari.unresolvedReferences` | Eine Zimmerkategorie oder Rate aus apaleo ist beim Channel Manager noch unbekannt; LeoFlex hat sie übersprungen. Unter Einstellungen › Channel Manager „Stammdaten synchronisieren“ anklicken. |
| `channelmanager.job.failed` | Ein Auftrag ist endgültig gescheitert. |

Das Protokoll hat keine Suche und keinen Filter. „Aktualisieren“ rechts oben lädt die Seite neu; unten wechselt man
die Seiten.

## Häufige Fragen

| Frage | Antwort |
| --- | --- |
| Eine Buchung fehlt in apaleo. | Unter [Buchungen](bookings.md) nach der Buchungsnummer suchen. Steht sie dort mit „Fehlgeschlagen“, nennt die Zeile den Grund. Fehlt sie dort, in der Aufgabenqueue nach der Nummer suchen. |
| Ein Preis kam nicht beim Portal an. | In der Aufgabenqueue nach „ARI-Webhook-Verarbeitung“ mit „Fehlgeschlagen“ oder „Wiederholung geplant“ filtern. Sonst unter Einstellungen › Channel Manager „Preise und Verfügbarkeiten aktualisieren“. |
| Ein alter Auftrag ist verschwunden. | Nach Ablauf der Frist im Hinweis löscht LeoFlex erledigte und fehlgeschlagene Aufträge. |

## Was diese Seiten nicht zeigen

- Die Aufträge des KI-Concierge: sie stehen im Protokoll des Moduls Messaging, siehe [Protokoll](../messaging/log.md).
- Technische Teilschritte und interne Wiederholungen: sie sieht nur das LeoFlex-Team.

## Verwandte Seiten

- [Buchungen](bookings.md) – Import erneut ausführen, Import löschen
- [Zahlungen](payments.md) – was eine VCC-Belastung tut
- [Supportanfrage senden](../help/support-request.md) – mit Verbindungs-ID oder Korrelation
