---
title: WooCommerce refunds that reconcile with the payment gateway
slug: woocommerce-refunds-reconcile-with-payment-gateway
date: 2026-12-17
category: WooCommerce
excerpt: "When WooCommerce's refund totals don't match the gateway, finance loses days every month. Here is how I build full and partial refunds so both records agree: honest gateway calls, stored refund IDs, line items and a nightly check."
readTime: 11 min
tags: [woocommerce, refunds, payments, payment-gateway, reconciliation, stripe, ecommerce, accounting]
---

# WooCommerce refunds that reconcile with the payment gateway

> **In short**
> - **The problem:** WooCommerce says one refund total, the payment gateway says another, and someone in finance spends days every month working out which customer actually got their money back.
> - **What I do about it:** treat every refund as two records that must agree, store the gateway's refund ID on the WooCommerce side, record partial refunds by line item, and run a nightly job that lists every mismatch.
> - **Who this is for:** WooCommerce store owners and agencies with steady refund volume, and engineers building or maintaining a payment gateway plugin.

It is the last day of the month. The accountant exports the refunds report from WooCommerce and the refunds list from the payment gateway, puts them side by side, and the totals are different. Not by much, but enough that the books can't close. Three orders show as refunded in the store with no matching refund at the gateway. Two refunds at the gateway have no trace in the store at all. One partial refund appears as the right amount in both places, but the tax report says the store collected tax on items it gave money back for.

None of this came from one big bug. It came from treating "refund" as a button in wp-admin instead of a money movement that happens in another system, on another schedule, and sometimes fails after it looked successful.

I owned the WooCommerce gateway plugin at Paysera end to end, including the reconciliation tooling, and at Brainstorm Force I have worked on SureCart's gateway integrations for Stripe, PayPal, Mollie and Razorpay. The pattern below is what I reach for whenever refunds and a gateway meet.

## A refund is two records that have to agree

In WooCommerce, a refund is its own object, `WC_Order_Refund`, stored as a child of the order with the type `shop_order_refund` (in the HPOS `wc_orders` table, or as a post on older stores). It holds an amount, a reason, and optionally the line items and tax being refunded.

At the gateway, a refund is a separate object with its own ID, its own status and its own timeline. Stripe, for example, gives every refund a status of `pending`, `requires_action`, `succeeded`, `failed` or `canceled`.

Reconciliation simply means those two lists agree: every WooCommerce refund that claims money went back has a matching gateway refund, and every gateway refund has a WooCommerce record. Everything in this article is about keeping that true as refunds come in from different places and change state after the fact.

## Refunds start in three places, and the store has to hear about all of them

The first mistake I look for is assuming every refund starts in wp-admin. In practice there are three sources:

1. **The WooCommerce order screen.** A store manager clicks "Refund via gateway". WooCommerce creates the refund record and asks the gateway plugin to move the money.
2. **The gateway's own dashboard.** Support staff often refund directly in the gateway because it's where they're already looking. WooCommerce knows nothing about it unless the gateway plugin listens for a refund webhook and records it.
3. **Disputes and chargebacks.** Money leaves the merchant, but it is not a refund. It needs its own handling and should not be turned into a WooCommerce refund automatically.

If the gateway plugin only handles the first case, the store's refund report is wrong the first time someone refunds from the gateway dashboard. Good gateway plugins handle refund webhooks, but I check rather than assume, because many smaller or older plugins do not.

## Let WooCommerce call the gateway, and treat a gateway error as a failed refund

When a refund starts in wp-admin, WooCommerce's `wc_create_refund()` does the right thing in the right order if the gateway plugin plays along. With `refund_payment` set to true, it saves the refund record, then calls the gateway's `process_refund( $order_id, $amount, $reason )`. If that method returns a `WP_Error`, WooCommerce deletes the refund record it just created and shows the error. The store never claims a refund the gateway refused.

That only works if the gateway plugin returns an error honestly. The bug I see most often is a `process_refund()` that logs the API failure and returns `true` anyway, or catches every exception and carries on. That is how a store ends up with "refunded" orders where no money moved.

Here is the shape I use. The gateway must declare `refunds` in `$this->supports`, otherwise the "Refund via gateway" button doesn't appear.

