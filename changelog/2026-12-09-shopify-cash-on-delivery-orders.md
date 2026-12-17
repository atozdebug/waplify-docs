---
title: "Shopify: Separate Messages for Cash on Delivery, and Confirm or Cancel Orders from an Automation"
tags: [shopify, automation, commerce]
---

If your Shopify store takes cash on delivery (COD) orders, you can now treat them differently from prepaid ones. Send a different order confirmation for each, and let an automation confirm or cancel a COD order based on what the customer replies.

<!-- truncate -->

## What is new

- **Separate confirmation messages.** In **Apps & Integrations**, open **Shopify**, then the **Order Status** tab. Under **Order confirmation message**, choose **Separate for cash on delivery and prepaid**. Pick a template for each. Leave one off if you only want to confirm the other. Choose **One message for every order** to keep a single message for both.
- **A new automation start: Shopify order placed.** An automation can now start when a customer places an order on your store. You can start it for all orders, only COD, or only prepaid.
- **A new step: Shopify Order.** Add it to an automation to change the order in Shopify. Choose **Confirm the order**, **Cancel the order** or **Add tags to the order**. The step has two exits, **Success** and **Failure**, so you can handle a problem.
- **Save buyers as contacts.** Tick **Save buyers as contacts** and every buyer is added to Contacts with the tag `shopify`.

## How it works for a COD order

1. A customer places a COD order.
2. Your automation starts and sends a template asking them to confirm.
3. You can then build it so that, if they confirm, the **Shopify Order** step marks the order **COD Confirmed**, so your team knows it is safe to ship.
4. If they decline, a second **Shopify Order** step can cancel the order in Shopify. No refund is made, because a COD order has taken no payment. Orders that have already shipped are left alone.

Messages to shoppers use approved WhatsApp templates. See [Message Templates](/docs/templates/message-templates) and [Connecting Other Tools](/docs/flows-v2/connecting-other-tools). To set up the store first, read the [Shopify post](/changelog/2026/10/20/shopify-integration).
