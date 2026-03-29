# REST API

Mornolink for WHMCS exposes two read-only JSON endpoints under the WordPress REST API namespace `whmcs-price/v1`. These are useful for headless WordPress setups, JavaScript price loaders, and any client that cannot execute PHP shortcodes or blocks.

All responses are served from the same transient cache used by shortcodes and blocks — no extra requests are made to WHMCS.

---

## Authentication

Both endpoints are **public** and require no authentication. Price data is already visible to all visitors on the front end, so authentication would serve no security purpose.

---

## Endpoints

### Get product data

```
GET /wp-json/whmcs-price/v1/product/{pid}
```

Returns a single attribute (name, description, or price) for a WHMCS product.

#### URL parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `pid` | Yes | integer | WHMCS Product ID (positive integer) |

#### Query parameters

| Parameter | Required | Default | Options | Description |
|-----------|----------|---------|---------|-------------|
| `billing_cycle` | No | `monthly` | `monthly` `quarterly` `semiannually` `annually` `biennially` `triennially` | Billing cycle |
| `attribute` | No | `price` | `name` `description` `price` | The field to retrieve |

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

Returns the price for a specific domain TLD and transaction type.

#### URL parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `tld` | Yes | string | Domain extension without the leading dot, e.g. `com`, `se` |

#### Query parameters

| Parameter | Required | Default | Options | Description |
|-----------|----------|---------|---------|-------------|
| `type` | No | `register` | `register` `renew` `transfer` | Transaction type |
| `reg_period` | No | `1` | `1`–`10` | Registration period in years |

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

#### Example response (503 — WHMCS unavailable)

```json
{
  "code": "whmcs_price_unavailable",
  "message": "Pricing data is currently unavailable.",
  "data": { "status": 503 }
}
```

---

## JavaScript example

Fetch a price and update the DOM without a full page reload:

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

REST API responses are served from the same WordPress transient cache as shortcodes and blocks. The cache duration is controlled by **Settings → Performance → Cache Duration**. Clearing the cache via the Admin Bar, dashboard widget, or settings page also invalidates REST API responses.

---

## Error handling

| HTTP status | Meaning |
|-------------|---------|
| `200` | Price retrieved successfully |
| `400` | Invalid parameter — e.g. non-integer `pid`, unknown `billing_cycle` |
| `503` | WHMCS is currently unreachable or the requested product/domain returned no data |

---

## Notes

- The response key for product data matches the requested `attribute` parameter (`name`, `description`, or `price`).
- The response key for domain data is always `price`.
- TLD values are stripped to alphanumeric and hyphen characters — the leading dot is optional and will be removed automatically.
