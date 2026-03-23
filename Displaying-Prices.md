# Displaying Prices

The plugin supports three ways to display prices. Use whichever fits your workflow.

| Method | Best for |
|--------|----------|
| **Gutenberg blocks** | Sites using the WordPress block editor |
| **Elementor widgets** | Sites using Elementor page builder |
| **Shortcodes** | Classic editor, theme files, or any page builder |

---

## Product pricing

Display product name, description, price, and setup fee — [Product Pricing →](Product-Pricing)

## Domain pricing

Display registration, renewal, and transfer prices for any TLD — [Domain Pricing →](Domain-Pricing)

## Setup fee

Show one-time setup fees as a separate column — [Setup Fee →](Setup-Fee)

## Per-period breakdown

Show e.g. `999 Kr/yr (83 Kr/mo)` automatically — [Per-Period Breakdown →](Per-Period-Breakdown)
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
