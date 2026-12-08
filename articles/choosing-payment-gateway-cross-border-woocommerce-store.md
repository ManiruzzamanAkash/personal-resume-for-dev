---
title: "Choosing a payment gateway for a cross-border WooCommerce store"
slug: choosing-payment-gateway-cross-border-woocommerce-store
date: 2026-12-08
category: WooCommerce
excerpt: "A store that sells abroad loses orders when buyers cannot pay the way they expect. Here is how I choose gateways for a cross-border WooCommerce store: by buyer country, local payment methods, currency, tax and the exit plan."
readTime: 11 min
tags: [woocommerce, payments, payment-gateway, cross-border, multi-currency, ecommerce, founders, wordpress]
---

# Choosing a payment gateway for a cross-border WooCommerce store

> **In short**
> - **The problem:** a store that sells to other countries usually picks one popular gateway, then quietly loses buyers who cannot pay the way they normally pay, see prices in the wrong currency, or fail a bank security check at checkout.
> - **What I do about it:** I start from where the buyers are and how they pay, check which gateways the business is actually allowed to use, then choose one primary gateway plus at most one or two that cover the gaps, with a plan for leaving each.
> - **Who this is for:** founders and agencies launching or expanding a WooCommerce store that sells outside its home country.

The pattern I see most often goes like this. A store launches with whatever gateway the developer used last time, usually a card processor plus PayPal. Sales at home are fine. Then the store starts advertising in a new country, traffic arrives, and conversion is far below the home market. The product pages are translated, shipping is priced, and nothing in the error logs looks wrong.

The cause is often at the last step. Buyers in that country mostly pay with a local bank method the checkout does not offer. Or prices are shown in a foreign currency and the buyer's bank adds a conversion fee they only discover on the statement. Or the card payment triggers a bank authentication step the checkout handles badly, and the buyer gives up.

None of this shows up as an error. It shows up as orders that never happen. That is why I treat the gateway choice as a product decision, not a plugin install.

## Start from where your buyers are, not from which gateway is popular

Before comparing gateways, I want a short table: the countries that make up most of the expected revenue, and how people there usually pay online. That list decides more than any feature comparison.

Card payments travel well, but they are not the default everywhere. In the Netherlands buyers expect iDEAL. In Belgium it is Bancontact. In Poland BLIK is common. In India UPI is a normal way to pay. Across the euro area, SEPA Direct Debit is common for recurring payments. Buy-now-pay-later options like Klarna matter in some markets and barely register in others.

If the store's revenue is 80% domestic and the rest scattered, one good card processor may be enough. If the plan is to grow two specific foreign markets, the gateway has to be strong in those two markets, and that can rule out the default choice.

## Your business entity decides which gateways you can use at all

This is the step people skip, and it is the one that kills a plan outright.

A gateway does not care where your buyers are nearly as much as where your company is registered and where your bank account is. Many processors only onboard businesses in specific countries, and some product categories are restricted or need extra review. A founder can spend a week building a checkout around a gateway and then fail onboarding because the legal entity is in an unsupported country, or the payout bank account is in the wrong currency.

So I check three things first, on the gateway's own site and not a blog post:

- **Supported business countries.** Is the company's country of registration on the list?
- **Payout currencies and banks.** Can it pay out to the account the business actually has, in a currency that does not lose money on every transfer?
- **Restricted businesses.** Is the product category allowed, and does it need extra verification?

Only gateways that pass all three go on the shortlist.

## Local payment methods win more orders than lower card fees

Founders often compare gateways by headline card fee. The difference in fees between mainstream processors is usually small next to the orders lost when a buyer's preferred method is missing.

This is why I like processors that bundle many local methods behind one integration. In my work on SureCart's core engineering I built payment-gateway integrations for Stripe, PayPal, Mollie and Razorpay, and each has a different strength. Stripe and Mollie both cover a wide range of European methods. Razorpay is built around Indian payment methods like UPI. PayPal is less about methods and more about trust: some buyers will only pay with an account they already have.

The practical rule: pick a primary gateway that covers the local methods of your top markets through one account, one dashboard and one reconciliation report. That beats stitching together a separate plugin per method, because each extra plugin is another set of webhooks, another settings screen and another thing to break on update.

## Decide where currency conversion happens, and who pays for it

Selling in several currencies has three separate parts, and mixing them up causes most of the confusion:

1. **Display currency.** The price the buyer sees on product pages.
2. **Charge currency.** The currency the buyer's card or bank is actually charged in.
3. **Settlement currency.** The currency that lands in the store's bank account.

If the buyer sees euros but is charged in US dollars, their bank converts it and often adds a fee. The buyer pays more than they expected and blames the store. If the store charges in euros but settles in dollars, the processor converts it and the store pays the spread on every order.

WooCommerce core uses a single store currency. Charging in several currencies needs either the gateway's own feature, such as the multi-currency option in WooPayments, or a multi-currency plugin that the gateway explicitly supports. I check that the currency the buyer sees is the currency they are charged in, end to end, including refunds. A refund in a different currency from the original charge is a support ticket waiting to happen.

Where a business has real costs in a currency, like a supplier paid in euros, it is often worth settling in that currency too, instead of converting twice.

## Bank authentication is a checkout flow, not a checkbox

In Europe, PSD2 rules require strong customer authentication for most online card payments, usually a 3D Secure step in the buyer's banking app. Other regions have their own versions of extra verification. This is not optional, and handled badly it is one of the quietest ways to lose a sale.

