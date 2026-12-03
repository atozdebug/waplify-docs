---
title: "Campaigns Now Retry Failed Messages for You"
tags: [campaigns]
---

When WhatsApp can't deliver a campaign message for a short while, for example because a customer got too many business messages that day, Waplify now tries again later on its own. More of your campaign reaches people, with no second campaign to set up.

![The Retry failed messages card with Enable Retry, Smart retry and Custom retry](/img/changelog/2026-11-23-campaign-retry-failed-messages-1.png)

<!-- truncate -->

## How it works

- On the campaign form, the **Retry failed messages** card is on by default.
- **Smart retry** (recommended) makes up to 3 more attempts, spaced out to match the reason the message failed.
- **Custom retry** lets you choose up to 3 retries yourself, each 1 to 72 hours after the attempt before it.
- Only temporary failures are retried. Numbers that are not on WhatsApp are not.
- Each re-send uses a message credit.

## Follow it on the campaign page

- **Retry progress** shows each attempt. Click **Retry Now** to send the next round straight away, or **Cancel retries** to stop.
- **Delivery issues** lists each contact as **Retrying**, **Recovered** or **Not delivered**, with the reason.

Full details are on the [Creating Campaigns](/docs/campaigns/creating-campaigns#retry-failed-messages) page.
