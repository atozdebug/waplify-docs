---
title: Inbox Overview
description: Manage all your WhatsApp customer conversations in one inbox — filter, assign, and reply in real time
sidebar_position: 1
keywords: [WhatsApp inbox, WhatsApp chat management, team inbox WhatsApp, WhatsApp business inbox, multiple WhatsApp numbers inbox]
---

## What is the Inbox?

The Waplify Inbox is where you see and manage all your WhatsApp conversations. When customers reply to your campaigns or send you a message, it appears here in real time. Think of it as your WhatsApp business inbox — all conversations with all contacts, in one place.

## How to use it

### Navigating the inbox

1. Go to **Chat** from the sidebar
![The Chat inbox: conversation list on the left, the open chat in the middle, customer details on the right](/img/docs/chat/inbox-overview-inbox.png)
2. On the left, you will see your **conversation list** — all contacts you have exchanged messages with
3. Click on any conversation to open it and see the full **message history**
4. On the right, you will see the **message area** with the conversation thread

### Working as a team

If more than one person handles your WhatsApp messages, the inbox is organized into tabs so the work can be shared:

- **Mine** — conversations assigned to you
- **Unassigned** — conversations waiting for someone to pick them up
- **Open** — conversations your teammates are handling
- **Resolved** — conversations marked as finished

You can **assign** a conversation to a teammate, **resolve** it when it's done, and **reopen** it later. For the full workflow, see [Working as a Team in the Inbox](./team-inbox.md).

If your inbox shows only **Inbox** and **Resolved** tabs, your workspace is using the Simple layout — an owner or admin can change this in [Inbox Style & Auto-Assignment](../team/inbox-setup.md).

### Understanding the messaging window

WhatsApp lets you send free-form messages only within a **24-hour window** after the customer's last message. Each conversation shows where it stands:

| Window | What it means |
|--------|---------------|
| **Open** | The 24-hour window is active — you can send any message freely |
| **Closed** | The window has expired — you can only send approved template messages |

A colored ring next to the customer's name counts down the time remaining in the window.

:::info
The 24-hour window is a WhatsApp policy, not a Waplify limitation. After it closes, you need an approved template message to restart the conversation.
:::

### Replying from your WhatsApp Business app too (coexistence)

You don't have to answer every customer from Waplify. If you reply to someone directly in the **WhatsApp Business app** on your phone, Waplify keeps everything in sync:

- Your phone reply **appears in the Waplify inbox** as an outgoing message, so your whole team sees the full conversation — including any photos or files you sent.
- **Unread counts stay accurate.** When you read or reply on your phone, Waplify clears the unread badge too, so the inbox doesn't pile up with chats you've already handled.
- **Your chatbot steps aside.** If a flow is running for that contact and you jump in from your phone, the bot **automatically pauses** so it never talks over you.

This "answer from anywhere" behaviour is on by default. Owners and admins can control the auto-pause in [Inbox Style & Auto-Assignment](../team/inbox-setup.md).

![A reply sent from the WhatsApp Business app shows in the chat, and the bot pauses](/img/docs/chat/inbox-overview-phone-reply.png)

### Searching for conversations

1. Use the **search bar** at the top of the conversation list
2. Type a contact's name or phone number to find their conversation
![Searching the conversation list for a customer by name](/img/docs/chat/inbox-overview-search.png)

