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

## Gutenberg Block

In the **Display Style** panel in the block sidebar, choose a value from the **Per-Period Breakdown** dropdown (Disabled, Per month, Per week, Per day).

---

## Elementor Widget

In the **Per-Period Breakdown** control, select **Per month**, **Per week**, or **Per day**.

---

## Notes

- The per-period amount is wrapped in a `<span>` element for styling purposes.
- Currency symbol position (prefix or suffix) is preserved from the original WHMCS price string.
- For domain pricing, multi-year registration periods (e.g. `reg="2"`) are divided correctly.
