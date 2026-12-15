---
titel: Anmelden
kurzfassung: Mit dem apaleo-Konto im LeoFlex-Dashboard anmelden, die Meldungen der Anmeldeseite verstehen und sich wieder abmelden.
description: "Im LeoFlex-Dashboard mit dem apaleo-Konto anmelden: Ablauf, Dauer der Anmeldung, Meldungen und Fehlercodes der Anmeldeseite, Abmelden, Seiten in apaleo."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-12-14
---

# Anmelden

LeoFlex hat kein eigenes Passwort. Angemeldet wird mit dem Benutzer von apaleo: LeoFlex leitet zu apaleo weiter, apaleo
prüft Benutzername und Passwort und schickt den Browser zurück. Beim ersten Mal eines Accounts folgt danach das
[Onboarding](onboarding.md).

## Voraussetzungen

- Ein Benutzer in apaleo. Für das erste Anmelden eines Accounts ein Account-Administrator, siehe
  [Voraussetzungen](requirements.md).
- Cookies für `app.leoflex.io` und `api.leoflex.io` sind im Browser erlaubt.

## Schritte

1. `https://app.leoflex.io` öffnen. Ohne Anmeldung erscheint die Seite „Anmelden um fortzufahren“.
2. „Mit apaleo verbinden“ anklicken (Rahmen 1).

   ![Die Startseite „Anmelden um fortzufahren“ mit dem Logo von LeoFlex und apaleo. Rahmen 1 markiert die Schaltfläche „Mit apaleo verbinden“, Rahmen 2 die Schaltfläche „Noch kein LeoFlex Konto?“. Darunter „Probleme bei der Anmeldung? support@leoflex.io“.](bilder/sign-in-start.png)

3. Auf der Seite von apaleo mit Benutzername und Passwort anmelden. apaleo fragt jedes Mal nach dem Passwort, auch
   wenn der Browser schon bei apaleo angemeldet ist. So meldet sich an einem gemeinsam genutzten Computer nie der
   Benutzer an, der zuletzt dort gearbeitet hat.
4. Nur beim ersten Anmelden des Accounts: apaleo fragt, ob LeoFlex auf die Daten des Accounts zugreifen darf. Die
   Freigabe bestätigen. Diese Frage beantwortet nur ein Account-Administrator.

Rahmen 2, „Noch kein LeoFlex Konto?“, erklärt in einem Hinweis: Beim ersten Login mit apaleo startet automatisch das
Onboarding.

## Ergebnis

| Lage | Wohin die Anmeldung führt |
| --- | --- |
| Der Account hat das Onboarding abgeschlossen | Die Seite, die vor der Anmeldung geöffnet war, sonst das [Dashboard](dashboard.md). |
| Der Account ist neu bei LeoFlex | Das [Onboarding](onboarding.md). |
| Die Anmeldung scheitert | Die Seite „Die Anmeldung ist fehlgeschlagen“ mit Fehlercode, siehe unten. |

Die Anmeldung gilt, solange im Dashboard gearbeitet wird. Nach 8 Stunden ohne Aktivität und spätestens 24 Stunden nach
der Anmeldung endet sie. Der nächste Klick führt dann zu apaleo; nach der Anmeldung öffnet sich dieselbe Seite wieder.

## Häufige Fehler

Scheitert die Anmeldung, zeigt LeoFlex die Seite „Die Anmeldung ist fehlgeschlagen“. Der rote Kasten nennt oben den
Fehlercode, darunter die Ursache.

![Die Seite „Die Anmeldung ist fehlgeschlagen“ mit dem roten Kasten „E115“ und dem Text, dass nur ein apaleo Account-Admin das LeoFlex-Onboarding durchführen kann, darunter die Schaltfläche „Mit apaleo erneut anmelden“.](bilder/sign-in-error.png)

