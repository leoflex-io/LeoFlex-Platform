---
titel: Smart Locks einrichten
kurzfassung: Hersteller vorbereiten, NUKI, Tedee oder Seam verbinden, Verbindungen verwalten, die Konfiguration der Codes festlegen und die Einstellungen sperren.
description: "Smart Locks einrichten: Hersteller vorbereiten, NUKI, Tedee oder Seam verbinden, Verbindungen verwalten, Codes konfigurieren und Einstellungen sperren."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-08
---

# Smart Locks einrichten

LeoFlex steuert die Schlösser über das Konto des Hotels beim Hersteller. Die Einrichtung verbindet dieses Konto mit
LeoFlex, legt fest, wann Codes entstehen und gelten, und sperrt die Einstellungen gegen versehentliche Änderungen.

## Voraussetzungen

- Smart Locks ist für das Hotel gebucht ([Module](../account/modules.md)).
- Der Benutzer ist in apaleo Account-Administrator.
- Beim Hersteller ist vorbereitet, was der Abschnitt [Hersteller vorbereiten](#hersteller-vorbereiten) nennt.

## Hersteller vorbereiten

LeoFlex schreibt Codes nur auf Schlösser mit Tastenfeld (Keypad). Ein Schloss ohne Keypad erscheint in LeoFlex,
lässt sich aber nicht zuordnen ([Zuordnung](mapping.md)).

| Hersteller | Tarif | Vorzubereiten |
| --- | --- | --- |
| NUKI | Standard | Ein Konto in Nuki Web ([web.nuki.io](https://web.nuki.io)), in dem alle Schlösser des Hotels angelegt sind. An jedem Schloss ein Nuki Keypad, gekoppelt. Für „Automatisch verbinden“: ein aktives Smart-Hosting-Abo von Nuki auf jedem Schloss. Für „Manuell verbinden“: in Nuki Web die API freischalten und ein API-Token erzeugen (Schritte unten). |
| Tedee | Standard | Ein Tedee-Konto mit allen Schlössern des Hotels. An jedem Schloss ein Tedee Keypad, gekoppelt. |
| Seam | Premium | Das Konto beim Hersteller der Schlösser. Über Seam verbindet LeoFlex die Schlösser von Yale, Omnitec, Akiles, Yacan, igloohome, Lockly, Ultraloq, 33 Lock, Dusaw, Schlage, Kwikset, August, Wyze, TTLock und Keyincode. Die Schlösser müssen PIN-Codes online speichern können; je nach Hersteller braucht es dafür eine Bridge, ein Gateway oder ein Keypad des Herstellers. |

## Verbindung herstellen

1. Im Kontext des Hotels „Einstellungen“ › „Smart Locks“ öffnen. Ohne Verbindung steht dort „Noch keine
   Smart-Lock-Verbindung“.
2. „Smart Lock hinzufügen“ anklicken (Rahmen 1). Dieselbe Schaltfläche steht rechts oben.

![Die Seite „Smart Locks“ der Einstellungen ohne Verbindung: der Hinweis „Noch keine Smart-Lock-Verbindung“ und darunter die Schaltfläche „Smart Lock hinzufügen“ (Rahmen 1).](bilder/settings-empty.png)

3. Im Dialog „Smart Lock hinzufügen“ den Hersteller anklicken. Im Tarif Standard stehen dort NUKI und Tedee, im
   Tarif Premium nur Seam.

![Der Dialog „Smart Lock hinzufügen“ im Tarif Standard mit den Einträgen „NUKI“ und „Tedee“.](bilder/provider-dialog.png)

![Der Dialog „Smart Lock hinzufügen“ im Tarif Premium mit dem einzigen Eintrag „Seam“.](bilder/provider-dialog-premium.png)

4. Weiter nach Hersteller, siehe die folgenden Abschnitte.

### NUKI automatisch verbinden

Diese Verbindungsart braucht ein aktives Smart-Hosting-Abo auf jedem Nuki-Schloss.

1. Im Dialog „NUKI verbinden“ unter „Automatisch verbinden“ die Schaltfläche „Automatisch verbinden“ anklicken
   (Rahmen 1).
2. Auf der Anmeldeseite von Nuki mit dem Nuki-Web-Konto anmelden und den Zugriff für LeoFlex erlauben.
3. Nuki leitet zurück zu LeoFlex.

![Der Dialog „NUKI verbinden“ mit zwei Abschnitten. Rahmen 1 markiert die Schaltfläche „Automatisch verbinden“, Rahmen 2 das Feld „NUKI API-Token“, Rahmen 3 die Schaltfläche „Manuell verbinden“.](bilder/nuki-connect-methods.png)

### NUKI manuell verbinden (API-Token)

Diese Verbindungsart braucht kein Smart-Hosting-Abo.

1. In Nuki Web ([web.nuki.io](https://web.nuki.io)) den Menüpunkt „API“ öffnen und den Nutzungsbedingungen zustimmen.
2. Unter „API Token erzeugen“ ein neues Token anlegen, mit diesen Berechtigungen: „Konto ansehen und verwalten“,
   „Geräte anzeigen“, „Geräte bedienen“, „Berechtigungen anzeigen und verwalten“, „Geräte-Konfiguration verwalten“.
3. Das Token kopieren.
4. Im Dialog „NUKI verbinden“ das Token in das Feld „NUKI API-Token“ einfügen (Rahmen 2).
5. „Manuell verbinden“ anklicken (Rahmen 3).

LeoFlex prüft das Token bei Nuki und legt die Verbindung ohne Weiterleitung an.

### Tedee verbinden

1. Im Dialog „Tedee verbinden“ „Weiter“ anklicken (Rahmen 1).
2. Auf der Anmeldeseite von Tedee mit dem Tedee-Konto anmelden und LeoFlex die Berechtigungen erteilen.
3. Tedee leitet zurück zu LeoFlex.

![Der Dialog „Tedee verbinden“ mit dem Hinweis auf die Weiterleitung zur Anmeldeseite von Tedee und der Schaltfläche „Weiter“ (Rahmen 1).](bilder/connect-redirect.png)

### Seam verbinden (Premium)

1. Im Dialog „Seam verbinden“ „Weiter“ anklicken. Der Dialog gleicht dem von Tedee.
2. Auf der Seite von Seam den Hersteller der Schlösser wählen und mit dem Konto bei diesem Hersteller anmelden. Die Seite
   zeigt nur die Hersteller aus der Tabelle oben.
3. Seam leitet zurück zu LeoFlex.

Ein Seam-Konto braucht das Hotel nicht.

### Ergebnis

Nach der Rückkehr meldet LeoFlex „Die Verbindung zu NUKI wurde hergestellt.“ (bzw. Tedee, Seam) und liest die
Schlösser des Kontos ein. Die Registerkarte „Verbindungen“ zeigt die neue Verbindung. Nächster Schritt:
[Zuordnung](mapping.md).

Ein Hotel kann mehrere Verbindungen haben, auch zwei zum selben Hersteller (etwa ein Konto je Gebäude). Eine neue
Verbindung ersetzt keine bestehende.

## Verbindungen verwalten

Die Registerkarte „Verbindungen“ zeigt je Verbindung eine Karte.

![Die Registerkarte „Verbindungen“ mit zwei Karten: Rahmen 1 die Verbindung zu NUKI „Haupthaus“ mit Status „Verbunden“, Rahmen 2 die Verbindung zu Tedee „Anbau“ mit Ausrufezeichen und Status „Neu verbinden erforderlich“, Rahmen 3 die Kachel mit dem Pluszeichen für eine weitere Verbindung.](bilder/connections.png)

| Nr. | Bereich | Bedeutung |
| --- | --- | --- |
| 1 | Karte einer Verbindung | Logo des Herstellers, Name der Verbindung, Status und die Angaben der Tabelle unten. |
| 2 | Verbindung mit Hinweis | Das Ausrufezeichen neben dem Logo trägt den Hinweis „Die Verbindung ist abgelaufen. Bitte verbinden Sie die Integration neu, um Schlösser und Codes weiter zu verwalten.“ |
| 3 | Kachel mit Pluszeichen | Öffnet den Dialog „Smart Lock hinzufügen“. |

| Angabe | Bedeutung |
| --- | --- |
| Verbindung | „Automatisch verbunden“ oder „Manuell per API-Key verbunden“. |
| Konto | Die E-Mail-Adresse des Kontos beim Hersteller. |
| Letzte Sync | Wann LeoFlex die Schlösser zuletzt beim Hersteller gelesen hat. |
| Schlösser | Wie viele Schlösser der Verbindung einem Zimmer oder Allgemeinbereich zugeordnet sind. |

| Status | Bedeutung |
| --- | --- |
| Verbunden | LeoFlex erreicht das Konto und verwaltet die Codes. |
| Neu verbinden erforderlich | Die Anmeldung beim Hersteller ist abgelaufen. LeoFlex schreibt so lange keine Codes auf die Schlösser dieser Verbindung. Gescheiterte Codes holt LeoFlex nach, sobald die Verbindung erneuert ist. |
| Inaktiv | Die Verbindung ist nicht aktiv; LeoFlex verwaltet über sie keine Codes. |

LeoFlex erneuert die Anmeldung bei Tedee selbst, bevor sie nach 14 Tagen ohne Nutzung verfällt. „Neu verbinden
erforderlich“ erscheint, wenn der Hersteller die Erneuerung der Anmeldung ablehnt.

### Menü einer Verbindung

Das Menü mit den drei Punkten rechts oben auf der Karte bietet:

![Das geöffnete Menü der Verbindung zu Tedee mit den Einträgen „Neu verbinden“ und „Trennen“.](bilder/connection-menu.png)

| Eintrag | Wofür |
| --- | --- |
| Synchronisieren | Liest die Schlösser des Kontos neu ein, etwa nachdem beim Hersteller ein Schloss dazugekommen ist. Es läuft immer nur eine Synchronisierung. |
| Neu verbinden | Steht statt „Synchronisieren“ bei „Neu verbinden erforderlich“. Führt durch dieselbe Anmeldung beim Hersteller wie beim Verbinden; Zuordnungen und Codes bleiben erhalten. |
| Trennen | Entfernt die Verbindung, siehe unten. |

### Verbindung trennen

Trennen entfernt die PIN-Codes, die LeoFlex auf die Schlösser dieser Verbindung geschrieben hat, und löscht in LeoFlex
die Schlösser, Zuordnungen, Codes und Aufträge der Verbindung. Gäste und Personal kommen mit diesen Codes danach nicht
mehr hinein.

1. Im Menü der Karte „Trennen“ anklicken.
2. Die Frage „Sind Sie sicher, dass Sie diese Verbindung trennen möchten?“ mit „Trennen“ bestätigen.
3. Im Dialog „Verbindung trennen bestätigen“ „Code anfordern“ anklicken. LeoFlex sendet einen sechsstelligen
   Einmalcode an die E-Mail-Adresse des angemeldeten Benutzers.
4. Den Code eingeben und „Trennen“ anklicken.

Der Code gilt fünf Minuten und nur für diese eine Trennung. Gesperrte Einstellungen bleiben gesperrt. Lehnt der
Hersteller das Entfernen der Codes ab (etwa weil seine Anmeldung abgelaufen ist), bleibt die Verbindung bestehen; der
nächste Versuch braucht einen neuen Code.

## Konfiguration

Die Registerkarte „Konfiguration“ legt fest, wann Gastcodes entstehen und gelten und ob es Notfall- und
Housekeeping-Codes gibt. Die Registerkarte erscheint, sobald eine Verbindung besteht.

![Die Registerkarte „Konfiguration“: Rahmen 1 markiert „Code-Vorlaufzeit (Tage)“ mit dem Wert 2, Rahmen 2 „Freigabezeit am Anreisetag“ mit 15:00, Rahmen 3 „Deaktivierungszeit am Abreisetag“ mit 11:00, Rahmen 4 den eingeschalteten Schalter „Notfallcodes aktivieren“ mit Rotierung „jeden Monat“ darunter, Rahmen 5 den eingeschalteten Schalter „Housekeeping-Codes aktivieren“ mit „Housekeeping-Code läuft nie ab“ und der Schaltfläche „Housekeeping-Code anzeigen“.](bilder/configuration.png)

Es gibt keine Schaltfläche zum Speichern: LeoFlex speichert jede Änderung eine halbe Sekunde nach der Eingabe. Solange
gespeichert wird, dreht sich am geänderten Schalter ein Ladekreis.

| Nr. | Feld | Pflicht | Werte | Vorgabe | Bedeutung und Tipp |
| --- | --- | --- | --- | --- | --- |
| 1 | Code-Vorlaufzeit (Tage) | ja | 0 bis 30 | 4 | So viele Tage vor der Anreise schreibt LeoFlex den Gastcode auf das Schloss. Gültig wird er trotzdem erst zur Freigabezeit am Anreisetag. Liegt der Zeitpunkt schon in der Vergangenheit (Buchung kurz vor Anreise), schreibt LeoFlex den Code sofort. Tipp: 1 oder 2 Tage – dann bleibt Zeit, falls ein Schloss nicht erreichbar ist. |
| 2 | Freigabezeit am Anreisetag | ja | Uhrzeit HH:mm | 09:00 | Ab dieser Uhrzeit des Hotels öffnet der Gastcode am Anreisetag. Tipp: die Check-in-Zeit, z. B. 15:00. |
| 3 | Deaktivierungszeit am Abreisetag | ja | Uhrzeit HH:mm | 14:00 | Bis zu dieser Uhrzeit öffnet der Gastcode am Abreisetag; danach löscht LeoFlex ihn. Tipp: die Check-out-Zeit, z. B. 11:00, oder etwas später, damit der Gast noch an sein Gepäck kommt. |
| 4 | Notfallcodes aktivieren | – | an, aus | aus | Hält für jedes zugeordnete Schloss drei Notfallcodes bereit, für Zimmer und Allgemeinbereiche. Abzurufen unter „Zugangsverwaltung“ › „Notfallcode“ ([Codes](codes.md#notfallcodes)). |
| – | Notfallcode-Rotierung aktivieren | – | an, aus | an | Erscheint bei eingeschalteten Notfallcodes. An: LeoFlex ersetzt die Notfallcodes im gewählten Abstand. Aus: die Codes bleiben, bis die Rotierung wieder eingeschaltet wird. |
| – | Rotierung Notfallcodes | – | alle 24 Stunden, 72 Stunden, 7 Tage, 14 Tage, jeden Monat, alle 3 Monate, 6 Monate | alle 7 Tage | Abstand, in dem LeoFlex je Schloss drei neue Notfallcodes erzeugt. Die neuen stehen bereit, bevor die alten ablaufen. Tipp: 1 Monat; kürzer, wenn Notfallcodes oft herausgegeben werden. |
| 5 | Housekeeping-Codes aktivieren | – | an, aus | aus | Ein gemeinsamer Code für alle zugeordneten Schlösser des Hotels, für Reinigung und Haustechnik. |
| – | Housekeeping-Code läuft nie ab | – | an, aus | an | An: der Code bleibt gleich. Aus: LeoFlex ersetzt ihn im gewählten Abstand. |
| – | Rotierung Housekeeping-Code | – | wie bei den Notfallcodes | alle 6 Monate | Erscheint, wenn „Housekeeping-Code läuft nie ab“ aus ist. Der alte Code gilt bis zum Ende seiner Frist, der neue steht vorher bereit. Tipp: bei Personalwechsel kürzer wählen. |

„Housekeeping-Code anzeigen“ öffnet den aktuellen Code mit „Gültig bis“. Fährt die Maus über die Ziffern, erscheint
ein Symbol zum Kopieren. Den Code zeigt LeoFlex auch bei gesperrten Einstellungen.

Geänderte Uhrzeiten und Vorlaufzeit gelten für Gastcodes, die LeoFlex danach plant. Bereits geplante und geschriebene
Codes behalten ihre Zeiten; einzeln ändern lassen sie sich unter [Codes](codes.md#zutritt-bearbeiten). Ausschalten der
Notfall- oder Housekeeping-Codes entfernt diese Codes von den Schlössern.

## Einstellungen sperren und entsperren

Die Sperre schützt die Registerkarten „Mapping“ und „Konfiguration“ – das, was an den Türen etwas verändert. Die
Registerkarten „Verbindungen“ und „apaleo-Einbindung“ sind nicht gesperrt.

Beim ersten Besuch weist der Hinweis „Zum Schluss sperren“ auf die Schaltfläche hin. „Verstanden“ schließt ihn; er
erscheint in diesem Browser nicht wieder.

![Der Hinweis „Zum Schluss sperren“ unter der Schaltfläche „Einstellungen sperren“ mit der Schaltfläche „Verstanden“.](bilder/settings-lock-hint.png)

### Sperren

1. Auf der Registerkarte „Mapping“ oder „Konfiguration“ rechts oben „Einstellungen sperren“ anklicken.
2. LeoFlex speichert offene Änderungen und meldet „Die Einstellungen sind gesperrt.“

Die Felder sind danach ausgegraut. Statt „Einstellungen sperren“ steht „Entsperren“ in der Kopfzeile (Rahmen 1), über
den Feldern ein Hinweis (Rahmen 2).

![Gesperrte Einstellungen: Rahmen 1 markiert die Schaltfläche „Entsperren“ rechts oben, Rahmen 2 den Hinweis „Diese Einstellungen sind gesperrt und lassen sich nicht bearbeiten …“.](bilder/settings-locked.png)

### Entsperren

1. „Entsperren“ anklicken.
2. Den Warnhinweis im Dialog „Smart-Lock-Einstellungen entsperren“ lesen und „Code anfordern“ anklicken.
3. LeoFlex sendet einen sechsstelligen Code an die E-Mail-Adresse des angemeldeten Benutzers; der Dialog nennt sie
   gekürzt.
4. Den Code eingeben und „Jetzt entsperren“ anklicken.

![Der Dialog „Smart-Lock-Einstellungen entsperren“ mit dem Hinweis „Ein sechsstelliger Code wurde an l***@example.com gesendet.“, sechs Eingabefeldern für den Code, der Restgültigkeit, „Keinen Code erhalten?“ und den Schaltflächen „Abbrechen“ und „Jetzt entsperren“.](bilder/settings-unlock-code.png)

Der Code gilt fünf Minuten. „Neuen Code anfordern“ steht nach einer Minute bereit. Nach dem Entsperren bleiben die
Einstellungen offen, bis jemand sie wieder sperrt.

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Kein Smart-Lock-Provider konfiguriert“ | LeoFlex bietet für das Hotel gerade keinen Hersteller an. | Den LeoFlex-Support informieren ([Supportanfrage senden](../help/support-request.md)). |
| „Die Verbindung zu NUKI konnte nicht gestartet werden.“ (oder Tedee, Seam) | LeoFlex erreicht die Anmeldeseite des Herstellers nicht. | Später erneut versuchen; bleibt es, Support anfragen. |
| „Die manuelle Verbindung zu NUKI konnte nicht hergestellt werden.“ | Das API-Token ist falsch, abgelaufen oder ihm fehlen Berechtigungen. | In Nuki Web ein neues Token mit allen fünf Berechtigungen erzeugen und erneut einfügen. |
| „Bitte hinterlegen Sie einen NUKI API-Token.“ | Das Feld „NUKI API-Token“ ist leer. | Das Token einfügen. |
| „Diese Anmeldung wurde in einem anderen Browser gestartet. Es wurde nichts verbunden. …“ | Der Anmeldelink des Herstellers wurde in einem anderen Browser geöffnet als dem, in dem die Verbindung begann. | Die Verbindung im selben Browser neu starten. |
| „Dieser Anmeldelink ist abgelaufen oder wurde schon verwendet. Es wurde nichts verbunden. …“ | Der Link ist älter als 30 Minuten oder wurde schon benutzt. | Die Verbindung neu starten. |
| „Neu verbinden erforderlich“ auf einer Karte | Die Anmeldung beim Hersteller ist abgelaufen. | Im Menü der Karte „Neu verbinden“. |
| „Die Verbindung konnte nicht synchronisiert werden.“ | Der Hersteller hat nicht geantwortet. | Später erneut synchronisieren. |
| „Bitte geben Sie eine gültige Uhrzeit im Format HH:mm ein.“ | Eine Uhrzeit ist unvollständig. | Die Uhrzeit vollständig eingeben, z. B. 15:00. |
| „Einstellungen konnten nicht gespeichert werden.“ | Die Einstellungen sind inzwischen gesperrt, oder die Verbindung zu LeoFlex ist unterbrochen. | Seite neu laden; wenn gesperrt, entsperren. |
| „Der Entsperrcode konnte nicht bestätigt werden.“ | Code falsch oder abgelaufen. Nach fünf falschen Eingaben ist der Code gesperrt. | „Neuen Code anfordern“. |

## Was diese Funktion nicht tut

- Sie legt keine Schlösser beim Hersteller an und koppelt kein Keypad; das geschieht in der App des Herstellers.
- Sie bucht kein Smart-Hosting-Abo bei Nuki. Den Bestelllink je Schloss zeigt die [Zuordnung](mapping.md).
- Sie ändert keine Codes, die das Hotel selbst in der App des Herstellers angelegt hat. LeoFlex verwaltet nur Codes,
  deren Name mit `LF_` beginnt.

## Verwandte Seiten

- [Zuordnung](mapping.md) – der nächste Schritt nach dem Verbinden
- [Codes](codes.md) – was die Konfiguration an den Codes bewirkt
- [Status](status.md) – ob die Verbindungen arbeiten
- [Benachrichtigungen](../account/notifications.md) – Meldungen bei abgelaufener Verbindung oder gesperrten Einstellungen
