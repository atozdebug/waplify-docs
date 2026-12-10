---
title: Creating Templates
description: How to create WhatsApp message templates in Waplify — choose a category, write content, and submit for approval
sidebar_position: 2
keywords: [create WhatsApp template, WhatsApp template builder, design message template, WhatsApp approved templates]
---

## What is Creating Templates?

Message templates are the foundation of WhatsApp business messaging. Every campaign or automated message you send must use an approved template. You have two ways to create them — both end up on Meta for approval.

## How to use it

### Option 1: Create directly in Waplify (recommended)

This is the easiest way — you fill in the template details right inside Waplify, and it submits everything to Meta for you.

1. Go to the **Templates** page in Waplify
2. Click **Create Template**. (Want a head start? Choose **Start from library** from the arrow next to it. See [Template Library](./template-library.md).)
![The Create Template button on the Templates page](/img/docs/templates/creating-templates-page.png)
3. Choose your **template category**:
   - **Marketing** — promotions, offers, updates, newsletters
   - **Utility** — order confirmations, shipping updates, reminders
   - **Authentication** — one-time passwords (OTP), login verification
![The Marketing, Utility and Authentication tabs under Set up your template](/img/docs/templates/creating-templates-category.png)
4. Enter a **template name** (use lowercase with underscores, e.g., `welcome_offer`)
5. Select the **language** for your template
6. Write your **message body** — this is the main content of your message
7. Optionally add:
   - A **header** (text, image, video, or document)
   - A **footer** (small text at the bottom)
   - **Buttons** (quick reply, URL, phone number, or copy code)
<!-- screenshot: Waplify template builder with body, header, footer, and buttons -->
8. Add **sample content** if your template uses variables — Meta uses this to review your template
9. Click **Submit for approval**. Waplify sends your template to Meta for approval. (Not ready yet? Click **Save as draft**.)

### Special Marketing template types

When you choose the **Marketing** category, you can build more than a standard message:

- **Media carousel** — a set of 2 to 10 swipeable cards, each with its own image or video and buttons. Ideal for showcasing several products at once. See [Carousel Templates](./carousel-templates.md) for a full walkthrough.
- **Limited-time offer** — adds a live countdown timer and a tappable coupon-code button, so customers can see exactly how long a deal lasts.

### Authentication templates: how the code reaches your app

When you pick the **Authentication** category, a **Code delivery setup** section appears. It decides how the customer gets the one-time code from WhatsApp into your app or website.

- **Copy code** (the default): the customer copies the code and pastes it in. Quick to set up and works everywhere.
- **One-tap auto-fill**: the customer taps a button and the code fills in by itself. If that can't work, it falls back to Copy code.
- **Zero-tap auto-fill**: the code fills in without any tap. Android only. Tick the zero-tap terms box to submit.

One-tap and zero-tap need your Android app's details under **Android app setup**: the **Package name** and the **App signature hash**. You can add up to 5 apps with **Add another app**. Your app developer has these details.

![The Code delivery setup section with Copy code, One-tap and Zero-tap options](/img/docs/templates/creating-templates-code-delivery.png)

### Message validity period (optional)

While building a template, you can set a **message validity period** — sometimes called "time to live". This controls how long WhatsApp keeps trying to deliver a message sent with this template before it gives up.

1. In the template builder, find the **Message validity period** section
2. Turn on **Set custom validity for your message**
3. Choose a duration from the dropdown
![The Set custom validity for your message switch, turned on](/img/docs/templates/creating-templates-validity.png)

The available durations depend on the template category:

- **Marketing** — from 12 hours up to 30 days
- **Utility** — from 30 seconds up to 12 hours
- **Authentication** — from 30 seconds up to 15 minutes

If you leave this turned off, WhatsApp uses its default of about 10 minutes. Choose a **shorter** period when timing matters — you'll find out quickly if a message failed — and a **longer** period when delivery can wait, so WhatsApp has more chances to retry.

### Option 2: Create on Meta's website

If you prefer, you can also create templates directly on Meta's website and then import them into Waplify.

1. On the Templates page, click the small arrow next to **Create Template**, then **Create on Meta**. This opens Meta's Template Manager in a new tab.
2. Create your template directly on Meta's platform
3. The template appears in Waplify automatically once Meta processes it — there's no manual import step

### Keeping templates in sync with Meta

Templates you create or change on Meta's website appear in Waplify **automatically** — you don't need to import them by hand.

If you want to refresh the list immediately, go to the **Templates** page and click **Sync from Meta** (the round arrows next to the search box). This pulls the latest status and content for every template straight from Meta.
![The Sync from Meta button next to the search box on the Templates page](/img/docs/templates/creating-templates-sync.png)

## Tips & best practices

- **Name templates clearly** — use descriptive names like `order_confirmation` or `monthly_newsletter` so your team can find them easily
- **Keep messages concise** — WhatsApp is a messaging platform, not email. Short, clear messages work best
- **Include opt-out text** in marketing templates (e.g., "Reply STOP to unsubscribe") — this is recommended by Meta and improves approval chances
- **Test your template** by creating a small campaign to yourself before sending it to customers
- **Sync is automatic**: templates created or edited on Meta show up in Waplify on their own. Use the **Sync from Meta** button only when you want an immediate refresh.
- New to templates? Read the [Message Templates Overview](./message-templates.md) to understand how templates and approvals work
- Want to add personalization or images? See [Template Variables & Media](./template-variables-and-media.md) to learn about variables and media headers

## Frequently asked questions

### How long does template approval take?

For verified businesses, approval usually takes a few hours. For new or unverified businesses, it can take up to 24 hours.

### Why was my template rejected?

Common reasons include: unclear purpose, missing opt-out for marketing messages, misleading content, or policy violations. Check Meta's rejection reason and resubmit with corrections.

### Can I create templates directly in Waplify?

Yes! Waplify lets you create templates directly from the Templates page. When you submit, Waplify sends it to Meta for approval on your behalf. You can also create templates on Meta's website and sync them back.

### Can I edit a template after it's created?

Yes. Open the template from the **Templates** page and click **Edit**. If the template is already **Approved**, your changes are sent to Meta for a fresh review and the template returns to **Pending** until it's re-approved — so it can't be used for sending in the meantime.

**Carousel templates are the exception** — they can't be edited at all. To change a carousel, create a new one. See [Carousel Templates](./carousel-templates.md).

### How many templates can I create?

There is no strict limit on the number of templates you can create. However, Meta may have quality-based limits for new accounts.
