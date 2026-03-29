# For Developers

---

## WHMCS_Price_API Class

The `WHMCS_Price_API` class in `includes/class-whmcs-api.php` handles all communication with WHMCS. All methods are static.

---

### `get_product_data( $pid, $billing_cycle, $attribute )`

Fetches a single attribute for a product from WHMCS.

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pid` | `int` | Product ID in WHMCS |
| `$billing_cycle` | `string` | Full cycle name: `monthly`, `quarterly`, `semiannually`, `annually`, `biennially`, `triennially` |
| `$attribute` | `string` | One of: `name`, `description`, `price` |

Returns `string` — the value from WHMCS, or `'NA'` on failure.

**Example:**
```php
$price = WHMCS_Price_API::get_product_data( 1, 'annually', 'price' );
echo esc_html( $price );
```

---

### `get_product_setup_fee( $pid, $billing_cycle )`

Fetches the setup fee for a product and billing cycle from WHMCS.

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pid` | `int` | Product ID in WHMCS |
| `$billing_cycle` | `string` | Full cycle name, e.g. `annually` |

Returns `string` — formatted setup fee (e.g. `$10.00`), or `''` if no fee is set or the feed is unavailable.

**Example:**
```php
$fee = WHMCS_Price_API::get_product_setup_fee( 1, 'annually' );
if ( $fee ) {
    echo esc_html( $fee );
}
```

---

### `get_domain_price( $tld, $type, $reg_period )`

Fetches pricing for a specific TLD and transaction type.

| Parameter | Type | Description |
|-----------|------|-------------|
| `$tld` | `string` | Domain extension without dot, e.g. `com`, `se` |
| `$type` | `string` | One of: `register`, `renew`, `transfer` |
| `$reg_period` | `string\|int` | Registration period in years, e.g. `1`, `2` |

Returns `string` — the formatted price from WHMCS, or `'NA'` on failure.

**Example:**
```php
$price = WHMCS_Price_API::get_domain_price( 'com', 'register', 1 );
echo esc_html( $price );
```

---

### `get_all_domain_prices()`

Fetches the full domain pricing table from WHMCS (`/feeds/domainpricing.php`).

Returns `string` — raw HTML from WHMCS, or `'NA'` on failure. Output is passed through a strict `wp_kses()` allowlist before rendering.

**Example:**
```php
$table = WHMCS_Price_API::get_all_domain_prices();
echo wp_kses( $table, /* allowlist */ );
```

---

### `divide_price( $price_str, $divisor )`

Divides a raw WHMCS price string by a given divisor while preserving the currency symbol and formatting.

Handles common WHMCS formats: `$9.99`, `€12.50`, `99.00 kr`, `9,99 kr`, `kr 99.00`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `$price_str` | `string` | Raw price string from WHMCS |
| `$divisor` | `float` | Number to divide by, e.g. `12` for monthly from annual |

Returns `string` — divided price with same currency formatting, or the original string if it cannot be parsed.

---

### `billing_cycle_months( $bc_internal )`

Returns the number of months in a WHMCS billing cycle.

| Parameter | Type | Description |
|-----------|------|-------------|
| `$bc_internal` | `string` | Internal billing cycle name, e.g. `annually` |

Returns `int` — number of months (1–36).

**Example:**
```php
$months = WHMCS_Price_API::billing_cycle_months( 'annually' ); // 12
```

---

## Helper Functions

Shared helpers in `includes/class-whmcs-price-helpers.php`:

### `whmcs_price_format_per( $price, $billing_cycle, $reg_period, $per )`

Formats a price with a per-period breakdown, e.g. `999 Kr/yr (83 Kr/mo)`. Used internally by all three output paths (shortcode, block, Elementor).

### `whmcs_price_unavailable_html()`

Returns a styled, translatable `<span class="whmcs-price-unavailable">` element shown when WHMCS returns `'NA'` for a data field. If a **Fallback Price** is configured in the plugin settings, it is returned wrapped in `<span class="whmcs-price-unavailable whmcs-price-fallback">` instead.

### `whmcs_price_flush_page_cache()`

Flushes all supported third-party page cache plugins. Called automatically when the WHMCS transient cache is cleared. Also fires the `whmcs_price_after_flush_page_cache` action for custom integrations.

---

## WordPress Filters

The plugin exposes several filters that allow themes and plugins to modify values without editing plugin files.

---

### `whmcs_price_product_data`

Filters the product data string returned from WHMCS before it is stored in the cache and displayed.

```php
apply_filters( 'whmcs_price_product_data', string $data, int $pid, string $billing_cycle, string $attribute )
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | `string` | The raw value from WHMCS (name, description, or price string) |
| `$pid` | `int` | WHMCS product ID |
| `$billing_cycle` | `string` | e.g. `annually` |
| `$attribute` | `string` | `name`, `description`, or `price` |

**Example — append a monthly breakdown label to annually billed prices:**
```php
add_filter( 'whmcs_price_product_data', function( $data, $pid, $billing_cycle, $attribute ) {
    if ( 'price' === $attribute && 'annually' === $billing_cycle ) {
        return $data . ' /yr';
    }
    return $data;
}, 10, 4 );
```

---

### `whmcs_price_domain_price`

Filters the domain price string returned from WHMCS before it is stored in the cache and displayed.

```php
apply_filters( 'whmcs_price_domain_price', string $data, string $tld, string $type, int $reg_period )
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | `string` | The raw price string from WHMCS |
| `$tld` | `string` | Domain extension without dot, e.g. `se` |
| `$type` | `string` | `register`, `renew`, or `transfer` |
| `$reg_period` | `int` | Registration period in years |