If your business has more than one WhatsApp number, search sits behind a small search icon instead. See [Searching when you have several numbers](#searching-when-you-have-several-numbers).

### When you have more than one WhatsApp number

If you have connected two or more WhatsApp numbers, each number keeps its own chats. So when the same customer messages two of your numbers, you see **two chats**, one for each number. Your reply always goes out from the number that chat belongs to, so the customer hears back on the number they wrote to.

Waplify links these chats together so you never lose track of who you are talking to.

:::info
Everything in this section only shows up for businesses with two or more WhatsApp numbers. With one number, your inbox looks exactly as described above.
:::

#### See which number a chat is on

In the chat list, each customer's photo has a **small badge** in the corner showing the photo of your number that the chat is on. Hover over the badge to see the number's name.

<!-- screenshot: Chat list rows with a small number photo badge on each customer's photo -->

#### Show chats from one number

Above the chat list there is a **numbers button**. It says **All numbers** when you are seeing chats from every number.

1. Click the numbers button
2. Pick one number to see only its chats, or pick **All numbers** to see everything again

The menu shows how many unread chats each number has. If you have six or more numbers, a **Search numbers** box appears at the top of the menu. Waplify remembers your choice on this device.

<!-- screenshot: Numbers button menu with All numbers, each number and its unread count -->

You only see the numbers your admin has given you access to.

#### Searching when you have several numbers

1. Click the **search icon** next to the numbers button, or press **/** on your keyboard (when you are not typing in a box)
2. Type a contact's name or phone number
3. Press **Esc** or click the **X** to clear the search and close it

<!-- screenshot: Search box open across the top of the chat list -->

#### Switch between a customer's chats

When you open a chat, the header shows the name of the number the chat is on. If the same customer also has chats on your other numbers, you will see a tag next to the number name, such as **2 chats**.

1. Click the number name or the **2 chats** tag
2. A menu opens with every chat you have with this customer. Each one shows the number, the last message, the time, and any unread messages. A tick marks the chat you have open.
3. Click a chat to switch to it

<!-- screenshot: Chat header with the number name, the "2 chats" tag and the open menu -->

A **blue dot** on the tag means another chat with this customer has unread messages. It goes away once you open that chat.

If a number has been disconnected, its chat says **Read only** in the menu. You can still open it and read the history.

### Selecting several chats

You can mark many chats as read, or delete them, in one go.

1. In the chat list, click the **⋯** menu at the top and pick **Select chats**. (You can also pick **Select** in a chat's own menu, or hold Ctrl and click a chat.)
2. Tick the chats you want. **Select all** picks every chat loaded in the list.
3. In the bar at the top, click **Mark as read**, or **Delete chats** (Owners and Admins only).
4. Press **Esc** or click the **X** to leave.

![Two chats selected, with the Mark as read and Delete chats buttons in the bar above the list](/img/docs/chat/inbox-overview-select-chats.png)

**Mark as read** clears the unread mark for your whole team, not just for you.

### Deleting a chat

Owners and Admins can delete a chat they no longer need in the inbox.

1. Open the chat, click **More actions** (**⋯**) at the top right, and click **Delete chat**. Or use **Delete chats** after selecting several (see above).
2. Read the message and click **Delete chat** to confirm.

![The Delete chat window, with Cancel and Delete chat](/img/docs/chat/inbox-overview-delete-chat.png)

What deleting does:

- The chat's messages are removed from the inbox **for everyone in your team**. There is no undo.
- The customer keeps their copy on WhatsApp.
- Campaign reports and your dashboard numbers do not change.
- If the customer messages you again, the chat comes back with only the new messages.

### Checking conversation counts

At the top of the inbox, you can see a summary of your conversations by status — how many are open, how many total conversations you have.

## Tips & best practices

- Check your inbox regularly — quick responses to customer messages improve satisfaction and can help your WhatsApp quality rating
- **Open conversations** (within the 24-hour window) are the best time to engage — you can [send free-form text](./sending-messages.md) without needing a template
- If a conversation is closed, send a template message to re-engage the contact
- Use the inbox to handle customer support queries, follow up on campaign responses, and build relationships. Save time on repetitive replies with [Quick Responses](./quick-responses.md)
- With more than one number, glance at the **chats** tag in the header before you reply. If the customer already asked something on your other number, you can answer both in one go
- Give each number a clear name and photo, so the badges in your chat list are easy to tell apart
- If a customer often writes to more than one of your numbers, an owner or admin can turn on [Same agent on every number](../team/inbox-setup.md#same-agent-on-every-number) so one teammate handles all of their chats

## Frequently asked questions

### Do I get notified when a customer sends a message?

Yes. New messages appear in real time in the inbox. If you have the Waplify tab open, you will see the conversation update instantly.

### What happens if my connection drops?

Nothing to worry about. If your internet blips or you lock your phone, the inbox shows a quiet **"Reconnecting…"** note and keeps trying on its own — no refresh needed. The moment your network returns or you switch back to the tab, it reconnects instantly and catches up on anything you missed.

### If I reply from my phone's WhatsApp app, will it show in Waplify?

Yes. Replies you send from the **WhatsApp Business app** appear in the Waplify inbox, your unread counts stay in sync, and any running chatbot pauses so it won't reply over you. See [Replying from your WhatsApp Business app too](#replying-from-your-whatsapp-business-app-too-coexistence).

### Can multiple team members use the inbox?

Yes. Team members can share the inbox, with conversations assigned to specific people so no two agents reply to the same customer. See [Working as a Team in the Inbox](./team-inbox.md) and [Roles & Permissions](../team/roles-and-permissions.md).

### What is the 24-hour messaging window?

WhatsApp allows businesses to send any message (not just templates) within 24 hours of the customer's last message. After 24 hours, you must use an approved template to send a message. This is a WhatsApp policy, not a Waplify limitation.

### Can I see messages from campaigns in the inbox?

Yes. All messages — whether from campaigns or individual chats — appear in the conversation history for each contact.

### A customer messaged two of my numbers. Why do I see two chats?

Each of your numbers keeps its own chat, so every reply goes out from the number the customer wrote to and each number's history stays clear. The two chats are linked: open either one and click the **2 chats** tag in the header to switch to the other. See [Switch between a customer's chats](#switch-between-a-customers-chats).

### What does the blue dot on the chats tag mean?

The customer has unread messages in one of their chats on another of your numbers. Click the tag and open that chat to read them.

### Why does one chat say "Read only"?

The number that chat belongs to has been disconnected from Waplify. You can still open the chat and read the conversation. To reply from that number again, an owner or admin needs to [connect it](../getting-started/connect-whatsapp.md) again.

### Why can't I see some contacts in the inbox?

The inbox only shows contacts you have exchanged messages with. Contacts who are in your contact list but have never been messaged will not appear here.
