# Mornolink for WHMCS — Documentation

Welcome to the official Wiki for **Mornolink for WHMCS**, a secure and lightweight WordPress plugin for displaying real-time product and domain pricing from your WHMCS instance.

---

## 📖 Table of Contents

| Section | Description |
|--------|-------------|
| [Getting Started](Getting-Started) | Requirements, installation, and quick start |
| [Configuration](Configuration) | WHMCS URL, cache settings, and user-agent |
| [Displaying Prices](Displaying-Prices) | Gutenberg, Elementor, and shortcodes |
| [Caching](Caching) | How caching works and how to clear it |
| [Security](Security) | SSRF protection, input validation, HTTPS |
| [Troubleshooting](Troubleshooting) | Common issues and how to fix them |
| [For Developers](For-Developers) | API class, hooks, and contributing |
| [Changelog](Changelog) | Full version history |

---

## 🚀 Quick Example

```
[whmcs pid="1" bc="1y" show="name,price,setupfee" per="month"]
```

Displays the product name, yearly price with monthly breakdown, and setup fee for product ID 1.

**Shortcode — domain price:**
```
[whmcs tld="com" type="register" reg="1y"]
```

Or use the native **Gutenberg blocks** or **Elementor widgets** — no shortcodes needed.

---

## 🔗 Links

- [GitHub Repository](https://github.com/morno/whmcs-price)
- [WordPress.org Plugin Page](https://wordpress.org/plugins/whmcs-price/)
- [Report an Issue](https://github.com/morno/whmcs-price/issues)
