# Domain Pricing

Display registration, renewal, and transfer prices for any TLD available in your WHMCS instance.

---

## Shortcode

### Single TLD

```
[whmcs tld="com" type="register" reg="1"]
```

### Multiple transaction types

```
[whmcs tld="com" show="register,renew" per="month"]
```

### All TLDs

Leave `tld` empty (or omit it) to render a full TLD comparison table fetched from your WHMCS all-domains feed:

```
[whmcs tld]
```

### Attributes

| Attribute | Required | Options | Default | Description |
|-----------|----------|---------|---------|-------------|
| `tld` | Yes* | e.g. `com` `se` `net` | — | Domain extension without the dot. Leave empty for all TLDs |
| `type` | No† | `register` `renew` `transfer` | `register` | Transaction type (single-type mode) |
| `show` | No† | `register` `renew` `transfer` | — | Comma-separated list for multi-type comparison table |
| `reg` | No | `1`–`10` | `1` | Registration period in years |
| `per` | No | `month` `week` `day` | — | Per-period breakdown. See [Per-Period Breakdown](Per-Period-Breakdown) |

*Not required when displaying all TLDs.  
†Use either `type` (single) or `show` (multi-column comparison), not both.

### Examples

Registration price for .se:
```
[whmcs tld="se" type="register" reg="1"]
```

Registration and renewal comparison for .com:
```
[whmcs tld="com" show="register,renew"]
```

All available TLDs:
```
[whmcs tld]
```

---

## Gutenberg Block

Add the **WHMCS Domain Price** block from the block inserter. Configure in the sidebar:

- **TLD** — domain extension, e.g. `com`
- **Transaction Type** — Register, Renew, or Transfer
- **Registration Period** — 1–10 years

---

## Elementor Widget

Find the **WHMCS Domain Price** widget under the **WHMCS Price** category. Controls: TLD, Registration Period, Transaction Type, and Display Style (Table, Badge, Inline).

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
