# Product Pricing

Display name, description, price, and setup fee for one or more WHMCS products.

---

## Shortcode

```
[whmcs pid="1" bc="1y" show="name,description,price,setupfee" per="month"]
```

### Attributes

| Attribute | Required | Options | Default | Description |
|-----------|----------|---------|---------|-------------|
| `pid` | Yes | Integer(s) | — | WHMCS Product ID. Comma-separated for multiple products, e.g. `pid="1,2,3"` |
| `bc` | No | `1m` `3m` `6m` `1y` `2y` `3y` | `1y` | Billing cycle |
| `show` | No | `name` `description` `price` `setupfee` | `name,price` | Columns to display, comma-separated |
| `per` | No | `month` `week` `day` | — | Show per-period breakdown alongside price. See [Per-Period Breakdown](Per-Period-Breakdown) |

### Billing cycle codes

| Code | Cycle |
|------|-------|
| `1m` | Monthly |
| `3m` | Quarterly |
| `6m` | Semi-annually |
| `1y` | Annually |
| `2y` | Biennially |
| `3y` | Triennially |

### Examples

Basic — name and annual price:
```
[whmcs pid="1" bc="1y" show="name,price"]
```

Multiple products with setup fee:
```
[whmcs pid="1,2,3" bc="1y" show="name,price,setupfee"]
```

With per-month breakdown:
```
[whmcs pid="1" bc="1y" show="name,price" per="month"]
```

---

## Gutenberg Block

Add the **WHMCS Product Price** block from the block inserter. Configure in the sidebar:

- **Product ID(s)** — comma-separated WHMCS product IDs
- **Billing Cycle** — dropdown
- **Display Columns** — checkboxes: Name, Description, Price, Setup Fee
- **Display Style** — Table (Classic), Cards, or Pricing Grid. Also contains the **Per-Period Breakdown** dropdown (month/week/day)

---

## Elementor Widget

Find the **WHMCS Product Price** widget under the **WHMCS Price** category in the Elementor widget panel.

Controls mirror the block settings: Product IDs, Billing Cycle, Display Columns (including Setup Fee), Display Style, and Per-Period Breakdown.

---

## Display Styles

### Table
Classic HTML table with a header row and one row per product. Shown as **Table (Classic)** in the block and Elementor editors.

### Cards
Modern card layout. Setup fee (if selected) is always shown above the description regardless of column order.

### Pricing Grid
Compact grid, suitable for side-by-side plan comparisons.