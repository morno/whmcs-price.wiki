# For Developers

---

## WHMCS_Price_API Class

The `WHMCS_Price_API` class in `includes/class-whmcs-api.php` handles all communication with WHMCS. All methods are static.

---

### `get_product_data( $pid, $billing_cycle, $attribute, $currency = null )`

Fetches a single attribute for a product from WHMCS.

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pid` | `int` | Product ID in WHMCS |
| `$billing_cycle` | `string` | Full cycle name: `monthly`, `quarterly`, `semiannually`, `annually`, `biennially`, `triennially` |
| `$attribute` | `string` | One of: `name`, `description`, `price` |
| `$currency` | `int\|null` | WHMCS currency ID. `null` = automatic (block/shortcode setting, then language mapping, then WHMCS default). Since 2.10.0 |

Returns `string` — the value from WHMCS, or `'NA'` on failure.

**Example:**
```php
$price = WHMCS_Price_API::get_product_data( 1, 'annually', 'price' );
echo esc_html( $price );
```

---

### `get_product_setup_fee( $pid, $billing_cycle, $currency = null )`

Fetches the setup fee for a product and billing cycle from WHMCS.

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pid` | `int` | Product ID in WHMCS |
| `$billing_cycle` | `string` | Full cycle name, e.g. `annually` |
| `$currency` | `int\|null` | WHMCS currency ID, as above |

Returns `string` — formatted setup fee (e.g. `$10.00`), or `''` if no fee is set or the feed is unavailable.

**Example:**
```php
$fee = WHMCS_Price_API::get_product_setup_fee( 1, 'annually' );
if ( $fee ) {
    echo esc_html( $fee );
}
```

---

### `get_domain_price( $tld, $type, $reg_period, $currency = null )`

Fetches pricing for a specific TLD and transaction type.

| Parameter | Type | Description |
|-----------|------|-------------|
| `$tld` | `string` | Domain extension without dot, e.g. `com`, `se` |
| `$type` | `string` | One of: `register`, `renew`, `transfer` |
| `$reg_period` | `string\|int` | Registration period in years, e.g. `1`, `2` |
| `$currency` | `int\|null` | WHMCS currency ID, as above |

Returns `string` — the formatted price from WHMCS, or `'NA'` on failure.

**Example:**
```php
$price = WHMCS_Price_API::get_domain_price( 'com', 'register', 1 );
echo esc_html( $price );
```

---

### `get_all_domain_prices( $currency = null )`

Fetches the full domain pricing table from WHMCS (`/feeds/domainpricing.php`).

Returns `string` — raw HTML from WHMCS, or `'NA'` on failure. Output is passed through a strict `wp_kses()` allowlist before rendering.

**Example:**
```php
$table = WHMCS_Price_API::get_all_domain_prices();
echo wp_kses( $table, /* allowlist */ );
```

---

### `get_all_product_cycles( $pid, $currency = null )`

Every billing cycle WHMCS offers for a product, with its price (since 2.9.0). Used by `[whmcs_cycles]`.

Returns `array<string,string>` keyed by cycle name, e.g. `[ 'monthly' => '99 Kr', 'annually' => '999 Kr' ]`. Cycles without a price are left out. Empty on failure.

---

### `invalidate_product( $pid )` and `invalidate_domain( $tld )`

Clear every cached value of one product (all cycles, the setup fee feed, every mapped currency) or one TLD (all types and periods, plus the all-domains table), including stale copies (since 2.10.0). Prices visitors use are re-fetched in the background right away. Returns the number of cache entries removed. This is what the [WHMCS webhook](WHMCS-Webhook) calls.

```php
WHMCS_Price_API::invalidate_product( 5 );
WHMCS_Price_API::invalidate_domain( 'se' );
```

### `bump_cache_version()`

Full purge: raises the cache version so every cached price becomes unreachable. Returns the new version.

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

### `whmcs_price_render_block( $block, $attributes )`

