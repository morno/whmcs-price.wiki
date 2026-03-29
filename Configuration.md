# Configuration

All plugin settings are found under **Settings > WHMCS Price Settings** in the WordPress admin. Settings are organised into four tabs: **Connection**, **Performance**, **Notifications**, and **Advanced**.

---

## Connection tab

### WHMCS URL

The base URL of your WHMCS installation.

**Rules:**
- Must use `https://` — HTTP URLs are blocked and will not be saved
- No trailing slash — use `https://billing.yourdomain.com` not `https://billing.yourdomain.com/`
- Cannot point to localhost, private IP ranges, or cloud metadata endpoints (SSRF protection)

**Example:**
```
https://billing.yourdomain.com
```

If your URL is rejected after saving, check that:
- It starts with `https://`
- It resolves to a publicly accessible server
- It is not an IP address in a private range (e.g. `192.168.x.x`, `10.x.x.x`)

---

### Bypass CDN Cache

When enabled, the plugin sends `Cache-Control: no-cache` and `Pragma: no-cache` headers with every request to your WHMCS server.

**Default:** Off

**When to enable:** Only if your WHMCS installation sits behind Cloudflare or another CDN/reverse proxy that is explicitly configured to cache PHP responses. This forces the CDN to fetch fresh data from your WHMCS origin server rather than serving a cached copy, ensuring price updates are visible immediately.

Most WHMCS installations do not need this — Cloudflare does not cache dynamic PHP responses by default.

---

## Performance tab

### Cache Duration

Controls how long prices are cached before the plugin fetches fresh data from WHMCS.

| Option | Value |
|--------|-------|
| 1 hour | 3600 seconds (default) |
| 2 hours | 7200 seconds |
| 3 hours | 10800 seconds |
| 6 hours | 21600 seconds |
| 12 hours | 43200 seconds |
| 24 hours | 86400 seconds |

Longer cache means fewer requests to WHMCS but slower price updates. For most setups, **1–6 hours** is a good balance.

See [Caching](Caching) for more details on how the cache works.

### Clear Cache

Click **Clear Cache** on the Performance tab to immediately flush all cached WHMCS data. The next page load will fetch fresh prices from WHMCS and rebuild the cache.

You can also clear the cache at any time from the **Clear WHMCS Cache** link in the WordPress Admin Bar (visible to admins only), or from the **WHMCS Price — Cache Status** widget on the WordPress admin dashboard.

---

## Notifications tab

### Outage Alerts

When enabled, the plugin sends an admin e-mail when your WHMCS instance becomes unreachable. A circuit-breaker ensures at most one notification is sent per outage window (6 hours). When WHMCS recovers, the circuit-breaker resets so a fresh alert is sent if it goes down again.

**Default:** On

### Alert Address

The e-mail address to notify. Defaults to the site admin address configured in **Settings → General**.

---

## Advanced tab

### Fallback Price

A static text string shown to visitors instead of the default "Pricing unavailable" message when WHMCS cannot be reached.

**Default:** Empty (shows the translated "Pricing unavailable" message)

**Maximum length:** 60 characters

**Example values:**
```
From 9.99 kr/mo
Contact us for pricing
See current prices →
```

Leave blank to show the default unavailable message. The fallback is shown inside a `<span class="whmcs-price-unavailable whmcs-price-fallback">` element so you can style it separately from the standard unavailable state.

> **Tip:** Use a short, reassuring string. Visitors who see this are experiencing a live outage — a helpful prompt is better than a technical error message.

---

### Custom User-Agent

By default, the plugin sends this User-Agent header with all requests to WHMCS:

```
WordPress (https://yoursite.com) whmcs-price/2.8.0
```

You can override this if your WHMCS server or firewall requires a specific string to allow requests through.

**Rules:**
- Printable ASCII characters only
- Maximum 255 characters
- Leave blank to use the default

**Example use case:** Your WHMCS host blocks unknown bots — set this to match a string already on their allowlist.
