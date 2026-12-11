<div align="center">

<img src="assets/app-icon.png" width="96" height="96" alt="iNTM app icon">

# iNTM

**See where your Mac connects. Decide what gets through.**

Network traffic monitor and app firewall for macOS.

[![macOS 14 or later](https://img.shields.io/badge/macOS-14%2B-147ce5?style=flat-square)](https://apps.apple.com/app/intm/id6758553441)
[![Free with in-app purchases](https://img.shields.io/badge/Free-with_in--app_purchases-347d39?style=flat-square)](https://intm.opcdrive.com/editions)

**[Get iNTM on the Mac App Store](https://apps.apple.com/app/intm/id6758553441)** · [Explore the interactive demo](https://intm.opcdrive.com/) · [Get help](https://intm.opcdrive.com/faq)

English · [简体中文](README.zh-CN.md)

</div>

![iNTM 3.0 workspace with an expandable app and domain list, upload and download charts, and live app speeds](screenshots/v3/01-realtime-overview.png)

iNTM brings live traffic, app connections, history, and firewall controls into one native workspace. Find the app using your bandwidth, expand its destinations, and decide which connections to allow or block.

**Basic features are free forever.** Pro adds longer history, more firewall modes, connection-specific rules, and display customization. The screenshots show iNTM 3.0 in English and include Pro features. [Compare Free and Pro](#free-and-pro) · [View all screenshots](screenshots/README.md).

## Find the app behind the traffic

Sort apps by upload, download, or recent activity. Expand an app into domains and individual endpoints, or search by app name, domain, or IP address. Select an app to inspect its live traffic, connection protocols and ports, and local app identity and code-signing information.

![An app selected in iNTM, with its live traffic chart and TCP and UDP connection details](screenshots/v3/02-per-app-live-connections.png)

## Control access from the same workspace

Block or unblock a supported app directly from its row in Blocklist mode. With Pro, add allow or block rules for domains, IP addresses, IPv4 subnets, ports, protocols, and connection directions. Organize rules into groups, include subdomains, or set an expiration time.

![iNTM showing a blocked destination and a partially blocked parent app in its connection tree](screenshots/v3/03-granular-firewall.png)

Choose how unmatched connections are handled:

| Mode | Behavior | Access |
| --- | --- | --- |
| **Blocklist** | Allow by default; block connections that match a block rule. | Free and Pro |
| **Allowlist** | Block managed connections by default; allow those covered by an allow rule. | Pro |
| **Approval** | Ask about unmatched managed connections outside system exemptions. Unanswered requests are allowed after the timeout. | Pro |
| **Quiet** | Allow by default. Ask only about unmatched outbound connections from programs confirmed to lack a trusted certificate signature. | Pro |

[Preview the mode picker](screenshots/v3/04-protection-modes.png) · [Firewall questions and current app limitations](https://intm.opcdrive.com/faq)

## See where connections go

Switch between all apps and one app to explore approximate remote IP locations. Connections at the same location share a route. Pro adds the connection list, country and city details, and route selection, with no fixed route-count limit for located positions.

![iNTM connection map with remote locations, traffic routes, and a connection list grouped by country](screenshots/v3/05-global-connection-map.png)

Locations are IP-based estimates and may represent a CDN, proxy, or network gateway. Some connections cannot be located; drawing routes also requires an available location for your Mac. The lines illustrate endpoints rather than the physical path taken by packets.

## Review usage over time

Compare upload and download totals by app or by time. Start with today’s statistics for free; Pro extends the view to the last 24 hours, 7 days, 30 days, a year, or all available history. Inspect the apps using the most traffic and their top connections.

![iNTM traffic history with cumulative upload and download totals and a chart grouped by time](screenshots/v3/08-time-traffic-history.png)

## Keep speeds in your menu bar

See upload and download rates without opening the main window. Open the menu bar panel for a live chart and active apps, pin it when needed, or jump back to the workspace.

![iNTM menu bar speeds and monitoring panel with a traffic chart and active apps](screenshots/v3/09-menubar-monitor.png)

Built with SwiftUI and AppKit, iNTM supports light and dark appearance, resizable panels, launch at login, menu bar operation, and **21 interface languages**. Manual local backup and restore are also available.

## Free and Pro

Pro includes all Free features.

| Feature | Free | Pro |
| --- | --- | --- |
| Menu bar speeds, app traffic, domains, and endpoints | Included | Included |
| Live trend window | Last 1 minute | Last 1, 3, 5, or 10 minutes |
| Traffic history | Today, with automatic granularity | Today, last 24 hours, 7 days, 30 days, a year, or all time |
| Firewall | Block or unblock entire supported apps in Blocklist mode | Four modes, connection-specific rules, explicit allow rules, and custom rule groups |
| Connection map | Overview; up to 10 routes for one app or 100 across all apps at a time | All located positions with no fixed route-count limit, connection list, city details, and route highlighting |
| Monitoring interval | 1 second | 0.5, 1, or 5 seconds |
| Display settings | Default traffic colors, compact lists, and bytes per second | Custom colors, list density, speed units, and visibility of app trends and firewall shortcuts |

Route counts refer to aggregated locations, not individual connections. The Free route allowance does not limit location markers or statistics. [Full edition comparison](https://intm.opcdrive.com/editions).

Eligible subscribers can use **Pro free for 14 days**. The selected subscription then renews automatically unless canceled at least 24 hours before the trial or billing period ends. Lifetime Pro is a separate one-time purchase. Eligibility, actual trial duration, prices, and terms are shown in the App Store purchase confirmation. Manage subscriptions through your App Store account; restore purchases from the in-app Pro panel.

## Get started

Requires **macOS 14.0 or later**.

1. [Install iNTM from the Mac App Store](https://apps.apple.com/app/intm/id6758553441).
2. Launch the app and follow the setup guide: review the Privacy Policy, enable the iNTM network extension in macOS, and allow network filtering.
3. Open the workspace to inspect traffic, or leave iNTM running in the menu bar.

The setup guide adapts to your macOS version. For authorization, repair, restoring purchases, or removing the network extension, see the [FAQ](https://intm.opcdrive.com/faq).

## Privacy

Traffic history, connection records, and firewall rules are processed and stored locally on your Mac. No iNTM account is required, and iNTM does not provide cloud sync for traffic history or rules.

To identify domains and match rules, iNTM locally parses relevant DNS messages, TLS server names (SNI), and plaintext HTTP Host headers. It does not decrypt HTTPS or store or upload request bodies, webpage content, or passwords.

Some features use external services: public IP lookup, GeoIP enrichment and database updates, domain resolution, Public Suffix List updates, Apple maps, and App Store purchase verification. Location and related DNS queries may send the necessary public IP or domain after privacy consent. See the [Privacy Policy](https://intm.opcdrive.com/privacy) for services, request metadata, and consent details.

## Help and feedback

| Need | Where to go |
| --- | --- |
| Setup, firewall behavior, map locations, or purchases | [Frequently asked questions](https://intm.opcdrive.com/faq) |
| Reproducible bug | [Report a bug](https://github.com/dcncy/iNTM/issues/new?template=bug_report.yml) |
| Feature or workflow suggestion | [Request a feature](https://github.com/dcncy/iNTM/issues/new?template=feature_request.md) |
| Private support or purchase details | [Contact support](https://intm.opcdrive.com/contact) |

Issues are public. Include your macOS version, iNTM version and build, and reproduction steps. Remove private IPs, domains, file paths, and account information from any screenshots or logs before posting.

This repository is iNTM’s public product and feedback hub. The Mac app is proprietary closed-source software. See [LICENSE](LICENSE), [Third-Party Licenses](THIRD_PARTY_LICENSES.md), and the [End User License Agreement](https://intm.opcdrive.com/eula).

Copyright © 2025–2026 iNTM. All rights reserved.
