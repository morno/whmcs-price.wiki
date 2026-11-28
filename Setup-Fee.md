# Setup Fee

Display the one-time setup fee for a product separately from the recurring price.

---

## Overview

WHMCS stores setup fees per product and billing cycle. This plugin fetches the setup fee from `productpricing.php` and displays it as a separate column or field — it is **never shown automatically** alongside the price. You must explicitly request it.

The recurring price field is automatically stripped of any embedded fee suffix that WHMCS sometimes appends (e.g. `999 Kr + 100 Kr` becomes `999 Kr`).

---

## Shortcode

Add `setupfee` to the `show` parameter:

```
[whmcs pid="1" bc="1y" show="name,price,setupfee"]
```

---

## Gutenberg Block

In the **Display Columns** panel, tick **Setup Fee**.

---

## Elementor Widget

In the **Display Columns** control, select **Setup Fee**.

---

## Shortcode, block and widget give the same result

The setup fee looks and behaves the same in all three.

---

## Display behaviour

### Table and Grid
Setup fee appears as a dedicated **Setup Fee** column with a translatable header.

### Cards
The setup fee is shown with a **"Setup Fee:"** label above the description, regardless of the order columns were selected.

### Zero or unavailable fees
If a product has no setup fee configured in WHMCS, the field is left empty. No placeholder or zero value is shown.

---

## With the billing period switcher

WHMCS can have a different setup fee per billing cycle. With the [Billing Period Switcher](Billing-Period-Switcher) on, the setup fee changes along with the price when a visitor picks another cycle.

---

## Caching

The setup fee is fetched from `productpricing.php` and cached per product (and per currency). All billing cycles of the same product share one cached response. The cache follows the same expiry and clear rules as all other plugin caches — see [Caching](Caching).
