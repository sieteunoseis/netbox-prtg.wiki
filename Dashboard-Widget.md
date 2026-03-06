# Dashboard Widget

The plugin includes a NetBox dashboard widget that displays aggregate PRTG sensor status across your entire PRTG instance.

## Adding the Widget

1. Go to the NetBox dashboard
2. Click **Add Widget**
3. Select **PRTG Status** from the widget list
4. Configure the cache timeout (60-3600 seconds)
5. Save

## Widget Display

The widget shows:
- Sensor counts by status: Up, Warning, Down, Paused, Unusual, Unknown
- Color-coded badges for each status
- Cache status indicator (fresh vs. cached)
- Direct link to your PRTG server

## Configuration

The widget has its own configurable cache timeout (separate from the plugin-level `cache_timeout`):
- **Minimum:** 60 seconds
- **Maximum:** 3600 seconds (1 hour)
- **Default:** Follows the plugin's `cache_timeout` setting

Higher values are recommended for the dashboard widget since it queries aggregate data across all PRTG devices.
