# Getting Started

Get up and running in a few minutes.

---

## Requirements

| Requirement | Minimum |
|-------------|---------|
| WordPress | 6.0 or later |
| PHP | 8.1 or later |
| WHMCS | Any version with data feeds enabled |
| HTTPS | Required — your WHMCS URL must use HTTPS |

---

## Installation

**Option A — Download ZIP**

1. Go to the [GitHub releases page](https://github.com/morno/whmcs-price/releases)
2. Download the latest `.zip` file
3. In WordPress admin, go to **Plugins > Add New > Upload Plugin**
4. Upload the ZIP and click **Install Now**
5. Click **Activate Plugin**

**Option B — Clone via Git**

```bash
cd wp-content/plugins/
git clone https://github.com/morno/whmcs-price.git
```

Then activate the plugin from **Plugins** in the WordPress admin.

---

## Quick Start Guide

After activating the plugin:

1. Go to **Settings > WHMCS Price Settings** in the WordPress admin
2. Enter your WHMCS URL — for example `https://billing.yourdomain.com`
   - Must use HTTPS — HTTP will be rejected
   - No trailing slash at the end
3. Click **Save Changes**
4. Add your first price using a block, widget, or shortcode:

```
[whmcs pid="1" show="name,price" bc="1y"]
```

That's it. Prices are cached automatically — see [Caching](Caching) for details.
