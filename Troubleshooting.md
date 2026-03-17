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

---

## Prices are not updating after a change in WHMCS

Prices are cached. You need to clear both the plugin cache and your page cache:

1. Click **Clear WHMCS Cache** in the WordPress Admin Bar — this automatically flushes supported page cache plugins at the same time
2. If your page cache plugin is not automatically flushed, clear it manually
3. Reload the page — you should now see the updated price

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

## Prices work but formatting looks wrong

The plugin outputs minimal, unstyled HTML. Styling is the responsibility of your theme. Add custom CSS targeting these classes:

| Element | Class |
|---------|-------|
| Product table | `.whmcs-product-table` |
| Product cards wrapper | `.whmcs-product-cards` |
| Single product card | `.whmcs-product-card` |
| Product grid wrapper | `.whmcs-product-grid` |
| Domain price wrapper | `.whmcs-price` |
| Domain badge | `.whmcs-domain-badge` |
| Domain inline | `.whmcs-domain-inline` |
| Unavailable field | `.whmcs-price-unavailable` |

---

## Enabling debug logging

Add these lines to `wp-config.php` to enable detailed logging from the plugin:

```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', false );
```

The plugin logs all API requests, cache hits, blocked requests, and errors to `wp-content/debug.log` prefixed with `[WHMCS Price]`.
