---
title: AI concierge
summary: Setting up the AI concierge – account settings with tone of voice, channels, greeting, FAQ and advanced settings, then per hotel hotel knowledge, services with booking period, actions and permissions and instructions of its own; finally locking the settings.
description: "Set up the LeoFlex AI concierge: tone of voice, channels, greeting, FAQ, then hotel knowledge, services, actions and instructions per hotel; locking."
audience: users
area: frontend
language: en
updated: 2026-12-16
---

# AI concierge

The AI concierge answers guest messages via WhatsApp, e-mail and the portals. It reads reservations, availability
and prices live from apaleo and answers from what the hotel has stored; it invents nothing. What it cannot settle
itself, it hands to the team.

The settings are in two places:

| Level | What is there | Where |
| --- | --- | --- |
| Account | How the AI concierge writes, on which channels it answers, greeting, frequent questions, what it may do across the account | "Account" context, **Settings › Messaging**, tab "AI concierge" |
| Hotel | Knowledge about the hotel, services, actions and permissions, instructions of its own | Context of the hotel, **Settings › AI concierge** |

## Prerequisites

- Messaging with the "AI Concierge" plan. Without it the tab says "The AI concierge is not booked on this account."
- The user is an account administrator.
- At least one connection is set up, see [Settings](settings.md).
- For door codes: the Smart Locks module is active for the hotel.

## Account settings

1. In the "Account" context, open **Settings › Messaging**, tab "AI concierge".
2. Switch on "AI concierge active" (frame 1).
3. Open and fill in the sections (frame 2).
4. Click "Save" (frame 4). "AI settings saved." confirms it.

