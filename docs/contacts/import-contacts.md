---
title: Import Contacts
description: Bulk import WhatsApp contacts from a CSV or Excel file in four steps - upload, match columns, tags, review
sidebar_position: 2
keywords: [import WhatsApp contacts, bulk upload contacts CSV, import contacts Excel, WhatsApp contact list upload]
---

## What is Import Contacts?

Import Contacts lets you add many customers at once from a **CSV or Excel** file, so you can start sending campaigns right away.

The import has four steps: **Upload**, **Match columns**, **Tags** and **Review**. Nothing is saved until you click **Import** on the Review step. The import then runs in the background, and at the end you see what happened to every row.

## How to use it

### Step 1: Upload

1. Go to **Contacts** and click **Bulk Upload**.
![The Contacts page with the Bulk Upload button](/img/docs/contacts/import-contacts-button.png)
2. Drop your file in the box, or click **choose a file**. You can use **.xlsx**, **.xls** or **.csv**, up to **200,000 contacts** and **50 MB**. The file needs one column with phone numbers.
3. No file yet? Under the box, click **Excel** or **CSV** to download a sample, fill it in and upload it.

![The Upload your file step with the drop box and the Excel and CSV sample buttons](/img/docs/contacts/import-contacts-upload.png)

As soon as you pick a file, Waplify reads it and moves on to the next step.

### Step 2: Match columns

Waplify matches each column of your file to a contact field, like **Name**, **Phone number** or **Email**. Check the matches and change any that look wrong.

1. For each column under **In your file**, pick where it **Saves in Waplify as**:
   - a contact field, like **First name**, **Name**, **Email**, **Company** or **Tags**,
   - one of your own fields,
   - **New field**, to create a new field with the column's name,
   - or **Don't save**, to leave that column out.
2. If some numbers have no country code, a **Country code** row appears under the phone column. Pick the code to add (India, **+91**, is the default), or pick **Don't add a code** to use the numbers exactly as in your file.
3. Click **Next**.

![The Match columns step with In your file and Saves in Waplify as](/img/docs/contacts/import-contacts-columns.png)

To mark who can get marketing messages, match a column to **Can get marketing messages**. Words like "no", "stop", "unsubscribed" or "opted out" in that column save the contact as not opted in.

### Step 3: Tags (optional)

1. Type a tag, or pick one under **Your tags**. You can add up to 10 tags. They are added to every contact in the file.
2. Optional: under **Add to a group**, pick a group to add everyone to.
3. Click **Next**, or **Skip** if you don't need tags.

### Step 4: Review

The Review step shows how many contacts are ready, and what needs your attention:

- **New contacts**: people not yet in your contacts.
- **Already in your contacts**: choose **Keep their details** or **Update with this file**. Their tags are added either way.
- **Have no name**: call them **Customer**, use their phone number as the name, or skip them.
- **Have a wrong number**: these are skipped unless you fix them. Click **Fix** to correct them here, or download them to fix in Excel.
- **Numbers in the file more than once**: each is saved once.

Then check two settings at the bottom:

- **These people agreed to get WhatsApp messages from my business** is ticked. Untick it if they did not, and they are saved as not opted in.
- **Run automations for these contacts** is off, so nobody gets a message from this import. Turn it on if you want flows and drip sequences that start for new or changed contacts to run for these people. This switch only shows when you have such automations.

Click **Import** (it shows the number of contacts, for example **Import 250 contacts**).

![The Review step with the counts, the consent box and the Import button](/img/docs/contacts/import-contacts-review.png)

### When it finishes

The import runs in the background, so you can leave the page. When it is done you see:

- how many **new contacts** were added,
- how many **contacts were updated** or were **already up to date**,
- how many were **added to group**, if you picked one,
- how many were **skipped**, and why.

Click **Rows to fix** to download the rows that were not imported, fix them and import them again. Click **Import more** to start another file, or **View contacts** to see your list.

<!-- screenshot: the Done screen with the counts and the Rows to fix, Import more and View contacts buttons -->

## Tips & best practices

- **Start from the sample file.** Its columns are matched for you.
- **Include country codes in your file** when your customers are in more than one country. The country code row adds only one code.
- **Leave automations off** for a big import, unless you really want every flow to start for every contact.
- **Untick the consent box** if these people never agreed to hear from you. WhatsApp can block numbers that message people without consent.
- **One import at a time.** If an import is still running, wait for it to finish before you start another.

## Frequently asked questions

### How many contacts can I import at once?

Up to 200,000 contacts and 50 MB per file. Your plan's contact limit still applies to new contacts.

### What happens to contacts that are already in my list?

They are not added twice. On the Review step you choose **Keep their details** or **Update with this file**. Either way, an empty cell in your file never erases what you saved, your file's tags are added, and an import never opts someone back in who opted out.

### Who can import contacts?

The Owner, Admins and Managers. Agents cannot import contacts.

### Why were some rows skipped?

Usually because the phone number is wrong or missing, or because you chose to skip contacts with no name. Click **Rows to fix** on the last screen to download them with the reason for each.

### Can I import straight into a group?

Yes. Either pick a group under **Add to a group** on the Tags step, or open the group and import from there.
