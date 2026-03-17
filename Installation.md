# Installation

## Requirements

| Requirement | Minimum |
|-------------|---------|
| WordPress | 6.4 |
| PHP | 8.1 |
| WHMCS | Any version with JS feeds enabled |
| HTTPS | Required for the WHMCS URL |

## Install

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

Deactivating the plugin leaves all settings intact. Deleting the plugin via the WordPress admin removes all stored options, cached transients, and per-user preferences from the database automatically via `uninstall.php`.
