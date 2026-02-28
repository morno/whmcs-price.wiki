# Caching

The plugin uses the WordPress Transients API to cache all prices fetched from WHMCS.

---

## How Caching Works

Every time a price is requested, the plugin checks for a cached value first. If one exists and has not expired, it is returned immediately — no request is made to WHMCS.

If no cached value exists, the plugin fetches the data from WHMCS, stores the result in a transient, and returns it.

**Cache keys follow this pattern:**

| Data type | Cache key format |
|-----------|-----------------|
| Product data | `whmcs_product_{md5(pid_cycle_attribute)}` |
| Single domain price | `whmcs_domain_{md5(tld_type_period)}` |
| All domain prices | `whmcs_domain_all` |
| Stampede lock | `lock_whmcs_product_*` / `lock_whmcs_domain_*` |

Cache duration is configurable in the plugin settings (1–24 hours, default 1 hour).

---

## Cache Stampede Protection

When the cache is cold or has just been cleared, multiple simultaneous page requests could all try to fetch from WHMCS at the same time — hammering your billing server.

The plugin prevents this using a short-lived transient lock (10 seconds). Only the first request acquires the lock and fetches from WHMCS. Subsequent requests that arrive while the lock is held return `NA` instead of making a duplicate API call. Once the cache is populated the lock is released and all requests are served from cache normally.

---

## Clearing Cache

**From the settings page:**
1. Go to **Settings > WHMCS Price Settings**
2. Scroll to the **Maintenance** section
3. Click **Clear Cache**

**From the Admin Bar:**
Click **Clear WHMCS Cache** in the top bar (visible to users with `manage_options` capability).

Both methods remove all `whmcs_*` and `lock_whmcs_*` transients from the database.

---

## Page Cache Compatibility

If you use a page cache plugin (WP Rocket, Autoptimize, W3 Total Cache, etc.), you may need to clear the page cache separately after clearing the WHMCS price cache. The plugin cache controls how often it fetches from WHMCS — the page cache controls how often WordPress serves a fresh page to visitors.

**Recommended workflow after a price change in WHMCS:**
1. Clear WHMCS Price cache (Admin Bar or settings page)
2. Clear your page cache plugin
3. Verify the new price appears on the frontend
