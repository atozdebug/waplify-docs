---
title: "Campaigns Stop Early When Every Message Fails"
tags: [campaigns]
---

If something is wrong with the campaign itself, like a broken template or an expired image, every message fails the same way. Waplify now spots this early: when the first 30 messages all fail with the same WhatsApp error, it stops the campaign instead of trying everyone else, and tells you what to fix.

![A campaign's Timeline with the Sending stopped card](/img/changelog/2026-11-16-campaigns-stop-early-when-every-message-fails-1.png)

<!-- truncate -->

## What you see

- The campaign shows as **Failed**.
- Open it and click **Timeline**. A **Sending stopped** card shows the WhatsApp error and the next step.
- Contacts that were not tried show "Not sent" with the same reason.

Fix the problem and send the campaign again. If even one message goes through, the campaign keeps going as normal.

## Also fixed

- Campaign images and videos that WhatsApp no longer has a copy of are uploaded again on their own before sending.

Full details are on the [Campaign Reports](/docs/campaigns/campaign-reports#when-a-campaign-stops-early) page.
