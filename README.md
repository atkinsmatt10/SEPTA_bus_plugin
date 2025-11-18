# Transit Arrivals Plugin for TRMNL

A TRMNL plugin that displays real-time transit arrival information using the Transit App API. Originally built for SEPTA but works with any transit system supported by Transit App.

## 📁 Plugin Files

- **`plugin_config.yaml`** - Main plugin configuration (strategy, polling URL, API key)
- **`custom_fields.yaml`** - Custom form fields for user input (stop ID, stop name, network ID)
- **`markup.html`** - Display template for the TRMNL device using Framework v2
- **`README.md`** - This documentation

## Features

- 📍 **Real-time Arrivals**: Shows the next 3 departures at your configured stop
- 🌍 **Universal Transit Support**: Works with any transit system in Transit App's network
- ⚠️ **Service Alerts**: Displays active alerts for routes serving your stop
- 🕐 **Accurate Times**: Shows departure times in your local timezone (EST/EDT)
- 📊 **Visual Status**: Color-coded emphasis bars show delayed buses at a glance
- 🏷️ **Clear Labels**: Easy-to-read labels show "X min early" or "X min late"
- 🎨 **TRMNL Framework v2**: Built with official framework best practices for e-ink optimization

## Setup Instructions

### 1. Get Your Transit App API Key

