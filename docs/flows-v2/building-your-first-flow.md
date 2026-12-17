---
title: Build Your First Flow
description: How to build, trigger, validate, and publish a WhatsApp chatbot in the Waplify Automations builder
sidebar_position: 2
keywords: [WhatsApp flow builder, build WhatsApp chatbot, publish WhatsApp flow, flow triggers, flow validation]
---

## Build your first flow

This guide walks you through the Automations builder: adding blocks, choosing how the flow starts, checking it for problems, and publishing it.

### Create a flow

1. Go to **Automations** in the sidebar
2. Click **New Flow**
3. Give it a name at the top of the builder, then start adding blocks

![The New Flow button on the Automations page](/img/docs/flows-v2/building-your-first-flow-new.png)

### Get to know the builder

When you open a flow you'll see:

- **The canvas** — the open space where you place and connect blocks
- **The blocks panel** — your library of blocks, grouped into **Send**, **Ask**, **Utility**, and **Connectors**
- **The toolbar** (top) — your flow name and status, plus **Save**, **Validate**, and **Publish**, and buttons for **triggers** (⚡), **flow settings** (⚙), and **validation issues** (⚠)

<!-- screenshot: Flow Builder V2 canvas with the blocks panel and toolbar labeled -->

### Add and connect blocks

1. **Start from the Start block** — every flow begins with a Start block that's already on the canvas. It defines how the flow begins (see [How your flow starts](#how-your-flow-starts) below).
2. **Drag a block** from the panel onto the canvas.
3. **Connect blocks** — drag a line from one block's output dot to the next block's input. This sets the order the conversation follows.
4. Blocks that offer choices (buttons, lists, conditions) have **multiple outputs**, so each option can lead somewhere different.

### Configure a block

Click any block to open its settings. As you edit a message, a **live preview** on the side shows roughly what the customer will receive in WhatsApp — so you can see your message take shape as you type.

<!-- screenshot: A Send Text block open, with the live WhatsApp preview on the right -->

To personalize a message, **type `/`** in any text field (or click the `{}` button) to drop in a saved answer or a contact detail like `{{contact.first_name}}`. See [Ask questions & save answers](./asking-questions-and-saving-answers.md) for the full picture.

## How your flow starts

A flow only runs when something **triggers** it. Open the **triggers** panel (the ⚡ button in the toolbar) to set this up. The most common triggers are:

- **Keyword** — the customer sends a word or phrase you choose (for example, "menu" or "pricing")
- **Button tap** — the customer taps a button in a message
- **Fallback** — a catch-all that runs when a message doesn't match anything else
- **Ad click (Click-to-WhatsApp)** — someone taps a Facebook or Instagram ad that opens WhatsApp — see [More ways to start a flow](./more-ways-to-start.md)

More advanced triggers are also available:

- **Template reply** — the customer taps a button on one of your template messages
- **Contact created or updated** — the flow starts when a contact changes in a way you choose (see [More ways to start a flow](./more-ways-to-start.md))
- **Webhook** — another system starts the flow by calling Waplify (see [Start a Flow from Another Tool](./start-a-flow-from-another-tool.md))
- **Pattern match** — an advanced text-matching rule, available as an option inside the Keyword trigger

:::tip Use specific keywords
Give each flow its own clear trigger words (like "menu" or "support") so two flows don't compete for the same message.
:::

## Check it before you go live

Click **Validate** to have Waplify scan your flow and flag anything incomplete — a missing message, an unconfigured option, or a trigger that can't fire. Issues appear in the **validation issues** panel (⚠) with a clickable link straight to the block that needs attention.

<!-- screenshot: Validation panel listing issues with clickable links -->

:::caution
You can't publish a flow that still has errors. Validate first, fix what's listed, then publish.
:::

## Publish your flow

1. Make sure every block is connected and configured
2. Set up at least one **trigger** so the flow knows when to run
3. Click **Validate** and clear any issues
4. Click **Publish**

Your flow's status changes to **Active** and it starts responding to customers right away. Need to take it offline? You can unpublish or archive it any time.

## Build with AI

Don't want to start from a blank canvas? Click **Build with AI** in the toolbar. You describe the flow in plain words to an AI chat you already use (ChatGPT, Gemini or Claude, free accounts work too), and it writes the flow for you:

1. Click **Build with AI**, then **Download AI kit**. This one file teaches the AI how Waplify flows work.
2. Open ChatGPT, Gemini or Claude and attach the kit file to a new chat.
3. In Waplify, click **Copy message**, paste it into the chat, and add the flow you want. For example: *"When someone messages 'hi', greet them, ask for their name and email, then send our price list."*
4. The AI may ask a few quick questions, then replies with a block of code. Copy all of it.
5. Back in Waplify, paste the code into the **Build with AI** box and click **Add to builder**. The flow appears on the canvas.
6. Click **Save**, then **Validate**. If anything is flagged, paste the message back into the same AI chat and it sends a fixed version. Then **Publish**.

<!-- screenshot: Build with AI dialog showing Download AI kit, Copy message and the paste box -->

:::tip
Keep using the same chat for changes, like "add a step that asks for their city". The AI remembers your flow and sends back the whole updated version. Prefer files? Save the code as a `.json` file and use **Import a .json file instead**.
:::

## Import, export, and reuse

From the **⋯ menu** in the toolbar you can:

- **Export JSON** — download your flow as a file (a handy backup, or to share with someone)
- **Import JSON** — load a flow file onto the canvas
- **Clear canvas** — start over

## Flow settings

Click **Settings** at the top of the builder. The window has a menu on the left. Pick a section to see its options:

- **Timing**: how soon the same person can start this flow again, and how long the bot keeps a paused chat before it ends the flow.
- **No reply**: what happens when the customer stops answering. See [When the customer stops replying](./when-the-customer-stops-replying.md).
- **When it ends**: after the last step, keep the chat open, mark it as resolved, or assign it to someone.
- **Variables**: values the flow can save and reuse while it runs, like an answer or a counter.

If a section needs a fix before you can save, it shows a red dot in the menu.

<!-- screenshot: Flow settings window with the menu on the left -->

## Tips & best practices

- **Plan on paper first** — sketch the conversation before you build it
- **Keep flows focused** — a separate flow for "pricing", "support", and "order status" is easier to manage than one giant flow
- **Save often** — the toolbar shows an **Unsaved** indicator when you have changes waiting
- **Always Validate before Publish** — it catches the small mistakes that break a live bot

## Frequently asked questions

### Can I edit a flow after publishing it?

Yes. Open it, make your changes, Validate, and Save/Publish again. Updates take effect for new conversations.

### What happens if a customer types something unexpected?

It depends on how you built the flow. Guiding people with **buttons and lists** — instead of relying on free typing — keeps them on a path your flow can handle. You can also use a **Fallback** trigger to catch anything that doesn't match.

### How do I test a flow?

Publish it (or use a test keyword) and message your own WhatsApp number to walk through it. While building, the **live preview** shows how each message will look. You can also test [Connectors](./connecting-other-tools.md) from within their settings.

### Where do I see the conversations my flow handled?

On the **Automations** page, open a flow's menu and choose **View Sessions**. See [Monitor your flows](./monitoring-your-flows.md).
