---
titel: Airbnb im Channel Manager
kurzfassung: Was bei Airbnb anders ist – Verbinden über die Anmeldung bei Airbnb, Inserate statt Zimmer zuordnen, die Übersicht der Einträge, eine Verbindung mit mehreren Hotels teilen, neu authentifizieren, trennen und das Performance Dashboard.
description: "Airbnb im Channel Manager: über das Airbnb-Konto verbinden, Inserate Raten in apaleo zuordnen, Verbindung teilen, neu authentifizieren, Performance Dashboard."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-21
---

# Airbnb

Airbnb wird nicht mit einer Hotel-ID verbunden, sondern über die Anmeldung beim Airbnb-Konto des Gastgebers. Statt
Zimmern ordnet das Hotel ganze Inserate (Airbnb-Listings) je einer Rate in apaleo zu. Ein Airbnb-Konto ist in LeoFlex
genau eine Verbindung; gehören Inserate des Kontos zu verschiedenen Hotels des Accounts, teilen diese Hotels die
Verbindung.

## Voraussetzungen

- Ein Airbnb-Konto mit den Inseraten, die verkauft werden sollen. Die Inserate legt das Hotel bei Airbnb an.
- Zugang zum Airbnb-Konto für die Anmeldung.
- In apaleo ist für das Hotel eine Zeitzone eingetragen; Airbnb braucht sie für den Kalender.

## Airbnb verbinden

