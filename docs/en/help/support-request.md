---
title: Send a support request
summary: Write to LeoFlex support from the dashboard – through the help menu or from the red error dialog, with a marked-up screenshot – and follow requests and answers on the "Support" page.
description: "Send a support request to LeoFlex: through the help menu or the red error dialog, with a marked-up screenshot, and follow requests on the Support page."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Send a support request

A support request goes from the dashboard straight into the ticket system of LeoFlex support. The sender is the
signed-in user; name and email address come from the sign-in. A screenshot of the page can be taken, cropped and marked
up without leaving the dashboard.

## Requirements

- Signed in to the dashboard, see [Sign in](../getting-started/sign-in.md). Every user can send requests.
- Not in the pages LeoFlex shows inside apaleo: there is neither the help menu nor "Get support" there. Write from the
  dashboard at `https://app.leoflex.io` or to `support@leoflex.io` instead.

## Request through the help menu

1. Click the question mark at the top right, then "Request support". The keyboard shortcut Ctrl + Alt + S (on a Mac
   Cmd + Option + S) opens the dialog from any page.
2. Fill in "Subject" (frame 1).
3. Fill in "Message" (frame 2).
4. If needed, attach files or capture a screenshot (frame 3), see [Capture and mark up a screenshot](#capture-and-mark-up-a-screenshot).
5. Check the attachments (frame 4). The cross on an attachment removes it again.
6. Click "Submit" (frame 5).

![The "Request support" dialog with the subject "Channel Manager: availability missing on Airbnb" (frame 1) and the message (frame 2) filled in. Frame 3 marks "Select files" and "Capture screenshot", frame 4 the attached screenshot "leoflex-support-1795770960000.png", frame 5 "Submit". Below it the note on languages, hours and storage location.](bilder/support-dialog.png)

| Field | Required | Values | Meaning |
| --- | --- | --- | --- |
| Subject | yes | text | Becomes the title of the ticket. Tip: module and topic, e.g. "Channel Manager: availability missing on Airbnb". |
| Message | yes | text, several lines | What happened. Tip: hotel, reservation or booking number, time, what was expected and what happened instead. |
| Select files | no | any files, several | Attaches files from the computer, for example a PDF of the booking confirmation. |
| Capture screenshot | no | – | Captures the open page, see below. |

"Submit" stays gray while subject or message is empty.

## Capture and mark up a screenshot

1. Click "Capture screenshot" in the dialog. The dialog steps aside, LeoFlex captures the open page and shows "Select
   capture area" (frame 1).
2. Drag the area support should see with the mouse button held down. When you let go, LeoFlex takes the selection.
   "Cancel selection" (frame 2) returns without a screenshot.

   ![The captured "Modules" page, darkened, above it "Select capture area" with the instruction to drag the area with the mouse. Frame 1 marks this heading, frame 2 "Cancel selection" at the top right.](bilder/support-screenshot-area.png)

3. In the "Review and annotate screenshot" dialog, choose a tool (frame 1) and mark the spot.
4. Click "Use screenshot" (frame 3). The screenshot with its marks is attached to the "Request support" dialog. "Select
   again" (frame 2) captures the page once more.

   ![The "Review and annotate screenshot" dialog with the crop of the module list. The row "Channel Manager – Alpenblick Salzburg" is outlined with a dashed red line by the "Frame" tool. Frame 1 marks the tools Select, Draw, Arrow, Frame and Text, frame 2 "Select again", frame 3 "Use screenshot".](bilder/support-screenshot-mark.png)

| Tool | Effect |
| --- | --- |
| Select | Click a mark, move it or resize it at its handles. |
| Draw | Draw freehand. |
| Arrow | Drag an arrow onto the spot. |
| Frame | Drag a frame around the spot. |
| Text | Write text into the picture. |
| Magnifier with minus and plus | "Zoom out" and "Zoom in" of the view; the picture itself stays the same. |
| Arrows to the left and right | "Undo" and "Redo" of the last step. |
| Eraser | "Delete" the selected mark. |

The screenshot shows what is on the page, guest names included. Select only the area support needs for the question.

## Request from the red error dialog

When LeoFlex reports an error in the red dialog "An error occurred", "Get support" sends the details of the error along.

1. Click "Get support" in the error dialog. What the dialog shows: [Error codes](error-codes.md).
2. The "Request support" dialog opens filled in: the subject with the error code (frame 1), in the message the message,
   code, endpoint, session code and status (frame 2), as an attachment a picture of the error dialog (frame 3).
3. Add to the message what was done before the error, e.g. "saved the rate".
4. Click "Submit".

![The "Request support" dialog opened from the error dialog. Frame 1 marks the subject "An error occurred: E203", frame 2 the message with the message, code E203, endpoint, session code and status 502, frame 3 the attachment "leoflex-api-error-1795770960000.png".](bilder/support-from-error.png)

## Result

After "Submit" the dialog shows "Thank you for your request." and the ticket number. "Close" ends the dialog.

![The "Request support" dialog after sending: a green check mark, "Thank you for your request. Your request has been assigned ticket number 26126." and the "Close" button.](bilder/support-submitted.png)

The ticket is stored in the Zammad ticket system of LeoFlex support, on servers in Austria. It appears on the "Support"
page. When support answers, the bell reports "Support ticket replied"; which notifications arrive is set under
[Notifications](../account/notifications.md).

## The "Support" page

Click "Support" in the account navigation. The page shows all support requests of the account, including those of other
users.

![The "Support" page with three tickets. Frame 1 marks the tabs "Open" and "Closed", frame 2 the list with the search field "Search tickets" and the tickets #26121 (New) and #26114 (In Progress), frame 3 the history of ticket #26114 with the attachment and the answer of LeoFlex Support, frame 4 the reply field "Message" with "Select files" and "Send reply", frame 5 the "New support case" button.](bilder/support-page.png)

| No. | Area | Purpose |
| --- | --- | --- |
| 1 | Open, Closed | Filters the list by the status of the tickets. The number next to "Support" counts all tickets. |
| 2 | Ticket list | Subject, number, the latest message, status and time. "Search tickets" filters by text. A click opens the ticket. |
| 3 | History | All messages of the ticket with sender and time. A picture attachment shows a preview; the downward arrow downloads the attachment. Where offered, "Translate" translates a message into the language of the dashboard; "Show original" restores it. |
| 4 | Reply | Fill in "Message", "Select files" if needed, then "Send reply". The reply goes into the same ticket. |
| 5 | New support case | Opens the "Request support" dialog for a new ticket. |

| Status | Meaning |
| --- | --- |
| New | The ticket has arrived and is not yet being worked on. |
| In Progress | Support is working on it or waiting for an answer. |
| Closed | The ticket is done. It can no longer be answered: "This ticket is already closed. New replies are no longer possible here." For a new question, use "New support case". |

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "The support request could not be sent. Please try again." | The ticket system could not be reached. The text stays in the dialog. | Click "Submit" again. If that does not help, copy the text and write to `support@leoflex.io`. |
| "The current view could not be captured as a screenshot." | The browser could not capture the page. | Reload the page and try again, or attach a screenshot taken with the computer through "Select files". |
| "The ticket list could not be loaded." | The ticket system could not be reached. | Open it again later. [status.leoflex.io](https://status.leoflex.io) shows the state. |

## What this function does not do

- Close a ticket: support does that.
- Give support access. If support should look into the account, an account administrator grants an approval for it,
  see [Support approvals](../account/support-access.md).
- No real-time answer: support answers in the ticket, Monday to Friday from 08:00 to 21:00 (CET).

## Related pages

- [Error codes](error-codes.md) – what the details in the red error dialog mean
- [Support approvals](../account/support-access.md) – give support insight into the account
- [The interface](../getting-started/interface.md) – the help menu in the top bar
