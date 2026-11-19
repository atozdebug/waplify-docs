---
title: Inbox Style & Auto-Assignment
description: Set up how your team's WhatsApp inbox works in Waplify — choose a layout and automatically share new conversations across your team
sidebar_position: 3
keywords: [WhatsApp inbox setup, auto-assign conversations, round-robin routing, team inbox settings, same agent multiple WhatsApp numbers]
---

## What are Inbox Style & Auto-Assignment?

These settings control how your team's shared WhatsApp inbox behaves. **Inbox Style** decides the *layout* everyone sees, and **Auto-Assignment** decides how new conversations are *shared* across your team.

Both are workspace-wide settings — only an **Owner** or **Admin** can change them, and the choice applies to everyone in the organization. You'll find them under **Settings → Inbox & routing**.

<!-- screenshot: Settings page with Inbox & routing selected -->

## How to use it

### Choosing your inbox style

There are two layouts:

| Style | Tabs your team sees | Best for |
|-------|--------------------|----------|
| **Team** | Mine, Unassigned, Open, Resolved | Customer service and sales teams that hand off conversations between agents |
| **Simple** | Inbox, Resolved | Businesses that mostly broadcast and only reply to customers occasionally |

To change it:

1. Go to **Settings → Inbox & routing**
2. Under **Inbox style**, choose **Team** or **Simple**
<!-- screenshot: Inbox style picker with Team and Simple options -->

The change takes effect for everyone right away. With the **Team** layout, see [Working as a Team in the Inbox](../chat/team-inbox.md) for how the tabs and assignments work day to day.

### Turning on auto-assignment

Auto-assignment shares brand-new conversations across your team automatically, so nobody has to grab them from the **Unassigned** tab manually.

1. On the **Inbox & routing** page, find the **Auto-assign new conversations** section
2. Switch on **Share new chats across your team**
<!-- screenshot: Auto-assign new conversations section with the "Share new chats across your team" switch turned on -->

New conversations are then handed out using **round-robin**: one by one, in turn, so the workload is shared evenly. A customer always stays with the same teammate for their follow-up messages, and conversations already in someone's inbox don't move.

If your business has more than one WhatsApp number, this section has a second switch, **Same agent on every number**. See below.

### Setting the assignment pool

The **assignment pool** is the group of teammates who receive auto-assigned conversations.

- Click the **Assignment pool** selector and choose the members who should be included
- **Leave it empty to include everyone** — all active team members will share new conversations
<!-- screenshot: assignment pool member selector -->

Any active member — Owner, Admin, Manager, or Agent — can be added to the pool.

### Same agent on every number

This switch only appears if your business has two or more WhatsApp numbers.

Sometimes a customer messages one of your numbers, and later messages another one. Each number has its own chat, so without this switch the second chat could land with a different teammate. Turn on **Same agent on every number** and the new chat goes to the teammate **already talking to that customer** on your other number. The customer deals with one person, and your team doesn't answer the same question twice.

1. Go to **Settings → Inbox & routing**
2. In **Auto-assign new conversations**, switch on **Same agent on every number**
3. Click **Save Changes**
<!-- screenshot: Auto-assign new conversations section with both switches, "Same agent on every number" turned on -->

When this happens, the chat shows a note such as *"Assigned to Priya, who is already chatting with this customer on Sales"*, so everyone can see why the chat went to that teammate.

<!-- screenshot: Activity note in a chat saying it was assigned to the agent already chatting with this customer on another number -->

How it decides:

- **It is off by default.** Nothing changes until an owner or admin turns it on.
- **It works on its own.** You don't need **Share new chats across your team** switched on. If both are on, this switch is checked first, and round-robin handles everyone else.
- **A number's own team comes first.** If you have chosen who gets new chats for a specific number (under **Settings → WhatsApp**, in that number's menu, **Assign new chats to**), those people always get that number's new chats.
- **It only follows open chats.** The other chat must be open and assigned to someone. Resolved chats don't count.
- **It never breaks access rules.** If the teammate isn't allowed to use the number the customer just wrote to, or is no longer an active member, Waplify skips them. It tries the next teammate who has an open chat with this customer, and if there is none, assigns the chat the usual way.

### Reopen behavior

When a customer replies to a conversation you've already resolved, it reopens. The **Reopen behavior** setting decides who gets it:

- **On** — the conversation returns to the agent who originally handled it. If that agent has since been removed or deactivated, it goes to **Unassigned** instead.
- **Off** — the reopened conversation goes straight to **Unassigned** for anyone to pick up.

This only applies when a *customer* reopens a chat by replying. When *you* manually reopen a resolved conversation, it's always assigned to you.

Remember to click **Save Changes** after adjusting auto-assignment, Same agent on every number, or reopen behavior.

### Chatbot settings

The same page also decides whether your chatbot goes quiet once a teammate is handling a chat, and whether replies from your phone pause it. See [Pause bot when a human replies](../chat/pause-bot-when-a-human-replies.md).

## Tips & best practices

- **Most teams should use the Team style** — it prevents two people replying to the same customer. Switch to Simple only if you rarely chat one-to-one.
- **Turn on auto-assignment once you have two or more agents** — it removes the "who's taking this one?" guesswork.
- **Keep the assignment pool to people who actually reply** — leave out teammates who only build campaigns or manage contacts, so conversations don't land with someone who won't see them.
- **Leave Reopen behavior on** — returning customers usually want the person who already knows their issue.
- **Have more than one number? Try Same agent on every number.** It suits businesses whose customers save both numbers, for example a sales line and a support line. One teammate sees the whole story.
- **Check number access first.** The switch only reaches teammates who can use both numbers, so make sure your agents have access to the numbers they should cover.
- Changing the inbox style affects everyone instantly, so let your team know before you switch it.

## Frequently asked questions

### Who can change these settings?

Only **Owners** and **Admins**. Managers and Agents can see the page, but the controls are read-only for them.

### What's the difference between the Team and Simple inbox styles?

**Team** splits conversations into Mine, Unassigned, Open, and Resolved tabs so a group can divide the work. **Simple** shows one combined Inbox plus Resolved — better when one person handles replies. Both layouts can still resolve and reopen conversations.

### How does round-robin assignment work?

Waplify gives each new conversation to the next teammate in the pool, in turn. Over time everyone gets a roughly equal share. Once a customer is assigned to someone, their future messages stay with that same teammate.

### Will auto-assignment move conversations already in my inbox?

No. Auto-assignment only applies to **new** conversations. Anything already assigned stays where it is.

### Does Same agent on every number need round-robin switched on?

No. **Same agent on every number** works even when **Share new chats across your team** is off. If the customer isn't already talking to anyone on another number, the chat simply waits in **Unassigned** as usual.

### What if the agent can't use the other number?

Waplify won't assign a chat to someone who doesn't have access to that number. It moves on and assigns the chat the normal way: round-robin if it is on, otherwise **Unassigned**.

### I set agents for one of my numbers. Which rule wins?

The number's own list wins. If you picked who gets new chats for a number under **Settings → WhatsApp → Assign new chats to**, those people always get that number's new chats, even when Same agent on every number is on.

### What happens if my assignment pool is empty?

Every active team member is included automatically. Auto-assignment never runs out of people to assign to, as long as you have active members.

### A teammate left — what happens to their conversations?

Their open conversations stay assigned to them until someone reassigns them. If a *customer* reopens one of their resolved conversations and Reopen behavior can't reach them, it falls back to **Unassigned**.
