# ESP32-S3 4" Weather Display Panel

A custom weather and home automation display panel built with ESPHome and LVGL, designed to show real-time weather information, solar power production, battery status, and home energy consumption.

## Hardware Requirements

### Main Components
- **ESP32-S3 DevKit** (ESP32-S3-DevKitC-1)
  - Variant: ESP32-S3
  - Flash: 16MB
  - Framework: ESP-IDF

- **4-inch Touch Display**
  - Resolution: 480x480 pixels
  - Interface: SPI
  - Touchscreen: GT911 (I2C)

### Display Connections
The display uses SPI for the LCD and I2C for the touch controller. Refer to your specific display module's pinout for exact connections.

## Features

### Weather Display
- **Current Conditions**
  - Live temperature and humidity from outdoor sensor
  - Weather condition text with dynamic font sizing
  - Today's rain forecast (visual dots indicator)

- **5-Day Forecast**
  - Daily temperature forecasts
  - Rain prediction indicators (visual dots, 2mm per dot)
  - Day labels (automatically updated)

### Power Monitoring
- **Grid Power**: Import/Export monitoring with color-coded status
- **Home Consumption**: Real-time power usage
- **Solar Production**: Combined output from multiple sources (SolarEdge + Deye inverters)
- **Battery Status**: 
  - State of Charge (SoC) with dynamic icon
  - Charge/discharge current with directional arrows
  - Color-coded status indicators

### Additional Features
- **Hot Water Temperature**: Visual indicator with color-coded status
- **Notification Area**: Three-line notification display (Hungarian language support)
- **Touch Controls**: Boot screen dismissal
- **Auto-dimming**: Time-based brightness control (80% daytime, 10% nighttime)

## Software Requirements

### ESPHome
- ESPHome 2023.x or later
- LVGL component
- Home Assistant integration

### Home Assistant
- Buienradar weather integration
- Template sensors for forecast data (included in `ha-templates.yaml`)
- Required sensors:
  - `sensor.th_buiten_62a9_temperature` (outdoor temperature)
  - `sensor.th_buiten_62a9_humidity` (outdoor humidity)
  - `sensor.house_active_power` (grid power)
  - `sensor.deye15kmodbus_deye15k_load_totalpower` (home consumption)
  - `sensor.deye15kmodbus_deye15k_battery_soc` (battery state of charge)
  - `sensor.deye15kmodbus_deye15k_battery_current` (battery current)
  - `sensor.solaredge_ac_power` (SolarEdge solar production)
  - `sensor.deye15kmodbus_deye15k_pv1_power` (Deye PV1 power)
  - `sensor.deye15kmodbus_deye15k_pv2_power` (Deye PV2 power)
  - `water_heater.water_heater` (hot water temperature)
  - `weather.buienradar` (weather forecast)

## Installation

### 1. Setup Secrets
This repository root **is** the ESPHome configuration directory, so create
`secrets.yaml` here, next to `custom.yaml`. It is gitignored. These are the
four keys the configs actually reference:

```yaml
wifi_ssid: "YourWiFiSSID"
wifi_password: "YourWiFiPassword"
api_key: "your-esphome-api-encryption-key"
camera_snap_url: "http://homeassistant.local:8123/api/camera_proxy/camera.your_camera"
```

`ota_password` is not used: `ota:` authenticates with the same `api:` encryption
key, which is why ESPHome warns about keeping a password as well.

### 2. Home Assistant Template Sensors
Add the template sensors to your Home Assistant configuration:

