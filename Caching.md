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

There are three ways to clear the WHMCS price cache:

**Admin Bar:** Click **Clear WHMCS Cache** in the WordPress top bar (visible to admins). Fastest option — available on any page in the admin.

**Dashboard Widget:** The **WHMCS Price — Cache Status** widget on the WordPress admin dashboard shows current cache stats and includes a **Clear Cache** button. See [Dashboard Widget](#dashboard-widget) below.

**Settings page:** Go to **Settings → WHMCS Price Settings → Performance** and click **Clear Cache**.

After clearing, the next page load will fetch fresh data from WHMCS and re-populate the cache.

### Automatic page cache flushing

When the WHMCS cache is cleared (by any method), the plugin automatically flushes supported page cache plugins in the same operation. This means visitors see updated prices immediately without waiting for the page cache to expire separately.

Supported integrations:

**Action-hook based:**
LiteSpeed Cache, Hummingbird, Breeze (Cloudways), NitroPack, Swift Performance, Cache Enabler (KeyCDN), Cachify, Pantheon, FlyingPress

**Function/class based:**
WP Rocket, WP Fastest Cache, W3 Total Cache, WP Super Cache, SG Optimizer (SiteGround), Autoptimize, Comet Cache, WP Engine, Kinsta

If you use a cache plugin not on this list, the `whmcs_price_after_flush_page_cache` action fires at the end of every cache clear — hook into it to add your own integration.

> **Note:** Cloudflare is not included as their WordPress plugin exposes no stable PHP API for cache purging.

---

## Stampede protection

The plugin uses lock transients (`_transient_lock_whmcs_*`) to prevent cache stampedes — situations where many simultaneous requests all try to fetch from WHMCS at once after the cache expires. Only one request fetches fresh data; others wait briefly and then read the freshly cached value.

---

## Dashboard Widget

The **WHMCS Price — Cache Status** widget appears on the WordPress admin dashboard (visible to `manage_options` users only). It shows:

| Field | Description |
|-------|-------------|
| **Cached entries** | Number of active price transients in the database |
| **Active locks** | Number of stampede-lock transients currently set |
| **Earliest expiry** | Time remaining until the first cache entry expires |
| **WHMCS URL** | The configured WHMCS base URL |
| **Active outage** | A warning banner if WHMCS is currently unreachable |

The widget also contains a **Clear Cache** button and a link to the full settings page.

---

## REST API cache

Requests to the [REST API endpoints](REST-API) (`/wp-json/whmcs-price/v1/product/{pid}` and `/domain/{tld}`) are served from the same transient cache as shortcodes and blocks. Clearing the WHMCS cache also invalidates REST API responses — no separate cache management is needed.
