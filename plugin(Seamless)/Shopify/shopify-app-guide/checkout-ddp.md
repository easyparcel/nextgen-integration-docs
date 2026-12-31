# 🌏 Duties and Taxes at Checkout (DDP)

> **TL;DR:** Tick **Include duties and taxes in international rates**, pick a **Parcel category**, and choose how your **shipping zone rules** treat the duties. Your overseas customers then pay import duties and taxes at checkout, and nothing at customs. 🎉
>
> ⚠️ This only works for courier services that **offer DDP**. A **DDU only** service in your zone never includes duties and taxes, even with the setting ticked.

When you ship overseas, the receiver usually has to pay **import duties and taxes** when the parcel clears customs. Surprise fees before delivery mean unhappy customers and returned parcels. 😬

With **DDP (Delivered Duty Paid)**, the courier pays those duties for you, and your customer pays them **at checkout** together with the shipping fee. No surprises at customs! 📦✨

⏱️ **Time needed:** About 2 minutes
📍 **Where:** EasyParcel app in Shopify → **Setting** → **Shipping Setting** tab → **Duties and Taxes at Checkout (DDP)**

---

## 🗺️ Table of Contents

1. [Before You Start](#-before-you-start)
2. [DDP or DDU? A Quick Explainer](#-ddp-or-ddu-a-quick-explainer)
3. [Step 1: Turn On Duties and Taxes at Checkout](#-step-1-turn-on-duties-and-taxes-at-checkout)
4. [Step 2: Choose a Parcel Category](#-step-2-choose-a-parcel-category)
5. [Step 3: Choose How Your Shipping Zone Rules Apply](#-step-3-choose-how-your-shipping-zone-rules-apply)
6. [What Your Customers See at Checkout](#-what-your-customers-see-at-checkout)
7. [When You Fulfil the Order](#-when-you-fulfil-the-order)
8. [Good to Know](#-good-to-know)

---

## ✅ Before You Start

- 🛒 **Live rates are set up** and your **International** shipping zone uses **Easyparcel (via app)** ([Live rates](live-rates.md))
- 🚚 Your international zones have couriers in the app ([Courier Setting](Courier-Setting.md)), and at least one of them **offers DDP** ([see below](#-check-your-courier-services-offer-ddp))

---

## 🤔 DDP or DDU? A Quick Explainer

| | **DDP** (Delivered Duty Paid) | **DDU** (Delivered Duty Unpaid) |
|---|---|---|
| 💳 **Who pays duties and taxes?** | Your customer, **at checkout** | Your customer, **at customs** |
| 🛃 **At customs** | Nothing more to pay. The parcel goes straight on to delivery | The receiver pays the duties and taxes before the parcel is released |
| 🏷️ **Shipping rate** | Includes the duties and taxes | Shipping only |

> 💡 **Some couriers only ship DDP** to certain countries. Their rates **always** include duties and taxes, whether or not you turn this setting on.

---

## 🔛 Step 1: Turn On Duties and Taxes at Checkout

1. Open the EasyParcel app and click **Setting**.
2. Stay on the **Shipping Setting** tab and **scroll down** to **Duties and Taxes at Checkout (DDP)**.
3. Tick **Include duties and taxes in international rates**. It saves straight away. ✅

![Duties and Taxes at Checkout (DDP) settings with the Include duties and taxes in international rates checkbox, Parcel category and Shipping zone rules apply to](./images/ddp-01-settings.png)

Here's what changes at checkout for your **international** rates:

| Courier | ☐ **Unticked** (default) | ☑️ **Ticked** |
|---|---|---|
| **Offers DDP** | Shipping only. Customer pays duties at customs | Rate **includes** duties and taxes |
| **Only ships DDP** | Rate **includes** duties and taxes | Rate **includes** duties and taxes |
| **Doesn't offer DDP** (DDU only) | Shipping only | Shipping only, plus an **estimate** of what your customer pays at customs |

> 🇲🇾 **Domestic rates don't change.** Duties and taxes only apply when you ship to another country.

### 🏷️ Check Your Courier Services Offer DDP

> ⚠️ **Ticking the setting isn't enough on its own.** DDP only shows at checkout when the **courier service you chose for the zone** offers it. If a zone only has **DDU only** services, your customers never see a rate with duties and taxes included, even with **Include duties and taxes in international rates** ticked.

When you add a courier to a zone in the app's **Live Rates** tab, each international service is labelled:

| Label | Meaning |
|---|---|
| **DDP only** | Always ships DDP to this zone |
| **DDP & DDU** | DDP at checkout when the setting is ticked |
| **DDU only** | ❌ Never DDP. Customer always pays duties at customs |
| **DDP for some countries** | DDP to some of the zone's countries only |

> 💡 **Want DDP for a zone?** Add at least one **DDP only** or **DDP & DDU** service to it.

![Live Rates Zone courier list: Aramex and SF Express services labelled DDP only, EMS and FedEx services labelled DDU only](./images/ddp-03-zone-courier-labels.png)

---

## 🏷️ Step 2: Choose a Parcel Category

Duties and taxes depend on **what's inside the parcel**. Pick the **Parcel category** that best describes most of what you sell (e.g. **Cameras**, **Clothing**).

| It's used for | |
|---|---|
| 🛒 **Every checkout rate** | To estimate the duties and taxes your customer sees |
| 📦 **DDP orders you fulfil** | When the order has no parcel category of its own |

> 🎯 **Pro tip:** Pick the category closest to your best-sellers. A closer match means a closer estimate! 🎯

---

## 📏 Step 3: Choose How Your Shipping Zone Rules Apply

Your courier zones can have **rules**: a **flat rate**, an **add-on**, or **free shipping**. Choose what those rules apply to under **Shipping zone rules apply to**:

| Option | What happens | Example: free shipping on a RM 60 rate with RM 20 duties |
|---|---|---|
| **Shipping and duties & taxes** (default) | The rule prices the **whole rate**. Free shipping also waives the duties and taxes, and **you** pay them | Customer pays **RM 0** |
| **Shipping fee only** | The rule changes the **shipping fee only**. Your customer always pays the duties and taxes in full | Customer pays **RM 20** |

> 💸 **Offering free shipping overseas?** With the default option, you cover the duties and taxes too. Choose **Shipping fee only** if you'd like your customers to pay them.

---

## 🛒 What Your Customers See at Checkout

Each international rate gets a short line under the courier name:

![Checkout shipping methods: EMS shows Duties & Taxes Excluded – Est. RM 71.52 (Payable Upon Arrival), Aramex shows Duties & Taxes Included – RM 176.41](./images/ddp-02-checkout.png)

| Line under the rate | What it means |
|---|---|
| ✅ **Duties & Taxes Included – RM 176.41** | The rate already includes the duties and taxes. Nothing more to pay at customs |
| 💬 **Duties & Taxes Excluded – Est. RM 71.52 (Payable Upon Arrival)** | Shipping only. The service doesn't offer DDP (DDU only), so your customer pays about this much at customs |

> 👀 **No line under a rate?** It's a domestic rate, the setting is unticked, or there's no estimate for that destination.

> 💱 **Keep the currencies matching.** The duties and taxes on that line are always in your EasyParcel account currency (**RM** or **S$**). If a Shopify market shows prices in another currency (e.g. **$** for the United States), your customer sees the rate in one currency and the duties in another. To avoid confusing them, set that market's currency to **Malaysian Ringgit** (or **Singapore Dollar** for a Singapore account): in Shopify, go to **Markets**, open the market, and change **Currency**.

---

## 📦 When You Fulfil the Order

Good news: **you don't need to remember who paid for DDP.** The app does it for you. 🙌

| How you fulfil | What happens |
|---|---|
| 📄 **Single fulfillment** | **DDP** is ticked for you when your customer paid for it |
| 📚 **Bulk fulfillment** | **DDP** is ticked for you on each parcel whose customer paid for it |
| ⚡ **Auto fulfillment** | Orders paid with DDP are booked with DDP |

> 💡 You can still book **any** order with DDP yourself, as long as the courier offers it.

---

## 💡 Good to Know

### 🧮 Estimates, not final amounts

The duties and taxes at checkout are **estimated from the order value**. The final amount is worked out when you book the parcel, based on what you declare.

---

## 🚚 What's Next?

Try it out! Add a product to your cart, go to checkout with an overseas address, and check the lines under your EasyParcel rates. 🛒

### 👉 [Back to Live Rates](live-rates.md)

---

<p align="center">
  <b>Happy shipping! 📦✨</b><br>
  <i>EasyParcel — Delivery Made Easy</i>
</p>