1. Copy `packages/WAVESHARE4INCH/ha-templates.yaml` to your Home Assistant packages folder
2. Ensure packages are enabled in `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. Restart Home Assistant

The template file creates the following sensors:
- `sensor.buirdr_rain_today` through `sensor.buirdr_rain_day_5`
- `sensor.buirdr_temp_max_today` through `sensor.buirdr_temp_max_day_5`
- `sensor.buirdr_temp_min_today` through `sensor.buirdr_temp_min_day_5`
- `sensor.buirdr_weather_condition_text`

### 3. Customize Configuration
Edit the configuration files to match your setup:

- **Your device**: `custom.yaml`
  - The file you build and flash. It is a complete single-file config.

- **Network Settings**: `packages/WAVESHARE4INCH/display/network.yaml`
  - Update static IP address
  - Configure WiFi credentials (uses secrets.yaml)

- **Sensor Entity IDs**: `packages/WAVESHARE4INCH/display/sensors.yaml`
  - Update entity IDs to match your Home Assistant sensors

- **Display Settings**: `packages/WAVESHARE4INCH/display/base.yaml`
  - Adjust brightness levels
  - Configure dimming schedule

### 4. Flash the ESP32
```bash
esphome run custom.yaml
```

Or use the ESPHome Dashboard to upload the configuration.

## Project Structure

The repo root doubles as the ESPHome configuration directory, so only
`custom.yaml` sits at the top: the dashboard treats every `.yaml` in this
directory as a device, which is why the reference config and the Home
Assistant templates live one level down.

Font and image paths throughout are written as
`packages/WAVESHARE4INCH/display/...` because ESPHome resolves them against
the **main** configuration file's directory, not the file that declares them.
Moving `custom.yaml` elsewhere therefore breaks them.

```
.
├── custom.yaml                          # ESPHome entry point for ha-panel-3
├── secrets.yaml                         # credentials (gitignored)
├── README.md
└── packages/
    └── WAVESHARE4INCH/
        ├── display/                     # modular components, merged by packages:
        │   ├── base.yaml                # substitutions, esphome, esp32, psram, logger
        │   ├── network.yaml             # wifi, api, ota, captive_portal
        │   ├── hardware.yaml            # i2c, spi, st7701s, touchscreen, output, light
        │   ├── lvgl_base.yaml           # LVGL theme, styles, page list
        │   ├── fonts.yaml               # font definitions
        │   ├── images.yaml              # image definitions
        │   ├── sensors.yaml             # globals, number, sensor
        │   ├── text_sensors.yaml        # text_sensor
        │   ├── binary_sensors.yaml      # binary_sensor
        │   ├── scripts.yaml             # script, time, interval
        │   ├── pages/                   # weather, lights_3x3, wled, heating,
        │   │                            #   rgbw_light, buttons, camera
        │   ├── fonts/                   # TTF files (only materialdesignicons
        │   │                            #   and Nunito-SemiBold are referenced)
        │   └── images/                  # PNG backgrounds
        ├── EXAMPLE_CODE.yaml            # complete single-file config, as a reference
        └── ha-templates.yaml            # Home Assistant template sensors
```

`display/display.yaml` merges those component files through `packages:`, so it
can serve as the entry point instead of `custom.yaml`. `custom.yaml` is
currently self-contained and does not include it.

## Configuration

### Display Brightness
The display automatically adjusts brightness based on time:
- **8 AM - 10 PM**: 80% brightness (daytime)
- **10 PM - 8 AM**: 10% brightness (nighttime)
- Touch the screen to temporarily boost to 100%

Edit times in `packages/WAVESHARE4INCH/display/base.yaml`:
```yaml
display_dim_start_hour: "8"
display_dim_end_hour: "22"
```

### Fonts
The project includes:
- **Roboto** (24px, 40px, 90px): Numbers and main text
- **Nunito SemiBold** (24px): Notification text with Hungarian character support
- **Material Design Icons**: Weather and status icons

### Rain Indicators
Rain forecast is displayed as dots:
- Each dot = 2mm of rain
- Maximum 5 dots (10mm+)
- Blue dots indicate expected rain
- Gray dots indicate no rain

## Customization

### Adding More Sensors
1. Add sensor definitions in `display/sensors.yaml`
2. Create UI elements in `display/pages/weather_page.yaml`
3. Link sensors to UI with `on_value` triggers

### Changing Colors
Color codes are in hexadecimal format (0xRRGGBB):
- Green (`0x00FF00`): Good/charging
- Yellow (`0xFFFF00`): Warning/medium
- Orange (`0xFFA500`): High
- Red (`0xFF0000`): Critical/discharging
- Blue (`0x6699FF`): Cool/rain/import

### Language Support
The notification area includes Hungarian character support. To add other languages:
1. Update the glyph string in `display/fonts.yaml` for Nunito font
2. Add required characters to the `glyphs:` parameter

## Troubleshooting

### Display Not Showing
- Check SPI connections
- Verify power supply (ESP32-S3 requires stable 5V)
- Check ESPHome logs for initialization errors

### Touch Not Working
- Verify I2C connections for GT911
- Check pull-up resistors on I2C lines

### Sensors Showing "---"
- Verify Home Assistant connection (API)
- Check sensor entity IDs in `display/sensors.yaml`
- Ensure sensors exist in Home Assistant

### Boot Screen Not Hiding
- Check Home Assistant API connection
- Verify `on_client_connected` trigger in `network.yaml`

## Credits

- Built with [ESPHome](https://esphome.io/)
- UI powered by [LVGL](https://lvgl.io/)
- Weather data from [Buienradar](https://www.buienradar.nl/)
- Icons from [Material Design Icons](https://materialdesignicons.com/)
- Fonts: Roboto (Google), Nunito (Vernon Adams)

## License

This project is provided as-is for personal use and modification.
