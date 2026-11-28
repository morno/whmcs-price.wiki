# Domain Pricing

Display registration, renewal and transfer prices for any TLD in your WHMCS. The block, the Elementor widget and the shortcode produce the same HTML.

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
| `currency` | No | WHMCS currency ID | automatic | Show the price in this WHMCS currency (since 2.10.0). See [Multilingual](Multilingual) |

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

Price in EUR (WHMCS currency 2):
```
[whmcs tld="com" type="register" currency="2"]
```

The shortcode shows a single type as a highlighted price and several types as a table. For the badge and inline styles, use the block or the Elementor widget.

---

## Gutenberg block

Add the **WHMCS Domain Price** block from the inserter (or the Domain Badge or Domain Comparison preset, see [Block Patterns](Block-Patterns)). The sidebar has:

| Panel | Settings |
|---|---|
| **Domain Settings** | TLD (empty for all TLDs), Registration Period (1–10 years), Show all transaction types, Transaction Type |
| **Display Style** | Table (Classic), Badge or Inline; Per-Period Breakdown (in the block since 2.10.1) |
| **Currency** | WHMCS currency ID (optional) |
| **Styles** | Text and background colour, margin, padding |
| **Advanced** | Additional CSS class(es) |

---

## Elementor widget

Find **WHMCS Domain Price** under the **WHMCS Price** category. It has the same settings as the block: Domain Settings, Display Style with Per-Period Breakdown, and Currency. Since 2.10.1 it renders through the block, so the output is identical.

---

## Display styles

| Style | One transaction type | All transaction types |
|---|---|---|
| **Table (Classic)** | A highlighted price | A table with Register, Renew and Transfer columns |
| **Badge** | One badge with TLD, type and price | A row of badges, one per type |
| **Inline** | `.se — 129 kr` in running text | `.se Register: 129 kr Renew: 149 kr …` |

An empty TLD always shows the table of all TLDs. To change the look, see [Styling](Styling).
