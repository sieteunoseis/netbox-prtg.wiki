# Export to PRTG

The plugin allows you to create devices in PRTG directly from NetBox when a device is not yet being monitored.

## How It Works

1. Navigate to any device or VM detail page
2. Click the **PRTG** tab
3. If the device is not found in PRTG, an **Export to PRTG** button appears
4. Click the button to create the device in PRTG

## Export Details

When exporting, the plugin:

- **Creates a "NetBox Import" group** in PRTG (under Local Probe) if it doesn't exist
- **Adds the device** to this group with auto-discovery enabled
- **Sets the host** using the device's primary IPv4, IPv6, or device name (in that order)
- **Exports tags** from NetBox as PRTG device tags
- **Sets the device icon** based on manufacturer if configured in `vendor_icons` (see [[Configuration]])

## After Export

After a device is exported:

1. PRTG runs auto-discovery to detect available sensors
2. The device appears in the "NetBox Import" group
3. Move the device to the appropriate group in PRTG as needed
4. The PRTG tab in NetBox will now show sensor status

## Virtual Chassis Export

For Virtual Chassis members, the export:
- Uses the **VC name** as the device name in PRTG
- Uses the **VC master's IP address** as the monitoring host
- Shows type as "Virtual Chassis" in the confirmation dialog

See [[Virtual Chassis]] for more details.

## Export Confirmation

![Export Confirmation](https://raw.githubusercontent.com/sieteunoseis/netbox-prtg/main/screenshots/netbox-prtg-export-confirm.png)

The confirmation dialog shows:
- Device name (or VC name)
- Host IP address
- Device type
- Tags to be exported
