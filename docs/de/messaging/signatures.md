---
titel: Signaturen
kurzfassung: Die Signatur von Messaging anlegen – je Sprache und in drei Varianten (HTML für E-Mail, Text für Portale, WhatsApp), mit Platzhaltern für Hotel- und Firmenangaben und mit Bedingungen (Wenn/Sonst).
description: "Signaturen in Messaging: eine Signatur je Sprache als HTML für E-Mail, Text für Portale und WhatsApp, mit Platzhaltern für Hotelangaben und Bedingungen."
zielgruppe: anwender
bereich: frontend
sprache: de
stand: 2026-11-27
---

# Signaturen

Die Signatur steht unter jeder E-Mail, die ein Mitarbeiter aus dem Posteingang schreibt, und unter den Antworten
des KI-Concierge. Es gibt **eine Signatur für den ganzen Account**; Platzhalter füllen sie mit den Angaben des
Hotels, dem die Unterhaltung zugeordnet ist. So schreibt jedes Hotel mit eigener Adresse und Bankverbindung, ohne
eigene Signatur.

## Voraussetzungen

- Messaging ist gebucht; der Benutzer ist Account-Administrator.
- Für Hotelangaben in der Signatur: Firma, Adresse, Bank und Steuernummer sind beim Hotel in apaleo hinterlegt.

## Wo die Signatur verwendet wird

| Variante | Verwendet für |
| --- | --- |
| „HTML (E-Mail)“ | E-Mails von Mitarbeitern: Antworten und „Neue E-Mail“. Die Signatur steht schon im Antwortfeld. |
| „Text (OTA)“ | Antworten des KI-Concierge per E-Mail und über Portale; E-Mails von Mitarbeitern, wenn keine HTML-Variante besteht. |
| „WhatsApp“ | Antworten des KI-Concierge über WhatsApp. Fehlt sie, nimmt er die Textvariante. |

