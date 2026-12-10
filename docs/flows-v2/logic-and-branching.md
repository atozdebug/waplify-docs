---
title: Logic & Branching
description: Send a WhatsApp conversation down the right path with conditions, switches, business hours, delays, and delivery checks in Waplify Automations
sidebar_position: 4
keywords: [WhatsApp bot logic, conditional flow, if then WhatsApp bot, business hours bot, flow branching]
---

## Logic & branching

Logic blocks decide **which way a conversation goes**. Use them to react to what a customer said, who they are, the time of day, or whether your last message was delivered.

## Condition

A **Condition** block checks one or more rules and sends the conversation down a **true** or **false** path.

You can combine several rules with **AND** / **OR**:

- **AND** — every rule must be true (e.g. *is a returning customer* **and** *order total is over 1000*)
- **OR** — any one rule is enough

Rules are checked left to right. Each rule compares a value (often a saved answer or contact detail) using one of these checks:

| Check | Meaning |
|-------|---------|
| **Equals / Does not equal** | Matches (or doesn't match) an exact value |
| **Greater than / Less than** | Compares numbers (with "or equal to" options) |
| **Contains / Does not contain** | The text includes (or doesn't include) something |
| **Starts with / Ends with** | The text begins or ends with something |
| **Is empty / Is not empty** | Whether there's any value at all |
| **Matches a pattern** | An advanced rule for flexible matching |

<!-- screenshot: Condition block with two rules joined by AND, and true/false outputs -->

## Switch

A **Switch** block is like a Condition with **many** paths instead of just two. You list the values you care about, and each gets its own output. Anything that doesn't match falls through to a **default** path.

Use a Switch when one value can lead to several different replies — for example, routing "Sales", "Support", and "Billing" each to their own branch.

## Business Hours

A **Business Hours** block checks the current time and branches into **open** or **closed**. Use it to reply instantly during the day and send an "we'll get back to you" message after hours.

<!-- screenshot: Business Hours block with open and closed outputs -->

## Delay

A **Delay** block pauses the conversation before the next step — wait a few minutes, hours, or days. Handy for spacing out follow-ups so they don't all arrive at once.

## Wait for Status

A **Wait for Status** block holds the flow until an earlier message is **delivered** or **read**, then branches:

- **Delivered/Read** — the message reached the customer, so carry on
- **Failed** — the message couldn't be delivered, so handle it differently
- **Timed out** — too much time passed, so the flow moves on safely instead of waiting forever

This lets you do things like: send an offer, wait until it's read, and only then send the follow-up.

:::note
Wait for Status always has a safe time limit, so a conversation can never get permanently stuck waiting for a status that never arrives.
:::

## Jump To (advanced)

A **Jump To** block sends the conversation to another block in the same flow. It's useful for loops ("ask again") or for reusing a shared section without rebuilding it. Waplify caps how many steps a flow can run so a loop can't go on forever.

## Go to Flow: continue in another flow

A **Go to Flow** block hands the customer to a different flow. Use it to split one big bot into small flows that are easier to build and fix. For example, keep your main menu in one flow, and "Track my order" and "Talk to sales" in their own flows.

1. In the blocks panel, find **Utilities** and drag **Go to Flow** onto the canvas.
2. Connect it after the step where the customer should move on.
3. Open the block and pick the **Flow to go to**.
4. Under **Start at**, keep **The beginning (its Start step)**, or pick a starting point you added to that flow with a **Flow Entry** block (see below).
5. Connect the **If it can't go** output to what should happen if the handover fails, for example a message or a handover to your team.

![The Go to Flow block with Flow to go to and Start at](/img/docs/flows-v2/go-to-flow-block.png)

What happens when the customer reaches the block:

- **This flow ends** and the other flow starts straight away.
- **Every saved value goes with them**, so `{{session.name}}` and your other variables still work in the next flow.
- The other flow must be **live** (published and on). If it is not, the customer goes down **If it can't go**.
- The other flow must run on the **same WhatsApp numbers** as this one. Waplify checks this when you publish.
- A flow can't go to itself. Use **Jump To** for that.

### Flow Entry: a starting point other flows can use

A **Flow Entry** block (also under **Utilities**) marks a named starting point inside a flow, for example "Menu without greeting". Other flows can then send customers straight there with **Go to Flow** > **Start at**. Give each Flow Entry a clear **Name**.

:::tip
Before you turn off, archive or delete a flow, Waplify tells you which other flows send customers to it with Go to Flow, so you don't break them by accident.
:::

:::info
If your plan doesn't include Go to Flow, the block shows a lock in the blocks panel. Click it to see your upgrade options. Flow Entry is available on every plan.
:::

## Tips & best practices

- **Name your branches in your head** — before connecting a Condition, know what "true" and "false" should each do
- **Always connect the `false`/`default` path** — don't leave a branch as a dead end
- **Prefer a Switch over many stacked Conditions** when one value has several outcomes — it's easier to read
- **Use Business Hours** so customers always get *some* reply, even after hours
- **Split big bots with Go to Flow.** Small flows are easier to read, test and change

## Frequently asked questions

### What can a Condition check?

Usually a **saved answer** (from an Ask block) or a **contact detail**. See [Ask questions & save answers](./asking-questions-and-saving-answers.md) for how values get saved.

### What's the difference between Condition and Switch?

A **Condition** has two outcomes (true/false). A **Switch** has many, plus a default — use it when a single value can lead to several different paths.

### Do I need a Condition to branch on a button choice?

Often not. **Ask Buttons** and **Ask List** blocks can branch directly — each option has its own output. Reach for a Condition or Switch when you need to branch on something else, like a number range or a contact detail. See [Branch on each button or list option](./asking-questions-and-saving-answers.md#branch-on-each-button-or-list-option).

### Can the flow wait for a real person, not just a status?

To bring a human in, use **Assign to Agent** — see [Hand off to a human](./handing-off-to-a-human.md). **Wait for Status** is only about whether your *message* was delivered or read.
