# Network + WireGuard for Omarchy

A fork of Omarchy's built-in Wi-Fi panel (`omarchy.network`) with your NetworkManager WireGuard tunnels built into the same popup, the way Advanced Audio Control extends the audio panel. One bar icon, one popup, one set of keyboard navigation.

## What changes

- **WireGuard section** between the band row and the Wi-Fi list: one row per tunnel (the WireGuard logo, not a generic VPN glyph) with its state and live up/down speed. Click or `Enter` switches it.
- **Lock icon on the bar.** While a tunnel is up, the Wi-Fi bars get a padlock (`md-wifi_strength_N_lock`), and Ethernet shows a shield with a lock.
- **Same DNS on every tunnel.** The panel sets one resolver list on every WireGuard profile (`ipv4.dns`, with `ipv4.dns-search ~` so every lookup goes through the tunnel). Off by default. Turn it on with the `defaultDns` widget setting, e.g. `omarchy bar set phantom.network defaultDns "10.8.0.1, 192.168.1.1"`; empty leaves DNS alone. A server outside a tunnel's AllowedIPs is skipped for that tunnel, since those lookups would leave through your normal network (a split tunnel that only routes `10.8.0.0/24` gets just `10.8.0.1`). Tunnels imported later get it too, and it applies the next time a tunnel connects. The row shows the DNS server while connected.
- **Other devices.** This only configures the machine running the panel. For a device that has its own WireGuard config (a Steam Frame, a phone), put the same line in that config: `DNS = 10.8.0.1, 192.168.1.1`.
- **DNS provider row removed** (DHCP / Cloudflare / Google / Custom). The panel no longer touches `omarchy-dns` or `omarchy-region`.

Keys: `j`/`k` move through the sections and rows, `Enter` switches a tunnel, plus all the original keys (`w` Wi-Fi on/off, `r` refresh, `Tab` next panel).

Not carried over from [hemmem/omarchy-wireguard](https://github.com/1hemmem/omarchy-wireguard): importing configs, auto-start rules, overlap warnings and route editing. Keep using `nmcli connection import type wireguard file x.conf` or that plugin's popup for those.

## Install

```bash
omarchy plugin add https://github.com/ericsandu/omarchy-network-wireguard --enable
omarchy plugin disable omarchy.network
omarchy plugin disable hemmem.wireguard   # if you have it
```

Then put `phantom.network` where `omarchy.network` was on the bar (`omarchy bar put phantom.network`). The plugin keeps the `omarchy.network` IPC target, so existing keybinds (`omarchy-shell omarchy.network toggle`) still work.

## Notes

- Based on the `omarchy.network` panel from Omarchy 4.6.1. Upstream changes to that panel are not picked up; re-clone and re-apply the diff when Omarchy updates it.
- Tunnels are read with `nmcli`, and the list follows `nmcli monitor`, so nothing polls while the panel is closed. Traffic counters are read every 2 s while the panel is open and a tunnel is up.
- Tests for the tunnel parsing: `node tests/wireguard.test.mjs`.

WireGuard is a registered trademark of Jason A. Donenfeld.
