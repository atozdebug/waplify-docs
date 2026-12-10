---
title: Quick Responses
description: How to create and use quick responses — reusable reply templates that speed up WhatsApp customer chats
sidebar_position: 3
keywords: [WhatsApp quick replies, canned responses WhatsApp, WhatsApp reply templates, fast WhatsApp responses]
---

## What are Quick Responses?

Quick Responses are pre-written message templates you can use in the chat inbox. Instead of typing the same reply over and over, you create it once and insert it with a click. They are great for common questions, greetings, or standard replies.

## How to use it

### Creating a quick response

1. Go to **Settings > Quick Responses** from the sidebar
2. Click **Create New**
![The Create Quick Response window](/img/docs/chat/quick-responses-create.png)
3. Fill in:
   - **Name** — a short label to identify this response (e.g., "Business Hours")
   - **Message** — the actual text you want to send
   - **Type** — choose text, image, video, audio, document, or **Form**
4. If you chose a media type, upload the media file
5. For a **text** quick response, you can optionally add **buttons** — see [Adding buttons](#adding-buttons-to-a-quick-response) below
6. Click **Save**

### Sending a WhatsApp Form from a quick response

Save a [WhatsApp Form](/docs/flows-v2/whatsapp-forms) as a quick response, and your team can send it in two clicks.

1. When creating the quick response, set **Type** to **Form**
2. Under **Form**, pick one of your published forms (**Choose a published form**)
3. Set the **Button label** the customer taps (for example "Open form"), and an optional **Header** and **Footer**
4. Click **Save**

In a chat, pick the quick response. The **Send form** box opens with everything filled in. Check it and click **Send form**. The customer gets your message with a button that opens the form inside WhatsApp, and their answers show up in the chat and under Forms.

![The Send form box in a chat](/img/docs/chat/quick-responses-send-form.png)

Good to know:

- Only **published** forms can be sent. If a form is unpublished later, the quick response asks you to choose another one.
- Like any normal reply, it can only be sent while the 24-hour chat window is open.
- The **Form** type only shows if your plan includes WhatsApp forms.

### Adding buttons to a quick response

A **text** quick response can include tappable buttons, just like the buttons on campaign messages. They're a simple way to guide a customer to the next step.

You can add **one** of these (not both):

- **Up to 3 reply buttons** — the customer taps one and their choice comes straight back to you as a reply (for example: *Yes* / *No*)
- **One website button** — opens a link you choose (for example: *Visit our store*)

To add buttons:

1. Create or edit a **text** quick response
2. In the **Buttons** section, click **Add a button**
<!-- screenshot: Buttons section of the quick response editor -->
3. Choose **Custom reply** for reply buttons, or **Visit website** for a website button
4. Type a short button label (up to 20 characters)
5. For a website button, also enter the full web address (starting with `https://`)
6. Check the live **Preview** to see how the message will look, then click **Save**

:::note
Buttons can only be added to **text** quick responses. When a quick response has buttons, its message text is limited to 1,024 characters.
:::

### Using quick responses in chat

1. Open a conversation in the **Chat** inbox
2. In the message input area, click the **Quick Response** icon
<!-- screenshot: Quick Response picker in chat -->
3. Browse or search for the response you want
4. Click on it. What happens next depends on the quick response:
   - **Text** — the message drops into the input box, ready for you to edit and send
   - **Image, video, or document** — a window opens so you can add or change the caption before sending
   - **With buttons** — a confirmation window opens showing the message and its buttons; review it (edit the text if you like), then click **Send**
5. A quick response is **never sent automatically** — you always review it first

### Editing or deleting a quick response

1. Go to **Settings > Quick Responses**
2. Click on any response to **edit** it
3. Or click the **delete** icon to remove it

## Tips & best practices

- Create quick responses for your **most common replies** — business hours, pricing, directions, thank you messages
- Use **descriptive names** so you can find them quickly when chatting
- You can include **placeholders** in your messages (like `{name}` or `{order_id}`) that you fill in each time you use the response
- Quick responses with media (images, documents) are useful for sending price lists, menus, or brochures repeatedly
- Keep your quick response library organized — delete outdated ones to keep the list manageable
- Once your quick responses are ready, head to the [Inbox](./inbox-overview.md) to start using them while [sending messages](./sending-messages.md) to customers

## Frequently asked questions

### Can all team members use the same quick responses?

Quick responses are available to all team members who have chat access in your organization.

### Is there a limit on how many quick responses I can create?

There is no strict limit. Create as many as you need.

### Can I use quick responses in campaigns?

No. Quick responses are only for one-on-one chat conversations. For campaigns, you use WhatsApp message templates.

### Can I include images or documents in a quick response?

Yes. When creating a quick response, you can choose a type other than text and upload media. This makes it easy to send product images, PDF menus, or other files with a single click.

### Can I add buttons to a quick response?

Yes. A text quick response can include up to 3 reply buttons (the customer taps to reply instantly) or one website button (opens a link). When you use it in chat, a confirmation window lets you review the message and buttons before sending. See [Adding buttons](#adding-buttons-to-a-quick-response) above.

### Can I search for a quick response?

Yes. The quick response picker in the chat has a search function. Just type a keyword to find the response you need.
