---
title: Why WooCommerce oversells in a flash sale, and how to stop it
slug: woocommerce-overselling-flash-sale-stock-reservations-locking
date: 2026-12-27
category: WooCommerce
excerpt: "WooCommerce already reserves stock at checkout, yet stores still oversell when a sale gets busy. Here is where overselling really comes from, how WooCommerce's reservations and stock updates work, and the guards I add around them."
readTime: 11 min
tags: [woocommerce, inventory, stock-management, flash-sale, race-conditions, mysql, ecommerce, performance]
---

# Why WooCommerce oversells in a flash sale, and how to stop it

> **In short**
> - **The problem:** during a busy sale, more customers pay for a product than you have in stock. You then refund people, apologize, and lose the goodwill the sale was meant to win.
> - **What I do about it:** keep WooCommerce's built-in stock reservations working, make every other sales channel go through the same stock check, replace "set stock to N" syncs with changes by amount, and run a check that flags any product that went below zero.
> - **Who this is for:** WooCommerce store owners and agencies planning limited drops or flash sales, and engineers who write inventory syncs or custom checkouts.

The sale opens at 10:00. There are 200 units. By 10:04 the product shows "Out of stock", which looks like success. Then the order count comes in at 213. Thirteen customers have paid for something that doesn't exist, the warehouse is asking which orders to ship, and support is writing apology emails on launch day.

The first reaction is usually "WooCommerce can't handle concurrency." That is mostly wrong. Modern WooCommerce has a careful stock reservation step that uses database locks. Overselling almost always comes from something that goes around that step, or from a gap between when the reservation ends and when the stock actually goes down.

This article explains how WooCommerce protects stock, where those protections stop, and the guards I put in place before a store runs a sale it cares about.

## WooCommerce already locks stock at checkout, if you let it

Since WooCommerce 4.3, checkout goes through a helper class, `Automattic\WooCommerce\Checkout\Helpers\ReserveStock`. When an order is created at checkout, it writes a row per product into a dedicated table, `wc_reserved_stock`, with the order ID, the quantity and an expiry time.

The important part is how it writes that row. It is a single `INSERT ... SELECT` that only inserts if the product's stock, minus what other unexpired reservations already hold, covers the quantity being requested. The query uses `FOR UPDATE` and `LOCK IN SHARE MODE`, so two checkouts asking for the last unit at the same moment are put in order by MySQL itself. One gets the row. The other gets a "not enough stock" error and never reaches payment.

A few details matter for a sale:

- **How long the hold lasts.** For the classic checkout, the length comes from the **Hold stock (minutes)** setting under WooCommerce → Settings → Products → Inventory (option `woocommerce_hold_stock_minutes`, default 60). The block checkout reserves stock against its draft order for a much shorter window, around ten minutes, while the customer fills in the form.
- **What is skipped.** Products that don't manage stock, and products that allow backorders, are not reserved at all. That is correct behavior, but it surprises people.
- **A filter to change the hold per order.** Since WooCommerce 8.8, `woocommerce_order_hold_stock_minutes` lets you adjust the minutes per order. Returning `0` skips the reservation for that order.
- **It needs InnoDB.** Row locks are an InnoDB feature. On an old install where some tables are still MyISAM, the locking clauses do not protect you the same way. I check the engine of the WordPress tables before any sale. The [database checks before a big sale](/article/woocommerce-database-needs-attention-before-big-sale/) cover this and the rest of the database side.

So the checkout path is guarded. The question is what isn't.

## Most overselling comes from orders that never pass through the reservation

The failure I see most often is a store with several ways for orders to arrive, and only one of them is the WooCommerce checkout. Common examples:

- A **point-of-sale app** or in-store tablet that creates orders over the REST API.
- A **marketplace or social shop sync** that imports orders from elsewhere.
- A **custom or headless checkout** that builds orders with `wc_create_order()` and calls payment directly.
- **Phone orders** entered by staff in wp-admin.

