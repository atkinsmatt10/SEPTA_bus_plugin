# SEPTA Bus Arrivals Plugin for TRMNL

A TRMNL plugin that displays real-time SEPTA bus arrival information, including the next 3-5 scheduled buses, detour alerts, and current bus locations.

## 📁 Plugin Files

- **`plugin_config.yaml`** - Main plugin configuration (strategy, polling URL)
- **`custom_fields.yaml`** - Custom form fields for user input (route & stop ID)
- **`markup.html`** - Display template for the TRMNL device
- **`README.md`** - This documentation

## Features

- 📍 **Real-time Arrivals**: Shows the next 3-5 buses arriving at your configured stop
- 🚌 **All SEPTA Routes**: Support for all SEPTA bus routes (1-150+) and trolley lines
- ⚠️ **Service Alerts**: Prominent warning banner displays active alerts for your bus route
- 🕐 **Arrival Times**: Clear display of scheduled arrival times
- 📍 **Bus Locations**: Shows current location information when available

## Setup Instructions

### 1. Create the Plugin in TRMNL

1. Log in to your TRMNL account at [usetrmnl.com](https://usetrmnl.com)
2. Navigate to **Plugins** → **Private Plugins**
3. Click **Create New Plugin**
4. Give your plugin a name (e.g., "SEPTA Bus Arrivals")

### 2. Configure Plugin Settings

In the TRMNL plugin builder, you'll enter configuration in **two separate sections**:

#### A. Main Plugin Configuration
Copy the contents of `plugin_config.yaml` into the main plugin settings:

```yaml
strategy: polling
polling_url: https://www3.septa.org/api/BusSchedules/index.php?stop_id={{ stop_id }}&route={{ bus_route }}
https://www3.septa.org/api/Alerts/get_alert_data.php?req1=bus_route_{{ bus_route }}
```

#### B. Custom Fields Configuration
Copy the contents of `custom_fields.yaml` into the **Custom Fields** section (separate field in TRMNL):

This defines two user-facing fields:
- **Bus Route**: Dropdown selector with all SEPTA routes
- **Stop ID**: Text input for the bus stop ID

**Important**: The custom fields YAML goes in the "Custom Fields" section of TRMNL, NOT in the main configuration!

### 3. Add the Markup Template

Copy the contents of `markup.html` into the Markup Editor section.

### 4. Configure Your Plugin Instance

Once saved, you can configure an instance of the plugin:

1. **Bus Route**: Select your SEPTA bus or trolley route from the dropdown
   - Examples: `7`, `23`, `LUCY`, `10 (Trolley)`, etc.
   
2. **Stop ID**: Enter your specific bus stop ID
   - This is the 5-digit number found at your bus stop
   - You can also find stop IDs using [SEPTA TransitView](https://www3.septa.org/transitview)

### 5. Finding Your Stop ID

There are several ways to find your SEPTA bus stop ID:

1. **At the Bus Stop**: Look for the stop ID on the bus stop sign or pole
2. **SEPTA TransitView**: Visit [www3.septa.org/transitview](https://www3.septa.org/transitview)
   - Select your route
   - Click on your stop on the map
   - The stop ID will be displayed
3. **SEPTA Website**: Use the trip planner at [septa.org](https://www.septa.org)

## SEPTA API Endpoints Used

This plugin leverages the following SEPTA API endpoints:

### 1. Bus Schedules API
```
https://www3.septa.org/api/BusSchedules/index.php?stop_id={stop_id}&route={route}
```
**Purpose**: Fetches the next scheduled bus arrivals for a specific stop and route

**Parameters**:
- `stop_id` - The numeric bus stop ID
- `route` - The bus route number (e.g., "7", "LUCY", etc.)

**Response**: JSON array with bus arrival data including:
- Arrival times
- Destination/direction
- Bus location
- Detour status
- Delay information

**Note**: This is the bus-specific endpoint. The `/Arrivals/` endpoint is for Regional Rail only.

### 2. Bus Alerts API
```
https://www3.septa.org/api/Alerts/get_alert_data.php?req1=bus_route_{route}
```
**Purpose**: Fetches active service alerts and advisories for a specific bus route

**Parameters**:
- `req1` - The bus route ID in the format `bus_route_7`, `bus_route_LUCY`, etc.

**Response**: JSON array with alert data including:
- Alert type (e.g., "Detour", "Service Advisory", "Delay")
- Alert message text
- Route name
- Additional description or details

**Display Behavior**:
- Alerts are route-specific (not stop-specific)
- A prominent warning banner appears at the top when alerts exist
- Multiple alerts are displayed with dividers
- Banner only shows when there are active alerts

**Note**: This endpoint returns full alert messages. Use `/Alerts/index.php` if you only need to check for alert existence.

### 3. TransitView API (Optional Enhancement)
```
https://www3.septa.org/api/TransitView/{route}
```
**Purpose**: Real-time bus locations for all buses on a route

**Response**: JSON array with bus locations including:
- Latitude/longitude
- Bus number
- Direction
- Next stop

### 4. Bus Detours API (Optional Enhancement)
```
https://www3.septa.org/api/BusDetours/{route}
```
**Purpose**: Current detour information for a specific route

**Response**: JSON array with detour details and affected stops

## Data Structure

The plugin expects data from the SEPTA Arrivals API in the following format:

```json
[
  {
    "direction": "To Frankford Transportation Center",
    "date": "2024-11-16 14:35:00",
    "destination": "Frankford",
    "location": "Market St & 15th St",
    "BlockID": "1234",
    "delay": "2 min",
    "detour_info": null,
    "isDirect": true
  }
]
```

## Customization

### Adjust Number of Arrivals Shown

In `markup.html`, find this line:
```liquid
{% if arrival_count < 5 %}
```

Change `5` to show more or fewer arrivals (e.g., `3` for 3 arrivals).

### Modify Styling

The plugin includes inline CSS that you can customize:
- Colors
- Font sizes
- Spacing
- Layout

### Add More Routes

To add additional special routes, edit the `options` array in `plugin_config.yaml`:

```yaml
options:
  - "Your New Route"
```

## Troubleshooting

### No Data Displayed

1. **Verify Stop ID**: Make sure your stop ID is correct and active
2. **Check Route**: Ensure the selected route actually stops at your stop ID
3. **API Status**: Check if SEPTA APIs are operational at [www3.septa.org/api](https://www3.septa.org/api)

### Incorrect Arrival Times

- SEPTA arrival times are predictions based on real-time GPS data
- Times may change as buses approach or encounter delays
- The plugin refreshes based on your TRMNL polling interval

### No Alerts Displayed

- Alerts are route-specific, not stop-specific
- If your route has no active service alerts, the banner won't appear
- Check [septa.org/realtime](https://www.septa.org/realtime/) for all system-wide alerts

### Alert Banner Not Showing

- Verify the route number is correct in your configuration
- Check if the SEPTA Alerts API is operational
- The banner only appears when there are active alerts for your specific route

## API Rate Limits

SEPTA's public APIs don't have strict rate limits, but be respectful:
- Default TRMNL polling interval is recommended
- Don't poll more frequently than every 30-60 seconds

## Resources

- [SEPTA Bus Routes](https://www3.septa.org/VIBusAndTrolley.html)
- [SEPTA TransitView](https://www3.septa.org/transitview)
- [SEPTA API Documentation](https://www3.septa.org/api)
- [TRMNL Plugin Documentation](https://help.usetrmnl.com/en/articles/10513740-custom-plugin-form-builder)
- [TRMNL Design System](https://usetrmnl.com/framework)

## Support

For issues with:
- **This Plugin**: Check the configuration and API responses
- **SEPTA APIs**: Contact SEPTA developer support
- **TRMNL Platform**: Visit [help.usetrmnl.com](https://help.usetrmnl.com)

## License

This plugin is provided as-is for use with TRMNL devices and SEPTA's public APIs.

## Contributing

Improvements and feature suggestions are welcome! Some ideas:
- Multiple stop support
- Route map integration
- Favorite stops
- Custom alert preferences
- Weekend/weekday schedule awareness

---

**Made for TRMNL** | **Powered by SEPTA APIs**