I worked through the PSD2 / SCA rollout at Paysera, building the WooCommerce gateway plugin used by more than 10,000 European merchants, and the lesson I took from it is that authentication is a flow with several exits: the buyer approves, the buyer cancels, the bank times out, the buyer closes the tab and approves on their phone a minute later. The order has to end up in the right state in every case. I wrote more about that work in [building a payment gateway used by 10K+ European merchants](/article/building-paysera-payment-gateway-10k-merchants/).

For gateway selection, that means preferring a gateway whose WooCommerce plugin handles authentication and its failure paths for you, rather than one that leaves the edge cases to your developer. For subscriptions, check that renewals can run as merchant-initiated payments without asking the buyer to authenticate every month.

## Selling digital products abroad? Price in tax before you pick

For physical goods, cross-border tax is mostly about customs and duties at delivery. For digital products and software sold to consumers, many countries expect the seller to charge VAT or sales tax at the buyer's local rate. In the EU, for example, digital services sold to consumers are taxed in the buyer's country, and the One-Stop Shop scheme lets a seller report that through a single registration instead of registering in every member state.

That leaves two options. Either the store handles tax itself with a WooCommerce tax setup, keeps records of buyer location and files returns, or it uses a merchant of record, a provider such as Paddle or Lemon Squeezy that legally sells the product on your behalf and takes on the tax collection and filing. A merchant of record costs more per transaction and gives you less control over checkout, but for a small team selling software into dozens of countries, that is often a cheap trade.

I am not a tax adviser, and the rules depend on where the business is registered. The engineering point is simple: decide this before choosing a gateway, because it changes which kind of gateway you need.

## Two gateways beat one, but five is a liability

I usually recommend one primary gateway and at most one secondary. The secondary is there for a clear reason: PayPal for buyers who insist on it, or a regional gateway for one market the primary covers poorly.

Two gateways also give the store a fallback if one account is frozen for review, which happens even to healthy businesses after a sudden sales spike.

Beyond two or three, the costs grow faster than the conversion gains. Every gateway has its own webhooks, its own refund flow, its own payout schedule and its own report to reconcile against WooCommerce orders. If those webhooks are not idempotent, meaning processing the same notification twice has the same effect as processing it once, you get double-paid orders and duplicate emails. I covered that pattern in [idempotent WooCommerce payment webhooks](/article/idempotent-woocommerce-payment-webhooks/).

## Judge the WooCommerce plugin as hard as the gateway

A great processor with a weak WordPress plugin is a weak choice. Before committing, I review the plugin itself:

- **Checkout block support.** It should register as a payment method in the Cart and Checkout blocks, not only the classic shortcode checkout. See [extending the WooCommerce blocks checkout](/article/woocommerce-blocks-checkout-store-api-extensibility/) for why that matters.
- **HPOS compatibility.** It should declare compatibility with High-Performance Order Storage, WooCommerce's dedicated order tables, and not read order data straight from post meta.
- **Refunds from the admin.** Staff should be able to refund, fully or partly, from the WooCommerce order screen, with the gateway updated automatically.
- **Webhook handling.** Signature checks, retries and safe handling of duplicate or out-of-order events.
- **Maintenance.** Who publishes it, how recently it was updated, and how fast issues get answered.

## Plan the exit before you sign up

Switching gateways later is normal: pricing changes, a market grows, an account gets reviewed. One-time purchases are easy to move. Saved cards and active subscriptions are not, because the card details live with the processor as tokens your store cannot read.

Some processors support moving card data to another PCI-compliant processor on request. Stripe, for example, documents a process for requesting a payment data export. I check whether the gateway offers this before choosing it, and I keep the store's own record of which customer has which subscription and which gateway token, so a migration is a mapping exercise rather than asking every subscriber to re-enter their card.

## When not to do all of this

- **A small store selling mostly at home.** One mainstream card processor plus PayPal is fine. Revisit when a foreign market becomes a real share of revenue.
- **A test of a new market.** Use what your primary gateway already offers there. Add a regional gateway only after the market proves it is worth the extra integration.
- **A business that is really a subscription SaaS.** A merchant of record or a dedicated billing platform may fit better than WooCommerce gateways, especially if tax compliance is the hard part.
- **When the store cannot reconcile what it already has.** Adding gateways to a store whose orders and payouts already do not match only multiplies the problem. Fix reconciliation first.

## What I check on a project like this

1. Which countries make up most of the expected revenue, and how do buyers there usually pay online?
2. Does each shortlisted gateway onboard the business's registered country, product category and payout bank account?
3. Does the primary gateway cover the local payment methods of the top markets through one account?
4. Is the display currency the same as the charge currency, including for refunds?
5. Are bank authentication failures, timeouts and late approvals handled so the order always ends in the right state?
6. For digital products, has the business decided between handling tax itself and using a merchant of record?
7. Does the gateway's plugin support the checkout blocks, HPOS, admin refunds and idempotent webhooks?
8. Is there a documented way to move saved cards and subscriptions if the gateway has to be replaced?

The right gateway for a cross-border WooCommerce store is rarely the one with the lowest card fee or the one the developer used last time. It is the one your company can legally use, that lets buyers in your top markets pay the way they already pay, in their own currency, through a plugin that handles the hard edges well. Pick one primary, add a second only for a clear reason, and decide on tax and the exit plan before launch. That keeps checkout simple for buyers and reconciliation simple for the team, which is where cross-border stores usually win or lose.