Renders the Product (`'product'`) or Domain (`'domain'`) block with the given block.json attributes, through `render_block()` (since 2.10.1). Use it for page builder integrations and anywhere you want block output from PHP. See [Page builders](#page-builders).

```php
echo whmcs_price_render_block( 'product', array(
	'pid'          => '1,2,3',
	'billingCycle' => '1y',
	'show'         => array( 'name', 'price' ),
	'displayStyle' => 'cards',
	'cycleToggle'  => true,
	'toggleCycles' => array( '1m', '1y' ),
) );
```

### `whmcs_price_schema_product( $name, $price, $currency = '', $url = '' )` and `whmcs_price_schema_domain( $tld, $price, $type = 'register', $currency = '', $url = '' )`

Return a Schema.org JSON-LD `<script>` for a product (`Product`) or domain (`Service`), for rich results (since 2.8.0). Not printed automatically; call them in your theme. Filters: `whmcs_price_enable_schema`, `whmcs_price_schema_data`.

```php
$name  = WHMCS_Price_API::get_product_data( 1, 'annually', 'name' );
$price = WHMCS_Price_API::get_product_data( 1, 'annually', 'price' );
echo whmcs_price_schema_product( $name, $price, 'SEK' );
```

### `whmcs_price_flush_page_cache()`

Flushes all supported third-party page cache plugins. Called automatically when the WHMCS transient cache is cleared. Also fires the `whmcs_price_after_flush_page_cache` action for custom integrations.

---

## WordPress Filters and Actions

Change the plugin's behaviour from your theme or a small plugin, without editing plugin files.

### Reference

| Hook | Type | Since | Purpose |
|---|---|---|---|
| `whmcs_price_product_data` | filter | 2.8.0 | Change a product value (name, description, price) |
| `whmcs_price_domain_price` | filter | 2.8.0 | Change a domain price |
| `whmcs_price_fallback_price` | filter | 2.8.0 | Change the fallback price text |
| `whmcs_price_unavailable_label` | filter | 2.8.0 | Change the "Pricing unavailable" text |
| `whmcs_price_promo_notice` | filter | 2.9.0 | Change the promo notice HTML (`$html, $code, $context`) |
| `whmcs_price_enable_schema` | filter | 2.8.0 | Return `false` to disable the JSON-LD helpers |
| `whmcs_price_schema_data` | filter | 2.8.0 | Change the Schema.org data before encoding |
| `whmcs_price_card_heading_level` | filter | 2.10.0 | Heading level of card titles, 2–6 (default 3). See [Accessibility](Accessibility) |
| `whmcs_price_load_default_styles` | filter | 2.10.1 | Return `false` to turn off the default stylesheets. See [Styling](Styling#5-replace-the-design-entirely) |
| `whmcs_price_currency` | filter | 2.10.0 | Choose the WHMCS currency (`$currency_id, $lang`). See [Multilingual](Multilingual) |
| `whmcs_price_current_language` | filter | 2.10.0 | Language used to pick a currency |
| `whmcs_price_max_stale_age` | filter | 2.10.0 | How old a price may be while a refresh is pending. See [Caching](Caching#tuning-the-stale-window) |
| `whmcs_price_warm_threshold` | filter | 2.10.0 | Cache warming: refresh entries expiring within this many seconds |
| `whmcs_price_warm_retention` | filter | 2.10.0 | Cache warming: how long an unused price stays on the list |
| `whmcs_price_warm_max_per_run` | filter | 2.10.0 | Cache warming: refreshes per run |
| `whmcs_price_warm_delay` | filter | 2.10.0 | Cache warming: pause between requests |
| `whmcs_price_warm_registry_size` | filter | 2.10.0 | Cache warming: maximum tracked prices |
| `whmcs_price_security_settings` | filter | 2.9.0 | All rate-limit settings with defaults applied |
| `whmcs_price_purge_min_interval` | filter | 2.9.0 | Seconds between successful full purges |
| `whmcs_price_rest_rate_limit_max` | filter | 2.9.0 | REST read limit: requests per window |
| `whmcs_price_rest_rate_limit_window` | filter | 2.9.0 | REST read limit: window in seconds |
| `whmcs_price_webhook_rate_limit` | filter | 2.10.0 | Targeted webhook invalidations per minute (default 120, 0 = off) |
| `whmcs_price_after_flush_page_cache` | action | 2.7.0 | Runs after a cache clear; add your own page cache integration |

The most common ones are described below. The caching filters are described on [Caching](Caching#filters).

---

### `whmcs_price_product_data`

Filters a product value before it is displayed. Runs on every request, also for cached values (since 2.10.0).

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

Filters a domain price before it is displayed. Runs on every request, also for cached values (since 2.10.0).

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

> **Note:** Since 2.10.0 the filter runs on every request, also when the value comes from the cache, so time-sensitive conditions work. The same applies to `whmcs_price_product_data`.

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

See [REST API](REST-API) for full documentation.

```
GET  /wp-json/whmcs-price/v1/product/{pid}?billing_cycle=annually&attribute=price&currency=2
GET  /wp-json/whmcs-price/v1/domain/{tld}?type=register&reg_period=1
POST /wp-json/whmcs-price/v1/purge-cache          (token)
POST /wp-json/whmcs-price/v1/webhook/invalidate   (token)
```

Also available: the [Abilities API](Abilities-API) (`whmcs-price/get-product-price`, `whmcs-price/get-domain-price`) and [WP-CLI](WP-CLI) (`wp whmcs-price …`).

---

## Page builders

Page builder integrations must match the Gutenberg blocks 1:1. They don't render prices themselves:

1. Register one control per attribute in `blocks/*/block.json`, with the block editor's labels, options and defaults. `whmcs_price_builder_options()` returns the shared option lists.
2. Map the settings to block attributes in a public `to_block_attributes( array $settings ): array` method.
3. Render with `whmcs_price_render_block( 'product' | 'domain', $attributes )`.

The block's `render.php` is the only renderer, so new block features (like the billing period switcher) reach every builder automatically. `tests/Unit/BuilderParityTest.php` fails if a block attribute has no control in a builder widget, or if the widget's defaults differ from block.json. Add new builders' widgets to its `builder_widgets()` list. More in [`docs/page-builders.md`](https://github.com/morno/whmcs-price/blob/main/docs/page-builders.md).

---

## File Structure

```
whmcs-price/
├── whmcs_price.php                     # Plugin entry point, constants, includes
├── uninstall.php                       # Cleanup on plugin deletion (all sites on Multisite)
├── includes/
│   ├── class-whmcs-api.php             # All WHMCS communication, caching, warming, invalidation
│   ├── class-whmcs-price-helpers.php   # Shared rendering and formatting helpers
│   ├── cycle-toggle.php                # Billing period switcher (2.10.1)
│   ├── builders.php                    # Shared rendering for page builders (2.10.1)
│   ├── multilingual.php                # WPML / Polylang, currency per language (2.10.0)
│   ├── cache-warming.php               # WP-Cron cache warming (2.10.0)
│   ├── patterns.php                    # Block patterns (2.10.0)
│   ├── abilities.php                   # Abilities API (2.10.0)
│   ├── rest-api.php                    # REST API endpoints (whmcs-price/v1)
│   ├── rate-limit.php                  # Rate limiting for REST and purge
│   ├── cli.php                         # WP-CLI commands
│   ├── site-health.php                 # Site Health checks
│   ├── dashboard-widget.php            # Admin dashboard cache status widget
│   ├── settings.php                    # Settings page
│   ├── gutenberg/blocks.php            # Block registration, variations, Pattern Overrides
│   ├── shortcode/
│   │   ├── shortcode.php               # [whmcs] and [whmcs_cycles]
│   │   └── shortcode-generator.php     # Shortcode Generator tab
│   └── elementor/
│       ├── class-whmcs-elementor.php   # Elementor bootstrap
│       └── widgets/                    # Product and domain widgets (render through the blocks)
├── assets/js/cycle-toggle.js           # Switcher script module (Interactivity API)
├── blocks/
│   ├── build/                          # Compiled JS and CSS
│   ├── whmcs-price-product/            # block.json, render.php, edit.js, styles.css
│   └── whmcs-price-domain/
├── docs/                               # Developer docs and the WHMCS hook file
├── languages/                          # POT and Swedish translation
└── tests/                              # PHPUnit tests (not shipped)
```

---

## Running the tests

```bash
composer install
composer test        # PHPUnit (Brain Monkey, no WordPress needed)
composer lint        # php -l on every file
```

GitHub Actions runs the tests on PHP 8.1, 8.3 and 8.6, and Plugin Check on pushes to `main`.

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
4. Run `composer test` and test against PHP 8.1+ and WordPress 6.4+
5. Submit a Pull Request with a clear description of what changed and why

**Please:**
- Prefix all functions and classes with `whmcs_price_` or `WHMCS_Price`
- Use `esc_html()`, `esc_attr()`, or `wp_kses()` on all output
- Use `sanitize_text_field()` or `intval()` on all input
- Add or update PHPDoc blocks for any changed methods
- Add or update PHPUnit tests for changed behaviour
- When you add a block attribute, add the control to every page builder widget (the parity test checks this)
- Reference any related issue number in your PR description

---

## Reporting a Security Issue

Please do not open a public GitHub issue for security vulnerabilities. Instead, contact the maintainer directly via GitHub: [@morno](https://github.com/morno).
