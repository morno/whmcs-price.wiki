# Security

This page documents the security measures built into the plugin.

---

## HTTPS Requirement

The WHMCS URL must use HTTPS. HTTP URLs are rejected at two levels:

1. **On save** — the `sanitize()` method checks for `https://` and shows an admin notice if it is missing. The URL is not saved.
2. **On request** — `get_url()` validates the scheme before any HTTP request is made, as a second layer of protection.

This prevents credentials or pricing data from being transmitted over an unencrypted connection.

---

## SSRF Protection

Server-Side Request Forgery (SSRF) is an attack where a malicious actor tricks a server into making HTTP requests to internal infrastructure. The plugin defends against this in `get_url()`:

**Blocked hosts and ranges:**
- `localhost` and `localhost.localdomain`
- Private IPv4 ranges: `10.x.x.x`, `172.16.x.x–172.31.x.x`, `192.168.x.x`
- Reserved IPv4 ranges
- IPv6 loopback and private ranges
- Cloud metadata endpoints:
  - `169.254.169.254` (AWS, Azure, GCP instance metadata)
  - `100.100.100.200` (Alibaba Cloud metadata)
  - `metadata.google.internal`
  - `metadata.google`
  - `instance-data`

If the configured WHMCS URL resolves to any blocked host or pattern, the request is silently blocked and `NA` is returned.

---

## Input Validation & Allowlists

All parameters passed to the WHMCS feed URLs are validated against strict allowlists. Invalid values are rejected before any API call is made.

| Parameter | Allowlist |
|-----------|-----------|
| `attribute` | `name`, `description`, `price` |
| `billing_cycle` | `monthly`, `quarterly`, `semiannually`, `annually`, `biennially`, `triennially` |
| `type` (domain) | `register`, `renew`, `transfer` |
| `reg_period` | Integer between `1` and `10` |
| `tld` | Alphanumeric and hyphens only, max 24 characters |
| `pid` | Positive integers only (`intval()` + `array_filter()`) |

---

## URL Construction

All WHMCS API URLs are built using WordPress's `add_query_arg()` function, which URL-encodes all parameters automatically. This prevents query string injection attacks.

---

## Output Escaping

All data returned from WHMCS is escaped before being output to the browser:

- Product and domain prices: `esc_html()`
- Table IDs and class names: `esc_attr()`
- Full TLD list (HTML from WHMCS): `wp_kses_post()` — allows safe table markup while stripping scripts and unsafe attributes

---

## Nonces

All cache-clearing actions are protected by WordPress nonces:

- Settings page clear cache button: `whmcs_clear_cache_action`
- Admin bar clear cache link: `whmcs_clear_cache_admin_bar`

Additionally, the admin bar action validates `current_user_can('manage_options')` before executing. Unauthorized requests are rejected with `wp_die()`.

---

## Data Cleanup on Uninstall

When the plugin is deleted via the WordPress admin, all plugin data is removed from the database:

- `whmcs_price_option` — plugin settings
- All `whmcs_*` transients — cached prices
- All `lock_whmcs_*` transients — stampede protection locks

On Multisite installations, data is cleaned from every sub-site individually.
