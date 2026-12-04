# EasyParcel CRM — User Guide

CRM (Customer Relationship Management) builds one list of your **organization's** customers from the sources you turn on: the **Address Book** and **shipments** of each shipping account linked to your organization, their stores' orders in **Imported Orders**, your **WhatsApp** chats, your **AI Agent** chats and leads, and your **Email Marketing** contacts. Use it to see who buys from you again, who has gone quiet and who your best customers are, and to follow up with them: send them WhatsApp messages and emails, and book their shipments, through your organization's other EasyParcel products. You can also add, import and edit customers yourself.

CRM belongs to your organization in EasyAccount, like WhatsApp Blaster and AI Agent. Everyone your organization gives CRM access to works on the same list.

> All screenshots in this guide use demo data. Your own screens show your organization, customers and amounts.

## Contents

1. [Open CRM and switch it on](#part-1--open-crm-and-switch-it-on)
2. [Data Sources](#part-2--data-sources)
3. [The Dashboard](#part-3--the-dashboard)
4. [The Customers page](#part-4--the-customers-page)
5. [A customer's profile](#part-5--a-customers-profile)
6. [Add, edit, merge and split customers](#part-6--add-edit-merge-and-split-customers)
7. [Segments and tags](#part-7--segments-and-tags)
8. [Import customers](#part-8--import-customers)
9. [Activity Log, API and Settings](#part-9--activity-log-api-and-settings)
10. [Send WhatsApp and email to your customers](#part-10--send-whatsapp-and-email-to-your-customers)
11. [Where your customers come from](#where-your-customers-come-from)
12. [Who can do what](#who-can-do-what)
13. [Your customers' privacy](#your-customers-privacy)
14. [Troubleshooting and FAQ](#troubleshooting-and-faq)

---

## Part 1 — Open CRM and switch it on

### Step 1: Open CRM

In any EasyParcel+ product, such as WhatsApp Blaster or AI Agent, click the **product** button (the grid icon) at the bottom of the left menu. Under **Switch product**, choose **CRM**. CRM opens for the organization you're working in. If you belong to several organizations, switch organization first.

![Open CRM from the product switcher](images/crm-01-open-crm.png)

### Step 2: Switch on CRM

The first time CRM is opened for an organization, it shows what CRM does and a **Switch On CRM** button.

![Switch on CRM](images/crm-02-switch-on.png)

Only the **organization owner** can switch CRM on. Everyone else sees *Ask your organization owner to switch on CRM*, and can use CRM as soon as the owner has.

1. Click **Switch On CRM**.
2. Read the terms. They explain where your customer list is kept, who can see it, what CRM keeps from chats and Email Marketing, the messages your organization sends to customers, and your responsibilities for their data.
3. Tick **I've read these terms, and I'm responsible for using my customers' data lawfully and for the messages my organization sends.**
4. Click **Agree & Switch On**.

![The CRM terms](images/crm-03-terms.png)

### Step 3: Choose your data sources

Your customer list starts empty. Go to **Data Sources** and turn on the sources you want. See [Part 2](#part-2--data-sources).

### When the terms are updated

The CRM terms are now **Version 3**. It adds sending to your customers through your organization's products, and Email Marketing as a source. If your organization accepted Version 2, CRM keeps working as before. Only these wait until the owner accepts Version 3:

- **Send WhatsApp** and **Send Email** from CRM, and a CRM segment as the audience in WhatsApp Blaster or Email Marketing
- Turning on the **Email Marketing** data source

The owner accepts the first time they use one of them:

1. **Accept Updated Terms** opens, with **What's new:** and a **View Terms** link to the full text.
2. Tick **I've read the updated terms, and I'm responsible for using my customers' data lawfully and for the messages my organization sends.**
3. Click **Agree & Continue**. What you started carries on.

![Accept the updated terms](images/crm-61-accept-updated-terms.png)

Everyone else sees **Ask Your Owner to Accept the Updated Terms**, with nothing to accept. EasyParcel Support can't accept the terms for you.

---

## Part 2 — Data Sources

**Data Sources** decides where your customer list comes from. Each source has its own switch.

![Data Sources](images/crm-04-data-sources.png)

| Group | Sources | What comes in |
|---|---|---|
| **Delivery** | One per linked shipping account | Bookings, their shipments and delivery results, and the account's Address Book |
| **eCommerce** | One per linked shipping account | Orders from the stores connected under that account in Imported Orders, with the parcels that ship them |
| **Marketing** | WhatsApp, Email Marketing | Who chats with your WhatsApp business numbers, and when. Your Email Marketing contacts, with their lists and unsubscribes. No message text comes in. |
| **Support & Sales Leads** | AI Agent | AI Agent chats and the leads it collects. No message text comes in. |

**Turning a source on**

- Switch it on. It brings in its **full history** in the background.
- **One source comes in at a time**, in the order they were turned on. A source waiting its turn says **Waiting**; the one coming in says **Importing** with how far it has got. Customers already in your list can be used meanwhile.
- When it's done it says **Synced**, and from then on it adds new orders and chats **within about 15 minutes**.

**A newly linked shipping account**

Shipping accounts are linked to your organization in EasyAccount, by the organization's owner. A newly linked account shows here switched off, marked **Newly linked**. Click **Sync This Account** to bring its customers in: its Delivery source comes in first, then its store orders. Click **Link a Shipping Account** to open EasyAccount.

> If a linked shipping account isn't shared with organization products, CRM can't see it. The organization's owner can turn sharing on in EasyAccount.

**Email Marketing**

Shows under **Marketing** when your organization has Email Marketing.

1. Switch on **Email Marketing**. **Turn On Email Marketing?** opens with how many contacts, lists and unsubscribes it holds, what comes in, how contacts match your customers and what doesn't come in.
2. Click **Turn On**.

![Turn on Email Marketing](images/crm-40-email-source-on.png)

- Each list comes in as a tag named **Email list · *list name***. Email Marketing calls its lists *segments*.
- Customers who unsubscribed from your emails show **Unsubscribed** for email on their profile.
- Once it says **Synced**, new contacts follow within about 15 minutes, and list changes and deletions within a day.
- When some contacts are left out, the row says how many, for example **12 contacts didn't come in**. Point at the **i** icon to see why: an address CRM can't use (masked, a placeholder, a marketplace relay or your own team's), or a customer you deleted from CRM.
- Until the owner accepts Version 3 of the terms, only the owner can turn it on: the terms tick is then at the bottom of **Turn On Email Marketing?**, and the button reads **Agree & Turn On**.

> If your organization loses Email Marketing, the row disappears and its customers stay. The Activity Log records that it stopped syncing. When access comes back, it starts syncing again and catches up on its own.

**Turning a source off**

Switch it off. **Turn Off …?** shows how many customers leave and how many stay:

- **… customers leave CRM**: they came only from this source, so their tags and notes go with them.
- **… customers stay**: another source holds them. They keep their tags and notes, and lose only what came from this source.
- A source still importing stops, and what it brought in so far is removed.

For **Email Marketing**, two more lines show:

- **The Email list tags come off** the customers who got them from Email Marketing. Tags someone added by hand stay on, and the list tags stay on the **Tags** page for when you turn it on again.
- **Unsubscribes still count**: customers who unsubscribed from your emails stay **Unsubscribed** for email.

Tick **I understand** and click **Turn Off**. You can turn it on again at any time: its customers come back, but the tags and notes of those who left don't.

![Turn off a source](images/crm-05-source-off.png)

> Before you turn **WhatsApp** on, check how many chats your business numbers hold: every person who has chatted with you becomes a customer.

The organization owner and CRM Admins can turn sources on and off. Everyone else sees the page read-only.

---

## Part 3 — The Dashboard

CRM opens on the **Dashboard**. It shows how many of your customers order, come back and where they come from, for the period you pick.

![The Dashboard](images/crm-06-dashboard.png)

- **Pick a period** at the top: the last 7, 30, 90 or 365 days, all time, or a custom range. Each figure is compared with the period of the same length before it.
- **The tiles:** Customers who ordered, New customers, Returning rate, Sales, Average order and Median days to a 2nd order.
- **What to do next** suggests who to follow up: customers due a second order, hot and warm leads with no order yet, VIPs whose last parcel failed or came back, regulars gone quiet, and possible duplicates to check. **Due a second order**, **Hot and warm leads, no order yet** and **Regulars gone quiet** also have **Send WhatsApp**, to send those customers a WhatsApp template (see [Part 10](#part-10--send-whatsapp-and-email-to-your-customers)).
- **Click a bar, row or card** to see those customers in your list, ready to save as a segment.
- **Refresh Now** fetches new shipments, orders and chats now, instead of waiting for the next update.

Further down:

| Section | What it shows |
|---|---|
| **Your customers** | New and returning customers over time, and how often they've ordered |
| **Repeat buying** | Days from the 1st to the 2nd order, and how many reached a 2nd and a 3rd order |
| **Where customers come from** | Customers by source, with each source's share, repeat rate and spend, and the customers on 2 or more sources |
| **Delivery by customer type** | Delivery results for new, repeat and VIP customers' parcels, and the COD return rate |
| **Chats and leads** | AI Agent leads by quality, per agent and channel, and how many ordered within 30 days |
| **Segments** | Your saved segments and how many customers each holds |
| **Where customers are** | Customers who ordered in the period, by their main address |

![Where customers come from](images/crm-07-dashboard-sources.png)

> The Dashboard counts **customers and orders**, so its numbers differ from the Delivery dashboard's, which counts parcels. **Sales are shown per currency**, never added across currencies.

---

## Part 4 — The Customers page

The **Customers** page is your list of everyone CRM holds for your organization.

![The Customers page](images/crm-08-customers.png)

| Part of the page | What it does |
|---|---|
| **How it works** | A short explanation of the page. Every CRM page has one. |
| **Import Customers** | Add customers from a file. See [Part 8](#part-8--import-customers). |
| **Add Customer** | Add one customer by hand. See [Part 6](#part-6--add-edit-merge-and-split-customers). |
| **Coverage line** | Tells you how many store orders aren't in your list, and why. Click **See Coverage** for the details. |
| **Segment cards** | **All customers**, then each **pinned** segment with its count. Click a card to show only those customers. See [Part 7](#part-7--segments-and-tags). |
| **Search**, **Filters**, **Saved Segments**, **Columns** | Find the customers you want, and choose what the list shows. |
| **The list** | Each customer's source, orders, spend, last order, latest delivery result and tags. Click a column header to sort by it. |

### Each row in the list

- **Name and phone.** Phones and emails are masked, for example `+60 12-••• ••81`. Click the **eye** icon to show one.
- **Source:** where the customer **came from** (their first source), for example *Imported Orders · Rimba Botanics · Shopify*, with **+1**, **+2** when they're on more sources. Click the number to see **All sources**.
- **Chat-only customers** have no phone or email yet, only a chat, for example *Instagram · @demo.shop*.
- **Shared number:** this phone was used with many different names, as an office front desk or a reseller's agent would. It is still one customer, so check the name on each order.
- **No orders yet:** a saved receiver, a chat, a lead or a customer you added who hasn't ordered yet.
- **⋮ (More actions):** view the profile, copy the phone, and more.

### Choose your columns

Click **Columns** to pick what the list shows: Source, All sources, Company, Email, Location, Customer since, Orders, Spend, Last order, Latest delivery result, Lead quality and Tags. **Customer** is always shown. Your choice is saved for you only. **Reset to Default** puts the default columns back.

![Columns](images/crm-09-columns.png)

### Search

Type in the search box to find a customer by **name, phone, email, chat username, order number or tracking number**. The row says what matched, for example *Matches tracking no.*

![Search by tracking number](images/crm-10-search.png)

### Filters

Click **Filters**, choose what you need, then click **Apply Filters**. **Reset All** clears them.

![Filters](images/crm-46-filters-marketing.png)

| Group | Filters |
|---|---|
| **Source and contact** | **Source** (pick one or more; tick **Came from only** to match only where each customer first came from), **Contact** (phone, email or chat only), **Chat channel**, **Lead quality** (Hot, Warm, Cold), **Lead status** (New, Contacted, Won, Lost) |
| **Orders and spend** | **Last order**, **First order**, **Customer since**, **Total orders**, **Spend** in one currency, **Top spenders** (your top % by spend in that currency), **Latest delivery result** |
| **Marketing** | **WhatsApp** (Can send, Unsubscribed, STOP), **Email** (Can send, Unsubscribed), **Do not contact** (On, Off), **Consent record** (Recorded, Not recorded), **Campaign** and **Last marketing message** (see [Campaign results](#campaign-results)). WhatsApp filters show when your organization has WhatsApp Blaster, Email filters when it has Email Marketing; without either, only **Do not contact** shows. |
| **Tags** | **Tags** (any of the tags you pick) and **Without tags** |
| **Location** | **Country**, **State** and **Postcode**, by each customer's main address. Postcode matches the start, so `119` finds `11950`. Separate several with commas. |

Each filter you use shows as a chip above the list. Click **×** on a chip to remove it, or **Clear all** to remove them all.

> **Spend is never converted between currencies.** A spend filter takes a currency, and customers are ranked by spend within one currency.

> **Lead quality** and **Lead status** read the same lead: each customer's most recently updated one.

### Why some store orders aren't in your list

CRM joins an order to a customer **by phone**, and a chat by phone, email or chat id. Shopee, Lazada, TikTok Shop and Amazon hide the buyer's phone on most of their orders, so those orders can't join anyone. They are left out and counted, so you always know how many.

Click **See Coverage** to see, for each source, how many of its orders are in your list and why the rest were left out, and how many **chat-only customers** you have.

![Coverage](images/crm-12-coverage.png)

> Your organization's own phones and emails, the saved sender, pickup and return addresses of your linked shipping accounts, and your team members' phones are never counted as a customer. Everyone else you ship to or chat with is.

### Possible duplicates

CRM merges two profiles on its own only when a new order or chat proves they're one person: it carries the phone of one and the email or chat id of the other, who was known only by that. The Activity Log records it as *Merged a customer automatically*.

Anything less certain is left to you. When two profiles look like the same person (the **same email**, the **same name and address**, or the **same name with phones one digit apart**), CRM lists them under **Possible duplicates**. Open them from the Dashboard's **What to do next**, or with the Possible duplicates filter.

![Possible duplicates](images/crm-13-duplicates.png)

For each pair, click **Merge** to combine them (see [Merge customers](#merge-customers)), or **Not the Same Person** so the pair isn't suggested again.

### Save a segment

A **segment** saves the filters and sort you are using, so everyone in your organization can open the same list again in one click. Its count is always up to date.

1. Pick your filters.
2. Click **Saved Segments**, then **Save as Segment** (or click **Save as Segment** beside **Clear all**).
3. **Create Segment** opens with your filters as its conditions, and shows how many customers match. Give it a **Name**, change the conditions if you like, and click **Save Segment**.

![Save as Segment](images/crm-14-save-segment.png)

To open a saved segment, click **Saved Segments** and pick it. Use the **⋮** beside a segment to **Rename** it, **Update to Current Filters** or **Delete** it. You can also create segments from a preset on the **Segments** page: see [Part 7](#part-7--segments-and-tags).

### Work on many customers at once

Tick the box beside each customer you want, or the box in the header to select the whole page. To include every page, click **Select All … Customers**. Moving to another page, sorting, searching or changing a filter clears what you ticked.

A bar shows the actions your role can use: the first three as buttons, the rest under **⋯**, with the **Opt-outs** group last. **Clear** unselects.

![Selected customers and the Opt-outs group](images/crm-45-bulk-optouts.png)

| Action | What it does |
|---|---|
| **Send WhatsApp**, **Send Email** | Send them a WhatsApp template or an email campaign. See [Part 10](#part-10--send-whatsapp-and-email-to-your-customers). |
| **Add Tags**, **Remove Tags** | Add or remove tags on every selected customer |
| **Merge** | Combine 2 to 10 customers you ticked yourself, not with **Select All**. See [Merge customers](#merge-customers). |
| **Turn On Do Not Contact**, **Turn Off Do Not Contact** | See [Opt-outs and Do not contact](#opt-outs-and-do-not-contact) |
| **Mark Unsubscribed**, **Lift Unsubscribe** | Mark or lift an unsubscribe on every phone or email each customer has. Shows when your organization has WhatsApp Blaster or Email Marketing. |
| **Record Consent** | Record Singapore WhatsApp consent for customers who agreed. Shows when your organization has WhatsApp Blaster. |

If you open a saved segment, change nothing and select everyone in it, the bar says **All … customers in *segment* selected**, and a send to them is listed under that segment's **Last Send** (see [Segments](#segments)).

> Tags you add in CRM don't become Address Book labels.

**Change opt-outs for many customers**

1. Select the customers, click **⋯** and pick an action under **Opt-outs**.
2. The dialog counts who changes and who doesn't, such as customers who already are, who have no phone or email, or who opted out themselves. With **Select All**, it counts every page.
3. For **Mark Unsubscribed** and **Lift Unsubscribe**, tick the **Channels**.
4. Pick one reason for all of them. It is saved in each customer's history.
5. For **Record Consent**, choose **How these customers agreed**, check **What they agreed to**, and tick the confirmation. Customers who already have a record, or have no Singapore number or WhatsApp account, are skipped.
6. Click the confirm button, for example **Turn On for 3 Customers**.

![Mark many customers unsubscribed](images/crm-62-bulk-mark-unsubscribed.png)

A message says how many changed. For more than 10,000 customers the change runs in the background: keep working, and a note shows its progress and says when it's done. If it stops partway, what was done stays, and **Try Again** does the rest.

Opt-outs customers made themselves (STOP, WhatsApp's own opt-out, an unsubscribe link) can't be lifted, so **Lift Unsubscribe** leaves them as they are.

---

## Part 5 — A customer's profile

Click a customer's name to open their profile.

![A customer's profile](images/crm-16-profile.png)

At the top:

- **Send** opens **Send WhatsApp** and **Send Email**. Each says where it opens, or why it can't be used now, for example **Unsubscribed on** a date or **Do not contact is on**. When you can send in only one of the two products, you see a single **Send WhatsApp** or **Send Email** button instead; point at it when it's greyed out to see why. See [Part 10](#part-10--send-whatsapp-and-email-to-your-customers).
- **Ship to This Customer** fills in a Delivery booking with their details. See [Ship to a customer](#ship-to-a-customer).
- **⋯ (More)** for Edit, Merge, Split Customer, View Activity, Report a Problem and Delete Customer.
- **Chat on WhatsApp** opens a WhatsApp chat with the customer's main phone.
- A red **Do not contact** tag beside the name means this customer gets no campaigns or shipping updates. See [Opt-outs and Do not contact](#opt-outs-and-do-not-contact).

When neither Send nor Ship to This Customer shows, **Edit** is a button of its own beside **⋯**. On a phone, Send and Ship to This Customer are at the top of **⋯**.

Above the tabs are **Contact details** and **Sources**; **Key numbers** and **Delivery results** head the **Orders** tab.

| Section | What it shows |
|---|---|
| **Customer since** | The date of their earliest source: their first order, shipment or chat, or when they were added or imported |
| **Sources** | Every place this customer came from, **Came from** first, with the first and last date for each |
| **Contact details** | Every phone, email, address and chat they have used, main one first, with when each was last used and in which shipping account's Address Book. Use the **copy** icon to copy one, or the **WhatsApp** icon beside a phone to chat. |
| **Key numbers** | Orders, spend, average order, first and last order. Spend is shown per currency. Cancelled orders aren't counted; when a customer has some, **Orders** says how many it leaves out. |
| **Delivery results** | Their parcels by result: **Delivered**, **In transit**, **Returned**, **COD returned** and **Cancelled**, plus how many parcels had a **failed attempt** |

> **Phones can't be edited.** A phone is what identifies a customer. If someone changes their number, add a customer with the new number, then merge the two.

The tabs on the right show what each kind of source knows about the customer. A tab shows only when it has something.

### Orders tab

Every order this customer has made, newest first, cancelled ones included. Click **>** on an order to see its parcels: the courier, tracking number, delivery result, any failed attempts, and the name, phone and address it was shipped to.

- **Search:** type part of an **order number**, **shipment number** (`ES-…`) or **tracking number** to find an order.
- **Delivery result:** show only the orders with a Delivered, In transit, Returned, COD returned or Cancelled parcel, or a failed attempt.
- **Source** and **Shipment:** show only one shipping account, store or booking method, or only orders that have (or don't have yet) a shipment.

![Orders, with one order opened](images/crm-17-orders.png)

- A **cancelled** order says **Not counted** and **Cancelled** as its delivery result. It doesn't add to the customer's orders or spend.
- A **failed attempt** is a delivery try that didn't reach the customer, for example nobody was home. The parcel may still be delivered later, so it is shown beside the result.
- A few couriers don't report failed attempts. Their parcels say **Not reported**.
- **View Shipment** (the open icon on a parcel) opens the parcel in Delivery's **All Parcels**, in a new tab. On a parcel from another of your shipping accounts, CRM asks first: click **Switch and View Shipment**, and the new tab switches Delivery to that account. The icon doesn't show on a parcel from a shipping account you have no seat on.
- **Ship Again** on a parcel books it again. See [Ship a parcel again](#ship-a-parcel-again).

### Marketing tab

From the top:

- **Opt-outs**: whether your messages can reach them. See [Opt-outs and Do not contact](#opt-outs-and-do-not-contact).
- **Campaigns**: the WhatsApp and email campaigns sent to them. Shows when your organization has WhatsApp Blaster or Email Marketing.
- Their **WhatsApp** chats with each of your business numbers: the first and last chat. Messages stay in WhatsApp: click **Open Chat** to go there.

![Opt-outs on the Marketing tab](images/crm-41-marketing-optouts.png)

**Campaigns** lists the campaigns sent from CRM, the campaigns you send from Email Marketing and the sends you make in WhatsApp Blaster itself, newest first, 10 at a time (**Show … Older Campaigns** for more). Each shows its name, the channel, for WhatsApp the template and whether it was a marketing or utility message, who it was sent to (for example **From CRM · Repeat buyers**), and what happened, with dates: **Sent**, **Delivered**, **Read** or **Opened**, **Clicked**, **Failed** or **Bounced**, **Unsubscribed**. The message itself stays in WhatsApp Blaster or Email Marketing. Campaigns sent before these features came to your CRM aren't listed.

![Campaigns on a profile](images/crm-55-campaign-results.png)

### Opt-outs and Do not contact

The **Opt-outs** box has a row for each channel your organization has: **WhatsApp** for the phone a send would use, and **Email**. **Do not contact** is last. Every send follows it, from CRM, WhatsApp Blaster or Email Marketing.

| Status | What it means |
|---|---|
| **Can send** | Campaigns reach them. On WhatsApp, shipping updates go too. |
| **Unsubscribed** | No campaigns on this channel. On WhatsApp, shipping updates still go. |
| **STOP** | They sent STOP, or your team blocked the number in WhatsApp Blaster. Nothing goes on WhatsApp, shipping updates included. |
| **Consent recorded** | Beside the status, on a Singapore number or WhatsApp account with a consent record. See *Record consent (Singapore)* below. |
| **No phone**, **No email** | Nothing to send to on this channel |

> Shipping updates are WhatsApp messages sent from WhatsApp Blaster with a utility template, such as order and delivery updates. Every Email Marketing email counts as a campaign. Delivery's own tracking notifications (Tracking WhatsApp, Tracking Email, Custom Tracking SMS) don't follow opt-outs or Do not contact.

The line under each status says where it came from and when. It also decides who can undo it:

| Where it came from | Who can undo it |
|---|---|
| The customer sent **STOP**, turned off your offers in WhatsApp, clicked an email's unsubscribe link, or reported an email as spam | Only the customer. The line says *The customer chose this, so it can't be lifted here.* |
| Blocked in WhatsApp Blaster | Your team, by unblocking it in WhatsApp Blaster |
| Your team marked it: by hand in CRM, by an import, or on Email Marketing's **Customers** page | Anyone who can edit customers, with **Lift Unsubscribe**. A mark made on Email Marketing's **Customers** page can also be undone there with **Resubscribe**. |
| An email bounced | The same, once the address is fixed |

STOP from WhatsApp and unsubscribes from Email Marketing come into CRM on their own, even when those data sources are off. Opt-outs still apply while CRM is switched off; you can change them again once it's on.

**Do not contact**

Turn it on when a customer asks you never to contact them. Nothing goes to them from CRM, WhatsApp Blaster or Email Marketing, shipping updates included. Their opt-outs, chats and orders stay as they are, and you can still ship to them.

1. On the **Do not contact** row, click the switch.
2. Pick a reason: **The customer asked**, **Written request (PDPA)**, **Complaint** or **Other**. Add a **Note (optional)** if you like.
3. Click **Turn On Do Not Contact**.

![Turn on Do not contact](images/crm-42-do-not-contact.png)

The **Do not contact** tag then shows beside their name on every tab. To turn it off, click the switch again, pick **The customer asked to hear from us again** or **Turned on by mistake**, and click **Turn Off Do Not Contact**. The dialog lists what they can get again on each channel.

**Mark a customer unsubscribed**

When a customer asks for no more campaigns on one channel:

1. On that channel's row, click **Mark Unsubscribed**.
2. Check the **Channel**, and pick a reason.
3. Click **Mark Unsubscribed**.

On WhatsApp, shipping updates still go; to stop those too, turn on **Do not contact**. Marking an email also adds it to Email Marketing's unsubscribe list.

To undo a mark, click **Lift Unsubscribe** on the row, pick **The customer asked to hear from us again** or **Marked by mistake**, and click **Lift Unsubscribe**. The channel goes back to **Can send**.

**Record consent (Singapore)**

A Singapore number (+65) or Singapore WhatsApp account needs a consent record before WhatsApp campaigns you send to CRM customers can reach it. Until then its row says it is left out of WhatsApp campaigns; shipping updates still go. Record consent only if the customer agreed to get marketing from your organization on WhatsApp.

1. On the WhatsApp row, click **Record Consent**. It shows only on a Singapore number or WhatsApp account without a record.
2. Choose **How the customer agreed**.
3. Check **What the customer agreed to**: the words the customer saw or heard.
4. Tick the confirmation, and click **Record Consent**.

![Record consent](images/crm-43-record-consent.png)

**Consent recorded** then shows beside **Can send**, with the record under it: who recorded it and when, how, and the wording. A record can't be edited or removed. If the customer later unsubscribes or sends STOP, that wins: to stop WhatsApp campaigns despite a record, mark WhatsApp **Unsubscribed**.

**View History**

Click **View History** for the **Opt-Out History**: every change to this customer's opt-outs, Do not contact and consent records, newest first, with who made it and why. Nobody can edit or remove an entry.

![Opt-Out History](images/crm-44-optout-history.png)

### Support & Sales Leads tab

The customer's **AI Agent** chats, per agent and channel, with the first and last chat. Under each chat is the **lead** the AI Agent collected: its **Quality** (Hot, Warm, Cold), **Status**, **Product interest**, **Company** and **Notes**. Messages stay in AI Agent: click **Open Chat** to go there. What else you see and can do here depends on your AI Agent role: see [Who can do what](#who-can-do-what).

![Support & Sales Leads](images/crm-19-support-leads.png)

- **AI is replying:** the AI Agent answers this chat.
- **With your team:** a person answers this chat, not the AI. When someone on your team handed it over, *Handed to your team by … on …* says who and when.
- A closed chat shows no status, and no Hand Off or Resume AI.
- **AI summary · read live from AI Agent** and **Next action** come from AI Agent each time you open the tab. CRM doesn't keep them. If AI Agent can't be reached, it says *Couldn't read the summary from AI Agent*: click **Try Again**. A lead with no summary yet shows none.

**Edit a lead**

1. Click **Edit Lead** beside the lead.
2. Change the **Status** (New, Contacted, Won or Lost), the **Notes** (up to 2,000 characters), or both.
3. Click **Save**.

![Edit Lead](images/crm-59-lead-edit.png)

It's the same lead as on AI Agent's Leads page, so your change shows there too. Empty the notes to remove them.

**Hand a chat to a person**

1. Click **Hand Off to a Person**.
2. Check the chat's channel in the message, then click **Hand Off**.

![Hand Off to a Person](images/crm-60-hand-off.png)

The AI Agent stops replying in that chat, and your team answers from AI Agent's inbox. The chat now says **With your team**. Click **Resume AI** to give it back to the AI. Resume AI doesn't ask first.

### Tags & Notes tab

- **Tags:** click **Add Tag** to put a tag on this customer, or **×** to take one off.
- **Notes:** type a note and click **Add Note**. Each note shows who wrote it and when. Only people in your organization with CRM access see notes. Click the **bin** icon to delete one.

![Tags & Notes](images/crm-20-tags-notes.png)

### More actions

![More actions](images/crm-21-more-menu.png)

| Action | What it does |
|---|---|
| **Edit** | Change their details. See [Edit a customer](#edit-a-customer). |
| **Merge** | Combine this customer with others who are the same person. See [Part 6](#merge-customers). |
| **Split Customer** | Take a phone, with its orders, out into a customer of its own. Only shows when the customer has two or more phones. |
| **View Activity** | Opens the Activity Log for this customer only. |
| **Report a Problem** | Tell us the profile looks wrong (for example, two different people are mixed together). We use reports to improve how customers are matched. Sending one doesn't change the profile. |
| **Delete Customer** | Deletes the profile, with its tags and notes, for example when the customer asks you to. Their shipments, store orders and chats stay where they are. |

### Ship to a customer

**Ship to This Customer** fills in Delivery's booking with the customer's details. You still enter the parcel, choose the courier and pay in Delivery: CRM never books or pays for you.

It shows when you have a seat on a shipping account linked to your organization, the seat isn't paused, and your role there includes **Get a Quote**, **Create a New Order** and **Order Cart**. Any CRM role works. It stays when CRM is switched off, and when the customer has **Do not contact** on.

1. Open the customer's profile and click **Ship to This Customer**.
2. Under **Ship from**, choose the shipping account. CRM picks the account of the customer's last parcel first, or the one you used last time.
3. Under **Ship to**, check the address. A customer with several addresses has a list, main address first.
4. Click **Continue to Delivery**. On an account Delivery doesn't have open, the button says **Switch and Continue**: Delivery switches to that account first, as its own account switcher does.

![Ship to This Customer](images/crm-56-ship-picker.png)

Each account under **Ship from** shows:

| Line | Meaning |
|---|---|
| **Active in Delivery** | The account Delivery has open now |
| **Last parcel to this customer** | When this account last shipped to them, or **No parcels to this customer yet** |
| **Credit** | The account's Topup Credit, as Delivery's account menu shows it. **Balance unavailable** when it can't be read; you can still choose the account. |

With only one account, CRM names it (**Ships from …**), without these lines.

**Quote & Book and Create Order**

1. **Quote & Book** opens with the customer's address in **To**, under **Filled in from CRM** and the customer's name. An address in another country opens the **International** tab.
2. Enter the weight, get a quote and choose a courier.
3. **Create Order** opens with the receiver filled in: name, phone, email, company and address, under the same note. Check them, then book and pay as you always do.

![Quote & Book filled in from CRM](images/crm-57-quote-filled.png)

![Create Order's receiver filled in from CRM](images/crm-69-create-order-filled.png)

> **The fill-in happens once.** Quote & Book fills **To** when it first opens; a refresh or a switch to another tab empties it. Create Order takes the receiver once. After 30 minutes nothing is filled in. To start again, click **Ship to This Customer** again.

| If the customer… | What happens |
|---|---|
| Has no address | **Ship to** says so. **To** stays empty: enter the postcode on Quote & Book, and the rest of the address on Create Order. The name and phone still fill in. |
| Has an address with no postcode | **To** stays empty: enter the postcode. The name, phone and address lines still fill in on Create Order. |
| Has no phone | **Ship to** says so. Delivery asks for one before you book. |

### Ship a parcel again

1. On the **Orders** tab, click **>** on an order.
2. Click **Ship Again** on a parcel. For an order with one parcel, you can also click **⋮ → Ship Again**.
3. Delivery's **Rebook** opens **Create Order** with that parcel's details, at today's prices. Check them, then book and pay.

![Ship Again](images/crm-58-ship-again.png)

- **Ship Again** shows on a parcel booked on a shipping account you can book on, by the same rule as Ship to This Customer.
- A parcel from another of your shipping accounts asks first: **Switch to …?** Click **Switch and Ship Again**, and Delivery switches to that account before Create Order opens.
- If the parcel's courier service isn't offered any more, Create Order asks you to choose another.

![Switch account first](images/crm-70-ship-again-switch.png)

> Ship to This Customer and Ship Again aren't recorded in CRM's Activity Log. The booking is in Delivery, like any other.

---

## Part 6 — Add, edit, merge and split customers

### Add a customer

1. On the **Customers** page, click **Add Customer**.
2. Enter the **Phone**. It is the only field you must fill in, and it can't be changed later.
3. Add a **Name** and **Company** if you have them.
4. Use **Emails**, **Addresses** and **Tags & Note** on the left to add more, now or later.
5. Click **Add Customer**.

![Add Customer](images/crm-22-add-customer.png)

When you add an address, **Also save to Address Book** is ticked, so the address fills in when you book. Choose which shipping account's Address Book under **Save to the Address Book of**: it lists the shipping accounts whose Address Book you can edit. It needs the customer's name, address line 1, postcode, city and state. Untick it to keep the address in CRM only.

![Add an address](images/crm-23-add-address.png)

If the phone already belongs to a customer, CRM says so and links to that customer instead, because a phone can belong to only one customer.

### Edit a customer

Open the profile and click **Edit** (or **⋯ → Edit**).

![Edit Customer](images/crm-24-edit-customer.png)

- **Your edits become the main details.** Names, emails and addresses from later orders are added as *other* details. They never replace yours.
- Editing also updates the customer's matching entries in the **Address Books** of linked shipping accounts where you can use the Address Book.
- **Shipments you've already booked never change.** New bookings use the new details.

### Merge customers

When two or more profiles are the same person, merge them. Their phones, emails, chats, orders, sources, tags and notes come together in one profile, and **new orders and chats to any of their phones land on the merged customer**.

1. Open one of the profiles and click **⋯ → Merge**. (Or tick two or more customers on the Customers page and click **Merge**, or click **Merge** on a possible duplicate.)
2. Search for the other customer and pick them.
3. Choose the **main profile**. Its name and details lead; the others' names, emails and addresses are kept as other details.
4. Optionally type a **Name after merging**.
5. Check **After merging**, then click **Merge Customers**.

![Merge Customers](images/crm-25-merge.png)

> Merged by mistake? Split a phone back out from the profile.

### Split a customer

When one profile holds two people, split one of them out.

1. Open the profile and click **⋯ → Split Customer**.
2. Choose the **phone, email or chat to take out**.
3. Check what **stays** and what **becomes a new customer**, then click **Split Customer**.

![Split Customer](images/crm-26-split.png)

It moves, with its orders, chats and sources, to a new customer named after the latest name on its orders. Tags and notes stay on the original profile. New orders to that phone go to the new customer.

### Move one order to another customer

If a single order belongs to someone else:

1. Open the profile's **Orders** tab.
2. Click **⋮** on the order and choose **Move Order**.
3. Pick the customer to move it to, check **After the move**, and click **Move Order**.

![Move Order](images/crm-27-move-order.png)

> New orders still follow the phone. To bring all of one phone's orders over, merge the two customers instead.

### Delete a customer

Open the profile, click **⋯ → Delete Customer**, choose a reason and confirm. Only the organization owner and CRM Admins can.

![Delete Customer](images/crm-28-delete.png)

- The customer's profile, tags and notes are deleted.
- Their shipments, store orders and chats stay where they are.
- CRM keeps only their phone, email and chat id, marked as deleted, so the next sync doesn't bring the profile back. If they order or message you again, they start a new profile.
- Their **Do not contact**, the unsubscribes your team made and their consent records stay, filed under their phone, email or WhatsApp account. If they come back, these apply to the new profile, so a customer who asked never to be contacted still isn't.

### Report a problem with a profile

If a profile looks wrong, click **⋯ → Report a Problem**, choose what looks wrong, add a comment if you like, and click **Send Report**.

![Report a Problem](images/crm-29-report.png)

---

## Part 7 — Segments and tags

### Segments

A segment is a saved set of conditions, like *Wholesale buyers who ordered in the last 90 days*, that everyone in your organization opens in one click.

The **Segments** page lists every saved segment, with its conditions, how many customers match it now and its **Last Send**. Click **View Customers** to open one in your list.

![Segments](images/crm-30-segments.png)

**Last Send** names the newest WhatsApp or email campaign sent to the segment, with its channel, date and how many sends it has had. Click it to see every campaign sent to the segment, newest first, with who sent it and its results: how many it reached, how many were delivered, read, opened, clicked or failed, and how many customers were left out. A scheduled one shows **Scheduled** until it goes out. **View Report** opens the campaign in WhatsApp Blaster or Email Marketing, and **Send WhatsApp** or **Send Email** at the bottom starts a new one.

![Sends to a segment](images/crm-65-segment-sends.png)

A send counts toward a segment when the segment was picked: from the Segments page, from a segment opened unchanged on the Customers page, or in WhatsApp Blaster or Email Marketing.

**Create a segment**

1. Click **Create Segment**.
2. Give it a **Name**.
3. Pick a **Preset**, or **None** to start with no conditions. A preset fills in the conditions for you.
4. Add or change **Conditions**: source, orders, spend, marketing, tags or location. Customers must match every condition. You see how many match as you go.
5. Click **Save Segment**.

![Create Segment](images/crm-31-create-segment.png)

| Preset | Starts with |
|---|---|
| **Repeat buyers** | 2 or more orders |
| **One-time buyers** | Exactly 1 order |
| **VIP** | Top 25% by spend |
| **Dormant** | No order for more than 180 days |
| **New** | Customer since: in the last 30 days |
| **Last 30 days orders** | Ordered in the last 30 days |
| **Leads, no order yet** | From AI Agent, no orders yet |
| **Not contacted in 90 days** | No WhatsApp or email campaign in 90 days, or never |
| **Opened a campaign, no order since** | Pick a campaign: read or opened it, no order since |
| **Country**, **State** | Pick one or more countries or states |
| **By source**, **By store**, **By tag** | Pick one or more sources, stores or tags |

Some presets show only when your list holds that kind of data, for example **Leads, no order yet** only when you have AI Agent leads. The two campaign presets show when your organization has WhatsApp Blaster or Email Marketing.

![Presets](images/crm-31b-create-segment-presets.png)

**Pin a segment** with **Pin to Customers**. Pinned segments show as cards above the Customers list, for everyone in your organization. **Unpin** takes the card away; the segment stays.

Each segment's **⋯** menu has **Send WhatsApp** and **Send Email** (see [Part 10](#part-10--send-whatsapp-and-email-to-your-customers)), **Edit** to change its name or conditions, and **Delete** to remove it for everyone. Deleting a segment doesn't change any customer, and its sends stay in each customer's Campaigns.

![Send to a segment](images/crm-49-segments-send.png)

A segment whose tag or source was deleted, or that uses a product your organization no longer has, shows a warning and can't be sent to until you edit it. See [When a segment can't be sent to](#when-a-segment-cant-be-sent-to).

### Tags

A tag is a name you give customers yourself, such as *Wholesale* or *Follow up*, so you can find them again.

On the **Tags** page you can **Create Tag**, see how many customers have each tag, click **View Customers**, and use **⋮** to **Rename** or **Delete** a tag. Deleting a tag takes it off every customer; the customers stay.

![Tags](images/crm-32-tags.png)

| Origin | Meaning |
|---|---|
| **Made here** | A tag someone in your organization created in CRM |
| **Address Book label** | Copied from the labels on your saved receivers, when the source came in and whenever a saved receiver gets a new label. Renaming or removing it in CRM doesn't change your Address Book. |
| **Email Marketing list** | An Email Marketing list (segment), named **Email list · *list name***. Deleting the tag in CRM leaves the segment in Email Marketing, and the tag comes back if a contact joins it later. Renaming it in CRM doesn't rename the segment. |

---

## Part 8 — Import customers

Import customers from a **CSV or Excel** file, such as a list you keep in a spreadsheet or one exported from another system. Only the organization owner and CRM Admins can import.

> Import opens when your customer list is ready, because it checks each phone against the customers you already have.

### Step 1: Upload your file

On the **Customers** page, click **Import Customers**. Drag your file in, or click **Choose File**.

- `.csv`, `.xlsx` or `.xls`, up to **50,000 rows** and **50 MB**.
- Row 1 holds the column names, and **every row needs a phone**.
- Not sure how to lay it out? Click **Download Template**.
- An Excel file with several sheets asks which sheet holds your customers.

![Upload File](images/crm-33-import-upload.png)

Click **Next**.

### Step 2: Map your columns

CRM matches your columns by their names. Check each one under **Imports As**, and change it if needed.

- **Phone** is required.
- Numbers without a country code get your organization's country code.
- Several tags in one cell? Separate them with commas. Tags you don't have yet are created.
- Set a column to **Don't import** to leave it out.
- To set opt-outs, add a column for any of **Do not contact**, **Unsubscribed (WhatsApp)**, **Unsubscribed (Email)** and **Consent recorded (WhatsApp)**. The WhatsApp and Email ones show when your organization has that product. The template doesn't include them.
- In these columns, **Yes**, **Y**, **True**, **1**, **✓** or **x** sets it. A blank, **No** or anything else leaves the customer as they are.
- A column named just *Unsubscribed* or *Opt out* is read as **Unsubscribed (Email)**. Check it under **Imports As**.

![Map Columns](images/crm-34-import-map.png)

Click **Check Rows**.

### Step 3: Check the rows

CRM checks every row before anything is saved:

| Box | Meaning |
|---|---|
| **Will be added** | New customers |
| **Will be updated** | Customers you already have, matched by phone, or by email for a customer CRM knew only by email: blanks are filled in and tags are added. **Nothing is overwritten.** |
| **Will be skipped** | Rows with errors, listed below with the reason, such as a missing or invalid phone |

Click **Download Error Rows** to get the skipped rows in a file, fix them, and import them later.

![Check Rows](images/crm-35-import-check.png)

Click **Next**.

### Step 4: Confirm

1. Optionally, **Tag everyone in this import**, for example `Bazaar Oct 2026`, so you can find them later.
2. Tick **Also save to Address Book** if you want new customers with a complete address saved as receivers. It starts unticked.
3. If your file sets opt-outs, check **Opt-outs and consent**. It counts how many customers each column marks, and how many already are. Unsubscribes apply to every phone or email the customer has. For **Consent recorded (WhatsApp)**, only Singapore numbers get a record: write **What they agreed to**, and tick **I confirm the … customers marked in … agreed to get marketing from … on WhatsApp, and I can show how if asked**.
4. Tick **I confirm I'm allowed to use the data in this file**.
5. Click **Import … Customers**.

![Confirm](images/crm-36-import-confirm.png)

![Opt-outs at Confirm](images/crm-47-import-optouts.png)

> An import only sets opt-outs. It never turns off Do not contact, lifts an unsubscribe or removes a consent record. To undo a mark, select the customers on **Customers** and use **⋯** (see [Work on many customers at once](#work-on-many-customers-at-once)).

Rows are saved in batches. **Keep the page open until it finishes.** If you leave, the import stops, and the rows already imported stay saved.

### Step 5: Summary

The summary shows how many customers were **added**, **updated**, **skipped** and **failed**. Click **View Imported Customers** to see them in your list. Each import is also a source: its customers show **Spreadsheet import** with the file name and date.

![Import finished](images/crm-37-import-summary.png)

> You can import the same file again after fixing it. Phones already on file are matched, so nobody is added twice.

---

## Part 9 — Activity Log, API and Settings

### Activity Log

The **Activity Log** shows who changed what in your CRM, and when: adding, editing, merging, splitting, moving, importing and deleting customers, tags, notes, segments, data sources and settings, opt-outs and AI Agent leads, and each WhatsApp or email campaign sent to your CRM customers.

![Activity Log](images/crm-38-activity-log.png)

- The **organization owner and CRM Admins** see everyone's activity. **CRM Editors** and **CRM Viewers** see only their own.
- Use **Find a customer** to see one customer's activity, or **Filters** to narrow by action, person and date.
- In **Filters**, campaigns sent, opt-out changes, Do not contact, consent records, lead changes and chat hand-offs are under **Marketing & Leads**. A change made for many customers at once is one entry. A change to a lead's notes records that the notes changed, not what they say.
- A data source that stops or starts syncing because your organization lost or regained the product is under **Data Sources**, and accepting updated terms under **Settings and access**.
- An **Unsubscribe** or **Resubscribe** on Email Marketing's **Customers** page shows in the customer's **Opt-Out History**, not here.
- EasyParcel Support can open your CRM only as a member of your organization, with that member's access. What they do is recorded and shown as **EasyParcel Support**.

### API keys

The **API** page connects your own systems, or a coding assistant, to CRM. Your developer finds the **Base URL**, **Docs for coding agents**, **Examples** and the **Endpoints** list there. Everyone with a CRM role can open it. Only the organization owner and CRM Admins can see, create and revoke keys.

![CRM's API page](images/crm-63-api.png)

**Create a key**

1. Click **Create API key**.
2. Give it a **Name** that says which program uses it.
3. Under **Access**, choose **Read only**, or **Read and write** to also let the program add, edit, merge, split, import and delete customers, and change tags, notes, segments and data sources.
4. Under **Where can this key be used from?**, keep **Any IP, checked by country**, or choose **Only these IPs** and add your server's addresses.
5. Click **Create key**, then **Copy key**. The key is shown only this once: put it in a password manager or your server's secrets, then click **I have saved it**.

Your organization can hold 10 active CRM keys. Keys don't expire, and EasyParcel Support can't create one for you. A key reads phones and emails in full, not masked, so keep it out of emails, chats and code other people can see.

When a key is called from a new country, the call is refused, the owner and CRM Admins get an email, and the page shows **A key was blocked: new country**. Approve the country if the call is yours; if not, revoke the key. **Access** beside a key changes its countries or IPs.

**Revoke a key** with the **Revoke** icon beside it. Anything using it stops at once. It stays in the list as **Revoked** and can't be turned back on.

> A key belongs to your organization, not to the person who created it. It keeps working after they leave or lose their CRM role, and what it changes shows in the Activity Log under their name. Revoke a key when the program that uses it should stop.

### Settings

![Settings](images/crm-39-settings.png)

| Section | What it does |
|---|---|
| **Status** | Shows whether CRM is **On** or **Off**, when it was switched on, when the first build finished and the **Last refreshed** time. |
| **Refresh Now** | Fetches new shipments, orders and chats now, instead of waiting for the next update (about every 15 minutes). |
| **Data Sources** | Opens [Data Sources](#part-2--data-sources). |
| **Switch Off CRM** | Your data sources stop bringing in new orders, shipments and chats, and no new customers are added. Your customers stay, with their tags and notes, and the data sources keep their switches. To switch CRM on again, you accept the terms again, and it catches up on everything since. Organization owner only. |
| **Terms** | Which version of the terms your organization accepted, by whom and when. Click **View Terms** to read that version. |
| **Delete All CRM Data** | Deletes every customer CRM holds for this organization, with their notes, tags, saved segments and import history. Your shipments, Address Book and Imported Orders aren't touched, and the Activity Log stays. Do not contact marks, unsubscribes your team made, consent records, and each campaign's record of who it went to (for 24 months) also stay, so they still apply if you switch CRM on again. Only while CRM is off: switch it off first, then type the word shown to confirm. Organization owner only. **This can't be undone.** |

Only the organization owner and CRM Admins can change Settings.

---

## Part 10 — Send WhatsApp and email to your customers

Send a WhatsApp template from **WhatsApp Blaster**, or an email campaign from **Email Marketing**, to the customers you pick in CRM. CRM works out who can receive it; the product does the sending, and its plan and limits apply as usual.

**Send WhatsApp** and **Send Email** show when your organization has the product and your role in it can send (see [Who can do what](#who-can-do-what)). Any CRM role works, CRM Viewer included. Sending also waits until the owner accepts Version 3 of the CRM terms: see [When the terms are updated](#when-the-terms-are-updated).

### Where to start a send

| Where | Who gets the message |
|---|---|
| A customer's profile: **Send**, then **Send WhatsApp** or **Send Email** | That customer |
| **Customers** page: tick customers, then **Send WhatsApp** or **Send Email** in the bar | The customers you ticked, or every customer matching your filters after **Select All … Customers** |
| **Segments** page: a segment's **⋯**, then **Send WhatsApp** or **Send Email** | Everyone in the segment |
| **Dashboard**: **Send WhatsApp** on a *What to do next* card | The customers on that card |
| WhatsApp Blaster's **Send Message**: **From CRM** | A saved segment you pick |
| Email Marketing's campaign builder: **To**, then **CRM customers** | A saved segment you pick |

![Send from a profile](images/crm-48-send-menu.png)

Clicking Send opens WhatsApp Blaster or Email Marketing in the same tab, with your customers already chosen. The link from CRM works for 24 hours, and only for you.

### Who is left out

CRM leaves out customers who can't receive the message, and counts them under **Left out, and why**. How to set opt-outs is in [Opt-outs and Do not contact](#opt-outs-and-do-not-contact).

| Reason on screen | WhatsApp | Email |
|---|---|---|
| **No phone** | Left out | — |
| **No email** | — | Left out |
| **Do not contact** | Left out | Left out |
| **Sent STOP** | Left out | — |
| **Unsubscribed** | Left out of marketing templates | Left out, as are bounced addresses and spam reports |
| **Singapore number or WhatsApp account without a consent record** | Left out of marketing templates | — |
| **Same phone or email as another customer** | Left out | Left out |

- A WhatsApp **utility** template, such as an order or delivery update, still goes to Unsubscribed customers and to Singapore customers without a consent record.
- When customers share a phone or email, the one with the most recent order gets it.
- A send goes to up to 100,000 customers at a time.

> Who gets it is checked again just before it sends. A customer who opts out, or leaves the segment, before then is left out, so the final count can be a little different from what you saw.

### Send on WhatsApp

1. Click **Send WhatsApp** in CRM. WhatsApp Blaster's **Send Message** page opens with **From CRM** chosen under **Recipients**, and who it goes to, for example **From CRM · Repeat buyers**.
2. Pick the **Sender Number** and the **Message Template**. Authentication templates can't be sent to CRM customers, so they aren't listed.
3. Under **Body Variables**, choose what each variable shows:
   - a **CRM field**, so each customer gets their own value. The list shows one customer's value as an example. For a field some customers don't have, type what they get instead under **If a customer has none**.
   - or **Type a value**, under **Same for everyone**.
4. Check how many **get this message** and how many are **left out**, with the reasons. Click a count, or **See Who Gets It**, to see the customers.
5. **Before You Send** shows your **Monthly messages** after this send. Each customer who gets it counts as one message on your plan; customers left out aren't sent anything.
6. To check it first, click **Send Test to Me**. It sends the preview to your own WhatsApp number in EasyAccount and counts as 1 message.
7. Click **Send to … Customers**. Or click **Schedule**, pick a date and time, and click **Confirm schedule**.

![WhatsApp from CRM](images/crm-50-whatsapp-from-crm.png)

| CRM field | Filled in from |
|---|---|
| **Name**, **First name** | The customer's name |
| **City**, **State** | Their main address |
| **Last order date**, **Last tracking number**, **Last tracking link** | Their latest order |
| **Order count**, **Merchant's name** | Always filled in |

After you send, WhatsApp Blaster's **History** opens and says how many messages were queued and how many customers were left out, and why. A scheduled send waits in **Scheduled**. If it can't go out when its time comes, for example because CRM was switched off or the segment's tag was deleted, it shows **Not sent** with the reason, nothing is sent or charged, and **Open as Draft** lets you set it up again.

**To send to a segment from WhatsApp Blaster:** on **Send Message**, click **From CRM** under **Recipients** and pick one under **CRM segment**. Only saved segments are listed; to send to customers you picked or filtered, start from CRM's Customers page. **Change Segment** picks another, and **Type Numbers Instead** goes back to typing numbers.

### Send an email campaign

1. Click **Send Email** in CRM. Email Marketing's **Create an email campaign** page opens and shows who it goes to.
2. Choose **New campaign** and name it, or **A draft you started** and pick the draft. Click **Continue**.
3. In the campaign builder, **To** is already set to **CRM customers**, with how many **get this email** and how many are **left out**. Fill in **From**, **Subject** and **Design** as usual.
4. Click **Review & Send**. The **To** row shows how many people and where they came from; **See Who** lists them.
5. **Send Test** sends a copy to your own EasyAccount email, using one customer's details.
6. Choose **Send now** and click **Send to … People**, or choose **Schedule**, pick a date and time, and click **Schedule Campaign**.

![Email to CRM customers](images/crm-51-email-to-crm.png)

- **%name%** and **%phone%** in your email are filled in with each customer's own details.
- Each person counts toward your plan's monthly emails; the Review page shows how many it uses.
- If your Email Marketing role can send campaigns but not create them, **Send Email** opens your **Campaigns** list, where you pick one of your drafts.

**To send to a segment from Email Marketing:** in the campaign builder's **To** step, choose **CRM customers** and pick one under **CRM segment**. Your Email Marketing lists are in CRM as tags, like *Email list · Newsletter*: to send to one, make a segment from its tag in CRM.

Team members without CRM access don't see **CRM customers**. They choose **A segment** to send to Email Marketing's own segments, as before.

### See who gets it

**See Who Gets It** (or **See Who** on the Review page) lists everyone the message goes to, 50 at a time.

- **Gets this email** (or **Gets this message**) lists who receives it. **Left out** lists the rest, with **Why**. For a shared address, it names the customer who gets it instead, for example **Same email as Nurul Aisyah**.
- Search by name, email or phone. Phones and emails are masked; click the **eye** to show one.
- Click a name to open that customer's profile in a new tab.

![See who gets it](images/crm-52-see-who.png)

### Type email addresses and save them as contacts

To send to a few addresses that aren't in CRM, choose **Type emails** in the **To** step and enter them under **Email addresses**, separated by commas or new lines.

When your organization has CRM, you can tick **Save these addresses as contacts**. They're added to Email Marketing's contacts when the campaign sends; if CRM's Email Marketing source is on, they then come into CRM as customers. Only save people who agreed to hear from you.

The Review page's **Contacts** row says how many will be saved and which are contacts already. If your plan can't hold them all, it says how many won't be saved; the email still goes to everyone.

![Type emails and save as contacts](images/crm-53-email-typed-save.png)

### Email Marketing's Customers page

When you have CRM access, Email Marketing's **Contacts** page becomes **Customers**: your CRM customers who have an email address.

- The tiles count **Customers With Email**, how many **Can Receive Email** (each address once), and how many are **Unsubscribed** or bounced.
- Search, or narrow the list by segment or status.
- **Status** shows **Subscribed**, **Unsubscribed**, **Bounced** or **Do not contact**, with how and when: **Unsubscribe link**, **Bounced**, **Spam report** or **Marked by hand**.
- **Unsubscribe** stops your emails to that address. **Resubscribe** shows only when your team unsubscribed the address or it bounced; a customer who used the unsubscribe link or reported spam can't be resubscribed. Both need a role that can send in Email Marketing.
- **View in CRM** opens the customer's profile.
- The **Segments** tab lists your CRM segments and how many in each can receive email. Segments are created and edited in CRM: **Edit in CRM**, **Manage Segments in CRM**.

![Email Marketing's Customers page](images/crm-54-email-customers.png)

> While CRM's Email Marketing source is off, your Email Marketing contacts aren't listed here. The owner or a CRM Admin can switch it on in CRM's **Data Sources**.

### When a segment can't be sent to

If a tag or source a segment uses is deleted, the segment would match more customers than you meant, so it can't be sent to. WhatsApp Blaster and Email Marketing say "**… can't be sent to.**" with the tag and the date it was deleted. The same happens when the segment uses a product your organization no longer has. Click **Edit Segment in CRM**, fix the conditions, and send again.

![A segment that can't be sent to](images/crm-68-segment-refused.png)

### Campaign results

Each campaign's results come back to CRM from WhatsApp Blaster and Email Marketing. Only results show in CRM; the message text stays in the product.

| Where | What you see |
|---|---|
| A profile's **Marketing** tab, **Campaigns** | Every campaign this customer was sent, and what they did with it. See [Marketing tab](#marketing-tab). |
| **Segments** page, **Last Send** | Every campaign sent to that segment, with its totals. See [Segments](#segments). |
| **Customers** page filters **Campaign** and **Last marketing message** | Customers by what they did with a campaign, or by when they last got one |

**Campaign** finds customers by what happened with one campaign, or with any campaign. The list holds WhatsApp campaigns sent from CRM (including those sent with **From CRM** in WhatsApp Blaster), and every Email Marketing campaign.

| What happened | Customers who… |
|---|---|
| **Received** | were sent it (including sends that failed) |
| **Read or opened** | read the WhatsApp message or opened the email |
| **Clicked** | clicked a link in the email (email only) |
| **Send failed** | didn't get it |

Add **No order since it was sent** to find customers who haven't ordered since that campaign.

**Last marketing message** finds customers by when they last got a marketing message: **In the last** or **More than** a number of days, or **Never**, on WhatsApp, email or either. **More than** includes customers who have never been sent one. It counts WhatsApp marketing templates (sent from CRM or from WhatsApp Blaster) and Email Marketing campaigns. Utility templates, shipping updates and test sends don't count.

The presets **Not contacted in 90 days** and **Opened a campaign, no order since** start from these filters (see [Segments](#segments)).

> Results start with the first campaign sent after these features came to your CRM. Each campaign's record of who it went to is kept for 24 months after it was sent.

### If a send can't go ahead

| Message | What to do |
|---|---|
| "Your WhatsApp role doesn't include sending any more." (or Email Marketing role) | Your role changed while you were sending. Ask your organization's owner or an admin. |
| "The organization owner must accept the updated CRM terms…" | The owner opens CRM and accepts the terms. |
| "This link from CRM has expired." | Go back to CRM and click Send again. |
| "CRM is switched off for …, so you can't send to its customers." | Ask the owner to switch CRM on, or type numbers instead. |
| "You can send to up to 100,000 customers at a time." | Narrow the list, for example by state, and send in parts. |
| "This product isn't available to your organization any more." | Your organization no longer has WhatsApp Blaster or Email Marketing. |
| "No one in this audience can receive email right now." | Everyone was left out. Check **Left out, and why**. |

---

## Where your customers come from

Every customer has one or more **sources**. The first one is where they **came from**; **Customer since** is that source's earliest date.

| Source | What it adds |
|---|---|
| **Delivery** · *shipping account* | The account's bookings with no store order, their shipments, delivery results and failed attempts, and its Address Book, with names, phones, emails, addresses and labels. A saved receiver who hasn't ordered yet is marked **No orders yet**. |
| **Imported Orders** · *store* | Orders from the stores connected under that account in Imported Orders, such as Shopify or Shopee, with each order's grand total and the parcels that ship it. |
| **WhatsApp** · *business number* | Everyone who chatted with your WhatsApp business numbers: name, phone and chat dates. Never the messages. |
| **Email** · *Email Marketing* | Your Email Marketing contacts: email, name and phone, each list as a tag, and who unsubscribed. Never what your emails said. Contacts made only because a campaign was sent to them are left out. |
| **AI Agent** · *agent and channel* | Everyone who chatted with your AI agents, on WhatsApp, WhatsApp Web, Messenger, Instagram, Telegram, Lark or your website, and the leads the agents collected, with each lead's quality, status and notes. Never the messages. Anonymous website visitors are left out. |
| **Added by hand** | Customers someone in your organization added. |
| **Spreadsheet import** · *file and date* | Customers from an import. |

**How customers are matched**

- One customer per **phone**. A person with no phone is matched by **email**, and a person with neither by their **chat id**: a **chat-only customer**.
- An Email Marketing contact joins the customer with the same email, or becomes a new customer. Its phone joins customers only if it was added in Email Marketing one at a time, with its country code. A phone from an Email Marketing spreadsheet import shows under **Other phones** and never joins two customers.
- A customer who shows up in two shipping accounts, or in a shop and a chat, is **one customer** with several sources.
- CRM joins two customers on its own only when a new order or chat proves they're one person. It never merges on a guess: lookalikes go under **Possible duplicates** for you to decide.

**How the numbers are counted**

- **Orders:** one order is one sale. A store order counts once however many parcels it took. A booking with no store order is one order.
- **Spend:** a store order adds its **grand total**. A booking adds the **declared parcel value as entered**. Spend is kept **per currency** and never converted, so a customer who bought in MYR and SGD shows both.
- **Delivery results** count **parcels**, not orders.
- A **cancelled** order, whether a store order or a booking, stays in the customer's history marked **Cancelled**, but isn't counted in orders or spend. Someone whose only booking was cancelled is still in your list, with **Cancelled** as their latest delivery result.
- Chats, imports and customers added by hand have no orders of their own until the customer orders.

---

## Who can do what

What a person can do in CRM comes from their **CRM role**, which your organization owner or an admin gives them in EasyAccount. Anyone without a CRM role has no CRM access, whatever their role in the organization.

| Action | Owner | CRM Admin | CRM Editor | CRM Viewer |
|---|---|---|---|---|
| View the Dashboard, customers, profiles, segments and tags; search, filter, sort | ✅ | ✅ | ✅ | ✅ |
| Reveal masked phones and emails, Chat on WhatsApp | ✅ | ✅ | ✅ | ✅ |
| See opt-outs and their history | ✅ | ✅ | ✅ | ✅ |
| Refresh Now | ✅ | ✅ | ✅ | ✅ |
| Add, edit, merge and split customers, move orders | ✅ | ✅ | ✅ | — |
| Add and remove tags, add and delete notes; create, edit and pin segments and tags | ✅ | ✅ | ✅ | — |
| Turn Do not contact on or off, mark or lift unsubscribes, record consent | ✅ | ✅ | ✅ | — |
| Import customers | ✅ | ✅ | — | — |
| Delete a customer | ✅ | ✅ | — | — |
| Turn data sources on or off, change Settings | ✅ | ✅ | — | — |
| [Create and revoke CRM API keys](#api-keys) | ✅ | ✅ | — | — |
| Activity Log | Everyone's | Everyone's | Their own | Their own |
| Switch CRM on or off, accept updated terms | ✅ | — | — | — |
| Delete all CRM data | ✅ | — | — | — |

While CRM is switched off, everyone can look, but nobody can change customers.

**With your organization's other products**

These depend on your organization having the product and on your role in it, not on your CRM role. The owner holds every product role, but still needs a seat on the shipping account to ship or view a shipment.

| Action | Also needs |
|---|---|
| **Send WhatsApp** | WhatsApp Blaster, with the **Admin** or **Agent** role |
| **Send Email** | Email Marketing, with the **Admin** or **Marketer** role |
| **View Report** on a segment's send | Any role in that product |
| **Open Chat** on a WhatsApp chat | Any WhatsApp Blaster role |
| A chat's status, **Open Chat** and the AI summary on **Support & Sales Leads** | Any AI Agent role |
| **Edit Lead**, **Hand Off to a Person**, **Resume AI** | AI Agent, with the **Admin** or **Operator** role, while CRM is switched on |
| **Ship to This Customer**, **Ship Again** | A seat on a linked shipping account that can book there (see [Ship to a customer](#ship-to-a-customer)). Works while CRM is switched off. |
| **View Shipment** | A seat on the parcel's shipping account |

---

## Your customers' privacy

- **Your list stays in this organization.** It's built only from the sources you turn on. Other organizations, other merchants and EasyParcel's own marketing never use it.
- **Chats and emails bring in people, never messages.** From WhatsApp, the AI Agent and Email Marketing, CRM keeps names, phones, emails, chat ids, chat dates and Email Marketing lists, never what was said or sent. The AI Agent's lead notes, which your team writes, come in with the lead; the AI summary is read from AI Agent each time and never kept in CRM. From campaigns, CRM keeps who got each one and what they did with it. Details from WhatsApp, Messenger and Instagram are kept for your organization alone, and leave CRM when you turn the source off.
- **Phones and emails are masked on screen** until someone reveals one, one at a time. Addresses show in full.
- **Only the owner and CRM Admins can import**, and they confirm before each import that they're allowed to use the data in the file. CRM has no export. A program can read or change your customers only with a key from CRM's **API** page, which only the owner and CRM Admins can create (see [API keys](#api-keys)).
- **Every send follows your opt-outs.** Do not contact and unsubscribes apply to sends from WhatsApp Blaster and Email Marketing too, not only CRM.
- **Singapore WhatsApp marketing needs consent on record.** CRM leaves out Singapore numbers and WhatsApp accounts without one when you send WhatsApp campaigns to CRM customers.
- **Every change is recorded** in the Activity Log, including what EasyParcel Support does.
- **You can delete a profile when a customer asks.** Their tags and notes go too; their shipments, store orders and chats stay where they are.
- **Opt-outs outlive a delete.** Do not contact marks, unsubscribes your team made and consent records stay when you delete a customer or all CRM data, so they still apply if the person comes back.
- You are responsible for how you use your customers' data, under Malaysia's Personal Data Protection Act 2010, Singapore's Personal Data Protection Act 2012 and Brunei's Personal Data Protection Order, 2025.

---

## Troubleshooting and FAQ

### Access and terms

**It says "Your role doesn't include CRM".**
You have no CRM role in this organization. Ask your organization owner or an admin to give you one in EasyAccount.

**It says "CRM isn't available for … yet".**
CRM is open to invited organizations only. Switch to an organization that has CRM, or contact EasyParcel support.

**It says "You're not a member of this organization".**
Switch to an organization you belong to, or ask its owner to invite you in EasyAccount.

**It says "Ask your organization owner to switch on CRM".**
Only the organization owner can switch CRM on. You can use it as soon as they do.

**It says "Accept the updated terms to keep using CRM".**
The CRM terms have changed. CRM is paused until the organization owner opens CRM and accepts them. Nothing is lost meanwhile: CRM keeps bringing in customers from your data sources.

**It says "Ask Your Owner to Accept the Updated Terms".**
Sending from CRM and the Email Marketing source wait until your organization owner accepts Version 3 of the terms. Everything else in CRM works as before. See [When the terms are updated](#when-the-terms-are-updated).

**It says "CRM access has ended for …".**
Your customer list, tags and notes are kept. Contact EasyParcel support if you'd like to keep using CRM.

### Your list and data sources

**My list is empty.**
No data source is on yet. Turn one on in **Data Sources**.

**A shipping account is missing from Data Sources.**
It isn't linked to your organization, or it isn't shared with organization products. The organization's owner links and shares shipping accounts in EasyAccount.

**Email Marketing is missing from Data Sources.**
It shows only when your organization has Email Marketing. If your organization's access to Email Marketing ended, the row is hidden and its customers stay; it comes back with access.

**I can't turn on Email Marketing.**
Only the owner and CRM Admins can turn sources on. Until the owner accepts Version 3 of the terms, only the owner can.

**Some Email Marketing contacts didn't come in.**
Point at the **i** icon beside the count on **Data Sources** to see why. Contacts Email Marketing made only because a campaign was sent to them never come in.

**Some of my Shopee, Lazada, TikTok Shop or Amazon orders are missing.**
These platforms hide the buyer's phone on most orders, and CRM joins orders to customers by phone. Those orders are left out and counted. Click the coverage line on the Customers page to see how many for each store. An order that does carry a full phone is matched like any other.

**A new order or chat isn't showing yet.**
New shipments, store orders and chats appear within about 15 minutes. Click **Refresh Now** in **Settings** to fetch them now.

**I turned a source off. Where did some customers go?**
Customers who came only from that source leave CRM, with their tags and notes. Customers another source also holds stay. Turn the source on again to bring its customers back; the tags and notes of those who left don't come back.

**I turned Email Marketing off. Do its unsubscribes still count?**
Yes. Customers who unsubscribed from your emails stay **Unsubscribed** for email.

**Someone I ship to also sends parcels with me. Are they a customer?**
Yes. Everyone you ship to or chat with is a customer. Only your organization's own phones and emails, the saved sender, pickup and return addresses of your linked shipping accounts, and your team members' phones are left out.

**The spend doesn't match my store.**
For a booking, CRM adds the declared parcel value as you entered it, which may be a placeholder. For a store order it adds the grand total. Spend is shown per currency and never converted.

**Will my customer list keep updating if I switch CRM off?**
No. Switching off stops new customers being added, but your existing customers stay until you delete them. Switch it on again and it catches up on everything since.

### Customers and profiles

**One profile holds two different people.**
Split it: **⋯ → Split Customer**. If they share one phone, it stays one customer marked **Shared number**; check the name on each order.

**One person has two profiles.**
Merge them: **⋯ → Merge**. CRM lists the pairs it suspects under **Possible duplicates**.

**I cancelled a booking. Why is it still on the customer's profile?**
A cancelled booking stays in their history, marked **Cancelled**, so you can see it happened. It isn't counted in their orders or spend. To see only those, pick **Cancelled** in the Orders tab's **Delivery result** filter.

**Why can't I see the full phone number?**
Phones and emails are masked on screen. Click the **eye** icon beside one to show it.

**Does editing a customer change my shipments?**
No. Shipments you've already booked never change. Edits also update the customer's matching Address Book entries, so new bookings use the new details.

**Does deleting a customer delete their shipments or chats?**
No. Only the CRM profile, tags and notes are deleted; their opt-outs stay (see [Delete a customer](#delete-a-customer)). Their shipments, store orders and chats stay where they are.

**Can I download my customer list?**
No. CRM has no export. A program can read your customers only with a key from CRM's **API** page, which only the owner and CRM Admins can create. See [API keys](#api-keys).

**My import stopped partway.**
The rows already imported stay saved. Import the file again: phones already on file are matched, so nobody is added twice.

### Opt-outs and consent

**I can't lift an unsubscribe.**
The customer made it themselves (STOP, WhatsApp's own opt-out, an unsubscribe link or a spam report), and only they can undo it. A number blocked in WhatsApp Blaster is unblocked there. Otherwise, your CRM role doesn't let you edit customers.

**A Singapore customer was left out of my WhatsApp campaign.**
Their number or WhatsApp account has no consent record. If they agreed to get marketing from you on WhatsApp, open their **Marketing** tab and click **Record Consent**. To find them, filter by **Consent record: Not recorded**.

**Does Do not contact stop me shipping to a customer?**
No. It stops messages only. You can still ship to them, and their orders still come in.

**Do opt-outs still apply when CRM is switched off?**
Yes. Every send still follows them. You can change them again once CRM is on.

### Sending and campaigns

**I don't see Send WhatsApp or Send Email.**
Your organization needs WhatsApp Blaster or Email Marketing, and your role needs to be able to send in it. On a profile, Send is greyed out when the customer can't be reached: point at it, or open the menu, to see why.

**Why are fewer customers getting my message than I picked?**
Customers who can't receive it are left out, for example those with Do not contact on, unsubscribed, or sharing a phone or email with another customer. **Left out, and why** shows how many for each reason; click a count to see who. See [Who is left out](#who-is-left-out).

**Can I send to an Unsubscribed customer?**
On WhatsApp, a utility template (such as an order or delivery update) still reaches them; marketing templates don't. Their profile's **Send WhatsApp** stays greyed out, so send it to a segment. Email never goes to an unsubscribed address.

**Why can't I send to a segment?**
A tag or source its conditions used was deleted, or it uses a product your organization no longer has. Edit the segment in CRM, then send again.

**Does CRM keep the message I sent?**
No. CRM keeps who it went to and what they did with it. The message stays in WhatsApp Blaster or Email Marketing.

**An older campaign isn't in a customer's Campaigns.**
Results start with the first campaign sent after these features came to your CRM.

### Leads and shipping

**I can't edit a lead or hand off a chat.**
Your organization needs AI Agent, your AI Agent role must be **Admin** or **Operator**, and CRM must be switched on. A closed chat has no Hand Off or Resume AI.

**I changed a lead in CRM. Does AI Agent see it?**
Yes. It's the same lead, saved in AI Agent.

**I don't see Ship to This Customer.**
You can't book on any shipping account linked to your organization. You need a seat on one, not paused, whose role includes **Get a Quote**, **Create a New Order** and **Order Cart**. Ask the account's owner.

**It says "You can't book on this shipping account any more".**
Your seat on that account was removed or paused, or its role changed, since the page opened. The account, or the button, goes. Ask the account's owner.

**Quote & Book didn't fill in my customer.**
The fill-in happens once, within 30 minutes of clicking **Continue to Delivery**, and **To** needs an address with a postcode. Click **Ship to This Customer** again.

**Ship Again says "Ship Again didn't open".**
If it says *Pick Up Address is required*, add your pickup address in Account Profile, then try again. Otherwise try again, or book the parcel from Quote & Book.

---

## Need help?

Click **Support** in CRM's left menu, or WhatsApp us at **+604-2023160**.