1. Visit the [Transit App Developer Portal](https://transitapp.com/developers)
2. Sign up for an API key (free for personal use)
3. Copy your API key - you'll need it for configuration

### 2. Find Your Stop Information

You need three pieces of information:

#### A. Global Stop ID
Format: `SEPTAB:92652` (feed_id:stop_id)

**How to find it:**
1. Use the Transit App API endpoint:
   ```
   https://external.transitapp.com/v3/public/nearby_stops?lat=YOUR_LAT&lon=YOUR_LON&max_distance=150&locale=en
   ```
2. Replace `YOUR_LAT` and `YOUR_LON` with your coordinates
3. Add header: `apiKey: YOUR_API_KEY`
4. Find your stop in the results and copy the `global_stop_id`

#### B. Stop Name (Friendly)
Example: `22nd & Fitzwater`

This is what displays on your screen. You can name it whatever you want.

#### C. Network ID
Format: `SEPTA|Philadelphia`

This is returned in the `route_network_name` or `route_network_id` from the API response.

### 3. Create the Plugin in TRMNL

1. Log in to your TRMNL account at [usetrmnl.com](https://usetrmnl.com)
2. Navigate to **Plugins** → **Private Plugins**
3. Click **Create New Plugin**
4. Give your plugin a name (e.g., "Transit Arrivals")

### 4. Configure Plugin Settings

In the TRMNL plugin builder, you'll enter configuration in **two separate sections**:

#### A. Main Plugin Configuration
Copy the contents of `plugin_config.yaml` into the main plugin settings:

```yaml
strategy: polling
polling_url: https://external.transitapp.com/v3/public/stop_departures?global_stop_id={{ stop_id }}&max_num_departures=10&should_update_realtime=true&locale=en

polling_headers: apiKey=YOUR_API_KEY_HERE
```

**Important**: Replace `YOUR_API_KEY_HERE` with your actual Transit App API key!

#### B. Custom Fields Configuration
Copy the contents of `custom_fields.yaml` into the **Custom Fields** section:

This defines three user-facing fields:
- **Global Stop ID**: The Transit App stop identifier
- **Stop Name**: Friendly name for display
- **Network ID**: The transit network identifier

**Important**: The custom fields YAML goes in the "Custom Fields" section of TRMNL, NOT in the main configuration!

### 5. Add the Markup Template

Copy the contents of `markup.html` into the Markup Editor section.

### 6. Configure Your Plugin Instance

Once saved, you can configure an instance of the plugin:

1. **Global Stop ID**: Enter your stop ID (e.g., `SEPTAB:92652`)
2. **Stop Name**: Enter a friendly name (e.g., `22nd & Fitzwater`)
3. **Network ID**: Enter the network ID (e.g., `SEPTA|Philadelphia`)

## Transit App API Endpoints Used

This plugin leverages the following Transit App API v3 endpoints:

### Stop Departures API
```
https://external.transitapp.com/v3/public/stop_departures
```

**Parameters**:
- `global_stop_id` - The global stop identifier (e.g., "SEPTAB:92652")
- `max_num_departures` - Number of departures per route (default: 10)
- `should_update_realtime` - Enable real-time updates (default: true)
- `locale` - Language code (default: en)

**Headers**:
- `apiKey` - Your Transit App API key

**Response**: JSON object with:
- `route_departures` - Array of routes serving this stop
  - `route_short_name` - Route number/letter
  - `route_long_name` - Full route name
  - `route_color` - Hex color code
  - `alerts` - Array of active alerts
  - `itineraries` - Direction/destination groups
    - `headsign` - Where the bus/train is going
    - `schedule_items` - Individual departures
      - `departure_time` - UNIX timestamp
      - `scheduled_departure_time` - Original scheduled time
      - `is_real_time` - Whether this is live tracked
      - `is_cancelled` - If departure is cancelled

## Display Features

### Visual Status Indicators

**Emphasis Bars** (left side of each item):
- No bar: On time or early
- Light bar: 1-5 minutes late
- Medium bar: 5-10 minutes late
- Dark bar: 10+ minutes late

**Status Labels**:
- `X min early` - Inverted label (filled background)
- `X min late` - Outlined label (1-10 min) or inverted (10+ min)

### Information Shown

For each departure:
- **Route & Destination**: "Route 7 • 33rd-Dauphin"
- **Alert Status**: "Sinkhole • Real-time" or "No alerts • Real-time"
- **Departure Time**: In local timezone (e.g., "11:40am")
- **Delay Status**: Clear label showing how early/late

### TRMNL Framework v2 Components

This plugin uses official TRMNL Framework v2:
- `layout` and `columns` for structure
- `item` component with `meta` and `content` sections
- `label` variants for status indicators
- `title`, `description`, `value` elements
- `flex` and `gap` utilities for spacing
- `data-overflow-max-height` for automatic content limiting
- `data-pixel-perfect` for crisp e-ink rendering

## Customization

### Adjust Number of Departures Shown

In `markup.html`, find this line:
```liquid
{% assign max_departures = 3 %}
```

Change `3` to show more or fewer departures.

### Modify Delay Thresholds

To change when emphasis bars appear, edit these values:
```liquid
{% if delay_minutes > 10 %}
  {% assign emphasis_class = "item--emphasis-3" %}
{% elsif delay_minutes > 5 %}
  {% assign emphasis_class = "item--emphasis-2" %}
{% elsif delay_minutes > 0 %}
  {% assign emphasis_class = "item--emphasis-1" %}
{% endif %}
```

### Change Stop Name Display

The stop name is set in your custom fields. Update it anytime in the plugin instance settings - no code changes needed!

## Troubleshooting

### No Data Displayed

1. **Verify API Key**: Make sure your Transit App API key is valid
2. **Check Stop ID**: Ensure your `global_stop_id` is correct (format: `FEED:STOPID`)
3. **Network ID**: Verify the network ID matches the format from the API
4. **Force Refresh**: Click "Force Refresh" in TRMNL to fetch new data

### Incorrect Times

- Times are automatically converted to your TRMNL account timezone
- Check your TRMNL account timezone setting if times seem off
- Transit App provides scheduled times + real-time updates when available

### No Alerts Displayed

- Alerts are route-specific from the Transit API
- If "No alerts" shows, there are no active service alerts
- Check the Transit App directly to verify alerts

### API Errors

**"No departures found"**:
- Your `global_stop_id` may be incorrect
- The stop may not have service at the current time
- Check the API response in debug logs

**"Invalid request"**:
- Check your API key is correct
- Verify the `network_id` format (should include pipe: `|`)

## Finding Your Information

### Using Terminal/Command Line

```bash
# Find nearby stops (replace with your coordinates)
curl -X GET "https://external.transitapp.com/v3/public/nearby_stops?lat=39.9436&lon=-75.1789&max_distance=150&locale=en" \
  -H "apiKey: YOUR_API_KEY"

# Get departures for a stop
curl -X GET "https://external.transitapp.com/v3/public/stop_departures?global_stop_id=SEPTAB:92652&max_num_departures=10&should_update_realtime=true&locale=en" \
  -H "apiKey: YOUR_API_KEY"
```

### API Response Example

From `nearby_stops`:
```json
{
  "stops": [
    {
      "global_stop_id": "SEPTAB:92652",
      "stop_name": "22nd St / Fitzwater St",
      "stop_lat": 39.94336,
      "stop_lon": -75.17889,
      "distance": 25
    }
  ]
}
```

From `stop_departures`, get the `route_network_name`:
```json
{
  "route_departures": [
    {
      "route_network_name": "SEPTA",
      "route_network_id": "SEPTA|Philadelphia"
    }
  ]
}
```

## API Rate Limits

- Transit App API has rate limits - check your plan
- Default TRMNL polling interval (15 minutes) is recommended
- Don't poll more frequently than necessary

## Resources

- [Transit App API Documentation](https://transitapp.com/developers)
- [TRMNL Plugin Documentation](https://help.usetrmnl.com/en/articles/9510536-private-plugins)
- [TRMNL Framework v2 Docs](https://usetrmnl.com/framework)
- [Transit App](https://transitapp.com/)

## Support

For issues with:
- **This Plugin**: Check the configuration and API responses
- **Transit App API**: Contact Transit App developer support
- **TRMNL Platform**: Visit [help.usetrmnl.com](https://help.usetrmnl.com)

## Supported Transit Systems

This plugin works with any transit system available in Transit App, including:
- SEPTA (Philadelphia)
- MTA (New York)
- CTA (Chicago)
- MBTA (Boston)
- And hundreds more worldwide!

## License

This plugin is provided as-is for use with TRMNL devices and Transit App's public API.

## Contributing

Improvements and feature suggestions are welcome! Some ideas:
- Multiple stop support
- Route filtering
- Favorite stops
- Accessibility information
- Bike rack availability

---

**Made for TRMNL** | **Powered by Transit App API**
