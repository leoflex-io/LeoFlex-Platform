---
title: Signatures
summary: Setting up the Messaging signature – per language and in three variants (HTML for e-mail, text for portals, WhatsApp), with placeholders for hotel and company details and with conditions (if/else).
description: "Messaging signatures: one signature per language as HTML for e-mail, text for portals and WhatsApp, with placeholders for hotel details and conditions."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Signatures

The signature is below every e-mail a staff member writes from the inbox, and below the replies of the AI concierge.
There is **one signature for the whole account**; placeholders fill it with the details of the hotel the conversation
is assigned to. That way every hotel writes with its own address and bank details without a signature of its own.

## Prerequisites

- Messaging is booked; the user is an account administrator.
- For hotel details in the signature: company, address, bank and tax number are stored for the hotel in apaleo.

## Where the signature is used

| Variant | Used for |
| --- | --- |
| "HTML (e-mail)" | E-mails from staff: replies and "New e-mail". The signature is already in the reply field. |
| "Text (OTA)" | Replies of the AI concierge by e-mail and through portals; e-mails from staff when there is no HTML variant. |
| "WhatsApp" | Replies of the AI concierge via WhatsApp. If it is missing, the AI concierge takes the text variant. |

The AI concierge only appends the signature when "Send signature" is switched on for the channel, see
[AI concierge](ai-concierge.md#channels). In WhatsApp and portal replies of a staff member the inbox inserts no
signature.

The language of the signature is the detected language of the conversation. If there is no signature for it, the
"Fallback language" applies. In the reply field the language can be changed under "Translation options" ›
"Signature language".

## Setting up the signature

1. In the "Account" context, open **Settings › Messaging**, tab "Signature".
2. At the top, choose the language, for example "EN" (frame 1 in the picture).
3. Under "Preview hotel", choose a hotel (frame 3) so that the preview shows its details.
4. Choose the "HTML (e-mail)" variant (frame 5).
5. Write the text in the editor. Insert placeholders with the "Placeholders" icon (`{}`), see below.
6. Check the preview below the editor.
7. Repeat steps 2 to 6 for each further language, or leave the translation to LeoFlex (frame 4).
8. Click "Save" at the top right.

![The "Signature" tab. Frame 1 marks the languages "DE" and "EN" with the plus for further languages, frame 2 the "Fallback language" field with "English", frame 3 the "Preview hotel" field with "Alpenblick Innsbruck", frame 4 the switches "Generate signature versions automatically" and "Translate signatures automatically", frame 5 the variants "HTML (e-mail)", "Text (OTA)" and "WhatsApp". Below that the editor with placeholders and the preview with Lena Moser, Alpenblick Innsbruck.](bilder/signature-editor.png)

The message "Signature saved." confirms the save. The signature needs no one-time code.

## Fields

| Field | Values | Default | Meaning |
| --- | --- | --- | --- |
| Languages (frame 1) | "DE", "EN" and added ones | DE, EN | Which language is being edited. DE and EN always exist. "+" ("Add language") adds French, Italian, Spanish, Dutch, Portuguese, Polish, Czech, Hungarian, Russian or Chinese; "×" ("Remove language") removes the chosen one. |
| "Fallback language" (frame 2) | one of the languages | English | Applies when there is no signature for the guest's language. |
| "Preview hotel" (frame 3) | "Account (no hotel)" or a hotel | Account | Only for the preview: whose details fill the placeholders. When sending, the hotel of the conversation always applies. |
| "Generate signature versions automatically" (frame 4) | on/off | on | On saving, LeoFlex fills empty "Text (OTA)" and "WhatsApp" variants from the HTML variant of the same language. |
| "Translate signatures automatically" (frame 4) | on/off | on | On saving, LeoFlex translates missing languages from an existing one. Placeholders and conditions stay unchanged. Greyed out when no translation service is available. |
| Variant (frame 5) | "HTML (e-mail)", "Text (OTA)", "WhatsApp" | HTML | Which variant is being edited. |

The first time the "Text (OTA)" or "WhatsApp" variant is opened, it is prefilled from the HTML variant. LeoFlex does
not overwrite a variant you edited yourself; "Generate signature from the HTML version" regenerates it on purpose. If
the chosen variant is empty in the chosen language, "Translate signature from another language" offers to translate
it from a "Source language".

| Variant | Editor |
| --- | --- |
| HTML (e-mail) | Bold, italic, underline, lists, links, emojis |
| Text (OTA) | Text only; portals show no formatting |
| WhatsApp | Bold, italic, strikethrough, code – what WhatsApp displays |

## Placeholders

The "Placeholders" icon (`{}`) in the editor opens the list. Below each placeholder is the value it takes with the
chosen preview hotel. A click inserts it at the cursor position, for example `{propertyName}`.

![The open "Placeholders" list: at the top "Condition (if/else)", below it "User name" with Lena Moser, "User e-mail", "Account name" with Alpenblick Hotels GmbH, "Property name" with Alpenblick Innsbruck, "Company name", "Managing directors", "Commercial register entry", "Address" and "Postal code".](bilder/signature-placeholders.png)

| Placeholder | In the text | Value |
| --- | --- | --- |
| "User name" | `{userName}` | The staff member who sends. For replies of the AI: what is set under "Name in the signature", see [AI concierge](ai-concierge.md#advanced-settings). |
| "User e-mail" | `{userEmail}` | Their e-mail address. Empty for replies of the AI. |
| "Account name" | `{accountName}` | The name of the apaleo account. |
| "Property name" | `{propertyName}` | The hotel of the conversation; empty if none is assigned. |
| "Company name" | `{companyName}` | From apaleo, details of the hotel |
| "Managing directors" | `{managingDirectors}` | From apaleo |
| "Commercial register entry" | `{commercialRegisterEntry}` | From apaleo |
| "Address", "Postal code", "City", "Country" | `{addressLine1}`, `{postalCode}`, `{city}`, `{country}` | From apaleo |
| "IBAN", "BIC", "Bank" | `{iban}`, `{bic}`, `{bankName}` | From apaleo |
| "Tax ID / VAT ID" | `{taxId}` | From apaleo |

All details from "Company name" on only exist when the conversation is assigned to a hotel. Without a hotel they stay
empty; a condition handles that. LeoFlex leaves an unknown placeholder (a typo) unchanged so that it stands out.

## Inserting a condition

A condition shows part of the signature only when a placeholder has a value or the conversation belongs to a hotel.
Typical: with a hotel its name, without a hotel the company name.

1. Place the cursor in the editor.
2. Click "Placeholders" (`{}`), then "Condition (if/else)".
3. Under "Placeholder", choose what it depends on, for example "Property name".
4. Under "Condition", choose when it applies, for example "is set".
5. In "Then show", write what appears in that case; in "Otherwise show (optional)", what appears otherwise. Both
   fields accept further placeholders and further conditions.
6. Click "Insert".

![The "Insert condition" dialog with the "Placeholder" field (Property name), the "Condition" field (is set), the "Then show" editor and below it "Otherwise show (optional)"; at the bottom "Cancel" and "Insert".](bilder/signature-condition.png)

The editor then shows, for example, `{if:propertyName}{propertyName}{else}{accountName}{/if}`.

| Field | Values | Meaning |
| --- | --- | --- |
| "Placeholder" | any placeholder or "Type (account/hotel)" | What the condition depends on. |
| "Applies when" | "Account (no hotel assigned)", "Hotel" | Only with "Type (account/hotel)": whether the conversation belongs to a hotel. |
| "Condition" | "is set", "is not set (empty)", "equals", "does not equal", "matches pattern (regex)" | When the "Then show" part appears. |
| "Comparison value" | Text | With "equals" and "does not equal"; upper and lower case do not matter. |
| "Pattern" | regular expression | With "matches pattern (regex)". "Regex editor" opens a help with examples ("Starts with "Hotel"", "Postal code (4 digits)" …) and a test field that reports "Matches" or "No match". Here upper and lower case matter. |
| "Then show" | Text with placeholders | Appears when the condition applies. |
| "Otherwise show (optional)" | Text with placeholders | Appears when it does not apply. Empty: nothing appears. |

### Examples

| Goal | Condition |
| --- | --- |
| Hotel name, otherwise company name | `{if:propertyName}{propertyName}{else}{accountName}{/if}` |
| Bank details only when an IBAN is stored | `{if:iban}IBAN {iban} · BIC {bic}{/if}` |
| A sentence of its own for Salzburg | `{if:propertyName=Alpenblick Salzburg}We look forward to welcoming you in Salzburg.{/if}` |
| Company details only in hotel conversations | Placeholder "Type (account/hotel)", "Applies when" "Hotel" |

## Common errors

| Message | Cause | Solution |
| --- | --- | --- |
| "The signature could not be saved." | Saving failed. | Save again; if it remains, [send a support request](../help/support-request.md). |
| "Translation failed." | The translation service did not answer. Your entries are saved anyway. | Have the missing language translated later or write it yourself. |
| Placeholders stay empty in the preview | "Preview hotel" is set to "Account (no hotel)", or the detail is missing in apaleo. | Choose a hotel; add the detail in apaleo. |
| `{propertName}` appears literally in the mail | Typo in the placeholder. | Insert the placeholder again from the list. |

## What this function does not do

- There is no signature of its own per staff member or per hotel; the differences come from placeholders and
  conditions.
- Pictures cannot be uploaded.
- The signature of a hotel's Channel Manager is a separate setting and is not managed here.

## Related pages

- [Conversation](conversation.md#signature-in-the-reply) – the signature in the reply field
- [AI concierge](ai-concierge.md) – "Send signature" and "Name in the signature"
- [Settings](settings.md) – the other tabs