1. Unter Channel Manager › Portale die Kachel mit dem Plus anklicken und „Airbnb“ wählen.
2. Im Dialog „Airbnb verbinden“ den Namen prüfen.
3. Ist das Airbnb-Konto noch mit keinem Hotel des Accounts verbunden, „Mit Airbnb verbinden“ anklicken. Ist es schon
   verbunden, siehe [Eine Verbindung teilen](#eine-verbindung-teilen).
4. Bei Airbnb anmelden und den Zugriff erlauben. Airbnb leitet zurück ins Dashboard.

Die Meldung „Airbnb wurde verbunden. Schließen Sie als Nächstes das Mapping ab.“ erscheint, und die Einstellungen der
neuen Verbindung öffnen sich. Als Nächstes die [Inserate zuordnen](#inserate-zuordnen).

Die Anmeldung gilt nur in dem Browser, in dem sie begonnen wurde, und nur einmal. Einen Anmeldelink an jemand anderen
weiterzuleiten, verbindet nichts.

## Eine Verbindung teilen

Hat ein anderes Hotel des Accounts das Airbnb-Konto schon verbunden, bietet der Dialog an, diese Verbindung zu teilen.
Eine zweite Anmeldung bei Airbnb ist dann nicht nötig.

![Der Dialog „Airbnb verbinden“ in Alpenblick Salzburg mit dem Namen „Airbnb - Alpenblick Salzburg“, dem Hinweis, dass ein Airbnb-Konto in LeoFlex genau eine Verbindung ist, der gewählten Option „Bestehende Verbindung teilen“ mit dem Feld „Zu teilende Verbindung“ = „Alpenblick Innsbruck · Airbnb - Alpenblick Innsbruck“ und der Option „Neuen Account verbinden“. Unten „Abbrechen“ und „Verbinden“.](bilder/airbnb-connect-share.png)

1. „Bestehende Verbindung teilen“ wählen.
2. Im Feld „Zu teilende Verbindung“ die Verbindung wählen. Sie trägt den Namen des Hotels, in dem sie eingerichtet
   wurde.
3. „Verbinden“ anklicken.

| Begriff | Bedeutung |
| --- | --- |
| Stammverbindung | Die Verbindung im Hotel, in dem das Airbnb-Konto zuerst verbunden wurde. Dort werden Einstellungen, Preisanpassung, Aktivieren und Deaktivieren verwaltet. Die Karte trägt „Stammverbindung“ und nennt unter „Geteilt mit“ die anderen Hotels. |
| Geteilt | Die Verbindung in jedem weiteren Hotel. Die Karte trägt „Geteilt“ und nennt unter „Verwaltet in“ das Hotel der Stammverbindung. |

Meldet sich jemand in einem zweiten Hotel mit demselben Airbnb-Konto an, teilt LeoFlex die Verbindung von selbst:
„Dieses Airbnb-Konto ist schon mit einer anderen Unterkunft verbunden. Die bestehende Verbindung wird jetzt hier
geteilt; ordnen Sie als Nächstes die Listings dieser Unterkunft zu.“

### Was ein Hotel mit geteilter Verbindung tut

![Die Einstellungen von „Airbnb - Alpenblick Salzburg“ mit nur drei Reitern (Rahmen 1): „Mapping“, „Einträge“ und „Zusatzleistungen“. Rahmen 2 markiert den Hinweis, dass die Verbindung in „Alpenblick Innsbruck“ verwaltet wird und hier nur die Listings und Zusatzleistungen dieser Unterkunft zugeordnet werden. Zwei Inserate tragen „Bei Alpenblick Innsbruck gemappt.“, „Loft an der Salzach“ ist der Rate „Apartment – Flexibel · 4 Pers.“ zugeordnet.](bilder/airbnb-shared.png)

| Aufgabe | Hotel mit Stammverbindung | Hotel mit geteilter Verbindung |
| --- | --- | --- |
| Eigene Inserate zuordnen, Zusatzleistungen | ja | ja |
| Konfiguration (Name, Zahlungen, Storno) und Preisanpassung | ja, für alle Hotels | nein |
| Aktivieren, Deaktivieren, Vollsynchronisation, Neu authentifizieren, Zukünftige Reservierungen abrufen | ja, für alle Hotels | nein |
| Trennen | erst, wenn kein anderes Hotel mehr teilt | „Für diese Unterkunft trennen“, nachdem das eigene Mapping entfernt ist |

Ändert die Stammverbindung die Preisanpassung, sendet jedes teilende Hotel seine Preise neu.

## Inserate zuordnen

1. Im Menü der Airbnb-Karte „Bearbeiten“ anklicken, dann den Reiter „Mapping“.
2. Für jedes Inserat, das dieses Hotel verkauft, im Feld „Ratenplan“ die Rate wählen (Rahmen 1). Die Auswahl nennt
   Zimmerkategorie, Rate und höchste Personenzahl, etwa „Apartment – Flexibel · 4 Pers.“.
3. Inserate anderer Hotels bleiben leer.
4. „Speichern“ anklicken (Rahmen 3).

![Der Reiter „Mapping“ von „Airbnb - Alpenblick Innsbruck“ mit vier Inseraten, oben der Verweis „Wie werden Inserate zugeordnet?“. „Apartment mit Bergblick“ ist „Apartment – Flexibel · 4 Pers.“ zugeordnet. Rahmen 1 markiert das Inserat „Doppelzimmer Altstadt“ mit seinem Feld „Ratenplan“ = „Doppelzimmer Standard – Flexibel“. Rahmen 2 markiert beim Inserat „Loft an der Salzach“ den Hinweis „Bei Alpenblick Salzburg gemappt.“. „Familienapartment Hungerburg“ hat keine Rate. Rahmen 3 markiert die gesperrte Schaltfläche „Speichern“.](bilder/airbnb-mapping.png)

| Bereich | Bedeutung |
| --- | --- |
| Inserat und Ratenplan (Rahmen 1) | Links Titel und Art des Inserats bei Airbnb, rechts im Feld „Ratenplan“ die Rate in apaleo, deren Preise und Verfügbarkeit das Inserat bekommt. Das Kreuz im Feld entfernt die Zuordnung. |
| „Bei … gemappt.“ (Rahmen 2) | Ein anderes Hotel verkauft dieses Inserat. Hier lässt es sich nicht zuordnen. |
| Speichern (Rahmen 3) | Erst wählbar, wenn sich etwas geändert hat. |

Die Meldung „Die Zuordnung wurde gespeichert.“ erscheint. Ist die Verbindung noch deaktiviert, fragt LeoFlex
„Jetzt aktivieren?“. Aktivieren lässt sich Airbnb, sobald mindestens ein Inserat zugeordnet ist.

Tipp: Jedes Inserat bekommt die Verfügbarkeit der Zimmerkategorie seiner Rate. Sind zwei Inserate derselben
Kategorie zugeordnet, verkaufen beide dieselben Zimmer. Für jede Wohneinheit, die ein eigenes Inserat hat, in apaleo
eine eigene Zimmerkategorie anlegen.

## Einträge

Der Reiter „Einträge“ zeigt alle Inserate des Airbnb-Kontos mit ihrem Stand.

![Der Reiter „Einträge“ von „Airbnb - Alpenblick Innsbruck“: „Apartment mit Bergblick“ (40000001, Apartment – Flexibel) mit „Veröffentlicht“, „Doppelzimmer Altstadt“ (40000002, Doppelzimmer Standard – Flexibel) mit „Unveröffentlicht“, „Loft an der Salzach“ mit „Bei Alpenblick Salzburg gemappt.“ und „Familienapartment Hungerburg“ mit „Nicht zugeordnet“. Rechts je Inserat das Menü mit drei Punkten.](bilder/airbnb-listings.png)

| Status | Bedeutung |
| --- | --- |
| Veröffentlicht | Zugeordnet und bei Airbnb buchbar. |
| Unveröffentlicht | Zugeordnet, aber bei Airbnb nicht freigeschaltet. Bei Airbnb prüfen. |
| Nicht zugeordnet | Ohne Rate; verkauft nichts über LeoFlex. |
| Bei … gemappt. | Ein anderes Hotel des Accounts verkauft das Inserat. |

Das Menü eines Inserats bietet „Aktualisieren“, „Vollsynchronisation“ und „Zukünftige Reservierungen abrufen“, hier
nur für dieses Inserat. Für die Warnung vor doppelten Buchungen siehe
[Portale verbinden](portals.md#zukunftige-reservierungen-abrufen).

## Das Menü der Airbnb-Karte

![Das Menü der Airbnb-Karte von Alpenblick Innsbruck mit „Stammverbindung“: „Bearbeiten“, „Vollsynchronisation“, „Performance Dashboard“, „Neu authentifizieren“, „Zukünftige Reservierungen abrufen“, in Rot „Mapping entfernen“, gesperrt „Portal deaktivieren“ mit „Erst das Mapping entfernen“ und gesperrt „Trennen“ mit „Zuerst in Alpenblick Salzburg trennen“.](bilder/airbnb-card-menu.png)

Die Einträge gleichen denen der anderen Portale, siehe [Portale verbinden](portals.md#das-menu-einer-karte). Dazu
kommen „Performance Dashboard“ und „Neu authentifizieren“.

### Neu authentifizieren

„Neu authentifizieren“ leitet zur Anmeldung bei Airbnb und erneuert den Zugriff. Das braucht es, wenn Airbnb den
Zugriff beendet hat oder die Karte einen Fehler der Anmeldung zeigt. Mit demselben Airbnb-Konto anmelden, mit dem die
Verbindung eingerichtet wurde.

### Trennen

„Trennen“ öffnet den Dialog „Airbnb-Verbindung trennen“: „Beim Trennen wird auch das Mapping dieser Verbindung
entfernt.“ Teilen noch andere Hotels die Verbindung, nennt der Dialog sie, und „Trennen“ bleibt gesperrt, bis sie dort
getrennt ist. Danach fragt LeoFlex wie bei jedem Portal den Einmalcode aus der E-Mail ab.

In einem Hotel mit geteilter Verbindung heißt der Eintrag „Für diese Unterkunft trennen“. Er trennt nur dieses Hotel;
die anderen verkaufen weiter.

## Performance Dashboard

Das Performance Dashboard zeigt die Bewertungen der Inserate bei Airbnb. Es öffnet sich über „Performance Dashboard“
im Menü der Karte. Bis Airbnb Bewertungsdaten liefert, ist der Eintrag gesperrt und nennt den Grund: „Airbnb liefert
noch keine Bewertungsdaten“.

![Das Performance Dashboard von „Airbnb - Alpenblick Innsbruck“. Oben die Filter „Wochen“/„Monate“, „Stand: heute“, „Inserat“ = „Alle Inserate (3)“, „Weitere Filter“ und „Ansichten“. Darunter die Kacheln „Gesamtbewertung“ 4,74 aus 186 Bewertungen über 3 Inserate, „Fünf-Sterne-Quote“ 79,2 % und „Zustand der Inserate“ 2 von 3 in gutem Zustand. Dann „Das fällt auf“ mit „Sauberkeit gibt nach“ und „Lage ist Ihre Stärke“, der „Verlauf“ der Gesamtbewertung über zwölf Kalenderwochen mit Vorjahr, die „Kategorien“ mit Sauberkeit als „Größter Hebel“ und „Was Gäste sagen“ mit häufigster Kritik und bestem Lob.](bilder/airbnb-performance.png)

| Bereich | Inhalt |
| --- | --- |
| Wochen, Monate | Ob die Werte je Kalenderwoche oder je Monat gezeigt werden. |
| Stand | Bis zu welchem Tag; leer heißt heute. |
| Inserat | Alle Inserate oder ein einzelnes. |
| Weitere Filter | Land, Stadt und Zustand des Inserats. |
| Ansichten | Die gewählten Filter unter einem Namen speichern und wieder aufrufen. Gespeicherte Ansichten gelten nur in diesem Browser. |
| Gesamtbewertung | Der Durchschnitt aller Bewertungen mit der Veränderung zur Vorwoche und zum Vorjahr. |
| Fünf-Sterne-Quote | Der Anteil der Bewertungen mit fünf Sternen. |
| Zustand der Inserate | Wie viele Inserate Airbnb als „Gut“, „Warnung“, „Sperrrisiko“ oder „Entfernt“ führt. |
| Das fällt auf | Die Kategorie, die seit der Vorwoche am meisten nachgibt, die stärkste Kategorie und Inserate mit Sperrrisiko. |
| Verlauf | Gesamtbewertung, Fünf-Sterne-Quote oder alle Kategorien über die Zeit, mit dem Vorjahr. |
| Kategorien | Sauberkeit, Genauigkeit, Check-in, Kommunikation, Lage, Preis-Leistung, die schwächste zuerst; der Strich zeigt das Vorjahr. Ein Klick zeigt Kritik und Lob der Gäste zu der Kategorie. |
| Was Gäste sagen | Die häufigste Kritik und das beste Lob je Kategorie, als Anteil der Bewertungen. |

Tipp: „Größter Hebel“ markiert die schwächste Kategorie. Dort bringt eine Verbesserung am meisten.

## Anfragen von Gästen

Airbnb-Anfragen, Buchungsanfragen und Änderungswünsche beantwortet das Hotel in der Unterhaltung des Moduls
Messaging, siehe [Unterhaltung](../messaging/conversation.md).

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Die Airbnb-Verbindung konnte nicht abgeschlossen werden.“ | Die Anmeldung bei Airbnb wurde abgebrochen oder ist gescheitert. | Erneut verbinden. |
| „Diese Anmeldung wurde in einem anderen Browser gestartet. …“ | Der Anmeldelink wurde in einem anderen Browser geöffnet. | Die Verbindung in diesem Browser erneut starten. |
| „Dieser Anmeldelink ist abgelaufen oder wurde schon verwendet. …“ | Der Link ist abgelaufen oder wurde schon benutzt. | Die Verbindung erneut starten. |
| „Dieses Airbnb-Konto ist mit dieser Unterkunft schon verbunden. Es wurde nichts hinzugefügt.“ | Das Konto ist in diesem Hotel bereits verbunden. | Nichts zu tun. |
| „Dieses Airbnb-Konto ist schon mit einer anderen Unterkunft verbunden, ließ sich hier aber nicht teilen – …“ | Alle Inserate sind schon zugeordnet, oder die Stammverbindung muss neu authentifiziert werden. | Die Stammverbindung im anderen Hotel prüfen, dann hier teilen. |
| „Airbnb hat einen Kanal gemeldet, der nicht zu diesem Hotel gehört. Es wurde nichts verbunden.“ | Die Rückmeldung von Airbnb passt nicht zu diesem Hotel. | Die Verbindung erneut starten. Bleibt der Fehler, eine [Supportanfrage senden](../help/support-request.md). |
| „Für dieses Konto wurden noch keine Airbnb-Einträge gefunden.“ | Das Airbnb-Konto hat keine Inserate, oder Airbnb hat sie noch nicht geliefert. | Bei Airbnb Inserate anlegen, dann „Aktualisieren“. |

## Was diese Seite nicht beschreibt

- Die Einstellungen der Inserate bei Airbnb (Preise, Verfügbarkeitsregeln, Hausregeln): sie werden bei Airbnb
  gepflegt; Preise und Verfügbarkeit kommen aus apaleo.
- Preisanpassung, Zusatzleistungen, Zahlungen und Storno: sie gelten wie bei jedem Portal, siehe
  [Portale verbinden](portals.md), [Mapping](mapping.md#zusatzleistungen-zuordnen) und [Zahlungen](payments.md).

## Verwandte Seiten

- [Portale verbinden](portals.md) – Karte, Menü, Aktivieren, Herausnehmen
- [Zahlungen](payments.md) – die Airbnb-Auszahlung
- [Unterhaltung](../messaging/conversation.md) – Anfragen von Airbnb-Gästen beantworten
