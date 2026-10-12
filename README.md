<div align="center">

# iNTM

**Network Traffic Monitor & App Firewall · Built for macOS**

[![Latest Version](https://img.shields.io/badge/version-2.6.0-blue.svg)](https://apps.apple.com/app/intm/id6758553441)
[![macOS](https://img.shields.io/badge/macOS-15.0+-orange.svg)](https://www.apple.com/macos)

[Download on the App Store](https://apps.apple.com/app/intm/id6758553441) · [Official Website](https://intm.opcdrive.com/)

[简体中文](README.zh-CN.md) | English

</div>

## Core Features

### 📊 Real-time Traffic Monitoring

- **System-Level Statistics**: View your Mac's current upload and download speeds and accumulated traffic in the dashboard.
- **Per-Application Analysis**: Track upload and download speeds and traffic usage for individual apps to see which ones use your network.
- **Menu Bar Display**: Keep current upload and download speeds visible in the menu bar while working in other apps.
- **Historical Data Tracking**: Review system and app traffic across time ranges and compare usage trends over time.
- **Smart Caching**: LRU caches reuse DNS and GeoIP results to reduce repeated lookups.

### 🔍 Connection Details

- **Live Connection List**: Inspect active network connections by app and see the remote endpoints they communicate with.
- **Process Identification**: Identify the application associated with each connection to understand where network activity comes from.
- **Domain Resolution**: Use reverse DNS lookups to display available domain names alongside IP addresses.
- **Connection Info**: View protocol types, local and remote addresses and ports, and upload and download traffic for each connection.

### 🛡️ Firewall Rules

- **Application-Level Firewall**: Allow or block connections using rules based on applications, domains, IP addresses, and ports.
- **Rule Group Management**: Organize rules into groups, enable or disable groups, and set group and rule priorities to control evaluation order.
- **Real-time Decisions**: Evaluate new connections against enabled rules in the network extension and apply allow or block decisions.

### 📈 Traffic Analysis

- **Data Persistence**: Store traffic statistics and connection records locally using GRDB and SQLite for later review.
- **Smart Aggregation**: Aggregate traffic by application and time range to compare usage across different periods.
- **Visualization**: Explore traffic trends and usage distribution through charts and app statistics.
- **Backup and Restore**: Export local data as a ZIP backup and restore it from a backup file.

### 🌍 Connection Map & GeoIP

- **Per-App Connection Map**: Explore the geographic locations associated with an app's remote IP addresses on a map.
- **Offline Country and ASN Lookups**: Built-in DB-IP Country Lite and ASN Lite databases provide country, autonomous system, and organization information locally.
- **Optional City Database**: Download DB-IP City Lite to add offline city, region, and coordinate lookups for maps and connection details.
- **Local Lookup First**: Use local GeoIP data where available, with online queries to fill in missing information when needed.
- **Window Controls**: Maximize or restore the main window directly from the map view to adjust the space available for exploring connections.

### 🎨 Native macOS Experience

- **SwiftUI Interface**: A native interface built with SwiftUI and familiar macOS windows and controls.
- **Menu Bar Integration**: Open the monitoring panel from the menu bar and optionally hide the Dock icon for menu bar use.
- **Dark Mode Support**: Adapt to the system's light or dark appearance.
- **System-Level Monitoring**: Use Apple's NetworkExtension framework for traffic monitoring and firewall rule evaluation.
- **Efficient Data Processing**: Reuse cached results and aggregated statistics to reduce repeated queries and data processing.

## Screenshots

<table>
  <tr>
    <td colspan="2" align="center"><b>Dashboard & Menu Bar</b></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/en/dashboard-01.png" alt="Network dashboard"></td>
    <td width="50%"><img src="screenshots/en/bar-01.png" alt="Menu bar monitoring panel"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>Traffic History & Connection Statistics</b></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/en/traffic-01.png" alt="Traffic history by app and time"></td>
    <td width="50%"><img src="screenshots/en/traffic-02.png" alt="Connection statistics for an app"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>App Firewall & Connection Map</b></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/en/firewall-01.png" alt="App firewall and connections"></td>
    <td width="50%"><img src="screenshots/en/firewall-02.png" alt="Map of an app's remote connections"></td>
  </tr>
</table>

## Installation

Requires **macOS 15.0 or later**.

1. Install iNTM from the App Store and launch it.
2. Follow the setup guide to install the network extension.
3. If prompted, open **System Settings → General → Login Items & Extensions → Extensions → Network Extensions** and enable **iNTM Network Extension**.
4. Allow network filtering when macOS requests permission.

## Trial & Paid Access

Core features require an active auto-renewable subscription or a lifetime purchase. Eligible subscriptions offer a **7-day free trial**. Prices, trial eligibility, and renewal terms are shown in the App Store purchase confirmation. You can manage or cancel subscriptions in your App Store account settings.

## Privacy

Traffic statistics and connection records are processed and stored locally on your Mac. Connectivity checks, public IP lookup, GeoIP, database downloads, and secure DNS may contact external services. Lookup requests contain the necessary IPs, domains, or DNS queries; packet contents, passwords, and browsing contents are not uploaded.

[Privacy Policy](https://intm.opcdrive.com/privacy) · [Terms of Use](https://intm.opcdrive.com/eula)

## Feedback

Report problems or suggest features through [GitHub Issues](https://github.com/dcncy/iNTM/issues). Include your macOS and iNTM versions and reproduction steps, and remove sensitive information from screenshots and logs.

## License

iNTM is proprietary closed-source software. See [LICENSE](LICENSE) and [Third-Party Licenses](THIRD_PARTY_LICENSES.md).

Copyright © 2025-2026 iNTM. All rights reserved.
