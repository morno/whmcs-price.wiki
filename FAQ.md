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

## Can I change how the prices look?

Yes. Use the block's **Styles** panel for colours and spacing, add your own CSS, or turn off the default stylesheet and style everything yourself. See [Styling](Styling).

---

## Can I show prices in more than one currency?

Yes. Set a WHMCS currency ID on a block, widget or shortcode (`currency="2"`), or map a currency to each language with WPML or Polylang. See [Multilingual](Multilingual).

---

## How do I get new prices on the site as soon as I change them in WHMCS?

Install the WHMCS hook file. It clears the affected prices the moment you save a product or domain pricing. See [WHMCS Webhook](WHMCS-Webhook).

---

## Do the Elementor widgets have the same features as the blocks?

Yes. Since 2.10.1 the widgets render through the blocks, so they have the same settings and produce the same HTML, including the billing period switcher and the currency setting.

---

## Where is the documentation?

All guides live in this [GitHub wiki](Home). The plugin settings page links to the wiki for advanced topics such as token revocation and the REST API.
