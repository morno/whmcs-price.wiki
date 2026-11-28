# Per-Period Breakdown

Show the full billing cycle price alongside a per-period equivalent — e.g. `999 Kr/yr (83 Kr/mo)`.

---

## Overview

When `per` is set, the plugin divides the full price by the appropriate number of periods and displays both values together. This works for all billing cycles and multi-year domain registration periods.

---

## Shortcode

```
[whmcs pid="1" bc="1y" show="name,price" per="month"]
```

```
[whmcs tld="se" show="register,renew" per="month"]
```

### `per` values

| Value | Output example |
|-------|---------------|
| `month` | `999 Kr/yr (83 Kr/mo)` |
| `week` | `999 Kr/yr (19 Kr/wk)` |
| `day` | `999 Kr/yr (2.74 Kr/day)` |

---

## Gutenberg blocks

In both the Product Price and the Domain Price block, open the **Display Style** panel and choose **Per-Period Breakdown**: Disabled, Per month, Per week or Per day. (The Domain Price block has the setting in its sidebar since 2.10.1.)

---

## Elementor widgets

Both widgets have the same **Per-Period Breakdown** setting under **Display Style**.

---

## Notes

- The full price and the per-period amount are in `<span class="whmcs-price-full">` and `<span class="whmcs-price-per">`. See [Styling](Styling#price-with-per-period-breakdown).
- Screen readers hear "990 kr per year, equivalent to 82.50 kr per month" instead of "/yr" and "/mo".
- With the [Billing Period Switcher](Billing-Period-Switcher) the breakdown is calculated for each cycle.
- Currency symbol position (prefix or suffix) is preserved from the original WHMCS price string.
- For domain pricing, multi-year registration periods (e.g. `reg="2"`) are divided correctly.
