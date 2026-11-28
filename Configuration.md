# Configuration

All settings are under **Settings → WHMCS Price Settings** in the WordPress admin, in five tabs: **Connection**, **Performance**, **Notifications**, **Advanced** and **Shortcode Generator**. A sidebar shows the **Operational Status** (cache and outage state) and a quick shortcode reference.

On a Multisite network every site has its own settings. Network admins get an overview of all sites under **Network Admin → WHMCS Price**.

---

## Connection

### WHMCS URL

The base URL of your WHMCS installation, for example `https://billing.yourdomain.com`.

- Must use `https://`. HTTP URLs are rejected.
- No trailing slash.
- Cannot point to localhost, private IP ranges or cloud metadata endpoints, and the hostname must resolve (see [Security](Security#ssrf-protection)).

If the URL is rejected, the notice after saving says why.

### Bypass CDN Cache

Sends `Cache-Control: no-cache` and `Pragma: no-cache` with every request to WHMCS. **Default:** off.

Enable it only if WHMCS sits behind Cloudflare or another CDN/reverse proxy that is configured to cache PHP responses. Most installations don't need it.

### Currency per Language

Shown only when WPML or Polylang is active. Enter a WHMCS currency ID per language to show prices in that currency. Leave a language empty for the WHMCS default currency. See [Multilingual](Multilingual).

---

## Performance

### Cache Duration

How long prices are cached before fresh data is fetched from WHMCS: 1, 2, 3, 6, 12 or 24 hours. **Default:** 1 hour.

After this time a price can still be served for a while (by default one more cache duration) while it is refreshed in the background. See [Caching → Stale-while-revalidate](Caching#stale-while-revalidate).

### Cache Warming

**Refresh cached prices in the background before they expire.** **Default:** off.

When on, a WP-Cron job refreshes the prices visitors have viewed before they expire, so visitors always get a fresh cached price. **Warming Interval** sets how often it runs: every 5 minutes, every 15 minutes or hourly. The next run is shown below the setting. See [Caching → Cache warming](Caching#cache-warming).

### Clear Cache

**Clear Cache Now** deletes all cached prices so the next page load fetches fresh ones. Also available from the admin bar, the dashboard widget, [WP-CLI](WP-CLI) and the [REST API](REST-API#purge-cache).

---

## Notifications

### Outage Alerts

Sends an e-mail when WHMCS becomes unreachable, at most once per outage (6-hour window). **Default:** on. See [Notifications](Notifications).

### Alert Address

Where outage e-mails go. Defaults to the site admin address under **Settings → General**.

### Promo Code

Shows a campaign notice below the price displays.

| Field | Description |
|---|---|
| **Promo Code** | The code, e.g. `SAVE10`. Leave blank to turn the notice off. |
| **Promo Text** | The text. `{code}` is replaced by the code, e.g. `Use {code} for 10% off your first year`. A preview is shown below the field. |
| **Show for** | Products and Domains, Products only, or Domains only. |

The notice is a `<p class="whmcs-price-promo">` below each display, so you can style it (see [Styling](Styling)). With WPML or Polylang the text can be translated (see [Multilingual](Multilingual)). Developers can change the HTML with the `whmcs_price_promo_notice` filter.

---

## Advanced

### Fallback Price

Text shown instead of "Pricing unavailable" when WHMCS can't be reached, for example `From 9.99 kr/mo` or `Contact us for pricing`. Maximum 60 characters. **Default:** empty (shows "Pricing unavailable").

It is shown in `<span class="whmcs-price-unavailable whmcs-price-fallback">`. With WPML or Polylang it can be translated per language.

Since 2.10.0 visitors rarely see it: an expired price keeps being shown while WHMCS is down, until the stale window ends.

### Cache Purge Token

Secret that protects `POST /wp-json/whmcs-price/v1/purge-cache` and the [WHMCS webhook](WHMCS-Webhook). At least 16 characters. **Generate** creates a secure random token, **Show** reveals it and **Clear** removes it. Leave it empty to keep both endpoints disabled.

To revoke a leaked token, generate a new one and save; the old one stops working immediately. See [FAQ](FAQ).

### Rate limiting

Limits per visitor IP address. Set a limit to 0 to turn that rule off.

| Setting | Default | What it does |
|---|---|---|
| **Purge success cooldown** | 5 seconds | Minimum time between successful full purges. Prevents purge loops from automation. |
| **Purge failed-auth limit** | 10 attempts per 60 seconds | Blocks guessing of the purge token. |
| **REST API rate limit** | Off (60 requests per 60 seconds when on) | Limits the public `GET /product` and `GET /domain` endpoints and the [Abilities API](Abilities-API) over REST. **Only count cache misses** limits only requests that would fetch from WHMCS. Returns HTTP 429 with `Retry-After`. |

Targeted webhook invalidations have their own limit (120 per minute), see [WHMCS Webhook](WHMCS-Webhook#endpoint-reference).

### Custom User-Agent

The User-Agent sent to WHMCS. Default:

```
WordPress (https://yoursite.com) whmcs-price/<version>
```

Override it if a firewall in front of WHMCS only allows a specific string. Printable ASCII, maximum 255 characters. Leave blank for the default.

---

## Shortcode Generator

Builds a `[whmcs]` shortcode for you. Choose product or domain, fill in the fields and copy the result. See [Displaying Prices](Displaying-Prices).
