---
title: Mapping – map a portal's rooms and rates
summary: How to map a portal's rooms and rates to the room categories and rates in apaleo, check and change the mapping, confirm missing occupancy prices, map additional services and fix common errors.
description: "Channel Manager mapping: map a portal's rooms and rates to room categories and rates in apaleo, missing occupancy prices and additional services."
audience: users
area: frontend
language: en
updated: 2026-12-21
---

# Mapping

The mapping defines which room and which rate of a portal belong to which room category and rate in apaleo. A portal
sells only what is mapped: LeoFlex sends prices and availability from apaleo for it, and a booking lands on the mapped
rate. Each portal has its own mapping.

The hotel creates the portal's rooms and rates in the portal's extranet. The mapping only links them.

## Requirements

- The portal is connected, see [Connect portals](portals.md). Airbnb maps listings instead of rooms, see
  [Airbnb](airbnb.md#map-listings).
- The room categories and rates exist in apaleo and have been transferred. New ones appear only after "Synchronize
  master data" under Settings › Channel Manager.
- Every rate plan has the booking channel "Channel Manager" in apaleo; otherwise it is missing under "Rate plans", see
  [Set up](setup.md#requirements).

## Create the mapping

1. Under Channel Manager › Portals, click "Edit" in the card's menu.
2. Click the "Mapping" tab. The portal's rooms are listed on the left, each with its rates.
3. For each room of the portal, choose the room category from apaleo in the "Room types" field.

   ![The "Mapping" tab of "HRS - Alpenblick Innsbruck", at the top the link "How do I map rooms and rates?" and "Refresh", below it the HRS rooms "Double room" (DZ) and "Single room" (EZ). The "Room types" field of the double room is open and lists the room categories from apaleo: Apartment, Double Room Standard, Double Room Superior, Junior Suite, Single Room. The "Save" button is locked.](bilder/mapping-room-options.png)

4. The room's rates appear below it. For each rate, choose the rate from apaleo in the "Rate plans" field. The field
   offers only rates of the chosen room category.
5. Repeat steps 3 and 4 for all rooms. "Save" becomes available only once every room and every rate is mapped.
6. Click "Save".

![The "Mapping" tab of "Booking.com - Alpenblick Innsbruck", fully mapped, at the top the link "How do I map rooms and rates?". Frame 1 marks the Booking.com room "Double Room" with the number 812345601 and its "Room types" field with "Double Room Standard". Below it the Booking.com rate "Standard Rate" with "Flexible". Frame 2 marks the Booking.com rate "Non-refundable Rate" with the number 24680102 and its "Rate plans" field with "Non-refundable". Below them the rooms "Junior Suite" and "Superior Double Room". Frame 3 marks "Save".](bilder/mapping-booking.png)

| No. | Area | Meaning |
| --- | --- | --- |
| 1 | Room | On the left name and number of the room at the portal, on the right in the "Room types" field the room category in apaleo whose availability the portal receives. |
| 2 | Rate | On the left name and number of the rate at the portal, on the right in the "Rate plans" field the rate in apaleo whose prices the portal receives. |
| 3 | Save | Stores the mapping in LeoFlex and at Channex. |

### Result

The message "Channel Manager mappings were saved." appears, and the portal's card shows the number under "Mappings".
If the portal is still deactivated, LeoFlex asks: "Activate now?". "Yes" switches it on, "No" leaves it off; it can be
activated later from the card's menu.

## Mapping rules

| Rule | Consequence |
| --- | --- |
| Every rate of the portal needs a rate in apaleo. | If one is missing, "Save" stays locked and the portal cannot be activated. Booking.com requires this for read-only rates as well. |
| A room category belongs to one room of the portal per mapping. | A category already mapped to another room of this portal can no longer be chosen. |
| A rate in apaleo belongs to one rate of the portal per room category. | Rates already chosen disappear from the other fields of this category. |
| If the hotel has two connections of the same portal, they share nothing. | What one connection has fully mapped is not offered to the other. |
| Another room category clears the rates. | After changing the category, choose the room's rates again. |

Tip: Rates with the same name (two times "Flexible") belong to different room categories. The "Rate plans" field
shows only the rates of the chosen category, so they cannot be mixed up.

## Missing occupancy prices

Many portals sell a rate per number of guests, for example for 1, 2 and 3 guests. If the rate in apaleo has no price
for one of these occupancies, LeoFlex asks when saving.

![The dialog "Reuse occupancy price?" with a table: Junior Suite, Standard Rate mapped to "Flexible", missing occupancy 3, replacement 2; Non-refundable Rate mapped to "Non-refundable", missing occupancy 3, replacement 2. At the bottom "No" and "Yes".](bilder/mapping-occupancy-fallback.png)

| Column | Meaning |
| --- | --- |
| OTA Rate | Room and rate of the portal. |
| Mapping | Room category and rate in apaleo. |
| Occupancy | The numbers of guests apaleo has no price for. |
| Replacement | The occupancy whose price LeoFlex sends instead: the next lower one with a price. |

"Yes" saves and sends the replacement price for the missing occupancy, in the picture the price for 2 guests for
3 guests. "No" does not save. Then create a price for the occupancy in apaleo or remove the occupancy at the portal.

## Check and change the mapping

- "Refresh" above the list reloads the portal's rooms and rates. Rooms or rates the hotel created in the extranet
  then appear; they must be mapped before "Save" becomes available again.
- To change a mapping, choose another category or rate in the field and click "Save". The cross in the "Rate plans"
  field clears the choice.
- To delete the whole mapping, use "Remove mapping" in the card's menu, see
  [Connect portals](portals.md#take-a-portal-out).

## Map additional services

Portals sell additional services such as breakfast, parking or pets. The "Additional services" tab defines which
service in apaleo LeoFlex books them as. The mapping applies to all portals of the hotel. "apaleo service" lists only
services that apaleo sells as extras and whose booking channels include "Channel Manager".

![The "Additional services" tab with three rows: "Breakfast (BREAKFAST)" to "Breakfast buffet (BRKF)", "Parking (PARKING)" to "Garage (GAR)", "Pet (PET)" to "Dog (DOG)". Frame 1 marks the last row with the "OTA service" field on the left and the "apaleo service" field on the right. Below it the button "Add mapping".](bilder/mapping-services.png)

1. Click the "Additional services" tab.
2. Click "Add mapping". A new row appears at the end.
3. In the row, choose the service in the "OTA service" field on the left and the service in apaleo in the "apaleo
   service" field on the right (frame 1).
4. Click "Save".

| Field | Values | Meaning |
| --- | --- | --- |
| OTA service | LeoFlex's service types, for example "Breakfast (BREAKFAST)", "Cleaning fee (CLEANINGFEE)" | The type under which LeoFlex files the additional services of all portals. Each type only once. |
| apaleo service | The hotel's services in apaleo, with code | The service LeoFlex books on the reservation. Each service only once. |

What happens to a service without a mapping: LeoFlex tries to assign it to a service type by itself and reports a new
assignment as a notification. If that fails, LeoFlex adds its amount to the room price; the invoice in apaleo then
has the right total, but the service is not listed separately. A service that the portal marks as included in the
room price is never booked on top.

Tip: Set up the service in apaleo so that its day fits: a final cleaning on the departure day, breakfast daily.
LeoFlex books the service on the day apaleo provides for it.

### Bookings created directly in Channex

A booking created directly in Channex (channel "Offline") lists each additional service under the name entered there.
LeoFlex recognises these names, regardless of upper and lower case:

| Name in Channex | Service type in LeoFlex |
| --- | --- |
| Breakfast | Breakfast (BREAKFAST) |
| Cleaning fee | Cleaning fee (CLEANINGFEE) |
| Parking | Parking (PARKING) |
| Pet fee | Pet (PET) |
| Bed linen | Bed linen (BEDLINEN) |
| Extra bed | Extra bed (EXTRABED) |
| Baby cot | Baby cot (BABYCOT) |

Do not enter the apaleo code in Channex: the mapping in this tab defines which service is booked in apaleo. Any other
name, such as "BRKF", is treated like a service without a mapping.

## Common errors

| Message or sign | Cause | Fix |
| --- | --- | --- |
| "Save" stays grey | At least one room or rate is not mapped. | Look through the list for empty "Room types" and "Rate plans" fields. |
| "No mappings yet." | The portal reports no rooms and rates, for example because they are missing in the extranet. | Create rooms and rates in the extranet, then "Refresh". |
| "Channel Manager mappings could not be loaded." | Channex or the portal did not answer. | Click "Refresh" later. If the error stays, [send a support request](../help/support-request.md). |
| A room category is missing from the choice | It is new in apaleo or already mapped to another room. | "Synchronize master data" under Settings › Channel Manager; otherwise check the other mapping. |
| A rate is missing under "Rate plans" | The rate plan does not have the booking channel "Channel Manager" in apaleo, or it is new. | In apaleo, add "Channel Manager" to the rate plan's booking channels, then "Synchronize master data" and "Refresh". |
| A service is missing under "apaleo service" | apaleo does not sell the service as an extra, or it lacks the booking channel "Channel Manager". | Set both on the service in apaleo, then open the "Additional services" tab again. |
| A booking has a wrong price | The portal's rate is mapped to the wrong rate in apaleo, or the price format does not fit. | Check the mapping; check the price formats under [Set up](setup.md#basic-settings). |

## What the mapping does not do

- It creates no rooms or rates at the portal and no categories or rates in apaleo.
- It sets no prices. The prices come from apaleo, changed by the [price adjustment](setup.md#price-adjustment).

## Related pages

- [Connect portals](portals.md) – connect, activate, take out
- [Airbnb](airbnb.md) – map listings instead of rooms
- [How it works](how-it-works.md) – what is transferred after the mapping
