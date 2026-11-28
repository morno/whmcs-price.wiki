# WP-CLI

Since 2.8.0 the plugin adds `wp whmcs-price` commands for servers, deployments and scripts.

---

## Cache

```bash
wp whmcs-price cache status            # cache statistics
wp whmcs-price cache clear             # delete all cached prices (same as Clear Cache in the admin)
wp whmcs-price cache warm              # refresh every price visitors have viewed, now
wp whmcs-price cache warm --due-only   # only what the scheduled warm-up would refresh
```

`cache status` shows:

| Field | Meaning |
|---|---|
| WHMCS URL | The configured WHMCS URL |
| Cache version | Goes up by one on every full purge |
| Cached entries | Number of cached prices |
| Active locks | Fetches running right now |
| Earliest expiry | When the first cached price expires |
| Outage active | Whether WHMCS is currently unreachable |
| Stale served | Expired prices served while a refresh was pending, and when the last one was. See [Caching](Caching#stale-while-revalidate). |
| Warming | Cache warming interval and next run, or Disabled |
| Tracked entries | Prices on the warm-up list |

`cache warm` needs nothing turned on in the settings. It is handy right after a deploy or a full purge. See [Caching → Cache warming](Caching#cache-warming).

---

## Prices

```bash
wp whmcs-price price product <pid> [--bc=<billing_cycle>] [--attr=<attribute>]
wp whmcs-price price domain <tld> [--type=<type>] [--reg=<period>]
```

| Option | Values | Default |
|---|---|---|
| `--bc` | `monthly`, `quarterly`, `semiannually`, `annually`, `biennially`, `triennially` | `annually` |
| `--attr` | `name`, `description`, `price` | `price` |
| `--type` | `register`, `renew`, `transfer` | `register` |
| `--reg` | `1`–`10` | `1` |

```bash
$ wp whmcs-price price product 1 --bc=annually --attr=price
999 Kr
$ wp whmcs-price price domain se --type=register --reg=1
239 Kr
```

These use the same cache as the site, so they are also a quick way to check that WordPress can reach WHMCS.

---

## Multisite

Add `--url=<site>` to run a command for one site of the network. Every site has its own settings and cache.

```bash
wp whmcs-price cache clear --url=https://shop.example.com
```