```php
public function process_refund( $order_id, $amount = null, $reason = '' ) {
    $order = wc_get_order( $order_id );

    if ( ! $order || null === $amount || (float) $amount <= 0 ) {
        return new WP_Error( 'invalid_refund', __( 'Refund amount must be greater than zero.', 'my-gateway' ) );
    }

    try {
        $gateway_refund = $this->client->refunds()->create( [
            'payment' => $order->get_transaction_id(),
            'amount'  => $this->to_minor_units( $amount, $order->get_currency() ),
            'reason'  => $reason,
        ] );
    } catch ( Throwable $e ) {
        $this->logger->error( 'Refund failed', [ 'order' => $order_id, 'error' => $e->getMessage() ] );
        return new WP_Error( 'refund_failed', $e->getMessage() );
    }

    // Remembered for the woocommerce_order_refunded hook below.
    $this->last_gateway_refund = $gateway_refund;

    return true;
}
```

`to_minor_units()` matters more than it looks. Most gateway APIs take amounts as integers in the currency's smallest unit (cents for USD), and some currencies, such as the Japanese yen, have no minor unit at all. Converting with a naive `* 100` refunds a JPY order a hundred times over, or fails, depending on the gateway. I keep a per-currency decimals table and round once, at that boundary, never earlier.

## Store the gateway refund ID on the WooCommerce refund, or you can't match them later

`process_refund()` doesn't receive the WooCommerce refund object, so the gateway's refund ID has nowhere obvious to go. Many plugins write it into an order note and stop there. Notes are for humans. A reconciliation job can't reliably parse them.

I attach the ID to the refund record itself, using the `woocommerce_order_refunded` action, which fires after a successful refund with the order ID and refund ID:

```php
add_action( 'woocommerce_order_refunded', function ( $order_id, $refund_id ) use ( $gateway ) {
    if ( ! $gateway->last_gateway_refund ) {
        return;
    }

    $refund = wc_get_order( $refund_id );
    $refund->update_meta_data( '_my_gateway_refund_id', $gateway->last_gateway_refund->id );
    $refund->update_meta_data( '_my_gateway_refund_status', $gateway->last_gateway_refund->status );
    $refund->save();

    $gateway->last_gateway_refund = null;
}, 10, 2 );
```

With that ID in place, the webhook handler for refunds made in the gateway dashboard can check whether a refund is already recorded before creating one:

```php
function my_gateway_on_refund_created( WC_Order $order, object $gateway_refund ): void {
    foreach ( $order->get_refunds() as $existing ) {
        if ( $existing->get_meta( '_my_gateway_refund_id' ) === $gateway_refund->id ) {
            return; // Already recorded, most likely started in wp-admin.
        }
    }

    $refund = wc_create_refund( [
        'order_id'       => $order->get_id(),
        'amount'         => my_gateway_from_minor_units( $gateway_refund->amount, $order->get_currency() ),
        'reason'         => 'Refunded in gateway dashboard',
        'refund_payment' => false, // The money already moved. Don't ask the gateway again.
    ] );

    if ( ! is_wp_error( $refund ) ) {
        $refund->update_meta_data( '_my_gateway_refund_id', $gateway_refund->id );
        $refund->save();
    }
}
```

`refund_payment => false` is the important line. Leave it true and a dashboard refund triggers a second refund through the API.

There is a race here as well. When a manager refunds from wp-admin, the gateway can send its "refund created" webhook before the `woocommerce_order_refunded` hook has written the ID. A naive handler then records the same refund twice. I process refund webhooks from a queue with a short delay and a per-order lock, the same pattern I described in [idempotent WooCommerce payment webhooks](/article/idempotent-woocommerce-payment-webhooks/).

## Partial refunds need line items, not just an amount

WooCommerce lets a manager type an amount into the refund box without choosing any items. The money moves correctly, so it looks fine. The damage shows up later:

- **Tax reports are wrong.** An amount-only refund doesn't say how much of it was tax, so the store still reports tax on money it gave back.
- **Stock is wrong.** There are no refunded quantities, so restocking can't happen.
- **Item-level reports are wrong.** Product sales figures still count the returned item as sold.

When refunds are created in code, I pass `line_items` to `wc_create_refund()`: for each order item, the quantity, `refund_total` and the `refund_tax` per tax rate. In wp-admin, I ask the store team to refund by entering item quantities, which fills those fields for them. For refunds that genuinely aren't tied to an item, such as a goodwill credit for a late delivery, an amount-only refund is correct, and the reason field should say so.

Restocking is a separate decision. `restock_items` is off by default, and I keep it off for damaged returns and on for unopened ones. That is a policy question for the store owner, not the developer, so I ask them.

## "Refunded" in WooCommerce is not the end of the story

A gateway accepting a refund request does not mean the customer has the money. Stripe's documentation is a good illustration of what can happen afterwards:

