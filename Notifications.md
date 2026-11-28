# Notifications

The plugin can send an admin e-mail when your WHMCS instance becomes unreachable, so you know about pricing outages before your visitors notice them.

---

## How it works

When any request to WHMCS fails — either a network error or a non-200 HTTP response — the plugin sends a notification to the configured alert address. A transient-based circuit-breaker ensures **at most one notification is sent per outage window (6 hours)**. When WHMCS recovers and a request succeeds, the circuit-breaker resets so a fresh alert will be sent if WHMCS goes down again.

---

## Configuration

Go to **Settings → WHMCS Price Settings → Notifications**.

### Outage Alerts

Enables or disables e-mail notifications. On by default.

### Alert Address

The e-mail address to notify. Defaults to the site admin address configured in **Settings → General**. You can override this with any valid e-mail address — for example a shared inbox monitored by your team.

---

## Outage banner

When an active outage is detected (the circuit-breaker transient is set), a warning banner is shown at the top of the Notifications tab in the settings page. This gives admins immediate visibility in the WordPress dashboard without needing to check the front end.

---

## Notes

- Notifications are sent via `wp_mail()` using whatever mail configuration your WordPress installation uses.
- The 6-hour circuit-breaker window means you will not receive repeated e-mails during a prolonged outage — just one alert when the outage starts, and no further alerts until WHMCS recovers and fails again.
- Clearing the WHMCS cache does not reset the circuit-breaker.
- During an outage visitors keep seeing the last known prices until the stale window ends (since 2.10.0, see [Caching](Caching#stale-while-revalidate)). After that they see your **Fallback Price** or "Pricing unavailable".
- Cache warming stops its run as soon as an outage alert has been sent, and tries again on the next run.
- **Tools → Site Health** also shows whether the WHMCS URL is configured and whether WHMCS can be reached (since 2.9.0).
