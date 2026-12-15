---
title: Contract
summary: Read, download and print the LeoFlex platform contract, look up the acceptances and confirm a new contract version with its changes.
description: "LeoFlex platform contract with the data processing agreement: view the current version and acceptances, download a PDF, print, confirm a new version."
audience: users
area: frontend
language: en
updated: 2026-11-27
---

# Contract

Every account is bound by the LeoFlex platform contract including the data processing agreement. The "Contract" page
shows which version applies, who accepted it and when, and the whole contract text. When a new version appears, the
page names the changed sections; it is confirmed with the next module order.

## Requirements

- Account administrator in apaleo. Only an account administrator can accept the contract for the company.

## The "Contract" page

1. In the navigation, expand "Account" and click "Contract".

![The "Contract" page. Frame 1 marks "Accepted" with "Accepted on … by Lena Moser · version LF-2026-11-18", frame 2 "Download" and "Print", frame 3 the "Acceptances" table with the acceptance of the platform contract; below it "Contract text" with the table of contents and the text.](bilder/contract-overview.png)

| No. | Area | Meaning |
| --- | --- | --- |
| 1 | Status | "Accepted" with time, person and version. "Not accepted yet" as long as the account has not accepted a version. |
| 2 | Download, Print | "Download" saves the current version as a PDF; "Print" prints the contract text. |
| 3 | Acceptances | Every acceptance with time, occasion, person and version. The icon at the end of the row downloads exactly the version that applied then. |

| Occasion | When it is recorded |
| --- | --- |
| Acceptance of the platform contract | In the onboarding or in the acceptance dialog. |
| Activation: module (hotels) | With every module activation: it confirms the contract in its current version. |

"Contract text" shows the whole contract. "Contents" on the left jumps to a section; "Hide the table of contents"
gives the text more room. The contract exists in German only; the dashboard shows the German text in every
language, and section names in the change notes are German as well.

## Accept the contract

| Situation | How the acceptance works |
| --- | --- |
| New account | In the onboarding, before the first entry, see [Onboarding](../getting-started/onboarding.md). |
| Account without an accepted contract | After sign-in the contract opens in a dialog, see below. |
| New version | With the next module activation, see [Confirm a new version](#confirm-a-new-version). |

In the dialog after sign-in:

1. Read the contract to the end. Only then can the boxes be ticked ("Read the contract to the end, then you can
   confirm and accept it.").
2. Tick "I have read the contract and accept it.".
3. Tick "I am authorised to represent the company in this contract.".
4. Click "Accept".

The dialog appears only to account administrators. If a new version is published while you read, it reports "A new
version of the contract has been published meanwhile. Please read and accept it." and shows it.

## Confirm a new version

When LeoFlex publishes a new version, the accepted version keeps applying to the account until the new one is
confirmed.

![The "Contract" page with the box "Changes in version LF-2026-11-26" (frame 1): version LF-2026-11-18 applies to your account; the new version changes the sections 2 Leistungsumfang (changed), 18 Gästedatenbank (new) and Anlage 2 – Dienstleister und Empfänger (changed).](bilder/contract-changes.png)

The box "Changes in version …" (frame 1) lists every changed section with "new", "changed" or "removed". In the
contract text below, the same sections carry the mark "New" or "Changed".

The new version is confirmed with the next module activation:

1. Choose a module in the module assistant, see [Activate and manage modules](modules.md).
2. Under "Confirm", the box "New contract version …" lists the changed sections (frame 1).
3. Tick the contract's box (frame 2). It says: this version then applies to the whole account, modules already
   running included.
4. "Open contract" shows the text with the marked sections.

![The "Confirm" section in the module assistant with the box "New contract version LF-2026-11-26" (frame 1) and the box "I confirm the LeoFlex platform contract (version LF-2026-11-26) including the data processing agreement and its annexes. This version then applies to our whole account, modules already running included." (frame 2).](bilder/checkout-contract-changes.png)

### Result

After the activation, "Acceptances" has a new row "Activation: …" with the new version, and the box "Changes in
version …" disappears.

## Common errors

| Message | Cause | Remedy |
| --- | --- | --- |
| "The contract could not be loaded." | The contract could not be retrieved. | Reload the page. |
| "The contract text could not be downloaded." | The PDF could not be retrieved. | Try again later. |
| "The platform contract could not be loaded. Please try again." (in the module assistant) | Without the contract no module can be activated. | Close the assistant and open it again. |
| The boxes in the acceptance dialog cannot be ticked | The contract has not been read to the end. | Scroll to the end. |

## What this function does not do

- Change the contract or deselect individual sections: the whole contract applies in one version.
- Confirm a new version without a module order: the dashboard confirms it with the next activation.
- Terminate the contract: how that works is stated in the contract text itself.

## Related pages

- [Onboarding](../getting-started/onboarding.md) – the first acceptance of the contract
- [Activate and manage modules](modules.md) – every activation confirms the contract