- Card refunds usually reach the customer in about 5 to 10 business days.
- If the merchant's available balance can't cover a card refund, Stripe holds it as pending. If it still can't be covered after 45 days, it fails with `insufficient_funds`.
- A refund can fail later because the card was closed or the bank rejected it. Stripe sends a `refund.failed` event, and returning the funds can take up to 30 days.
- Some payment methods without native refunds need the customer to provide bank details first. That refund sits in `requires_action` until they do.

WooCommerce has no "refund failed" state. Once the refund record exists, the order says the money went back. So I store the gateway's refund status on the refund record, update it from `refund.updated` and `refund.failed` events, add an order note, and alert the support team when a refund fails, because someone now has to return that money another way. I don't delete the WooCommerce refund automatically. A human decides, and the meta and notes keep the history.

## Fees and currency conversion are the gap nobody budgets for

Even with perfect records, the refund total won't explain the payout total. Stripe states plainly that for all refunds, payment processing, Connect and currency conversion fees from the original charge are not returned. Other gateways have their own rules, and some changed theirs in recent years, so I read the current fee terms for whichever gateway the store uses.

For reconciliation, that means comparing gross refund amounts between WooCommerce and the gateway, and treating fees as a separate line the accountant reconciles against the gateway's balance report. Mixing them is how "the numbers are off by a few dollars" turns into a monthly investigation. For cross-border stores this gets bigger, which is one of the things I weigh in [choosing a payment gateway for a cross-border WooCommerce store](/article/choosing-payment-gateway-cross-border-woocommerce-store/).

## A nightly reconciliation job catches what webhooks miss

Webhooks get lost, endpoints go down during deploys, and staff do surprising things. So I don't rely on them alone. At Paysera we ran a separate reconciliation worker that polled outstanding payments and fixed divergence, and I build a smaller version of the same idea for refunds.

Once a night, using Action Scheduler (WooCommerce's built-in job queue), the job:

1. Lists the gateway's refunds for the last few days through its API.
2. Loads WooCommerce refunds for the same window, with their stored gateway refund IDs.
3. Matches them by ID, then checks amount, currency and status.
4. Writes three lists: gateway refunds missing in WooCommerce, WooCommerce refunds with no gateway match, and pairs whose amount or status disagree.

The job reports. It doesn't fix. Automatically creating or deleting refunds from a nightly script is how a small mismatch becomes a large one. The report goes to whoever owns refunds, and most mornings it should be empty. When it isn't, it shows exactly which orders to look at, instead of leaving someone to compare two spreadsheets at month end.

## Trade-offs: when not to build all of this

- **Low refund volume.** A store with a handful of refunds a month, using a well-maintained official gateway plugin that already handles dashboard refunds, can reconcile by hand in a few minutes. A nightly job and custom meta are cost without much return.
- **The gateway plugin already does it.** If the plugin stores refund IDs and handles refund webhooks, I add the reconciliation report and nothing else. A second listener next to the plugin's own is how duplicate refunds start.
- **Disputes.** I keep chargebacks out of the refund flow. Stripe also warns that refunding a charge that is already disputed, or issuing a refund on bank debits while the customer's bank starts a dispute, can pay the customer twice.
- **Marketplaces.** On a multivendor store, a refund also has to reverse vendor earnings and sometimes a transfer at the gateway. That is a bigger design, and I'd scope it separately rather than bolting it on.

## What I check on a project like this

1. Does the gateway plugin declare `refunds` support, and does `process_refund()` return a `WP_Error` on every failure instead of `true`?
2. Is the gateway's refund ID stored as meta on each WooCommerce refund, not only in an order note?
3. Are refunds made in the gateway dashboard recorded in WooCommerce through a webhook, with `refund_payment` set to false and a duplicate check?
4. Are amounts converted to minor units in one place, with zero-decimal currencies handled?
5. Do partial refunds for returned items carry line items and tax, so tax and stock reports stay correct?
6. Is the gateway refund status tracked, and does a failed refund alert a person?
7. Is there a scheduled report comparing gateway refunds against WooCommerce refunds by ID, amount and status?
8. Are fees reconciled separately from gross refund amounts?

Refunds are where a store's books most often drift from reality, because the money moves in one system and the record lives in another, and the two only meet when someone forces them to. The fix isn't clever code. It is an honest `process_refund()`, a stored gateway ID on every refund, line items for partial refunds, and a boring nightly report that turns month-end detective work into a list of order numbers. Build those four things and the accountant gets the month closed on time.
