# Virtual Chassis Support

The plugin provides special handling for devices that are members of a Virtual Chassis (VC), allowing you to monitor an entire switch stack as a single PRTG device.

## How It Works

When a device is a VC member:

1. **Lookup:** The plugin searches PRTG using the **VC name** instead of the individual member name
2. **Monitoring host:** Uses the **VC master's primary IP address** for monitoring
3. **Display:** Shows a VC badge on the PRTG tab indicating VC membership and master device

## Requirements

- The device must be assigned to a Virtual Chassis in NetBox
- The VC should have a master device with a primary IP address assigned
- In PRTG, the stack should be monitored as a single device using the VC name

## Example

If you have a switch stack:
- **VC Name:** `STACK-BLDG1-FL3`
- **Members:** `SW-BLDG1-FL3-1` (master), `SW-BLDG1-FL3-2`, `SW-BLDG1-FL3-3`
- **Master IP:** `10.1.3.1`

The plugin will:
- Search PRTG for a device named `STACK-BLDG1-FL3`
- Use `10.1.3.1` as the monitoring host when exporting
- Show the same PRTG status on all three member device pages in NetBox

## Exporting Virtual Chassis

When exporting a VC member to PRTG:
- The device is created using the VC name
- The host is set to the VC master's primary IP
- The export confirmation shows type as "Virtual Chassis"
- Only one PRTG device is created for the entire stack