Each of those creates a paid order and reduces stock, but none of them asked `ReserveStock` first. During a quiet week it doesn't matter, because there is plenty of stock. In the first five minutes of a sale, the POS takes three units the website had already reserved for customers who are entering their card details. Those customers then pay, their orders reduce stock, and stock goes negative.

The fix is a rule more than a line of code: **one place decides whether stock is available, and every channel asks it.** For a custom checkout, that means reserving through the same mechanism WooCommerce uses, or going through the Store API rather than around it. I wrote about extending the block checkout properly, instead of replacing it, in [WooCommerce Blocks checkout and Store API extensibility](/article/woocommerce-blocks-checkout-store-api-extensibility/). For external channels, it means their orders go through an endpoint that does a guarded claim, shown below, before an order is created.

## "Set stock to N" syncs undo other people's sales

The second common cause is an inventory sync from an ERP, warehouse system or spreadsheet that writes an absolute number: "this product now has 140."

WooCommerce's own stock decrease is safe in one important way. `wc_update_product_stock()` with `'decrease'` runs a relative update in SQL, along the lines of `SET meta_value = meta_value - 1`, so two decreases at the same moment both count. A `'set'` operation writes the number it was given, full stop.

Now picture the sync reading 150 from the warehouse at 10:00:00, while ten orders reduce stock to 140 at 10:00:02, and the sync writing 150 at 10:00:05. Those ten sales have been erased from the count. WooCommerce now offers ten units that are already sold.

My defaults for any sync that runs during trading hours:

1. **Send changes by amount, not totals.** "Received 50", "damaged 2". Let WooCommerce apply them with `'increase'` and `'decrease'`.
2. **If the other system can only send totals, pause it during the sale** and run it once afterward, when you can reconcile calmly.
3. **Never let two systems both own the number.** Decide which one is the source of truth for stock, and make the other one read only.

This is the same principle as in [idempotent WooCommerce payment webhooks](/article/idempotent-woocommerce-payment-webhooks/): when two systems describe the same thing, the design has to say which one wins and how repeats are handled.

## A reservation that expires before payment completes leaves a gap

The third cause is timing. A reservation lasts a fixed number of minutes. Stock is only reduced later, when the order reaches a paid status such as processing or on-hold.

Most payments finish well inside the hold. Some don't: offsite gateways that redirect to a bank page, 3-D Secure challenges the customer has to find their phone for, buy-now-pay-later approvals. If the customer takes longer than the hold, the reservation expires, their unit becomes available to the next person, and then both orders are paid.

Two things help:

- **Keep the hold long enough for your slowest common payment path,** not your fastest. For most stores the 60 minute default of the classic checkout is generous. If you shortened it to free up stock faster during a sale, check it against the gateways you actually use.
- **Adjust per order instead of globally** when one gateway is slow. On 8.8 or later:

```php
add_filter( 'woocommerce_order_hold_stock_minutes', function ( $minutes, $order ) {
    // Offsite and redirect-based gateways need more time than card fields.
    $slow_gateways = [ 'my_bank_redirect', 'my_bnpl' ];

    if ( in_array( $order->get_payment_method(), $slow_gateways, true ) ) {
        return max( (int) $minutes, 30 );
    }

    return $minutes;
}, 10, 2 );
```

The gateway IDs are placeholders for your own. The point is that hold length is a business decision per payment method, not a single number someone set once.

## Custom stock claims need a guard in the SQL, not in PHP

When I do write stock code outside the checkout, for example the endpoint a POS calls, the rule is that the "is there enough?" check and the decrease must be one database statement. The broken version reads the stock in PHP, compares it, and then writes. Two requests can both read "1", both pass the check, and both decrease.

The guarded version puts the condition in the `WHERE` clause and checks whether a row changed:

