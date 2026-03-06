# NetBox PRTG Plugin

A NetBox plugin that displays [PRTG Network Monitor](https://www.paessler.com/prtg) status on Device and Virtual Machine detail pages.

![NetBox Version](https://img.shields.io/badge/NetBox-4.0+-blue) ![Python Version](https://img.shields.io/badge/Python-3.10+-green) [![PyPI](https://img.shields.io/pypi/v/netbox-prtg)](https://pypi.org/project/netbox-prtg/)

## Features

- **Device & VM Tabs** - PRTG monitoring summary on detail pages
- **Sensor Summary** - Color-coded status badges (Up, Warning, Down, Paused, Unusual)
- **Export to PRTG** - Create devices in PRTG directly from NetBox with auto-discovery
- **Virtual Chassis Support** - Monitors entire stack using VC name and master IP
- **Dashboard Widget** - Aggregate PRTG sensor status widget
- **Direct Links** - Quick link to view the device in PRTG
- **Caching** - Configurable caching to minimize API calls
- **Custom Field** - Optional `prtg_device_id` field for explicit device mapping
- **Vendor Icons** - Auto-set device icons in PRTG based on manufacturer

## Wiki Pages

- [[Installation]] - How to install and configure the plugin
- [[Configuration]] - All configuration options explained
- [[Device Matching]] - How NetBox devices are matched to PRTG devices
- [[Export to PRTG]] - Exporting devices from NetBox to PRTG
- [[Virtual Chassis]] - Virtual chassis support details
- [[Dashboard Widget]] - Using the PRTG status dashboard widget
- [[API Endpoints]] - PRTG API endpoints used by the plugin
- [[Troubleshooting]] - Common issues and solutions

## Screenshots

### Device Tab
![Device Tab](https://raw.githubusercontent.com/sieteunoseis/netbox-prtg/main/screenshots/netbox-prtg-device.png)

### Export to PRTG
![Export](https://raw.githubusercontent.com/sieteunoseis/netbox-prtg/main/screenshots/netbox-prtg-export.png)

### Settings Page
![Settings](https://raw.githubusercontent.com/sieteunoseis/netbox-prtg/main/screenshots/netbox-prtg-settings.png)

## Links

- [PyPI Package](https://pypi.org/project/netbox-prtg/)
- [GitHub Repository](https://github.com/sieteunoseis/netbox-prtg)
- [Issue Tracker](https://github.com/sieteunoseis/netbox-prtg/issues)
- [Changelog](https://github.com/sieteunoseis/netbox-prtg/blob/main/CHANGELOG.md)