![The "AI concierge" tab in the "Account" context. Frame 1 marks the switch "AI concierge active", frame 2 the sections "Name and introduction" (open, with "Lea", "Female" and "Alpenblick Hotels"), "Tone of voice", "Channels", "Greeting", "Frequently asked questions (FAQ)" and "Advanced settings", frame 3 the "Hotels" list with Alpenblick Innsbruck ("configured") and Alpenblick Salzburg ("default"), frame 4 the buttons "Save" and "Lock settings".](bilder/ai-account.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | "AI concierge active" | The main switch. Off: the AI answers nowhere, whatever the channels say. Default: off. |
| 2 | Sections | The settings for the whole account, see below. |
| 3 | "Hotels" | For each hotel its state and "Open settings", see [Settings of a hotel](#settings-of-a-hotel). |
| 4 | "Save", "Lock settings" | Saves all sections; locks the settings, see [Locking the settings](#locking-the-settings). |

Leaving the tab with unsaved changes asks first, see [Settings](settings.md#unsaved-changes).

### Name and introduction

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| "Concierge name" | no | Text | – | The name the AI introduces itself with, for example "Lea". Empty: it introduces itself through the hotel. |
| "Gender" | yes | "Neutral", "Female", "Male" | Neutral | How the AI refers to itself in German: "die virtuelle Assistenz", "die virtuelle Assistentin", "der virtuelle Assistent". In English it is always "the virtual assistant". |
| "Company name" | no | Text | the account name from apaleo | Applies while a conversation is assigned to no hotel. Empty: the AI names no company. |

The box "How the AI introduces itself while no house is assigned" shows the sentence the AI introduces itself with,
for example "Hello! I am Lea, the virtual assistant of Alpenblick Hotels. How can I help?". When the conversation is
assigned to a hotel, the AI names the hotel instead.

### Tone of voice

![The "Tone of voice" section with "Form of address" (Formal), "Tone" (Friendly), "Emojis" (Sparingly), "Reply length" (Balanced) and "Default language" (English).](bilder/ai-persona.png)

| Field | Values | Default | Meaning |
| --- | --- | --- | --- |
| "Form of address" | "Formal", "Informal" | Formal | How the AI addresses the guest, in languages that make this distinction (German "Sie" or "du"). |
| "Tone" | "Matter-of-fact", "Friendly", "Very warm" | Friendly | How warm the replies sound. |
| "Emojis" | "None", "Sparingly", "Frequently" | Sparingly | How often the AI uses emojis. |
| "Reply length" | "Short", "Balanced", "Detailed" | Short | How detailed the replies are. "Short" suits WhatsApp, "Balanced" e-mail. |
| "Default language" | "German", "English" | German | Only the fallback when the guest's language cannot be recognized. Otherwise the AI always answers in the guest's language. |

Honesty, no invented details and the guest's language are built in and cannot be switched off.

### Channels

![The "Channels" section: WhatsApp "Send automatically" with "Send signature" off, E-mail and "OTA (Booking.com, Airbnb, …)" each "Prepare a draft" with "Send signature" on.](bilder/ai-channels.png)

Per channel (WhatsApp, E-mail, "OTA (Booking.com, Airbnb, …)"):

| Field | Values | Default | Meaning |
| --- | --- | --- | --- |
| Reply mode | "Send automatically", "Prepare a draft", "Do not reply" | Send automatically | "Send automatically": the AI sends its reply itself. "Prepare a draft": the reply appears in the conversation as an "AI reply suggestion" and only goes out after "Send", see [Conversation](conversation.md#ai-reply-suggestion). "Do not reply": the AI stays silent on this channel. |
| "Send signature" | on/off | on | Appends the signature of the "Signature" tab to the AI's reply, on WhatsApp the WhatsApp variant, otherwise the text variant, see [Signatures](signatures.md). |

Tip for the start: set e-mail and portals to "Prepare a draft" and read the suggestions for a few days before the AI
sends itself.

### Greeting

| Field | Required | Limit | Meaning |
| --- | --- | --- | --- |
| "Greeting text" | no | 1,000 characters | How the AI opens a new conversation. Empty: the built-in greeting with name and introduction. |

### Frequently asked questions (FAQ)

Ready answers for questions that come up again and again. They apply to all hotels of the account.

1. Click "Add question".
2. Enter "Question" and "Answer", for example "Are dogs allowed?" and "Yes, in both hotels, €15 per night."
3. Order them with "Move up" and "Move down": if several entries fit, the upper one wins.
4. Save.

"Remove question" deletes an entry. LeoFlex discards rows without a question or without an answer when saving.
Without entries the AI answers from the hotel knowledge alone. If an answer applies to one hotel only, name the hotel
in the answer or write it into that hotel's [hotel knowledge](#hotel-knowledge).

### Advanced settings

These settings change what the AI may do. If in doubt, leave them unchanged.

![The "Advanced settings" section with "Custom instructions (system prompt)" ("For questions about excursions, mention the ski bus … Always pass complaints to the team."), the group "What the AI may do" with "Allow access to your own website" and "Allowed pages", "Details required before reserving" (Last name, First name, E-mail), the switch "Use the apaleo MCP", "Allowed link domains" (example.com), "Addresses the AI may write to" with two addresses and "Name in the signature" (The name of the assistant).](bilder/ai-advanced.png)

| Field | Values | Default | Meaning |
| --- | --- | --- | --- |
| "Custom instructions (system prompt)" | Text, up to 8,000 characters | – | Adds to the built-in rules for all hotels. The safety rules – prices only from apaleo, only allowed links, the format of the channel – cannot be overridden with it. |
| "Allow access to your own website" | on/off | off | The AI may read the pages under "Allowed pages" and answer from them, for example the menu or spa hours. |
| "Allowed pages" | full addresses | – | The AI reads only these pages. Enter an address and accept it with the Enter key. |
| "Details required before reserving" | "First name", "E-mail", "Phone", "Street / number", "Postal code", "City", "Country", "Date of birth", "Company" | Last name | The AI asks for these details before it creates a new reservation. If one is missing, it hands over to the team. The last name is always required because apaleo accepts no reservation without it; the AI always asks for children's ages. |
| "Use the apaleo MCP" | on/off | on | Live access to availability, prices and reservations in apaleo. Off: the AI answers only from the stored knowledge and cannot book anything. |
| "Allowed link domains" | Domains | – | Additional domains the AI may link to, for example your own website. Sub-domains are included. Payment links and other links from apaleo and a hotel's online booking link are always sent. LeoFlex removes any other link before sending and hands the conversation to the team. |
| "Addresses the AI may write to" | E-mail addresses | – | Only to these addresses does the AI pass something on to the team, for example a proof of payment to check. Empty: the AI writes to nobody; handovers only run through the conversation. |
| "Name in the signature" | "The name of the assistant", "The name of the hotel", "Custom text" | The name of the assistant | What appears for "User name" in the signature when the AI answers. "User e-mail" stays empty in AI replies. With "Custom text", "Sender name" appears (up to 200 characters), for example "Your Alpenblick team". Below it says "The signature will read: …". |

If "apaleo access missing" is shown at the switch "Use the apaleo MCP", the apaleo MCP is not connected. It is
connected under "Account" › ["apaleo permissions"](../account/apaleo-permissions.md#the-apaleo-mcp-ai-concierge), in
the row "apaleo MCP – AI Concierge".

### Hotels

"Hotels" lists every hotel of the account with its state:

| State | Meaning |
| --- | --- |
| "configured" | Settings of its own are stored for the hotel. |
| "default" | Nothing stored yet; the AI answers with the account settings and what apaleo provides. |
| "off" | "Assistant active for this hotel" is off. |

"Open settings" switches to the hotel's context and its settings.

## Settings of a hotel

What distinguishes one hotel from another is in the context of the hotel.

1. At the top left under "Context", choose the hotel (frame 1).
2. Open **Settings › AI concierge** (frame 2).

![The navigation in the context "Alpenblick Innsbruck". Frame 1 marks the "Context" field, frame 2 the entry "AI concierge" under "Settings".](bilder/ai-hotel-navigation.png)

![The "AI concierge" page of Alpenblick Innsbruck. Frame 1 marks "Copy settings from another hotel", frame 2 the switch "Assistant active for this hotel", frame 3 the field "Name shown to guests" (Alpenblick Innsbruck), frame 4 the sections "Hotel knowledge", "Services", "Actions & permissions" and "Advanced settings". Above them the introduction "Hello! I am Lea, the virtual assistant of Alpenblick Innsbruck. …".](bilder/ai-hotel.png)

| No. | Field | Meaning |
| --- | --- | --- |
| 1 | "Copy settings from another hotel" | Takes over instructions, hotel knowledge and switches of another hotel, see below. |
| 2 | "Assistant active for this hotel" | Off: the AI does not answer messages of this hotel; a staff member takes over. The settings are kept. Default: on. |
| 3 | "Name shown to guests" | The name the AI uses for the hotel. Empty: the name from apaleo. |
| 4 | Sections | Hotel knowledge, services, actions & permissions, advanced settings, see below. |

Save with "Save" at the top right. If the account setting "AI concierge active" is off, the top says "The AI
concierge is switched off at account level. While it is off there, it answers in no hotel." with "Open account
settings".

If the apaleo access is missing, "apaleo connection required" is shown above the sections: booking services,
upselling, payment links and new reservations cannot be switched on then. "Go to advanced settings" leads to the
switch "Use the apaleo MCP".

### Copying from another hotel

1. Click "Copy settings from another hotel".
2. Under "Copy from which hotel?", choose the hotel and click "Copy".
3. Check and save.

| Copied | Not copied |
| --- | --- |
| Instructions, short description, check-in, check-out, parking, public transport, house rules, the switches under "Services" and "Actions & permissions", "Name in the signature" | Name shown to guests, telephone number for guests, the individual services, early check-in and late check-out, online booking link, online pre-check-in link, the switch "Assistant active for this hotel" |

What is not copied belongs to exactly one hotel: another hotel's booking page would book the guest into the wrong
hotel.

### Hotel knowledge

![The "Hotel knowledge" section: at the top the "From apaleo" box with address, check-in from 15:00, check-out until 11:00, three room categories and the age category "Child (ages 0–12)", below it the fields "Short description", "Telephone number for guests", "Check-in", "Check-out", "Parking", "Public transport" and "House rules", all filled in.](bilder/ai-hotel-knowledge.png)

The "From apaleo" box shows what the AI reads directly from apaleo: address, "Check-in from", "Check-out until",
"Room categories" and "Age categories". Do not enter these details again; a change belongs in apaleo.

| Field | Limit | Meaning | Example |
| --- | --- | --- | --- |
| "Short description" | 2,000 characters | Location, facilities, special features. What is not written here, the AI cannot tell a guest. | "City hotel in the old town of Innsbruck, 42 rooms, roof terrace with a view of the Nordkette." |
| "Telephone number for guests" | Text | The AI gives this number when it hands a case to the team, for example when no door code can be sent. | "+43 512 000 00 10" |
| "Check-in" | Text | What applies beyond the time from apaleo. | "Front desk staffed around the clock." |
| "Check-out" | Text | The same for departure. | "Luggage can stay at the front desk until 6 pm." |
| "Parking" | Text | Where and how to park. | "Underground car park in the building, entrance Museumstraße, max. height 2.00 m." |
| "Public transport" | Text | Train, bus, walk. | "Main station 8 minutes on foot, tram 1." |
| "House rules" | Text | Smoking, quiet hours, pets. | "Non-smoking hotel. Quiet time from 10 pm." |

Tip: write short sentences with facts, no advertising. Do not enter prices for rooms and services; they come live
from apaleo.

### Services

The AI may book services for an existing reservation, for example breakfast, a parking space or the ski room. The list
shows every service of the hotel that is released in apaleo for direct sale (channel "IBE").

![The "Services" section. Frame 1 marks the switch "Allow booking extra services", frame 2 the service "Ski room with boot dryer" (code SKIR) with its switch, number 3 the fields "Bookable from" (2026-12-01) and "Bookable until" (2027-04-06), number 4 the "Description (optional)". Above it "Breakfast buffet" with a description and "Underground parking", below it "E-bike rental" and "Late check-out" switched off.](bilder/ai-hotel-services.png)

1. Switch on "Allow booking extra services" (frame 1).
2. Switch on each service the AI may offer (frame 2).
3. If needed, enter the period (number 3) and write a description (number 4).
4. Save.

| Field | Required | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| "Allow booking extra services" | – | on/off | off | Allows the AI to book services at all. Needs the apaleo access. |
| Switch of the service | – | on/off | off | The AI offers only services that are switched on. "Code" is the code of the service in apaleo. |
| "Bookable from" | no | Date | empty | First day on which the service is sold. |
| "Bookable until" | no | Date | empty | Last day on which the service is sold. |
| "Description (optional)" | no | Text | the description from apaleo | Replaces the description from apaleo in replies to the guest. |

#### The period "Bookable from" – "Bookable until"

What for: some services exist only in one season – ski room in winter, bike rental in summer, Christmas menu in
December. Without a period the AI would offer them all year.

| Entry | Effect |
| --- | --- |
| both empty | Bookable all year. |
| both set | The AI offers the service when the stay touches the period. It is booked only for the days inside the period; both days count. |
| only "Bookable from" | From this day, without an end. |
| only "Bookable until" | Up to this day. |
| "Bookable from" is after "Bookable until" | The service is never sold. |

Example: ski room from December 1, 2026 to April 6, 2027, stay from November 28 to December 3, 2026. The AI offers the
ski room and books it for December 1, 2 and 3. If the whole stay is outside, the AI says that the service is not available at the
moment. Even if the AI tries anyway, LeoFlex refuses the booking.

Tips:

- The dates are fixed calendar dates with a year. Enter the period again every year for the next season.
- Only set a period if the service really is not sold all year.
- If a service no longer exists at all, switch it off instead of setting a period in the past.

#### The description

The AI reads the description when it offers the service and passes it on to the guest in substance. It should hold
what a guest wants to know before booking:

| In | Not in |
| --- | --- |
| Times ("daily 7:00 to 10:30 am, Sundays until 11:00 am") | Prices – they come live from apaleo; a price in the text goes out of date |
| Location ("in the basement", "restaurant on the ground floor") | Promises the hotel cannot always keep |
| What is included ("one place per room", "boot dryer") | Advertising language |
| Conditions ("on request", "access with the room key card") | Details about other services |

Empty: the AI uses the description from apaleo.

#### What the AI does with it

1. It offers only services that are switched on, and only within their period.
2. It reads the price live from apaleo.
3. It books only after the guest has agreed, and only for an existing reservation.

### Actions & permissions

![The "Actions & permissions" section: at the top "Early check-in & late check-out" with "Early check-in service" (empty) and "Late check-out service" (Late check-out, "Book directly"), below it the switches "Allow upselling", "Allow sending payment links" and "Allow new reservations", the field "Online booking link" with the placeholders and an example, the switches "Allow sending the door code" (on) and "Allow sending the emergency code" (off) and the field "Online pre-check-in link".](bilder/ai-hotel-actions.png)

Each switch allows the AI one action. When it is off, the AI still answers the question; it just does not act itself.

| Field | Default | Meaning |
| --- | --- | --- |
| "Early check-in service", "Late check-out service" | empty | The service in apaleo that represents an early check-in or late check-out. It must be created in apaleo and released for the "IBE" channel. |
| "Early check-in", "Late check-out" | Do not offer; with a service chosen "Offer only" | "Do not offer": do not mention it. "Offer only": offer it, pass the interest to the team. "Book directly": book in apaleo as soon as the guest agrees. "Hand to the team": every request goes to the team. Only selectable once a service is chosen. |
| "Allow upselling" | off | The AI may suggest a higher room category or suitable services on its own when it fits the request. |
| "Allow sending payment links" | off | The AI may send a payment link from apaleo. LeoFlex sends payment links from apaleo regardless of the allowed link domains. |
| "Allow new reservations" | off | For direct requests the AI may create a new reservation in apaleo, with the required details from the [advanced settings](#advanced-settings). Never in portal conversations: a booking that bypasses the portal breaks the contract with the portal. |
| "Online booking link" | empty | The hotel's booking page. The AI offers it to guests who want to book themselves and sends it when no offer fits or a booking fails – filled in with the details already known. Empty: the AI looks for the booking page on the website if it may read the website. |
| "Allow sending the door code" | on | The AI may give out the room code, only to the guest of the reservation and only from the arrival day. Only with the Smart Locks module for this hotel. |
| "Allow sending the emergency code" | on | The emergency code opens outside the stay as well. If in doubt, switch it off. Only with Smart Locks. |
| "Online pre-check-in link" | empty | The AI sends this link when a guest asks for the door code before the online pre-check-in. |

Upselling, payment links, new reservations, early check-in and late check-out need the apaleo access; without it the
switches are grey. Without Smart Locks the door codes show "Requires an active SmartLock module for this hotel.
Without one the assistant cannot send any codes."

#### Online booking link

The link contains placeholders that the AI fills in for each request. The buttons under "Insert a placeholder:"
insert a placeholder at the cursor position.

| Button | Placeholder | Replaced by |
| --- | --- | --- |
| "Arrival", "Departure" | <code v-pre>{{arrival:…}}</code>, <code v-pre>{{departure:…}}</code> | The date in the format chosen in the dialog "Date format for the arrival" or "… for the departure", for example `dd.MM.yyyy` for 27.12.2026 |
| "Nights" | <code v-pre>{{nights}}</code> | The number of nights |
| "Rooms" | <code v-pre>{{rooms}}</code> | The number of rooms |
| "Adults" | <code v-pre>{{adults}}</code> | The number of adults |
| "Children" | <code v-pre>{{children}}</code> | The number of children |
| "Children’s ages" | <code v-pre>{{childrenAges}}</code> | The ages of the children; only possible in the parameters of the address |
| "Persons" | <code v-pre>{{persons}}</code> | Adults and children together |
| "Language" | <code v-pre>{{language}}</code> | The guest's language, for example `en` |

Example:

```text
https://booking.example.com/alpenblick-innsbruck?arrival={{arrival:dd.MM.yyyy}}&departure={{departure:dd.MM.yyyy}}&adults={{adults}}
```

Below the field "Example:" shows the link for a sample stay; "Open example" opens it. Use it to check that your booking
page takes over the details correctly. Which parameters the booking page expects is known to its provider.

Limits: `https://` only, at most 1,000 characters, no spaces, placeholders only after the domain.

#### Online pre-check-in link

Placeholders under "Append a placeholder:": "Reservation number" (<code v-pre>{{reservationId}}</code>), "Booking number"
(<code v-pre>{{bookingId}}</code>), "External booking number" (<code v-pre>{{externalCode}}</code>). `https://` addresses only.

### Advanced settings of a hotel

![The "Advanced settings" section of Alpenblick Innsbruck with "Instructions for this hotel only" ("Guests with a dog get a room on the ground floor. Always pass groups of four rooms or more to the team.") and "Name in the signature" (Use the account setting).](bilder/ai-hotel-instructions.png)

| Field | Values | Default | Meaning |
| --- | --- | --- | --- |
| "Instructions for this hotel only" | Text, up to 4,000 characters | – | Applies in addition to the account's instructions as soon as the conversation is assigned to this hotel. If they contradict each other, this instruction wins. |
| "Name in the signature" | "Use the account setting", "The name of the assistant", "The name of the hotel", "Custom text" | Use the account setting | Replaces the account setting for this hotel only. |

What belongs into a hotel's instructions:

| Good | Better elsewhere |
| --- | --- |
| Rules of this hotel: "Guests with a dog get a room on the ground floor." | Facts about the hotel – in the [hotel knowledge](#hotel-knowledge) |
| When to hand over: "Always pass groups of four rooms or more to the team." | Rules for all hotels – in the account's instructions |
| Promises the AI must never make: "Never promise a check-in before 1 pm." | Prices – they come from apaleo |
| Notes for special periods: "The spa is closed until 01/15/2027." | Answers to frequent questions – in the [FAQ](#frequently-asked-questions-faq) |

The instructions are hints to the AI, not programming. A rule that must hold for certain belongs into the switches
above as well.

## When the AI answers

The AI answers a message only if all of this applies:

1. "AI concierge active" is on for the account.
2. If the conversation is assigned to a hotel: "Assistant active for this hotel" is on.
3. The channel is not set to "Do not reply".
4. No staff member has taken over the conversation, see [Conversation](conversation.md#replying-without-the-ai).

If the conversation is assigned to no hotel, the AI answers with the account settings and without hotel knowledge.

## Locking the settings

When the settings are finished, they can be locked. Locking covers all settings of the AI concierge: those of the
account and those of all hotels. The AI keeps answering; only changing is locked. Connections are not affected; every
change to them needs a [one-time code](settings.md#one-time-code) of its own.

1. Click "Lock settings" at the top right. LeoFlex saves unsaved changes first.
2. "The settings are locked." confirms it. The top right now shows "Unlock".

To unlock:

1. Click "Unlock" at the top right.
2. In the "Unlock AI concierge settings" dialog, click "Request code". LeoFlex sends a six-digit code to the e-mail
   address of the signed-in user.
3. Enter the code under "One-time code" and click "Unlock now".

The settings stay unlocked until someone clicks "Lock settings" again.

## Common errors

| Message | Cause | Solution |
| --- | --- | --- |
| "The AI concierge is not booked on this account." | Messaging does not have the "AI Concierge" plan. | Book the plan, see [Activate and manage modules](../account/modules.md). |
| "The AI settings could not be saved." | Saving failed, for example because the settings have been locked meanwhile. | Reload the page; unlock if necessary. |
| "The apaleo services could not be loaded. Connect apaleo or check the authorization." | apaleo did not deliver the services. | Open again later; if it remains, check under "Account" › ["apaleo permissions"](../account/apaleo-permissions.md) whether the app of the Messaging plan is connected. |
| "This hotel has no services released for direct sale (Ibe) in apaleo." | No service is released for the "IBE" channel in apaleo. | Release the service for the "IBE" channel in apaleo. |
| "Door codes were not enabled for "…": the Smart Locks module is not active for this hotel. …" | Door code allowed, but Smart Locks is missing for the hotel. | Book Smart Locks for the hotel or switch the door code off. |
| "The online booking link is not valid. …" | The link breaks a rule; the message at the field names it. | Correct the link as the message says; insert placeholders only with the buttons. |
| "The online pre-check-in link must be a valid address starting with https://." | The address does not start with `https://`. | Enter the full address. |
| A link is missing from the AI's reply | The domain is not under "Allowed link domains". | Enter the domain. |

## What this function does not do

- The AI changes no prices and no rates in apaleo.
- The AI creates no reservation in portal conversations.
- The AI does not answer with WhatsApp templates; after 24 hours of silence from the guest it cannot reply freely
  either, see [WhatsApp](whatsapp.md#replying-after-24-hours).
- The instructions do not override the built-in safety rules.

## Related pages

- [Conversation](conversation.md) – AI reply suggestion, takeover by the team
- [Reservations](reservations.md) – what the AI booked in apaleo
- [Signatures](signatures.md) – what "Send signature" appends
- [Log](log.md) – the jobs of the AI