```php
function claim_stock( int $product_id, int $qty ): bool {
    global $wpdb;

    // _stock is stored as text, so cast it before comparing numbers.
    $updated = $wpdb->query( $wpdb->prepare(
        "UPDATE {$wpdb->postmeta}
            SET meta_value = meta_value - %d
          WHERE post_id = %d
            AND meta_key = '_stock'
            AND CAST(meta_value AS DECIMAL(20,6)) >= %d",
        $qty,
        $product_id,
        $qty
    ) );

    if ( 1 !== $updated ) {
        return false; // Not enough stock, or no stock row. Refuse the sale.
    }

    // WooCommerce's own stock update also clears caches and refreshes the
    // product lookup table. A custom claim has to do the same.
    wp_cache_delete( $product_id, 'post_meta' );
    wc_delete_product_transients( $product_id );

    return true;
}
```

Products live in posts and postmeta whether or not the store uses HPOS, because HPOS moves orders, not products, into their own tables. For variable products, claim against the ID that actually manages stock, which may be the parent; WooCommerce exposes it as `$product->get_stock_managed_by_id()`.

I keep code like this in one small, tested class. It is easy to get right once and easy to get wrong when it is copied into three plugins. My default, though, is to avoid custom stock SQL entirely and route channels through WooCommerce's own order and reservation flow. The guarded claim is for the cases where that isn't possible.

## Assume it will still happen once, and catch it in minutes

Even with all of this, a manual edit or an integration you didn't know about can push stock below zero. So I add a check that runs every few minutes during a sale and daily otherwise, and alerts someone when any managed product has negative stock:

```sql
SELECT product_id, sku, stock_quantity
  FROM wp_wc_product_meta_lookup
 WHERE stock_quantity < 0;
```

Adjust the table prefix to your install. A negative number is the earliest honest signal that the store sold something it didn't have. Catching it at 10:06 means a few customers get a quick, polite message and a choice. Catching it at the end of the week means a warehouse full of confused pick lists.

## Trade-offs: reservations protect stock, but they also hide it

Strict stock control has costs, and a store owner should choose them on purpose.

- **Held stock looks sold.** In a hot drop, many shoppers start checkout and leave. Their reservations make the product show "out of stock" while units are still unpaid. Longer holds mean fewer oversells but more "sold out, then back in stock" complaints. That is a real tension, not a bug.
- **Shortening holds to fix that reopens the payment gap.** Pick the length based on your slowest common payment method, and accept some held stock.
- **Very large drops need a queue, not just locks.** Locks make sure each unit is sold once. They don't make the site fast when thousands of people hit checkout in the same second. For that, a waiting room in front of the store does more than any stock code.
- **When not to bother.** Digital products, made-to-order goods and stores that intentionally take backorders don't need any of this. Neither does a store that never sells close to its last unit. Adding guarded SQL there is complexity without a payoff.
- **Some overselling is cheaper than prevention.** For a low-cost product with easy restocking, a store may prefer to accept the occasional oversell and handle it with a backorder email. That is a valid business choice, as long as it is a choice.

## What I check on a project like this

1. Stock management is on for the sale products, backorders are off unless intended, and the stock is managed at the right level (parent or variation).
2. Every order channel is listed (website, POS, marketplaces, phone orders, custom checkout), and each one reserves or claims stock through a single source of truth.
3. No inventory sync writes absolute stock totals during trading hours; changes are sent as amounts, or the sync is paused for the sale.
4. The hold length fits the slowest common payment method, with per-gateway adjustments where needed.
5. All WordPress tables use InnoDB, and the `wc_reserved_stock` table exists and clears expired rows.
6. Any custom stock code does the check and the decrease in one guarded SQL statement and is covered by a test with two concurrent requests.
7. A negative-stock alert runs every few minutes during the sale, with a named person and a prepared customer message.
8. For a large drop, a waiting room or queue is in place so checkout isn't the first thing to fall over.

WooCommerce is better at stock concurrency than its reputation suggests: the checkout reservation is a properly locked database operation, and the stock decrease is safe against simultaneous orders. Overselling during a sale almost always means some order, sync or slow payment found a path around those guards. The work before a sale is not rewriting WooCommerce's inventory; it is finding every path that skips the check, closing the ones you can, and catching the rest within minutes instead of days.
