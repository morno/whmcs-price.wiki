# Caching

The plugin uses the WordPress Transients API to cache all data fetched from WHMCS. No outbound request is made on page load if a valid cached value exists.

---

## Cache keys

| Data | Cache key pattern |
|------|-------------------|
| Product attribute (name, price, etc.) | `whmcs_product_{md5}` |
| Product pricing feed (setup fee) | `whmcs_pricefeed_{md5(pid)}` |
| Single domain price | `whmcs_domain_{md5}` |
| All-domains feed | `whmcs_domain_all` |

All keys are stored as WordPress transients in `wp_options`.

---

## Clearing the cache

**Admin Bar:** Click **Clear WHMCS Cache** in the WordPress top bar (visible to admins).

**Settings page:** Go to **Settings → WHMCS Price Settings → Performance** and click **Clear Cache**.

After clearing, the next page load will fetch fresh data from WHMCS and re-populate the cache.

> **Note:** If you use a page cache plugin (WP Rocket, W3 Total Cache, etc.) or a CDN, clear those caches too after clearing the WHMCS cache — otherwise visitors may still see stale prices from the page cache layer.

---

## Stampede protection

The plugin uses lock transients (`_transient_lock_whmcs_*`) to prevent cache stampedes — situations where many simultaneous requests all try to fetch from WHMCS at once after the cache expires. Only one request fetches fresh data; others receive the previous cached value until it is ready.

---

## Diagnostics

The **Operational Status** box on the settings page sidebar shows:

- Number of active cached entries
- Number of active lock transients
- Nearest and farthest cache expiry times

This is read-only and does not trigger any outbound WHMCS request.