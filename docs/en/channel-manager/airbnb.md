---
title: Airbnb in the Channel Manager
summary: What is different with Airbnb – connecting by signing in at Airbnb, mapping listings instead of rooms, the overview of listings, sharing a connection with several hotels, re-authenticating, disconnecting and the Performance Dashboard.
description: "Airbnb in the Channel Manager: connect through the Airbnb account, map listings to apaleo rates, share a connection, re-authenticate, Performance Dashboard."
audience: users
area: frontend
language: en
updated: 2026-12-21
---

# Airbnb

Airbnb is not connected with a hotel ID but by signing in to the host's Airbnb account. Instead of rooms, the hotel
maps whole listings to one rate in apaleo each. An Airbnb account is exactly one connection in LeoFlex; if listings of
the account belong to different hotels of the account, these hotels share the connection.

## Requirements

- An Airbnb account with the listings to be sold. The hotel creates the listings at Airbnb.
- Access to the Airbnb account for signing in.
- A time zone is set for the hotel in apaleo; Airbnb needs it for the calendar.

## Connect Airbnb

1. Under Channel Manager › Portals, click the tile with the plus and choose "Airbnb".
2. In the dialog "Connect Airbnb", check the name.
3. If the Airbnb account is not yet connected to any hotel of the account, click "Connect with Airbnb". If it is
   already connected, see [Share a connection](#share-a-connection).
4. Sign in at Airbnb and allow the access. Airbnb sends you back to the dashboard.

The message "Airbnb connected. Complete the mapping next." appears, and the settings of the new connection open. Next,
[map the listings](#map-listings).

The sign-in works only in the browser in which it was started, and only once. Forwarding a sign-in link to someone
else connects nothing.

## Share a connection

If another hotel of the account has already connected the Airbnb account, the dialog offers to share this connection.
A second sign-in at Airbnb is then not needed.

![The dialog "Connect Airbnb" in Alpenblick Salzburg with the name "Airbnb - Alpenblick Salzburg", the note that an Airbnb account is exactly one connection in LeoFlex, the chosen option "Share existing connection" with the field "Connection to share" = "Alpenblick Innsbruck · Airbnb - Alpenblick Innsbruck" and the option "Connect a new account". At the bottom "Cancel" and "Connect".](bilder/airbnb-connect-share.png)

1. Choose "Share existing connection".
2. In the field "Connection to share", choose the connection. It carries the name of the hotel in which it was set up.
3. Click "Connect".

| Term | Meaning |
| --- | --- |
| Core connection | The connection in the hotel in which the Airbnb account was connected first. Settings, price adjustment, activating and deactivating are managed there. The card carries "Core connection" and lists the other hotels under "Shared with". |
| Shared | The connection in every further hotel. The card carries "Shared" and names the hotel of the core connection under "Managed at". |

If someone signs in with the same Airbnb account in a second hotel, LeoFlex shares the connection by itself: "This
Airbnb account is already connected at another property. The existing connection is now shared here; map this
property's listings next."

### What a hotel with a shared connection does

![The settings of "Airbnb - Alpenblick Salzburg" with only three tabs (frame 1): "Mapping", "Listings" and "Additional services". Frame 2 marks the note that the connection is managed at "Alpenblick Innsbruck" and that only this property's listings and extras are mapped here. Two listings carry "Mapped at Alpenblick Innsbruck.", "Loft on the Salzach" is mapped to the rate "Apartment – Flexible · 4 Pers.".](bilder/airbnb-shared.png)

| Task | Hotel with the core connection | Hotel with a shared connection |
| --- | --- | --- |
| Map its own listings, additional services | yes | yes |
| Configuration (name, payments, cancellation) and price adjustment | yes, for all hotels | no |
| Activate, deactivate, full synchronization, re-authenticate, import future reservations | yes, for all hotels | no |
| Disconnect | only when no other hotel shares any more | "Disconnect this property", after its own mapping is removed |

If the core connection changes the price adjustment, every sharing hotel sends its prices again.

## Map listings

1. In the menu of the Airbnb card, click "Edit", then the "Mapping" tab.
2. For each listing this hotel sells, choose the rate in the "Rate plan" field (frame 1). The choice names room
   category, rate and the highest number of guests, for example "Apartment – Flexible · 4 Pers.".
3. Leave the listings of other hotels empty.
4. Click "Save" (frame 3).

![The "Mapping" tab of "Airbnb - Alpenblick Innsbruck" with four listings, at the top the link "How do I map listings?". "Apartment with mountain view" is mapped to "Apartment – Flexible · 4 Pers.". Frame 1 marks the listing "Double room in the old town" with its "Rate plan" field = "Double Room Standard – Flexible". Frame 2 marks the note "Mapped at Alpenblick Salzburg." at the listing "Loft on the Salzach". "Family apartment Hungerburg" has no rate. Frame 3 marks the locked button "Save".](bilder/airbnb-mapping.png)

| Area | Meaning |
| --- | --- |
| Listing and rate plan (frame 1) | On the left title and type of the listing at Airbnb, on the right in the "Rate plan" field the rate in apaleo whose prices and availability the listing receives. The cross in the field removes the mapping. |
| "Mapped at …" (frame 2) | Another hotel sells this listing. It cannot be mapped here. |
| Save (frame 3) | Available only once something has changed. |

The message "The listing mapping was saved." appears. If the connection is still deactivated, LeoFlex asks "Activate
now?". Airbnb can be activated as soon as at least one listing is mapped.

Tip: Each listing receives the availability of its rate's room category. If two listings are mapped to the same
category, both sell the same rooms. For every unit with a listing of its own, create a room category of its own in
apaleo.

## Listings

The "Listings" tab shows all listings of the Airbnb account with their state.

![The "Listings" tab of "Airbnb - Alpenblick Innsbruck": "Apartment with mountain view" (40000001, Apartment – Flexible) with "Published", "Double room in the old town" (40000002, Double Room Standard – Flexible) with "Unpublished", "Loft on the Salzach" with "Mapped at Alpenblick Salzburg." and "Family apartment Hungerburg" with "Not mapped". On the right of each listing the menu with three dots.](bilder/airbnb-listings.png)

| Status | Meaning |
| --- | --- |
| Published | Mapped and bookable at Airbnb. |
| Unpublished | Mapped, but not published at Airbnb. Check it at Airbnb. |
| Not mapped | Without a rate; sells nothing through LeoFlex. |
| Mapped at … | Another hotel of the account sells the listing. |

A listing's menu offers "Refresh", "Full synchronization" and "Import future reservations", here for this listing
only. For the warning about double bookings, see
[Connect portals](portals.md#import-future-reservations).

## The menu of the Airbnb card

![The menu of the Airbnb card of Alpenblick Innsbruck with "Core connection": "Edit", "Full synchronization", "Performance Dashboard", "Re-authenticate", "Import future reservations", in red "Remove mapping", locked "Deactivate portal" with "Remove the mapping first" and locked "Disconnect" with "Disconnect at Alpenblick Salzburg first".](bilder/airbnb-card-menu.png)

The entries match those of the other portals, see [Connect portals](portals.md#the-menu-of-a-card). In addition there
are "Performance Dashboard" and "Re-authenticate".

### Re-authenticate

"Re-authenticate" leads to the sign-in at Airbnb and renews the access. It is needed when Airbnb has ended the access
or the card shows a sign-in error. Sign in with the same Airbnb account the connection was set up with.

### Disconnect

"Disconnect" opens the dialog "Disconnect Airbnb connection": "Disconnecting also clears the listing mapping of this
connection." If other hotels still share the connection, the dialog names them, and "Disconnect" stays locked until it
is disconnected there. Then LeoFlex asks for the one-time code from the e-mail, as for every portal.

In a hotel with a shared connection the entry is called "Disconnect this property". It disconnects only this hotel;
the others keep selling.

## Performance Dashboard

The Performance Dashboard shows the reviews of the listings at Airbnb. It opens with "Performance Dashboard" in the
card's menu. Until Airbnb supplies review data, the entry is locked and gives the reason: "Airbnb has no review data
yet".

![The Performance Dashboard of "Airbnb - Alpenblick Innsbruck". At the top the filters "Weeks"/"Months", "As of: today", "Listing" = "All listings (3)", "More filters" and "Views". Below them the tiles "Overall rating" 4.74 from 186 reviews across 3 listings, "Five-star rate" 79.2 % and "Listing condition" 2 of 3 in good condition. Then "Worth noting" with "Cleanliness is slipping" and "Location is your strength", the "Trend" of the overall rating over twelve calendar weeks with last year, the "Categories" with Cleanliness as "Biggest lever" and "What guests say" with the most frequent criticism and the best praise.](bilder/airbnb-performance.png)

| Area | Content |
| --- | --- |
| Weeks, Months | Whether the values are shown per calendar week or per month. |
| As of | Up to which day; empty means today. |
| Listing | All listings or a single one. |
| More filters | Country, city and condition of the listing. |
| Views | Save the chosen filters under a name and call them up again. Saved views apply only in this browser. |
| Overall rating | The average of all reviews with the change against last week and last year. |
| Five-star rate | The share of reviews with five stars. |
| Listing condition | How many listings Airbnb rates as "Good", "Warning", "At risk" or "Removed". |
| Worth noting | The category that has dropped most since last week, the strongest category and listings at risk of suspension. |
| Trend | Overall rating, five-star rate or all categories over time, with last year. |
| Categories | Cleanliness, Accuracy, Check-in, Communication, Location, Value, the weakest first; the stroke shows last year. A click shows the guests' criticism and praise for the category. |
| What guests say | The most frequent criticism and the best praise per category, as a share of the reviews. |

Tip: "Biggest lever" marks the weakest category. An improvement there brings the most.

## Requests from guests

The hotel answers Airbnb inquiries, reservation requests and alteration requests in the conversation of the Messaging
module, see [Conversation](../messaging/conversation.md).

## Common errors

| Message | Cause | Fix |
| --- | --- | --- |
| "The Airbnb connection could not be completed." | The sign-in at Airbnb was cancelled or failed. | Connect again. |
| "This sign-in was started in another browser. …" | The sign-in link was opened in another browser. | Start the connection again in this browser. |
| "This sign-in link has expired or was already used. …" | The link has expired or was already used. | Start the connection again. |
| "This Airbnb account is already connected at this property. Nothing was added." | The account is already connected in this hotel. | Nothing to do. |
| "This Airbnb account is already connected at another property but could not be shared here — …" | All listings are already mapped, or the core connection needs to be re-authenticated. | Check the core connection in the other hotel, then share it here. |
| "Airbnb reported a channel that does not belong to this hotel. Nothing was connected." | Airbnb's answer does not match this hotel. | Start the connection again. If the error stays, [send a support request](../help/support-request.md). |
| "No Airbnb listings found for this account yet." | The Airbnb account has no listings, or Airbnb has not supplied them yet. | Create listings at Airbnb, then "Refresh". |

## What this page does not cover

- The settings of the listings at Airbnb (prices, availability rules, house rules): they are maintained at Airbnb;
  prices and availability come from apaleo.
- Price adjustment, additional services, payments and cancellation: they apply as for every portal, see
  [Connect portals](portals.md), [Mapping](mapping.md#map-additional-services) and [Payments](payments.md).

## Related pages

- [Connect portals](portals.md) – card, menu, activate, take out
- [Payments](payments.md) – the Airbnb payout
- [Conversation](../messaging/conversation.md) – answer requests from Airbnb guests
