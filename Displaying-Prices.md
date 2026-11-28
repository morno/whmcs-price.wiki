# Displaying Prices

There are several ways to put WHMCS prices on your site. They all use the same cache and, for blocks, widgets and shortcodes, the same HTML.

| Method | Best for |
|--------|----------|
| **Gutenberg blocks** | Sites using the block editor. Live preview, colour and spacing settings. |
| **Block patterns and variations** | Ready-made pricing sections to start from. See [Block Patterns](Block-Patterns). |
| **Elementor widgets** | Sites using Elementor. Same settings and output as the blocks. |
| **Shortcodes** | Classic editor, theme files, other page builders. The **Shortcode Generator** tab in the settings builds them for you. |
| **[REST API](REST-API)** | Headless sites and your own JavaScript |
| **[Abilities API](Abilities-API)** | AI agents and other plugins (WordPress 6.9+) |

---

## Product pricing

Name, description, price and setup fee, as a table, cards or pricing grid.

```
[whmcs pid="1" show="name,price" bc="1y" per="month"]
```

Billing cycles: `1m` `3m` `6m` `1y` `2y` `3y`. Fields: `name` `description` `price` `setupfee`. [Full reference: Product Pricing →](Product-Pricing)

## Domain pricing

Register, renew and transfer prices for one TLD or all TLDs, as a table, badges or inline text.

```
[whmcs tld="com" show="register,renew" reg="1" per="month"]
```

[Full reference: Domain Pricing →](Domain-Pricing)

---

## More options

- **Setup fees** as their own field. [Setup Fee →](Setup-Fee)
- **Per-period breakdown**, e.g. `999 Kr/yr (83 Kr/mo)`. [Per-Period Breakdown →](Per-Period-Breakdown)
- **A billing period switcher** so visitors can flip between monthly and annual prices. [Billing Period Switcher →](Billing-Period-Switcher)
- **Prices in another currency**, per block or per language. [Multilingual →](Multilingual)
- **A promo code notice** below the prices. [Configuration → Promo Code](Configuration#promo-code)

To change the look, see [Styling](Styling).

---

## Page builders

The Elementor widgets render through the blocks (since 2.10.1), so a new block feature is available in Elementor at the same time, with the same settings and the same HTML. Other page builders can use the shortcodes until they get their own integration.

---

## Real-Time Collaboration

Both Gutenberg blocks (Product Price and Domain Price) are fully compatible with WordPress 7.0 Real-Time Collaboration (RTC).

Block attributes — such as Product ID, TLD, billing cycle, and display style — are stored in the block's attribute model, which is what Yjs synchronises between collaborators. This means that when one editor changes a block's configuration, the other editor sees the updated settings in real time without any special handling in this plugin.

The live price preview in the editor (via `ServerSideRender`) automatically re-renders when attributes change, so both collaborators will see the updated preview as soon as the attribute sync propagates.

### Enabling Real-Time Collaboration

As of WordPress 7.0, Real-Time Collaboration is **opt-in**. To enable it, add the following to your `wp-config.php`:

```php
define( 'WP_ALLOW_COLLABORATION', true );
```

Without this constant, RTC is disabled regardless of the WordPress version.
