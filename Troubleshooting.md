# Troubleshooting

## Common Issues

### "PRTG not configured" error on device tab

The plugin cannot find `prtg_url` or `prtg_api_token` in your configuration.

**Solution:** Verify both values are set in `configuration.py` under `PLUGINS_CONFIG['netbox_prtg']` and restart NetBox.

### Connection test fails

The settings page shows a red "Disconnected" badge.

**Possible causes:**
- Incorrect `prtg_url` - verify the URL is reachable from the NetBox server
- Invalid `prtg_api_token` - generate a new token in PRTG
- SSL certificate issues - try setting `verify_ssl: False` if using self-signed certificates
- Network/firewall blocking access to PRTG API
- Timeout too low - increase `timeout` value

### Device not found in PRTG

The tab shows "Device not found" even though it exists in PRTG.

**Possible causes:**
- Device name mismatch between NetBox and PRTG
- PRTG device uses a different naming convention

**Solutions:**
1. Ensure the device name in NetBox matches the device name in PRTG
2. Set the `prtg_device_id` custom field on the device with the PRTG object ID
3. For virtual chassis members, ensure PRTG monitors the stack using the VC name

### Export fails

**Possible causes:**
- Device already exists in PRTG (duplicate check failed)
- No primary IP assigned to the device
- PRTG API token lacks permissions to create devices
- PRTG API rate limiting

**Solutions:**
1. Check if the device already exists in PRTG under a different name
2. Assign a primary IP to the device in NetBox
3. Verify the API token has admin privileges in PRTG

### Stale data shown

Sensor data appears outdated.

**Solution:** The plugin caches data for `cache_timeout` seconds (default 60). Wait for the cache to expire or reduce the `cache_timeout` value. The tab shows a cache indicator when displaying cached data.

### Vendor icon not set after export

The device icon in PRTG wasn't updated after export.

**Possible causes:**
- Manufacturer name doesn't match `vendor_icons` config (case-sensitive)
- Icon filename doesn't exist in PRTG

**Solution:** Verify the manufacturer name in NetBox matches exactly with the key in `vendor_icons`, and that the icon filename exists in your PRTG installation.

## Status Indicators

| Status | Color | Description |
|--------|-------|-------------|
| Up | Green | Sensor is healthy |
| Warning | Orange | Sensor has warnings |
| Down | Red | Sensor is down/critical |
| Paused | Gray | Sensor is paused |
| Unusual | Amber | Sensor has unusual readings |
