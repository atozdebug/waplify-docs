---
title: Payments & Invoices
description: How to view payment history, download invoices, and manage your Waplify subscription billing
sidebar_position: 2
keywords: [Waplify payment history, download invoice Waplify, Waplify billing, WhatsApp marketing invoices]
---

## What are Payments & Invoices?

Waplify keeps a record of all your payments and generates invoices for each transaction. You can view your complete payment history, check payment statuses, and download invoices from your account settings.

## How to use it

### Viewing payment history

1. Go to **Settings > Subscription** from the sidebar
2. Scroll down to the **Payment History** section
<!-- screenshot: Payment history table showing past payments -->
3. Each entry shows:
   - **Plan type** — which plan the payment was for
   - **Amount** and **currency**
   - **Payment status** — successful, failed, or pending
   - **Date** of the transaction

### Downloading an invoice

1. In the Payment History section, find the payment you need an invoice for
2. Click the **Invoice** or **Download** link next to that payment
3. The invoice will open with your payment details

### Retrying a failed payment

1. If a payment has failed, you will see a **Retry** option
2. Click **Retry Payment** to attempt the payment again
3. The Razorpay payment window will open for you to complete the transaction

### Adding your billing details to past invoices

Your invoices show the billing details you had when you paid. If you add something later, such as your GSTIN or business address, Waplify can add it to earlier invoices that left it blank.

1. Go to **Settings > Subscription** and find the **Billing details** card
2. Fill in the missing details and click **Save**. They appear on your next invoice.
3. If earlier invoices are missing any of these details, the **Update previous invoices?** box opens. Each invoice shows what will be added, for example "Adds: GSTIN / tax number".
4. Click **Update** to add the details, or **Not now** to leave them. If you choose Not now, a note with a **Review** button stays on the page so you can do it later.

![The Update previous invoices box listing invoices and the details they will get](/img/docs/billing/payments-and-invoices-past-invoices.png)

Good to know:

- Waplify only **fills in blanks**. Nothing an invoice already shows is changed.
- Some invoices can't be updated here, for example when the GST return for that month may already be filed, or when the new details would change how tax was charged. The box lists these under **Needs support** with the reason. Email support@waplify.io to change them.
- Only people who can manage billing see this.

### Understanding your charges

Waplify has **two separate types of charges**:

| Charge | Paid to | Description |
|--------|---------|-------------|
| **Waplify Subscription** | Waplify | Platform access fee (quarterly, yearly, 2-year, or lifetime) |
| **WhatsApp Messaging** | Meta (Facebook) | Per-conversation charges for messages sent through WhatsApp |

Your Waplify payment history only shows the platform subscription charges. Meta messaging costs are managed separately on Meta's billing portal.

## Tips & best practices

- Keep your payment method updated to avoid failed payments and service interruptions
- Download invoices promptly if you need them for accounting or tax purposes
- If a payment fails, check with your bank first — most failures are due to card declines or insufficient balance
- Remember that your Waplify subscription and WhatsApp messaging costs are billed separately by different companies — see [Subscription Plans](./subscription-plans.md) for details on what each plan includes

## Frequently asked questions

### What payment methods does Waplify accept?

Waplify uses Razorpay, which supports credit cards, debit cards, UPI, net banking, and wallets depending on your region.

### Can I get a GST invoice?

Yes. Add your business name, address and GSTIN under **Settings > Subscription > Billing details**. They appear on every invoice after that, and you can add them to earlier invoices too. See [Adding your billing details to past invoices](#adding-your-billing-details-to-past-invoices).

### What happens if my payment fails?

Nothing is charged automatically, so a failed payment just means the plan wasn't bought or renewed. Your current plan keeps running until its end date. Check with your bank, then try again from **Settings > Subscription**. If your plan has already ended, everything keeps working for about 3 more days before most of the app pauses until you renew.

### Do I get charged for WhatsApp messages through Waplify?

No. WhatsApp messaging costs are charged directly by Meta to the payment method you set up on Meta's billing portal. Waplify does not add any markup to messaging costs.

### Can I switch between quarterly, yearly and 2-year billing?

Yes, from the Subscription page. Moving to a higher plan or a longer period takes effect immediately, and you get credit for the days you haven't used. Moving to a lower plan is scheduled for the end of your current period. On a 2-Year plan, you can switch to a shorter period when your 2 years end.
