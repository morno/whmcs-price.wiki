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

Returns a styled, translatable `<span class="whmcs-price-unavailable">` element. Used when WHMCS returns `'NA'` for a data field.

### `whmcs_price_flush_page_cache()`

Flushes all supported third-party page cache plugins. Called automatically when the WHMCS transient cache is cleared. Also fires the `whmcs_price_after_flush_page_cache` action for custom integrations.

---

## File Structure

```
whmcs-price/
├── whmcs_price.php                      # Plugin entry point, constants, includes
├── uninstall.php                        # Cleanup on plugin deletion
├── includes/
│   ├── class-whmcs-api.php              # API service class (all WHMCS communication)
│   ├── class-whmcs-price-helpers.php    # Shared rendering and formatting helpers
│   ├── blocks.php                       # Gutenberg block registration
│   ├── settings.php                     # Admin settings page (WHMCSPrice class)
│   ├── shortcode/
│   │   └── shortcode.php               # [whmcs] shortcode handler
│   └── elementor/
│       ├── class-whmcs-elementor.php   # Elementor integration bootstrap
│       └── widgets/
│           ├── product-price-widget.php
│           └── domain-price-widget.php
├── blocks/
│   ├── whmcs-price-product/
│   │   ├── block.json                  # Block metadata (API v3)
│   │   ├── render.php                  # Server-side render
│   │   ├── index.js                    # Block registration (editor)
│   │   └── edit.js                     # Editor UI with ServerSideRender
│   └── whmcs-price-domain/
│       ├── block.json
│       ├── render.php
│       ├── index.js
│       └── edit.js
└── languages/
    ├── whmcs-price.pot                 # Translation template
    └── whmcs-price-sv_SE.mo           # Swedish translation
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