Der KI-Concierge hängt die Signatur nur an, wenn beim Kanal „Signatur senden“ eingeschaltet ist, siehe
[KI-Concierge](ai-concierge.md#kanale). In WhatsApp- und Portal-Antworten eines Mitarbeiters setzt der
Posteingang keine Signatur ein.

Die Sprache der Signatur ist die erkannte Sprache der Unterhaltung. Gibt es dafür keine Signatur, gilt die
„Rückfallsprache“. Im Antwortfeld lässt sich die Sprache unter „Übersetzungsoptionen“ › „Signatursprache“ wechseln.

## Signatur anlegen

1. Im Kontext „Account“ **Einstellungen › Messaging** öffnen, Reiter „Signatur“.
2. Oben die Sprache wählen, zum Beispiel „DE“ (Rahmen 1 im Bild).
3. Unter „Vorschau-Hotel“ ein Hotel wählen (Rahmen 3), damit die Vorschau dessen Angaben zeigt.
4. Variante „HTML (E-Mail)“ wählen (Rahmen 5).
5. Im Editor den Text schreiben. Platzhalter über das Symbol „Platzhalter“ (`{}`) einfügen, siehe unten.
6. Die Vorschau unter dem Editor prüfen.
7. Für jede weitere Sprache Schritt 2 bis 6 wiederholen, oder die Übersetzung LeoFlex überlassen (Rahmen 4).
8. Oben rechts „Speichern“ anklicken.

![Der Reiter „Signatur“. Rahmen 1 markiert die Sprachen „DE“ und „EN“ mit dem Plus für weitere Sprachen, Rahmen 2 das Feld „Rückfallsprache“ mit „Deutsch“, Rahmen 3 das Feld „Vorschau-Hotel“ mit „Alpenblick Innsbruck“, Rahmen 4 die Schalter „Signaturversionen automatisch erzeugen“ und „Signaturen automatisch übersetzen“, Rahmen 5 die Varianten „HTML (E-Mail)“, „Text (OTA)“ und „WhatsApp“. Darunter der Editor mit Platzhaltern und die Vorschau mit Lena Moser, Alpenblick Innsbruck.](bilder/signature-editor.png)

Die Meldung „Signatur gespeichert.“ bestätigt das Speichern. Die Signatur braucht keinen Einmalcode.

## Felder

| Feld | Werte | Vorgabe | Bedeutung |
| --- | --- | --- | --- |
| Sprachen (Rahmen 1) | „DE“, „EN“ und hinzugefügte | DE, EN | Für welche Sprache gerade bearbeitet wird. DE und EN gibt es immer. „+“ („Sprache hinzufügen“) fügt Französisch, Italienisch, Spanisch, Niederländisch, Portugiesisch, Polnisch, Tschechisch, Ungarisch, Russisch oder Chinesisch hinzu; „×“ („Sprache entfernen“) entfernt die gewählte. |
| „Rückfallsprache“ (Rahmen 2) | eine der Sprachen | Englisch | Gilt, wenn es für die Sprache des Gastes keine Signatur gibt. |
| „Vorschau-Hotel“ (Rahmen 3) | „Konto (ohne Hotel)“ oder ein Hotel | Konto | Nur für die Vorschau: wessen Angaben die Platzhalter füllen. Beim Senden gilt immer das Hotel der Unterhaltung. |
| „Signaturversionen automatisch erzeugen“ (Rahmen 4) | an/aus | an | Beim Speichern füllt LeoFlex leere Varianten „Text (OTA)“ und „WhatsApp“ aus der HTML-Variante derselben Sprache. |
| „Signaturen automatisch übersetzen“ (Rahmen 4) | an/aus | an | Beim Speichern übersetzt LeoFlex fehlende Sprachen aus einer vorhandenen. Platzhalter und Bedingungen bleiben unverändert. Ausgegraut, wenn kein Übersetzungsdienst bereitsteht. |
| Variante (Rahmen 5) | „HTML (E-Mail)“, „Text (OTA)“, „WhatsApp“ | HTML | Welche Variante bearbeitet wird. |

Wer die Variante „Text (OTA)“ oder „WhatsApp“ zum ersten Mal öffnet, findet sie aus der HTML-Variante
vorbefüllt. Eine selbst bearbeitete Variante überschreibt LeoFlex nicht; „Signatur aus der HTML-Version erstellen“
erzeugt sie bewusst neu. Ist die gewählte Variante in der gewählten Sprache leer, bietet „Signatur aus anderer
Sprache übersetzen“ an, sie aus einer „Quellsprache“ zu übersetzen.

| Variante | Editor |
| --- | --- |
| HTML (E-Mail) | Fett, kursiv, unterstrichen, Listen, Links, Emojis |
| Text (OTA) | nur Text; Portale zeigen keine Formatierung |
| WhatsApp | Fett, kursiv, durchgestrichen, Code – was WhatsApp darstellt |

## Platzhalter

Das Symbol „Platzhalter“ (`{}`) im Editor öffnet die Liste. Unter jedem Platzhalter steht der Wert, den er mit dem
gewählten Vorschau-Hotel annimmt. Ein Klick fügt ihn an der Stelle des Cursors ein, etwa `{propertyName}`.

![Die geöffnete Liste „Platzhalter“: oben „Bedingung (Wenn/Sonst)“, darunter „Name des Nutzers“ mit Lena Moser, „E-Mail des Nutzers“, „Kontoname“ mit Alpenblick Hotels GmbH, „Unterkunftsname“ mit Alpenblick Innsbruck, „Firmenname“, „Geschäftsführung“, „Handelsregistereintrag“, „Adresse“ und „PLZ“.](bilder/signature-placeholders.png)

| Platzhalter | Im Text | Wert |
| --- | --- | --- |
| „Name des Nutzers“ | `{userName}` | Der Mitarbeiter, der sendet. Bei Antworten der KI: was unter „Name in der Signatur“ eingestellt ist, siehe [KI-Concierge](ai-concierge.md#erweiterte-einstellungen). |
| „E-Mail des Nutzers“ | `{userEmail}` | Seine E-Mail-Adresse. Bei Antworten der KI leer. |
| „Kontoname“ | `{accountName}` | Der Name des apaleo-Accounts. |
| „Unterkunftsname“ | `{propertyName}` | Das Hotel der Unterhaltung; leer, wenn keines zugeordnet ist. |
| „Firmenname“ | `{companyName}` | aus apaleo, Angaben des Hotels |
| „Geschäftsführung“ | `{managingDirectors}` | aus apaleo |
| „Handelsregistereintrag“ | `{commercialRegisterEntry}` | aus apaleo |
| „Adresse“, „PLZ“, „Stadt“, „Land“ | `{addressLine1}`, `{postalCode}`, `{city}`, `{country}` | aus apaleo |
| „IBAN“, „BIC“, „Bank“ | `{iban}`, `{bic}`, `{bankName}` | aus apaleo |
| „Steuernummer / USt-IdNr.“ | `{taxId}` | aus apaleo |

Alle Angaben ab „Firmenname“ gibt es nur, wenn die Unterhaltung einem Hotel zugeordnet ist. Ohne Hotel bleiben sie
leer; eine Bedingung fängt das ab. Einen unbekannten Platzhalter (Tippfehler) lässt LeoFlex unverändert stehen,
damit er auffällt.

## Bedingung einfügen

Eine Bedingung zeigt einen Teil der Signatur nur, wenn ein Platzhalter einen Wert hat oder die Unterhaltung einem
Hotel gehört. Typisch: mit Hotel dessen Name, ohne Hotel der Name des Unternehmens.

1. Im Editor den Cursor an die Stelle setzen.
2. „Platzhalter“ (`{}`) anklicken, dann „Bedingung (Wenn/Sonst)“.
3. Unter „Platzhalter“ wählen, wovon es abhängt, zum Beispiel „Unterkunftsname“.
4. Unter „Bedingung“ wählen, wann es zutrifft, zum Beispiel „ist gesetzt“.
5. In „Dann anzeigen“ schreiben, was in diesem Fall erscheint; in „Sonst anzeigen (optional)“, was sonst erscheint.
   Beide Felder nehmen weitere Platzhalter und weitere Bedingungen auf.
6. „Einfügen“ anklicken.

![Der Dialog „Bedingung einfügen“ mit dem Feld „Platzhalter“ (Unterkunftsname), dem Feld „Bedingung“ (ist gesetzt), dem Editor „Dann anzeigen“ und darunter „Sonst anzeigen (optional)“; unten „Abbrechen“ und „Einfügen“.](bilder/signature-condition.png)

Im Editor steht danach zum Beispiel `{if:propertyName}{propertyName}{else}{accountName}{/if}`.

| Feld | Werte | Bedeutung |
| --- | --- | --- |
| „Platzhalter“ | jeder Platzhalter oder „Typ (Konto/Hotel)“ | Wovon die Bedingung abhängt. |
| „Trifft zu bei“ | „Konto (kein Hotel zugeordnet)“, „Hotel“ | Nur bei „Typ (Konto/Hotel)“: ob die Unterhaltung einem Hotel gehört. |
| „Bedingung“ | „ist gesetzt“, „ist nicht gesetzt (leer)“, „ist gleich“, „ist nicht gleich“, „entspricht Muster (Regex)“ | Wann der Teil „Dann anzeigen“ erscheint. |
| „Vergleichswert“ | Text | Bei „ist gleich“ und „ist nicht gleich“; Groß- und Kleinschreibung zählt nicht. |
| „Muster“ | regulärer Ausdruck | Bei „entspricht Muster (Regex)“. „Regex-Editor“ öffnet eine Hilfe mit Beispielen („Beginnt mit „Hotel"“, „Postleitzahl (4 Ziffern)“ …) und einem Testfeld, das „Trifft zu“ oder „Trifft nicht zu“ meldet. Hier zählt Groß- und Kleinschreibung. |
| „Dann anzeigen“ | Text mit Platzhaltern | Erscheint, wenn die Bedingung zutrifft. |
| „Sonst anzeigen (optional)“ | Text mit Platzhaltern | Erscheint, wenn sie nicht zutrifft. Leer: es erscheint nichts. |

### Beispiele

| Ziel | Bedingung |
| --- | --- |
| Hotelname, sonst Firmenname | `{if:propertyName}{propertyName}{else}{accountName}{/if}` |
| Bankverbindung nur, wenn eine IBAN hinterlegt ist | `{if:iban}IBAN {iban} · BIC {bic}{/if}` |
| Eigener Satz für Salzburg | `{if:propertyName=Alpenblick Salzburg}Wir freuen uns auf Sie in Salzburg.{/if}` |
| Firmenangaben nur bei Hotel-Unterhaltungen | Platzhalter „Typ (Konto/Hotel)“, „Trifft zu bei“ „Hotel“ |

## Häufige Fehler

| Meldung | Ursache | Abhilfe |
| --- | --- | --- |
| „Signatur konnte nicht gespeichert werden.“ | Das Speichern ist fehlgeschlagen. | Erneut speichern; bleibt es, eine [Supportanfrage senden](../help/support-request.md). |
| „Übersetzen fehlgeschlagen.“ | Der Übersetzungsdienst hat nicht geantwortet. Die Eingaben werden trotzdem gespeichert. | Die fehlende Sprache später übersetzen lassen oder selbst schreiben. |
| Platzhalter bleiben in der Vorschau leer | „Vorschau-Hotel“ steht auf „Konto (ohne Hotel)“, oder die Angabe fehlt in apaleo. | Ein Hotel wählen; die Angabe in apaleo nachtragen. |
| `{propertName}` steht wörtlich in der Mail | Tippfehler im Platzhalter. | Den Platzhalter über die Liste neu einfügen. |

## Was diese Funktion nicht tut

- Eine eigene Signatur je Mitarbeiter oder je Hotel gibt es nicht; die Unterschiede entstehen über Platzhalter und
  Bedingungen.
- Bilder lassen sich nicht hochladen.
- Die Signatur des Channel Managers eines Hotels ist eine eigene Einstellung und wird hier nicht verwaltet.

## Verwandte Seiten

- [Unterhaltung](conversation.md#signatur-in-der-antwort) – die Signatur im Antwortfeld
- [KI-Concierge](ai-concierge.md) – „Signatur senden“ und „Name in der Signatur“
- [Einstellungen](settings.md) – die übrigen Reiter
