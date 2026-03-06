# Device Matching

The plugin uses a three-tier matching strategy to find the corresponding PRTG device for a NetBox device or VM.

## Matching Priority

### 1. Custom Field (`prtg_device_id`)

If the device has the `prtg_device_id` custom field populated, the plugin uses that PRTG object ID directly. This is the most reliable method and bypasses hostname-based searching entirely.

To set this:
1. Navigate to the device in NetBox
2. Edit the device
3. Under the **PRTG Monitoring** custom field group, enter the PRTG object ID
4. Save

You can find the PRTG object ID in the PRTG web interface URL when viewing a device (e.g., `https://prtg.example.com/device.htm?id=12345` - the ID is `12345`).

### 2. Virtual Chassis Name

If the device is a member of a Virtual Chassis, the plugin searches PRTG using the **VC name** instead of the individual device name. See [[Virtual Chassis]] for details.

### 3. Hostname Lookup

The default method searches PRTG by device name:

1. **Name match:** Searches PRTG devices where the name contains the NetBox device name (substring match)
2. **Host match:** If no name match found, searches where the host field contains the device name
3. **Exact preference:** If multiple results, prefers exact case-insensitive matches over partial matches

## Caching

Device lookups are cached for the configured `cache_timeout` duration (default: 60 seconds). The PRTG tab shows whether data is fresh or cached:

- **Fresh data** - Data was just fetched from PRTG
- **Cached data** - Data is from cache (with cache icon indicator)

## Tips for Reliable Matching

- **Consistent naming:** Ensure device names in NetBox match device names in PRTG
- **Use custom field:** For devices with names that don't match between systems, set `prtg_device_id`
- **Virtual chassis:** PRTG should monitor the VC as a single device using the VC name
