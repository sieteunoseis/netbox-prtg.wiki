# Installation

## Requirements

- NetBox 4.0.0 or higher
- Python 3.10+
- PRTG Network Monitor with API access
- PRTG API Token

> **Note:** This plugin is developed and tested exclusively on NetBox 4.x. It is not compatible with NetBox 3.x.

## Install via pip (recommended)

```bash
pip install netbox-prtg
```

## Install from source

```bash
git clone https://github.com/sieteunoseis/netbox-prtg.git
cd netbox-prtg
pip install .
```

## Enable the Plugin

Add to your NetBox `configuration.py`:

```python
PLUGINS = [
    'netbox_prtg',
]

PLUGINS_CONFIG = {
    'netbox_prtg': {
        'prtg_url': 'https://prtg.example.com',
        'prtg_api_token': 'your-api-token-here',
    }
}
```

Restart NetBox to load the plugin.

## Getting a PRTG API Token

1. Log into your PRTG web interface
2. Go to **Setup** > **Account Settings** > **My Account**
3. Under **API Keys**, click **Create API Key**
4. Copy the token and add it to your NetBox configuration

## Verify Installation

After restarting NetBox:
1. Navigate to **Plugins** > **PRTG** > **Configuration** in the NetBox menu
2. The settings page will show connection status and current configuration
3. A green "Connected" badge confirms successful setup

## Next Steps

See [[Configuration]] for all available options.
