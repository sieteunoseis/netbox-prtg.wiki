# API Endpoints

## Plugin URL Routes

| Path | Method | Description |
|------|--------|-------------|
| `/plugins/prtg/settings/` | GET | Plugin configuration and connection status |
| `/plugins/prtg/test-connection/` | GET | JSON endpoint to test PRTG connectivity |
| `/plugins/prtg/export-device/<id>/` | POST | Export a device to PRTG |
| `/plugins/prtg/export-vm/<id>/` | POST | Export a virtual machine to PRTG |

The device and VM detail tabs are registered automatically at the `prtg` path on their respective detail pages.

## PRTG API Endpoints Used

The plugin communicates with the following PRTG API endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/status.json` | GET | Test connection and get PRTG version |
| `/api/table.json?content=devices` | GET | Search/find devices by hostname |
| `/api/table.json?content=sensors` | GET | Get sensor status for a device |
| `/api/table.json?content=groups` | GET | Find groups (for export) |
| `/api/addgroup.htm` | GET | Create "NetBox Import" group |
| `/api/adddevice2.htm` | GET | Create device with auto-discovery |
| `/api/setobjectproperty.htm` | GET | Set device properties (e.g., icon) |

## Authentication

All PRTG API calls use token-based authentication via the `apitoken` query parameter. The token is configured in the plugin settings.

## PRTG API Documentation

For more information on the PRTG HTTP API, see the [official PRTG API documentation](https://www.paessler.com/manuals/prtg/http_api).
