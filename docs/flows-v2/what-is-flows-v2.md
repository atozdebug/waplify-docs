---
title: What are Automations?
description: Automations is Waplify's WhatsApp chatbot builder. Ask questions, save answers, branch on replies, hand off to your team, and connect to other tools
sidebar_position: 1
keywords: [WhatsApp chatbot builder, Automations, Flows V2, WhatsApp automation, conversational flow, WhatsApp bot]
---

## What are Automations?

**Automations** is where you build WhatsApp chatbots in Waplify. Each chatbot is called a **flow**. You design the conversation on a visual canvas, and the flow runs on its own, day and night. Your bot can:

- **Ask customers questions** and save their answers (name, email, order number, a photo, a location, and more)
- **Make decisions** based on what someone says or who they are
- **Hand the chat to a real person** on your team at exactly the right moment
- **Connect to your other tools**, for example call an external service or read and write Google Sheets

:::note Flows V2 is now called Automations
On 2 December 2026 the **Flows V2** item in the sidebar was renamed **Automations**. Your flows did not change, and old links still open the right page. The older flow builder was retired at the same time.
:::

Don't want to build from scratch? The [Automations library](./automations-library.md) has ready-made automations, such as a welcome message and an off-hours reply, that you switch on from a short form.

![The Automations page with the Library and New Flow buttons](/img/docs/flows-v2/what-is-flows-v2-list.png)

## What you can build

Each capability has its own guide:

- [Automations library](./automations-library.md): ready-made automations you switch on from a short form
- [Build your first flow](./building-your-first-flow.md): the builder, triggers, validating, and publishing
- [Ask questions & save answers](./asking-questions-and-saving-answers.md): capture input and personalize messages
- [Logic & branching](./logic-and-branching.md): send the conversation down the right path
- [Hand off to a human](./handing-off-to-a-human.md): pass the chat to your team
- [Connect to other tools](./connecting-other-tools.md): APIs and Google Sheets
- [Monitor your flows](./monitoring-your-flows.md): see and replay every conversation

## The building blocks

You build a flow by dragging **blocks** onto the canvas and connecting them. Blocks come in four groups:

- **Send**: send a message (text, buttons, a list, media, a location, an approved template, or an interactive form)
- **Ask**: ask the customer for something and save their answer
- **Utility**: logic and timing: conditions, switches, business hours, delays, waiting for delivery, and handing off to an agent
- **Connectors**: talk to other tools: call an API or use Google Sheets

## Flow statuses

The Automations page has tabs for **All**, **Active**, **Draft** and **Archived**. Every flow shows a status badge:

| Status | What it means |
|--------|----------------|
| **Draft** | Still being built, not responding to customers yet |
| **Active** | Published and live, responding to its triggers |
| **Archived** | Switched off and stored for reference |

A flow made from the library also shows a **Library** badge.

## Frequently asked questions

### Do I need technical knowledge to use Automations?

No. Building, asking questions, branching, and handing off to your team are all visual, with no code. The only advanced part is the [Connectors](./connecting-other-tools.md) (calling an API), which a developer can help set up.

### I used Flows V2. Where did it go?

It is the same thing with a new name. Click **Automations** in the sidebar. Your flows, their sessions and their settings are all there.

### Do I need approved templates?

Only for the **Send Template** block, which sends a pre-approved WhatsApp [template](../templates/message-templates.md). Most other blocks send normal messages that work inside an open conversation.

### Is it really a chatbot? Does it run 24/7?

Yes. Once a flow is **Active**, it responds to its triggers automatically at any time, even when your team is offline.