**Example — add a campaign badge to .se registration prices:**
```php
add_filter( 'whmcs_price_domain_price', function( $data, $tld, $type, $reg_period ) {
    if ( 'se' === $tld && 'register' === $type ) {
        return $data . ' <span class="campaign">Campaign price!</span>';
    }
    return $data;
}, 10, 4 );
```

> **Note:** The filtered value is stored in the cache. If you need the filter to run on every request (e.g. for time-sensitive conditions), be aware that the result will be cached for the configured cache duration.

---

### `whmcs_price_fallback_price`

Filters the fallback price string shown when WHMCS is unavailable and a fallback is configured in the plugin settings.

```php
apply_filters( 'whmcs_price_fallback_price', string $fallback_price )
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `$fallback_price` | `string` | The admin-configured fallback price string |

**Example — make the fallback price dynamic based on the current page:**
```php
add_filter( 'whmcs_price_fallback_price', function( $price ) {
    if ( is_page( 'hosting' ) ) {
        return 'Starting from 49 kr/mo';
    }
    return $price;
} );
```

---

### `whmcs_price_unavailable_label`

Filters the "Pricing unavailable" label shown when WHMCS is unreachable and no fallback price is configured.

```php
apply_filters( 'whmcs_price_unavailable_label', string $label )
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `$label` | `string` | The translated unavailable label |

**Example — replace the default message with a custom string:**
```php
add_filter( 'whmcs_price_unavailable_label', function( $label ) {
    return 'Contact us for pricing';
} );
```

---

### `whmcs_price_after_flush_page_cache`

Action fired after the WHMCS transient cache is cleared and all built-in page cache integrations have been flushed. Use this to add support for page cache plugins not covered by the built-in integrations.

```php
do_action( 'whmcs_price_after_flush_page_cache' );
```

**Example — integrate a custom cache plugin:**
```php
add_action( 'whmcs_price_after_flush_page_cache', function() {
    if ( function_exists( 'my_cache_plugin_flush_all' ) ) {
        my_cache_plugin_flush_all();
    }
} );
```

---

## REST API

The plugin exposes two read-only REST API endpoints. See the [REST API](REST-API) page for full documentation.

```
GET /wp-json/whmcs-price/v1/product/{pid}?billing_cycle=annually&attribute=price
GET /wp-json/whmcs-price/v1/domain/{tld}?type=register&reg_period=1
```

---

## File Structure

```
whmcs-price/
├── whmcs_price.php                          # Plugin entry point, constants, includes
├── uninstall.php                            # Cleanup on plugin deletion
├── includes/
│   ├── class-whmcs-api.php                  # API service class (all WHMCS communication)
│   ├── class-whmcs-price-helpers.php        # Shared rendering and formatting helpers
│   ├── rest-api.php                         # REST API endpoints (whmcs-price/v1)
│   ├── dashboard-widget.php                 # Admin dashboard cache status widget
│   ├── settings.php                         # Admin settings page (WHMCSPrice class)
│   ├── gutenberg/
│   │   └── blocks.php                       # Gutenberg block registration + Pattern Overrides
│   ├── shortcode/
│   │   └── shortcode.php                    # [whmcs] shortcode handler
│   └── elementor/
│       ├── class-whmcs-elementor.php        # Elementor integration bootstrap
│       └── widgets/
│           ├── product-price-widget.php
│           └── domain-price-widget.php
├── blocks/
│   ├── build/                               # Compiled JS and CSS (deployed to SVN)
│   ├── whmcs-price-product/
│   │   ├── block.json                       # Block metadata (API v3)
│   │   ├── render.php                       # Server-side render
│   │   ├── index.js                         # Block registration source
│   │   └── edit.js                          # Editor UI source
│   └── whmcs-price-domain/
│       ├── block.json
│       ├── render.php
│       ├── index.js
│       └── edit.js
└── languages/
    ├── whmcs-price.pot                      # Translation template
    └── whmcs-price-sv_SE.mo                 # Swedish translation
```

---

## Adding a Translation

1. Copy `languages/whmcs-price.pot`
2. Rename it to `whmcs-price-{locale}.po` (e.g. `whmcs-price-de_DE.po`)
3. Translate the strings using [Poedit](https://poedit.net/) or a similar tool
4. Export the `.mo` file and place both files in the `languages/` directory
5. Submit a Pull Request

---

## Contributing

1. Fork the repository on GitHub
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes following [WordPress Coding Standards](https://developer.wordpress.org/coding-standards/)
4. Test against PHP 8.1+ and WordPress 6.4+
5. Submit a Pull Request with a clear description of what changed and why

**Please:**
- Prefix all functions and classes with `whmcs_price_` or `WHMCS_Price`
- Use `esc_html()`, `esc_attr()`, or `wp_kses()` on all output
- Use `sanitize_text_field()` or `intval()` on all input
- Add or update PHPDoc blocks for any changed methods
- Reference any related issue number in your PR description

---

## Reporting a Security Issue

Please do not open a public GitHub issue for security vulnerabilities. Instead, contact the maintainer directly via GitHub: [@morno](https://github.com/morno).
