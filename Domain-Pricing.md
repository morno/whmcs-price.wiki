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

> The block currently supports one transaction type at a time. For a multi-type comparison table (Register + Renew side by side), use the shortcode with `show="register,renew"`.

---

## Elementor Widget

Find the **WHMCS Domain Price** widget under the **WHMCS Price** category. Controls: TLD, Registration Period, Transaction Type, and Display Style.

**Display styles:** Table, Badge, Inline.