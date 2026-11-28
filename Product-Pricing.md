# Product Pricing

Display the name, description, price and setup fee of one or more WHMCS products. The block, the Elementor widget and the shortcode have the same options and produce the same HTML.

---

## Shortcode

```
[whmcs pid="1,2,3" bc="1y" show="name,description,price,setupfee" style="cards" per="month"]
```

### Attributes

| Attribute | Required | Options | Default | Description |
|-----------|----------|---------|---------|-------------|
| `pid` | Yes | Integer(s) | — | WHMCS product ID. Comma-separate several: `pid="1,2,3"` |
| `bc` | No | `1m` `3m` `6m` `1y` `2y` `3y` | `1y` | Billing cycle |
| `show` | No | `name` `description` `price` `setupfee` | `name,price` | Fields to display, comma-separated |
| `style` | No | `table` `cards` `grid` | `table` | Display style (since 2.9.0) |
| `per` | No | `month` `week` `day` | — | Per-period breakdown. See [Per-Period Breakdown](Per-Period-Breakdown) |
| `currency` | No | WHMCS currency ID | automatic | Show the price in this WHMCS currency (since 2.10.0). See [Multilingual](Multilingual) |
| `toggle` | No | Cycles, e.g. `1m,1y` | — | Let visitors switch billing cycle, cards and grid only (since 2.10.1). See [Billing Period Switcher](Billing-Period-Switcher) |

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

Name and annual price in a table:
```
[whmcs pid="1" bc="1y" show="name,price"]
```

Three plans as cards with setup fee:
```
[whmcs pid="1,2,3" bc="1y" show="name,price,setupfee" style="cards"]
```

Annual price with monthly breakdown:
```
[whmcs pid="1" bc="1y" show="name,price" per="month"]
```

Cards with a monthly / annual switcher:
```
[whmcs pid="1,2,3" bc="1y" show="name,price" style="cards" toggle="1m,1y"]
```

Price in EUR (WHMCS currency 2):
```
[whmcs pid="1" bc="1y" currency="2"]
```

### All billing cycles of one product

`[whmcs_cycles]` lists every billing cycle a product is offered in, with its price, in one table (since 2.9.0):

```
[whmcs_cycles pid="1"]
[whmcs_cycles pid="1" style="cards"]   (also "grid"; default "table")
[whmcs_cycles pid="1" currency="2"]
```

---

## Gutenberg block

Add the **WHMCS Product Price** block from the inserter (or one of its presets, see [Block Patterns](Block-Patterns)). The sidebar has:

| Panel | Settings |
|---|---|
| **Product Settings** | Product ID(s), Billing Cycle, Display Columns (Name, Description, Price, Setup Fee) |
| **Display Style** | Table (Classic), Cards or Pricing Grid; Per-Period Breakdown; Billing period switcher and the cycles to offer (cards and grid) |
| **Currency** | WHMCS currency ID (optional) |
| **Styles** | Text and background colour, margin, padding |
| **Advanced** | Additional CSS class(es) |

The editor shows a live preview of the real prices.

---

## Elementor widget

Find **WHMCS Product Price** under the **WHMCS Price** category. It has the same settings as the block, with the same labels and defaults: Product Settings, Display Style (including Per-Period Breakdown and the Billing period switcher) and Currency.

Since 2.10.1 the widget renders through the block, so its output is identical to the block's.

---

## Display styles

### Table (Classic)
A table with a header row and one row per product. The product name is the row header.

### Cards
One card per product. The setup fee (if shown) always comes before the description, whatever order the columns were chosen in.

### Pricing Grid
A compact grid of products, each with labelled fields. Good for side-by-side comparisons.

To change the look, see [Styling](Styling).
