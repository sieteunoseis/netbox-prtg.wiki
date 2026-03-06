# Configuration

All configuration is done in NetBox's `configuration.py` under `PLUGINS_CONFIG`.

## Full Example

```python
PLUGINS_CONFIG = {
    'netbox_prtg': {
        'prtg_url': 'https://prtg.example.com',
        'prtg_api_token': 'your-api-token-here',
        'timeout': 30,
        'cache_timeout': 60,
        'verify_ssl': True,
        'vendor_icons': {
            'Cisco': 'cisco.png',
            'Juniper': 'juniper.png',
            'Arista': 'arista.png',
        }
    }
}
```

## Options Reference

| Option | Type | Default | Required | Description |
|--------|------|---------|----------|-------------|
| `prtg_url` | string | `""` | Yes | PRTG server URL (e.g., `https://prtg.example.com`) |
| `prtg_api_token` | string | `""` | Yes | API token from PRTG account settings |
| `timeout` | int | `30` | No | API request timeout in seconds |
| `cache_timeout` | int | `60` | No | How long to cache API responses in seconds |
| `verify_ssl` | bool | `True` | No | Verify SSL certificates when connecting to PRTG |
| `vendor_icons` | dict | `{}` | No | Manufacturer name to PRTG icon filename mapping |

## Option Details

### prtg_url

The full URL to your PRTG server, including the protocol. Do not include a trailing slash.

```python
'prtg_url': 'https://prtg.example.com'
```

### prtg_api_token

An API token generated from your PRTG account settings. See [[Installation#getting-a-prtg-api-token]] for instructions.

### timeout

Controls how long the plugin waits for PRTG API responses before timing out. Increase this if your PRTG server is slow or behind a high-latency link.

### cache_timeout

Controls how long device sensor data is cached. Set to `0` to disable caching (not recommended for production). Higher values reduce API calls but may show stale data.

### verify_ssl

Set to `False` if your PRTG server uses a self-signed certificate. Not recommended for production environments.

### vendor_icons

Maps NetBox manufacturer names to PRTG device icon filenames. When a device is exported to PRTG, the plugin will automatically set the device icon based on its manufacturer.

```python
'vendor_icons': {
    'Cisco': 'cisco.png',
    'Juniper': 'juniper.png',
    'HP': 'hp.png',
}
```

The icon filename must match a valid icon in your PRTG installation. The manufacturer name must match exactly (case-sensitive) with the manufacturer name in NetBox.

## Custom Field

The plugin automatically creates a `prtg_device_id` custom field on first run:

- **Type:** Integer
- **Label:** PRTG Device ID
- **Group:** PRTG Monitoring
- **UI Visible:** If set
- **Assigned to:** Device and VirtualMachine models

This field allows explicit mapping between NetBox devices and PRTG device objects. See [[Device Matching]] for details.

## Permissions

The plugin defines a custom permission:

- `netbox_prtg.configure_prtg` - Required to access the settings/configuration page

## Settings Page

Navigate to **Plugins** > **PRTG** > **Configuration** to view:
- Current configuration values
- Connection status with PRTG version info
- Quick links to PRTG and test endpoints

![Settings](https://raw.githubusercontent.com/sieteunoseis/netbox-prtg/main/screenshots/netbox-prtg-settings.png)
