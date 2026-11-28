# Troubleshooting

---

## Price shows "Unavailable" or a styled message

The plugin could not fetch or validate data from WHMCS. Work through this checklist:

```
□ Is the WHMCS URL configured under Settings > WHMCS Price Settings?
□ Does the URL start with https://?
□ Does the URL have a trailing slash? (Remove it if so)
□ Is the product ID correct? Check it in WHMCS under Products/Services.
□ Is the billing cycle available for that product in WHMCS?
□ Can your WordPress server reach the WHMCS URL? (Test with a browser or curl)
□ Is the WHMCS data feed enabled? Check: https://yourbilling.com/feeds/productsinfo.php?pid=1&get=price&billingcycle=annually
□ Is a firewall on the WHMCS server blocking requests from your WordPress server IP?
□ Is WP_DEBUG enabled? Check debug.log for [WHMCS Price] entries.
```

You can also configure a **Fallback Price** under **Settings → Advanced** so visitors see a helpful text instead of the unavailable message during outages.

---

## Prices are not updating after a change in WHMCS

Prices are cached. You need to clear both the plugin cache and your page cache:

1. Click **Clear WHMCS Cache** in the WordPress Admin Bar — this automatically flushes supported page cache plugins at the same time
2. If your page cache plugin is not automatically flushed, clear it manually
3. Reload the page — you should now see the updated price

You can also clear the cache from the **WHMCS Price — Cache Status** dashboard widget on the WordPress admin dashboard.

If prices still do not update, reduce the cache duration in **Settings → WHMCS Price Settings → Performance**.

If your WHMCS instance is behind Cloudflare or another CDN configured to cache PHP responses, enable **Bypass CDN Cache** under **Settings → WHMCS Price Settings → Connection**.

---

## WHMCS URL is not saving

The URL is rejected if:

- It does not start with `https://` — HTTP is blocked for security reasons
- It points to localhost or a private IP range
- It points to a cloud metadata endpoint

Check the red/orange error notice shown after saving for the specific reason.

---

## REST API returns 503

If requests to `/wp-json/whmcs-price/v1/product/{pid}` or `/wp-json/whmcs-price/v1/domain/{tld}` return a 503 response, WHMCS is currently unreachable or the requested product/domain does not exist in WHMCS. Check the same items as the checklist above. See [REST API](REST-API) for endpoint documentation.

---

## Slow page save in Gutenberg

This was a known issue fixed in v2.4.6. When saving a post, WordPress fires the `the_content` filter via a REST request, which previously triggered live HTTP calls to WHMCS for every block on the page.

Both `render.php` files now skip WHMCS calls during autosave (`DOING_AUTOSAVE`). If you are still experiencing slow saves, make sure you are running v2.4.6 or later.

---

## Block shows a placeholder in the editor

If no Product ID (or TLD) has been entered, a placeholder is shown asking you to configure the block. Enter a value in the settings panel on the right — the block will then show a live price preview directly in the editor.

If you have configured the block but still see no preview, check that your WHMCS URL is correctly saved and that the product or domain exists in WHMCS.

---

## Shortcode output is empty

Check that:

- `pid` and `bc` are both set for product shortcodes
- `bc` uses a valid code: `1m`, `3m`, `6m`, `1y`, `2y`, `3y`
- `show` contains only valid values: `name`, `description`, `price`, `setupfee`
- The product ID exists and has pricing for the selected billing cycle in WHMCS

---

## Prices work but the design doesn't fit my theme

The plugin ships with its own design for tables, cards, grids and badges. Change colours and spacing in the block's **Styles** panel, override details with your own CSS, or turn the default stylesheet off and write your own. All classes and examples are on the [Styling](Styling) page.

If your CSS has no effect, start the selector with the wrapper (`.whmcs-product-display` or `.whmcs-domain-display`) so it is more specific than the plugin's rules. The card price and the per-period breakdown need extra properties; see [Styling → Things to know](Styling#things-to-know).

---

## The billing period switcher doesn't show

- It only works with the **Cards** and **Pricing Grid** styles, and needs at least two cycles.
- It needs WordPress 6.5 or later.
- The switcher is hidden until its script runs. If it stays hidden on the site, check the browser console for JavaScript errors from other plugins, and make sure no optimisation plugin removes or defers `<script type="module">` tags or the import map.
- If all cycles show at once, your CSS sets `display` on `.whmcs-price-cycle` with `!important`, or the default stylesheet is turned off without the rules from [Styling → Replace the design entirely](Styling#5-replace-the-design-entirely).

See [Billing Period Switcher](Billing-Period-Switcher).

---

## Prices update late even with cache warming

Cache warming and background refreshes run on WP-Cron, which by default only runs when someone visits the site. On low-traffic sites, or with `DISABLE_WP_CRON` and a system cron that runs rarely, refreshes happen late. Run WP-Cron from a system cron every few minutes, or use the [WHMCS Webhook](WHMCS-Webhook) so price changes arrive immediately.

`wp whmcs-price cache status` shows the next warm-up and how many stale prices were served. See [Caching](Caching).

---

## The webhook doesn't clear prices

- Check the **WHMCS Activity Log** for "Mornolink for WHMCS: could not clear cached prices".
- HTTP 403 means no Cache Purge Token is set in WordPress; 401 means the token in the hook file doesn't match.
- Test with `curl` as shown on [WHMCS Webhook → Checking that it works](WHMCS-Webhook#checking-that-it-works).

---

## Enabling debug logging

Add these lines to `wp-config.php` to enable detailed logging from the plugin:

```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', false );
```

The plugin logs all API requests, cache hits, blocked requests, and errors to `wp-content/debug.log` prefixed with `[WHMCS Price]`.
