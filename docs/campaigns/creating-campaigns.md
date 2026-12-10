---
title: Creating Campaigns
description: How to create a WhatsApp broadcast campaign — select contacts, pick a template, and send bulk messages
sidebar_position: 1
keywords: [create WhatsApp campaign, WhatsApp broadcast, bulk WhatsApp messaging, WhatsApp marketing campaign]
---

## What is a Campaign?

A campaign (also called a broadcast) lets you send a WhatsApp message to many contacts at once. You pick a message template, choose your audience, and Waplify handles the delivery — sending to each contact individually so it feels personal.

## How to use it

### What you need before creating a campaign

- At least one **approved message template** synced to Waplify (see [Message Templates](../templates/message-templates.md))
- At least one **contact** or **contact group** added to Waplify (see [Import Contacts](../contacts/import-contacts.md))
- A **payment method** set up on Meta (see [Add Payment Method](../getting-started/add-payment-method.md))

### Step-by-step campaign creation

1. Go to **Campaigns** from the sidebar and click **New Campaign**
![The New Campaign button on the Campaigns page](/img/docs/campaigns/creating-campaigns-new.png)
2. Enter a **campaign name** and an optional **description**
3. Select your connected **WhatsApp number** if you have more than one
4. Under **Message Template**, click **Select a template**, then pick an approved template in the **Pick a template** box
![The Pick a template box with your approved templates](/img/docs/campaigns/creating-campaigns-template.png)
5. If the template has **variables** (like customer name), you will see a mapping section:
   - **Map to a contact field** (e.g., first name, phone number) so each contact gets a personalized message
   - Or **enter a fixed value** that will be the same for all recipients
6. If the template has a **media header** (image, video, or document), upload your media file
![Variable Configuration: $first_name fills in each contact's first name](/img/docs/campaigns/creating-campaigns-variables.png)
7. Choose your **recipients**:
   - **Select contacts** individually from your contact list
   - **Select contact groups** to send to everyone in those groups
   - Using **Select Contacts**? Click **Filter** to narrow the list, for example **Tags** **is any of** `vip` and `diwali` (see [Filter by several tags](/docs/contacts/tags#filter-by-several-tags-at-once))
8. Check **Retry failed messages** (on by default). See [Retry failed messages](#retry-failed-messages) below.
9. Under **Scheduling**, choose **Send Manually**, or **Schedule for a specific time** to let Waplify send it for you (see [Scheduling Campaigns](./scheduling-campaigns.md))
10. Click **Create Campaign** (or **Schedule Campaign** if you picked a time)

### Sending the campaign

1. After you create it, you are taken back to the **Campaigns** list. A campaign you will send yourself shows there as a **Draft**.
2. Click **Send** on the campaign's row
3. Check the message in the **Send Campaign** box, then click **Send Campaign** to start sending
![The Send button on a draft campaign in the Campaigns list](/img/docs/campaigns/creating-campaigns-send.png)

A scheduled campaign needs nothing more. It starts on its own at the time you picked.

### Retry failed messages

Sometimes WhatsApp can't deliver a message for a short while, for example when a customer has received too many business messages that day. Waplify can send those messages again later, on its own.

1. On the campaign form, find the **Retry failed messages** card. **Enable Retry** is on by default.
2. Pick a **Retry type**:
   - **Smart retry** (recommended): up to 3 retries. Messages held back by WhatsApp's limits wait 24, 48 and 72 hours after sending. Other short-lived failures wait 6, 12 and 24 hours.
   - **Custom retry**: choose up to 3 retries yourself, each 1 to 72 hours after the attempt before it. Click **Add retry** for another one.

![The Retry failed messages card with Enable Retry, Smart retry and Custom retry](/img/docs/campaigns/creating-campaigns-retry.png)

Good to know:

- Only temporary failures are retried. Numbers that are not on WhatsApp, and other permanent errors, are not.
- **Each re-send uses a message credit.** If you don't have enough credits, the retry waits.
- Contacts who were deleted, opted out or changed their number in the meantime are skipped.
- On the campaign's details page, **Retry progress** shows each attempt. Click **Retry Now** to send the next round straight away, or **Cancel retries** to stop. The **Delivery issues** card lists each contact as **Retrying**, **Recovered** or **Not delivered**.

### Viewing campaign results

After sending, the campaign details page shows real-time delivery stats (see [Campaign Reports](./campaign-reports.md) for a detailed breakdown):
- **Sent** — messages sent to WhatsApp servers
- **Delivered** — messages that reached the contact's phone
- **Read** — messages that were opened and read
- **Failed** — messages that could not be delivered
![Campaign results: Sent, Delivered, Read, Replied, Clicked and Failed](/img/docs/campaigns/campaign-reports-metrics.png)

You can also **export** the contact list with delivery status to a CSV file.

## Tips & best practices

- **Test first**: Send to a small group of 5-10 contacts before blasting your full list
- Learn how to [choose and personalize templates](./campaign-templates.md) for your campaigns
- **Personalize**: Use template variables to include the contact's name — personalized messages get better engagement
- **Timing matters**: Schedule campaigns for when your audience is likely to check their phone (mornings and early evenings tend to work well)
- **Check your quality**: Keep an eye on your WhatsApp quality rating on the dashboard — low quality can reduce your messaging limits
- **No campaign limit**: There is no restriction on the number of campaigns you can create or send

## Frequently asked questions

### Can I send a campaign to contacts who are not saved in Waplify?

No. All recipients must be imported as contacts in Waplify before you can include them in a campaign. You can quickly [import contacts](../contacts/import-contacts.md) using a CSV file.

### What happens if a message fails?

Failed messages are tracked in the campaign report. Common reasons include invalid phone numbers, numbers not on WhatsApp, or billing issues on Meta. You can see the specific failure reason for each contact. If **Retry failed messages** is on, Waplify sends temporary failures again later on its own. See [Retry failed messages](#retry-failed-messages).

### Why did my campaign stop with "Sending stopped"?

If the first 30 messages of a campaign all fail with the same WhatsApp error, the problem is almost always with the campaign itself, not the contacts: for example the template, the media, or your WhatsApp account. Waplify then stops the campaign and does not try the rest, so you don't send the same broken message to everyone. The campaign shows as **Failed**, and its **Timeline** shows a **Sending stopped** card with the error and what to fix. Fix it and send the campaign again. If even one message goes through, Waplify never stops the campaign this way.

### Can I edit a campaign after creating it?

You can edit a campaign that is still in **draft** status. Once a campaign has been sent, it cannot be edited.

### How many contacts can I send to in one campaign?

There is no hard limit from Waplify's side. However, your daily sending limit depends on your Meta verification status and quality rating — 250 customers per day when unverified, rising to 1,000 and beyond once verified. See [WhatsApp Account Info](../account/whatsapp-account-info.md) for the tier breakdown.

### Can I send different messages to different contacts?

Each campaign uses one template, but you can personalize it using **template variables**. For completely different messages, create separate campaigns with different templates.