| Code | Meldung | Ursache | Abhilfe |
| --- | --- | --- | --- |
| `E115` | „Für dieses apaleo-Konto existiert noch kein LeoFlex-Konto. Nur ein apaleo Account-Admin kann das LeoFlex-Onboarding durchführen …“ | Der Account ist neu bei LeoFlex, der angemeldete Benutzer ist in apaleo kein Account-Administrator. | Einen Account-Administrator das Onboarding durchführen lassen. Danach kann sich jeder Benutzer anmelden. |
| `E107`, `account_suspended` | „Dieser Account ist gesperrt. Bitte wenden Sie sich an LeoFlex …“ | LeoFlex hat den Account gesperrt, oder der Account ist in apaleo gesperrt. | An `support@leoflex.io` schreiben. Eine neue Anmeldung hilft nicht. |
| `frontend_session_not_established` | „apaleo hat die Anmeldung zwar bestätigt, aber Ihr Browser hat danach keine LeoFlex-Sitzung gespeichert …“ | Der Browser hat das Anmelde-Cookie blockiert, meist durch eine Einstellung gegen Cookies oder einen Werbeblocker. | Cookies für `app.leoflex.io` und `api.leoflex.io` erlauben, dann „Mit apaleo erneut anmelden“. |
| `invalid_frontend_callback` | „Die Rückmeldung von apaleo war unvollständig oder ist abgelaufen. Bitte melden Sie sich erneut an.“ | Die Rückleitung von apaleo kam unvollständig an, etwa nach einem Klick auf „Zurück“ im Browser. | „Mit apaleo erneut anmelden“. |
| `E102` | „Die Anmeldung hat zu lange gedauert oder wurde bereits verwendet. Bitte melden Sie sich erneut an.“ | Zwischen dem Klick auf „Mit apaleo verbinden“ und der Rückkehr aus apaleo lagen mehr als 10 Minuten, oder die Rückleitung wurde ein zweites Mal geöffnet. | „Mit apaleo erneut anmelden“. |
| `E203` | „apaleo hat die Anmeldung nicht bestätigt. Bitte melden Sie sich erneut an.“ | apaleo hat die Anmeldung abgelehnt oder nicht beantwortet. | „Mit apaleo erneut anmelden“. Hilft das zweimal nicht, eine [Supportanfrage](../help/support-request.md) senden. |
| `frontend_auth_failed` | „Die Anmeldung konnte nicht abgeschlossen werden. Bitte melden Sie sich erneut an.“ | Ein anderer Fehler bei der Anmeldung. | „Mit apaleo erneut anmelden“. Hilft das zweimal nicht, eine [Supportanfrage](../help/support-request.md) senden. |
| `frontend_login_redirect_failed` | „Die Weiterleitung zu apaleo konnte nicht gestartet werden.“ | LeoFlex war beim Klick auf die Schaltfläche nicht erreichbar. | Internetverbindung prüfen, Seite neu laden, erneut versuchen. Den Zustand aller Dienste zeigt [status.leoflex.io](https://status.leoflex.io). |
| `frontend_bootstrap_failed` | „Die Verbindung zur API konnte nicht hergestellt werden.“ | Wie oben, schon beim Öffnen der Startseite. | Wie oben. |

„Mit apaleo erneut anmelden“ beginnt die Anmeldung von vorn. Weitere Codes erklärt [Fehlercodes](../help/error-codes.md).

## Abmelden

1. Rechts oben das Personen-Symbol anklicken.
2. „Von LeoFlex abmelden“ anklicken.

LeoFlex zeigt die Startseite mit der Meldung „Abmeldung erfolgreich“. Die Anmeldung bei apaleo selbst bleibt bestehen;
wer den Computer mit anderen teilt, meldet sich zusätzlich in apaleo ab.

## In apaleo

Einige Module zeigen eigene Seiten direkt in apaleo, etwa eine Registerkarte in der Reservierung oder einen Eintrag im
Menü. Dort meldet LeoFlex automatisch mit der Anmeldung von apaleo an; eine eigene Anmeldung gibt es nicht. Welche Seiten
das sind, steht im Kapitel des Moduls, z. B. [Messaging in apaleo](../messaging/apaleo-tab.md).

| Code | Meldung | Abhilfe |
| --- | --- | --- |
| `embedded_exchange_context_missing` | „Die Einbettung wurde ohne gültigen apaleo-Kontext geöffnet …“ | Die Seite in apaleo neu laden. Direkt im Browser lässt sie sich nicht öffnen. |
| `embedded_exchange_failed` | „Ihre apaleo-Anmeldung konnte für LeoFlex nicht bestätigt werden …“ | Die Seite in apaleo neu laden. Besteht das Problem weiter, den Account-Administrator fragen. |
| – | „apaleo UI Integration nicht aktiviert“ | Die Integration des Moduls ist in apaleo nicht eingerichtet. Das Kapitel des Moduls beschreibt, wie sie eingerichtet wird. |

## Was diese Funktion nicht tut

- Benutzer anlegen oder Passwörter ändern: das geschieht in apaleo.
- Zwischen apaleo-Accounts wechseln: wer mehrere Accounts betreut, meldet sich ab und mit dem anderen Benutzer neu an.

## Verwandte Seiten

- [Voraussetzungen](requirements.md) – was vor dem ersten Anmelden vorliegen muss
- [Onboarding](onboarding.md) – die erste Einrichtung nach dem ersten Anmelden
- [Die Oberfläche](interface.md) – Benutzermenü und Navigation
- [apaleo-Berechtigungen](../account/apaleo-permissions.md) – die apaleo-App jedes gebuchten Tarifs verbinden
