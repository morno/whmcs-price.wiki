# Configuration

All plugin settings are found under **Settings > WHMCS Price Settings** in the WordPress admin.

---

## WHMCS URL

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

## Cache Duration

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

---

## Custom User-Agent

By default, the plugin sends this User-Agent header with all requests to WHMCS:

```
WordPress (https://yoursite.com) whmcs-price/2.5.2
```

You can override this if your WHMCS server or firewall requires a specific string to allow requests through.

**Rules:**
- Printable ASCII characters only
- Maximum 255 characters
- Leave blank to use the default

**Example use case:** Your WHMCS host blocks unknown bots — set this to match a string already on their allowlist.

---

## Clearing Cache

You can clear the plugin cache in two ways:

- **Settings page:** Scroll down to the Maintenance section and click **Clear Cache**
- **Admin Bar:** Click **Clear WHMCS Cache** in the top WordPress admin bar (visible to admins only)

After clearing, the next page load will fetch fresh prices from WHMCS and rebuild the cache.
