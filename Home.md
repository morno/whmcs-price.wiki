# Mornolink for WHMCS — Wiki

Welcome to the documentation for **Mornolink for WHMCS** (plugin slug: `whmcs-price`).

This plugin lets you display real-time product and domain pricing from your WHMCS instance directly on your WordPress site — via shortcodes, native Gutenberg blocks, or Elementor widgets.

---

## Pages

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Requirements and quick start guide |
| [Installation](Installation) | Install steps and initial configuration |
| [Configuration](Configuration) | All settings — Connection, Performance, Notifications, Advanced |
| [Displaying Prices](Displaying-Prices) | All three ways to display prices — blocks, widgets, shortcodes |
| [Product Pricing](Product-Pricing) | Display product name, description, price, and setup fee |
| [Domain Pricing](Domain-Pricing) | Display domain registration, renewal, and transfer prices |
| [Setup Fee](Setup-Fee) | Show one-time setup fees alongside or separately from recurring prices |
| [Per-Period Breakdown](Per-Period-Breakdown) | Show e.g. `999 Kr/yr (83 Kr/mo)` automatically |
| [Caching](Caching) | How transient caching works, automatic page cache flushing, and how to clear |
| [Notifications](Notifications) | Outage e-mail alerts when WHMCS becomes unreachable |
| [REST API](REST-API) | JSON endpoints, cache purge, and token revocation |
| [FAQ](FAQ) | Common questions (e.g. revoking a compromised purge token) |
| [Security](Security) | SSRF protection, output escaping, input validation, and admin controls |
| [Localization](Localization) | Translation files and how to contribute |
| [Troubleshooting](Troubleshooting) | Common issues and how to resolve them |
| [For Developers](For-Developers) | API reference, filters, REST API, file structure, and contributing guide |

---

## Quick example

```
[whmcs pid="1" bc="1y" show="name,price,setupfee" per="month"]
```

Displays the product name, yearly price with monthly breakdown, and setup fee for product ID 1.
