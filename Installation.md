# Installation

## Requirements

| Requirement | Minimum |
|-------------|---------|
| WordPress | 6.4 or later (6.5 for the [billing period switcher](Billing-Period-Switcher), 6.9 for the [Abilities API](Abilities-API)) |
| PHP | 8.1 or later |
| WHMCS | Any version with data feeds enabled |
| HTTPS | Required — your WHMCS URL must use HTTPS |

## Install

**From WordPress.org:** go to **Plugins → Add New**, search for **Mornolink for WHMCS**, click **Install Now** and **Activate**.

**From GitHub:**

1. Download the latest ZIP from the [Releases page](https://github.com/morno/whmcs-price/releases).
2. In WordPress admin go to **Plugins → Add New → Upload Plugin**.
3. Upload the ZIP and click **Install Now**, then **Activate**.

Alternatively, clone the repository directly into `wp-content/plugins/`:

```bash
git clone https://github.com/morno/whmcs-price.git
```

## Configuration

1. Go to **Settings → WHMCS Price Settings**.
2. Enter your WHMCS URL, e.g. `https://billing.yourdomain.com`.
   - Do **not** include a trailing slash.
   - HTTP is blocked — HTTPS is required.
3. Save settings.

That's it. You can now use shortcodes, blocks, or Elementor widgets to display pricing.

## Uninstalling

Deactivating the plugin leaves all settings intact and stops its scheduled WP-Cron jobs. Deleting the plugin via the WordPress admin removes all stored options, cached prices, fetch locks, statistics, the warm-up list, scheduled jobs and per-user preferences via `uninstall.php` (on Multisite, for every site).
