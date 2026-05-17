# FAQ

Frequently asked questions about Mornolink for WHMCS.

---

## How do I revoke the cache purge API token if someone unauthorized gets it?

There is no separate **Revoke** button. You invalidate the token by changing or removing it in WordPress:

### Rotate the token (recommended)

1. Go to **Settings → WHMCS Price Settings → Advanced → Cache Purge Token**
2. Click **Generate** (or paste a new random secret — at least 16 characters)
3. Click **Save Changes**

The previous token stops working **immediately**. Update the new token everywhere it is used (WHMCS hook, n8n, Zapier, cron script, etc.).

### Disable the endpoint

1. Clear the **Cache Purge Token** field completely
2. Click **Save Changes**

`POST /wp-json/whmcs-price/v1/purge-cache` then returns **403** until you configure a new token.

### After a suspected leak

1. Rotate or disable the token as above
2. Review **Rate limiting** on the same settings page (failed-auth limit defaults to 10 attempts per 60 seconds per IP)
3. Check server logs for unexpected POST requests to `/wp-json/whmcs-price/v1/purge-cache`

See also [REST API → Revoking the cache purge token](REST-API#revoking-the-cache-purge-token) and [Security → Cache purge token](Security#cache-purge-token).

---

## What is the cache purge REST endpoint used for?

`POST /wp-json/whmcs-price/v1/purge-cache` clears all cached WHMCS prices on your WordPress site. Use it when you change prices in WHMCS and want the site to show updated values without waiting for the cache TTL.

- Requires a secret token in the `X-WHMCS-Price-Token` header
- Token is configured under **Settings → Advanced → Cache Purge Token**
- Leave the token field **blank** to keep the endpoint disabled (recommended until you need automation)

Full reference: [REST API](REST-API).

---

## Where is the documentation?

All guides live in this [GitHub wiki](Home). The plugin settings page links to the wiki for advanced topics such as token revocation and the REST API.
