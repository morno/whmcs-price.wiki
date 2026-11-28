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

All areas are addressed by controls described below.

---

## Cache purge token

The **Cache Purge Token** protects `POST /wp-json/whmcs-price/v1/purge-cache` and `POST /wp-json/whmcs-price/v1/webhook/invalidate` (since 2.10.0). It is stored in WordPress options and compared with `hash_equals()` (timing-safe).

| Topic | Detail |
|-------|--------|
| Minimum length | 16 characters (letters, digits, hyphen, underscore) |
| Generation | **Generate** button uses `crypto.getRandomValues()` (192-bit entropy) |
| Disabled when empty | Endpoint returns HTTP 403 |
| Failed attempts | Rate-limited per IP (default 10 per 60 seconds) |
| Successful purges | Cooldown between full purges (default 5 seconds) |
| Targeted webhook invalidations | Separate limit, 120 per minute (filter `whmcs_price_webhook_rate_limit`), at most 50 targets per request |

### Revoking a compromised token

See **[REST API → Revoking the cache purge token](REST-API#revoking-the-cache-purge-token)** or **[FAQ](FAQ)**:

1. **Rotate** — generate a new token and save; update all integrations
2. **Disable** — clear the token field and save

There is no separate revoke endpoint; invalidating the stored secret is the revocation mechanism.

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
| DNS fail-closed | Hostnames must resolve; empty or failed DNS → URL rejected |
| DNS resolution check | All A/AAAA records checked against private/reserved ranges — mitigates DNS rebinding and CNAME chains |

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

### GET (product / domain) and Abilities

Public by design — cached price data is already visible on the front end. Optional per-IP rate limiting in **Settings → Advanced → Rate limiting**, which also covers the two read-only [abilities](Abilities-API) when they are called over REST.

| Control | Detail |
|---------|--------|
| Read-only | `GET` only |
| Input validation | Allowlists on all parameters via REST `args` schema |
| Same cache | No extra WHMCS request when data is cached |
| 503 on unavailable | No raw error details exposed |

### POST (purge-cache, webhook/invalidate)

| Control | Detail |
|---------|--------|
| Secret token | Required in `X-WHMCS-Price-Token` header, compared with `hash_equals()` |
| Scope validation | `webhook/invalidate` accepts only `product:<id>`, `domain:<tld>` and `all`, at most 50 targets |
| Brute-force limit | Configurable failed-auth limit per IP |
| Purge cooldown | Configurable minimum interval between successful purges |

See [REST API](REST-API) and [FAQ](FAQ) for endpoint documentation and token revocation.

---

## SQL

All direct database queries use `$wpdb->prepare()`. This applies to transient cleanup in `settings.php`, `uninstall.php`, and the dashboard widget.

---

## Front end

| Control | Detail |
|---------|--------|
| Billing period switcher | No requests when switching: all cycles are rendered on the server and the script only changes which one is shown. The script module loads only on pages that use the switcher. |
| WHMCS webhook file | The hook file for WHMCS exits on direct web access and does nothing when loaded outside WHMCS. Failures are logged to the WHMCS Activity Log without the token. |

---

## Debug Logging

When debug mode is enabled, log entries record only the **length** of fetched responses (`'length' => strlen($data)`). Raw response content is never written to logs, preventing WHMCS data from leaking into debug output on shared or multi-tenant environments.

---

## Known Design Choices

These are intentional decisions documented for transparency:

- **Cache clear uses GET** — protected by nonce and capability check. POST would be stricter but the current implementation has no exploitable weakness.
- **URL validation at save is simpler than at runtime** — the settings page checks for HTTPS only; the full SSRF policy is enforced at runtime in `get_url()`. Runtime is the authoritative enforcement layer.
- **REST API is public** — price data is already public on the front end. Requiring authentication would break headless and JavaScript use cases without any meaningful security benefit.
