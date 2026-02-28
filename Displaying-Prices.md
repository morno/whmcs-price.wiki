# Displaying Prices

The plugin supports three ways to display prices. Use whichever fits your workflow.

---

## Gutenberg Blocks

Native WordPress block editor support. Find the blocks in the inserter by searching for **WHMCS**.

### WHMCS Product Price Block

Displays product pricing from WHMCS.

**Block settings (sidebar):**

| Setting | Description |
|---------|-------------|
| Product ID(s) | One or more WHMCS product IDs, comma-separated |
| Billing Cycle | Monthly, Quarterly, Semiannually, Annually, Biennially, Triennially |
| Display Columns | Name, Description, Price — select one or more |
| Display Style | Table, Cards, or Grid |

**Display styles:**

- **Table** — Classic row-based table, one product per row
- **Cards** — Modern card layout, suited for pricing sections
- **Grid** — Compact grid, good for side-by-side comparisons

### WHMCS Domain Price Block

Displays domain registration, renewal, or transfer pricing.

**Block settings (sidebar):**

| Setting | Description |
|---------|-------------|
| TLD | Domain extension, e.g. `com`, `se`, `net`. Leave empty to show all TLDs |
| Transaction Type | Register, Renew, or Transfer |
| Registration Period | 1–10 years |
| Show All Types | Toggle to display register, renew, and transfer prices together |
| Display Style | Table, Badge, or Inline |

**Display styles:**

- **Table** — All transaction types in a table row
- **Badge** — Compact badge with TLD and price, suited for landing pages
- **Inline** — Single line text format

---

## Elementor Widgets

Find the widgets under the **WHMCS Price** category in the Elementor widget panel.

### Product Price Widget

Same settings as the Gutenberg block, configured via Elementor's visual sidebar. Supports live preview in the editor with display styles: **Table**, **Cards**, and **Pricing Grid**.

### Domain Price Widget

Same settings as the Gutenberg block, configured via Elementor's visual sidebar. Supports live preview in the editor with display styles: **Table**, **Badge**, and **Inline**.

---

## Shortcodes

Shortcodes work in the classic editor, theme templates, and any page builder without native widgets.

### Product Pricing

```
[whmcs pid="1" show="name,description,price" bc="1y"]
```

| Attribute | Required | Options | Description |
|-----------|----------|---------|-------------|
| `pid` | Yes | Integer | Product ID from WHMCS. Comma-separate for multiple: `pid="1,2,3"` |
| `show` | No | `name`, `description`, `price` | What to display. Defaults to all three. |
| `bc` | Yes | `1m` `3m` `6m` `1y` `2y` `3y` | Billing cycle |

**Billing cycle reference:**

| Code | Cycle |
|------|-------|
| `1m` | Monthly |
| `3m` | Quarterly |
| `6m` | Semiannually |
| `1y` | Annually |
| `2y` | Biennially |
| `3y` | Triennially |

**In a theme file:**
```php
<?php echo do_shortcode('[whmcs pid="1" show="name,price" bc="1y"]'); ?>
```

### Domain Pricing

**Single TLD:**
```
[whmcs tld="com" type="register" reg="1y"]
```

**All TLDs:**
```
[whmcs tld]
```

| Attribute | Required | Options | Description |
|-----------|----------|---------|-------------|
| `tld` | No | String | Domain extension without dot, e.g. `com`, `se`. Omit for all TLDs. |
| `type` | No | `register` `renew` `transfer` | Transaction type. Defaults to `register`. |
| `reg` | No | `1y`–`10y` | Registration period. Defaults to `1y`. |
