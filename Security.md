# Security

This page documents the security model and hardening measures in Mornolink for WHMCS.

---

## Overview

The plugin fetches pricing data from an external WHMCS instance configured by a site administrator. The main attack surfaces are:

- The configured WHMCS URL (SSRF vector)
- The data returned by WHMCS (XSS vector)
- Admin actions such as cache clearing (CSRF vector)
- Shortcode and block attributes supplied by editors (input injection)
- REST API endpoints (public, unauthenticated access)

All five areas are addressed by controls described below.

---

## SSRF Protection

`get_url()` in `class-whmcs-api.php` validates the configured WHMCS URL before every outbound request:

| Check | Detail |
|-------|--------|
| HTTPS required | HTTP URLs are rejected at both save time and runtime |
| No embedded credentials | `https://user:pass@host` is blocked |
| Port 443 only | Non-standard ports are blocked |
| No localhost | `127.0.0.1`, `::1`, and `localhost` variants are blocked |
| No private/reserved IPs | RFC 1918, link-local, and reserved ranges are blocked via `FILTER_FLAG_NO_PRIV_RANGE` |
| No metadata endpoints | Cloud metadata endpoints (e.g. `169.254.169.254`) are blocked |
| DNS resolution check | The hostname is resolved via `dns_get_record()` and all A/AAAA records are checked against private/reserved ranges — prevents DNS rebinding and CNAME chain attacks |

Additionally, `wp_remote_get()` is called with:

| Argument | Value | Purpose |
|----------|-------|---------|
| `reject_unsafe_urls` | `true` | WordPress built-in SSRF filter as an additional layer |
| `sslverify` | `true` | Enforces valid TLS certificate verification |
| `redirection` | `0` | Redirects are never followed |
| `limit_response_size` | `1048576` | Caps response at 1 MB to prevent memory exhaustion |

---

## Output Escaping

All data returned by WHMCS is treated as untrusted and escaped before rendering:

| Field | Escaping method |
|-------|----------------|
| `name` | `esc_html( wp_strip_all_tags() )` |
| `description` | `esc_html( wp_strip_all_tags() )` |
| `price` | `wp_kses()` with a `<span class="">` allowlist only |
| `setupfee` | `esc_html()` |
| `fallback_price` | `esc_html()` |
| HTML attributes | `esc_attr()` |
| URLs | `esc_url()` |

This model is applied consistently across all rendering paths — shortcode, Gutenberg block, and Elementor widget — in all display styles (Table, Cards, Grid).

The all-domains feed HTML is passed through a strict `wp_kses()` allowlist limited to table and list elements (`table`, `thead`, `tbody`, `tfoot`, `tr`, `th`, `td`, `ul`, `li`, `p`, `strong`, `small`, `span`). Previously `wp_kses_post()` was used which permits `<a>`, `<img>`, and `<iframe>`.

---

## Response Parsing

`unwrap_response_body()` unwraps the WHMCS JS feed wrapper using a single anchored regex that only matches when the wrapper spans the entire response. Malformed or unexpected payloads are rejected rather than passed through. `wp_kses_no_null()` is applied to strip null bytes.

The function performs response normalisation, not sanitisation — output escaping carries the XSS responsibility.

---

## Input Validation

| Input | Validation |
|-------|-----------|
| `pid` | `intval()` — non-positive values discarded |
| `bc` (billing cycle) | Allowlist: `monthly`, `quarterly`, `semiannually`, `annually`, `biennially`, `triennially` |
| `tld` | `sanitize_text_field()` + `strtolower()` |
| `reg` (registration period) | `absint()` + range check 1–10 |
| `type` / `show` (domain) | Allowlist: `register`, `renew`, `transfer` |
| `show` (product columns) | Allowlist: `name`, `description`, `price`, `setupfee` |
| `per` (period breakdown) | Allowlist: `month`, `week`, `day` |
| `displayStyle` | Allowlist: `table`, `cards`, `grid` — falls back to `table` |
| `fallback_price` | `sanitize_text_field()` + `substr( $v, 0, 60 )` — max 60 chars |
| WHMCS URL | HTTPS required, no credentials, no non-443 ports, no private IPs, DNS check |

---

## Admin Actions

| Action | Protection |
|--------|-----------|
| Settings save | WordPress Settings API with `manage_options` capability check |
| Cache clear (Admin Bar) | Nonce via `wp_nonce_url()` + `check_admin_referer()` + `manage_options` check |
| Cache clear (Settings page) | Same nonce + capability flow |
| Cache clear (Dashboard Widget) | Redirects to Settings page clear flow — same nonce + capability |
| Admin query flags | `wp_unslash()` + `absint()` sanitization |
| Dashboard Widget visibility | `current_user_can( 'manage_options' )` check at registration |

---

## REST API

The REST API endpoints (`/wp-json/whmcs-price/v1/product/{pid}` and `/domain/{tld}`) are intentionally public with `permission_callback => '__return_true'`. This is by design — the endpoints return only cached price data that is already visible to all visitors on the front end.

Security controls on the REST endpoints:

| Control | Detail |
|---------|--------|
| Read-only | `GET` only via `WP_REST_Server::READABLE` — no write operations |
| Input validation | All parameters validated and sanitised via `args` schema before the callback runs |
| `pid` | Must be a positive integer |
| `billing_cycle` | Allowlist enforced by `validate_callback` |
| `attribute` | Allowlist: `name`, `description`, `price` |
| `tld` | Stripped to `[a-zA-Z0-9-]` only |
| `type` | Allowlist: `register`, `renew`, `transfer` |
| `reg_period` | Integer 1–10 |
| Same cache | Responses served from the same transient cache — no extra WHMCS requests |
| 503 on unavailable | Returns a `WP_Error` with HTTP 503 when WHMCS returns `'NA'` — no raw error details exposed |

See [REST API](REST-API) for endpoint documentation.

---

## SQL

All direct database queries use `$wpdb->prepare()`. This applies to transient cleanup in `settings.php`, `uninstall.php`, and the dashboard widget.

---

## Debug Logging

When debug mode is enabled, log entries record only the **length** of fetched responses (`'length' => strlen($data)`). Raw response content is never written to logs, preventing WHMCS data from leaking into debug output on shared or multi-tenant environments.

---

## Known Design Choices

These are intentional decisions documented for transparency:

- **Cache clear uses GET** — protected by nonce and capability check. POST would be stricter but the current implementation has no exploitable weakness.
- **URL validation at save is simpler than at runtime** — the settings page checks for HTTPS only; the full SSRF policy is enforced at runtime in `get_url()`. Runtime is the authoritative enforcement layer.
- **REST API is public** — price data is already public on the front end. Requiring authentication would break headless and JavaScript use cases without any meaningful security benefit.
