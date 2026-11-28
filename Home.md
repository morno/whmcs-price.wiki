# Mornolink for WHMCS — Wiki

Welcome to the documentation for **Mornolink for WHMCS** (plugin slug: `whmcs-price`).

The plugin shows real-time product and domain prices from your WHMCS installation on your WordPress site — with Gutenberg blocks, Elementor widgets or shortcodes. Prices are cached, refreshed in the background, and can be updated instantly from WHMCS.

---

## Getting started

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Requirements and quick start |
| [Installation](Installation) | Install, configure and uninstall |
| [Configuration](Configuration) | Every setting: Connection, Performance, Notifications, Advanced, Shortcode Generator |

## Showing prices

| Page | Description |
|------|-------------|
| [Displaying Prices](Displaying-Prices) | Blocks, widgets, shortcodes, REST and Abilities at a glance |
| [Product Pricing](Product-Pricing) | Product name, description, price and setup fee as table, cards or grid |
| [Domain Pricing](Domain-Pricing) | Register, renew and transfer prices as table, badges or inline |
| [Setup Fee](Setup-Fee) | One-time setup fees |
| [Per-Period Breakdown](Per-Period-Breakdown) | Show e.g. `999 Kr/yr (83 Kr/mo)` automatically |
| [Billing Period Switcher](Billing-Period-Switcher) | Let visitors switch between monthly and annual prices |
| [Block Patterns](Block-Patterns) | Ready-made pricing sections and block presets |
| [Multilingual](Multilingual) | WPML and Polylang, a WHMCS currency per language |
| [Styling](Styling) | Change the design with settings or your own CSS |
| [Accessibility](Accessibility) | WCAG 2.1 AA markup and what to keep in mind |

## Keeping prices fresh

| Page | Description |
|------|-------------|
| [Caching](Caching) | Stale-while-revalidate, cache warming, page cache flushing, Multisite |
| [WHMCS Webhook](WHMCS-Webhook) | Clear changed prices the moment you save them in WHMCS |
| [Notifications](Notifications) | E-mail alerts when WHMCS becomes unreachable |

## Integrations and reference

| Page | Description |
|------|-------------|
| [REST API](REST-API) | JSON endpoints, cache purge and webhook |
| [Abilities API](Abilities-API) | Price lookups for AI agents and other plugins (WordPress 6.9+) |
| [WP-CLI](WP-CLI) | `wp whmcs-price` commands |
| [For Developers](For-Developers) | PHP API, filters, page builder integrations, file structure, tests |
| [Security](Security) | SSRF protection, escaping, tokens and rate limits |
| [Localization](Localization) | Translations |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |
| [FAQ](FAQ) | Frequently asked questions |

---

## Quick example

```
[whmcs pid="1,2,3" bc="1y" show="name,price,setupfee" style="cards" per="month" toggle="1m,1y"]
```

Three products as cards with name, annual price (with monthly breakdown) and setup fee, and a switcher between monthly and annual prices.
