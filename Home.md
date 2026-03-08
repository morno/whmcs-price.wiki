# Mornolink for WHMCS — Wiki

Welcome to the documentation for **Mornolink for WHMCS** (plugin slug: `whmcs-price`).

This plugin lets you display real-time product and domain pricing from your WHMCS instance directly on your WordPress site — via shortcodes, native Gutenberg blocks, or Elementor widgets.

---

## Pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | Requirements, install steps, and initial configuration |
| [Displaying Prices](Displaying-Prices) | All three ways to display prices — blocks, widgets, shortcodes |
| [Product Pricing](Product-Pricing) | Display product name, description, price, and setup fee |
| [Domain Pricing](Domain-Pricing) | Display domain registration, renewal, and transfer prices |
| [Setup Fee](Setup-Fee) | Show one-time setup fees alongside or separately from recurring prices |
| [Per-Period Breakdown](Per‐Period-Breakdown) | Show e.g. `999 Kr/yr (83 Kr/mo)` automatically |
| [Caching](Caching) | How transient caching works and how to clear it |
| [Security](Security) | SSRF protection, output escaping, input validation, and admin controls |
| [Localization](Localization) | Translation files and how to contribute |

---

## Quick example

```
[whmcs pid="1" bc="1y" show="name,price,setupfee" per="month"]
```

Displays the product name, yearly price with monthly breakdown, and setup fee for product ID 1.
