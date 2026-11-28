# REST API

Mornolink for WHMCS exposes JSON endpoints under the WordPress REST API namespace `whmcs-price/v1`:

- **Read-only GET** endpoints for product and domain prices (public)
- **POST purge-cache** for clearing the whole price cache from automation (requires a secret token)
- **POST webhook/invalidate** for clearing single products or TLDs when they change in WHMCS (same token, since 2.10.0). See [WHMCS Webhook](WHMCS-Webhook)

Read responses use the same cache as shortcodes and blocks. A cache miss may trigger a fetch from WHMCS.

---

## Authentication

### GET endpoints (product / domain)

Public — no authentication. Price data is already visible on the front end.

Optional **rate limiting** can be enabled under **Settings → WHMCS Price Settings → Advanced → Rate limiting**. The same limit applies to the [Abilities API](Abilities-API) when it is called over REST.

### POST purge-cache and webhook/invalidate

Both require a **Cache Purge Token** configured under **Settings → Advanced → Cache Purge Token**.

Send the token in every request:

```
X-WHMCS-Price-Token: your-secret-token-here
```

Minimum token length: 16 characters. Leave the field blank to disable both endpoints.

---

## Revoking the cache purge token

There is no separate revoke API. Rotation or removal is done in WordPress admin:

### Option 1 — Rotate (recommended)

1. Go to **Settings → WHMCS Price Settings → Advanced**
2. Click **Generate** (or paste a new random secret, at least 16 characters)
3. Click **Save Changes**

The old token stops working **immediately**. Update the token everywhere it is used (WHMCS hook, n8n, Zapier, cron script, etc.).

### Option 2 — Disable the endpoint

1. Clear the **Cache Purge Token** field completely
2. Click **Save Changes**

`POST /wp-json/whmcs-price/v1/purge-cache` then returns **403** until you configure a new token.

### After a suspected leak

1. Rotate or disable the token as above
2. Review **Rate limiting** on the same settings page (failed-auth limit defaults to 10 attempts per 60 seconds per IP)
3. Check server/access logs for unexpected `POST` requests to `/wp-json/whmcs-price/v1/purge-cache`

See also the [FAQ](FAQ).

---

## Endpoints

### Get product data

```
GET /wp-json/whmcs-price/v1/product/{pid}
```

Returns a single attribute (`name`, `description`, or `price`) for a WHMCS product.

#### URL parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `pid` | Yes | integer | WHMCS Product ID (positive integer) |

#### Query parameters

| Parameter | Required | Default | Options | Description |
|-----------|----------|---------|---------|-------------|
| `billing_cycle` | No | `monthly` | `monthly`, `quarterly`, `semiannually`, `annually`, `biennially`, `triennially` | Billing cycle |
| `attribute` | No | `price` | `name`, `description`, `price` | Field to retrieve |
| `currency` | No | automatic | WHMCS currency ID | Since 2.10.0. Omit for the currency mapped to the request language (WPML/Polylang), else the WHMCS default. See [Multilingual](Multilingual) |

#### Example request

```
GET /wp-json/whmcs-price/v1/product/1?billing_cycle=annually&attribute=price
```

#### Example response (200)

```json
{
  "price": "999 Kr"
}
```

#### Example response (503 — WHMCS unavailable)

```json
{
  "code": "whmcs_price_unavailable",
  "message": "Pricing data is currently unavailable.",
  "data": { "status": 503 }
}
```

---

### Get domain price

```
GET /wp-json/whmcs-price/v1/domain/{tld}
```

Returns the price for a specific TLD and transaction type.

#### URL parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `tld` | Yes | string | Extension without leading dot, e.g. `com`, `se` |

#### Query parameters

| Parameter | Required | Default | Options | Description |
|-----------|----------|---------|---------|-------------|
| `type` | No | `register` | `register`, `renew`, `transfer` | Transaction type |
| `reg_period` | No | `1` | `1`–`10` | Registration period in years |
| `currency` | No | automatic | WHMCS currency ID | Since 2.10.0, as above |

#### Example request

```
GET /wp-json/whmcs-price/v1/domain/se?type=register&reg_period=1
```

#### Example response (200)

```json
{
  "price": "239 Kr"
}
```

---

### Webhook: clear single products or TLDs

```
POST /wp-json/whmcs-price/v1/webhook/invalidate
```

Clears only the prices of the given products or TLDs (`{"scope":"product:5,domain:se"}`), or everything (`all`). Used by the WHMCS hook file. Full reference: [WHMCS Webhook → Endpoint reference](WHMCS-Webhook#endpoint-reference).

---

### Purge cache

```
POST /wp-json/whmcs-price/v1/purge-cache
```

Invalidates all cached WHMCS prices (version bump). Use when prices change in WHMCS.

#### Headers

| Header | Required | Description |
|--------|----------|-------------|
| `X-WHMCS-Price-Token` | Yes | Token from plugin settings |

#### Body (optional JSON)

| Field | Default | Options | Description |
|-------|---------|---------|-------------|
| `scope` | `all` | `all`, `product`, `domain` | Recorded in response; invalidation is always global. For targeted clearing use `webhook/invalidate` above |

#### Example request

```bash
curl -X POST 'https://yoursite.com/wp-json/whmcs-price/v1/purge-cache' \
  -H 'X-WHMCS-Price-Token: your-secret-token-here' \
  -H 'Content-Type: application/json' \
  -d '{"scope":"all"}'
```

#### Example response (200)

```json
{
  "purged": true,
  "scope": "all",
  "cache_version": 4,
  "message": "Cache invalidated."
}
```

#### Error responses

| HTTP | Code | Meaning |
|------|------|---------|
| 401 | `whmcs_price_purge_unauthorized` | Wrong or missing token |
| 403 | `whmcs_price_purge_disabled` | No token configured |
| 429 | `whmcs_price_rate_limited` | Success cooldown or failed-auth limit exceeded |

Rate limits are configurable under **Settings → Advanced → Rate limiting**.

---

## JavaScript example (GET)

```javascript
fetch('/wp-json/whmcs-price/v1/product/1?billing_cycle=annually&attribute=price')
  .then(res => {
    if (!res.ok) throw new Error('Pricing unavailable');
    return res.json();
  })
  .then(data => {
    document.querySelector('#hosting-price').textContent = data.price;
  })
  .catch(() => {
    document.querySelector('#hosting-price').textContent = 'Contact us for pricing';
  });
```

---

## Caching

REST responses use the same cache as shortcodes and blocks. Duration: **Settings → Performance → Cache Duration**.

Clearing cache via Admin Bar, dashboard widget, settings, WP-CLI, or the purge endpoint invalidates REST responses too.

---

## Error handling (GET)

| HTTP status | Meaning |
|-------------|---------|
| `200` | Data retrieved successfully |
| `400` | Invalid parameter |
| `429` | Rate limit exceeded (when enabled) |
| `503` | WHMCS unreachable or no data for request |

---

## Notes

- The response key for product data matches the requested `attribute` parameter (`name`, `description`, or `price`).
- The response key for domain data is always `price`.
- TLD values are stripped to alphanumeric and hyphen characters — the leading dot is optional and will be removed automatically.

---

## Related

- [FAQ](FAQ)
- [Security](Security)
- [Caching](Caching)
