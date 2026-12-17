# Pond Control for Home Assistant

Home Assistant plans pond equipment operation and requests filter cleaning. A separate Raspberry Pi handles the Nexus relay sequence. This repository contains the Home Assistant side of the installation, with private addresses and notification targets removed.

**Lighting is awaiting a physical relay check.** The live automation is disabled. The public YAML uses `switch.pond_lights_unassigned`. Leave it unassigned until the wiring and relay are identified.

## Dashboard

| Tab | What it shows |
| --- | --- |
| What's happening | Lighting status and manual switch when available, water temperature, filter and feeder connectivity, Nexus status, equipment decisions, actual switches and history graphs |
| Settings | Lighting enable and times, UV and aeration schedule, pump schedule and speeds, sensor references and automatic output permissions |

## Files and dependencies

| File | Contents |
| --- | --- |
| [Pond control](packages/pond_control.yaml) | 25 helpers, six template entities, the Apply enabled plans automation and the manual starting-settings script |
| [Lighting](packages/pond_lighting.yaml) | Two adjustable time helpers and the existing Pond - Lights On/Off automation |
| [Nexus](packages/pond_nexus.yaml) | Five REST sensors, four POST commands and the start/stop scripts |
| [Monitoring](packages/pond_monitoring.yaml) | Feeder disconnect counter, two-hour feeder warning and 15-minute Pi warning |
| [Dashboard](dashboards/pond_control.yaml) | Both views in one dashboard |
| [Shared timestamp](examples/shared_helper.yaml) | Fallback definition for input_datetime.last_action_run if it does not already exist |
| [Optional mains restart](examples/pond_mains_restart.yaml) | Turns on pond mains 19 minutes after HA starts. Omit unless automatic re-energisation is intended. |

## Installation

1. Back up Home Assistant. Check for existing helper names, scripts and automation IDs. If you already have the UI versions, keep one copy of each. The lighting times were created in the UI on the original system and are provided as YAML here for new installations.
2. Enable packages under the existing `homeassistant` section of configuration.yaml. Merge the key into your existing configuration.

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. Copy the required files from `packages/` into your HA packages directory. Include the shared timestamp example only if missing. Keep the mains restart example separate. For commissioning, keep the automation outputs isolated and add `initial_state: false` beside the automation IDs before loading. Remove that override after testing so HA can remember enabled states across restarts.
4. Merge [the six endpoint examples](examples/secrets.yaml.example) into your private secrets.yaml. Replace the host and port with your Pi's details. Confirm the endpoint paths against the installed Pi software. Choose one cleaning scheduler to prevent duplicate runs. HA can request a clean at noon even when the equipment permission toggles are off.
5. Map the entities below throughout the files. Check configuration in Developer Tools, restart HA and verify each input in States. Confirm that the lighting automation entity ID is `automation.pond_lights` or replace that ID in the dashboard and automation. A new installation may generate a different ID from the alias.
6. Create a dedicated dashboard under Settings → Dashboards. Open that dashboard's raw configuration editor and paste the dashboard YAML. Replacing an existing dashboard's entire configuration would remove its other views.
7. Set the times and thresholds below. Verify the displayed plans and relay mapping before allowing any automatic output. Test the cleaning interlock with the UV isolated.

### Entity mapping

| Function | Source entities or replacements |
| --- | --- |
| Filter water and power | `sensor.pond_mains_air_temperature` measures water despite its name. Power uses `sensor.pond_mains_electric_consumption_w`. |
| Supplies and outputs | `switch.pond_mains`, `switch.pond_waterfall`, `switch.pond_double_switch_2_2_2_3` for UV and `switch.pond_double_switch_2_2_3` for bottom air |
| Connectivity | Configure Ping entities for `binary_sensor.pond_pond_filter_rpi` and `binary_sensor.pond_feeder_online`. Replace `notify.notify` with the desired notification action. |
| Environment | `sun.sun`, `zone.home`, `alarm_control_panel.alarmo`, `weather.forecast_home`, `sensor.season` and `sensor.pirateweather_temperature` |
| Optional hardware | Settings accepts a pump speed number entity, UV flow binary sensor and dissolved oxygen sensor in mg/L. Leave unverified inputs unset. |

## Operating settings

- **Lighting** — Set morning start to 06:30 and evening end to 22:00. The time helpers retain edits. With automation enabled, the light is requested only when someone is home, the sun is below the horizon and the clock is inside that interval. A sunrise before 06:30 skips morning lighting. Arrival after sunset turns it on before 22:00. Departure of the last person, sunrise or 22:00 turns it off. Manual changes last until the next trigger. Disabling automation leaves manual control available and does not force the relay off. Replace the lighting placeholder in both files only after the relay check.
- **UV** — Set the schedule to 00:00–06:00 and enable the schedule and UV permission. The original starting-settings script resets UV to **08:00–20:00**. Reapply overnight times after running it. Filtration must report ready for two minutes. Without a flow sensor this checks equipment status only.
- **Pump** — Winter speed is set manually at 20%. The plan uses 10°C and 16°C thresholds, a 00:00–06:00 boost window and 20/60/80% profiles. Automatic speed control starts disabled.
- **Bottom air** — Warm-water setting 22°C, four hours before sunrise. Oxygen start/stop settings are 6 and 7 mg/L when a suitable sensor is configured.
- **Waterfall** — Checks daylight, occupancy, alarm, Pi connectivity and outdoor temperature. Stops at 10°C or below and requires water above 11°C to restart.
- **Cleaning** — The noon check uses 10 days in winter, four in spring/autumn and two in summer, with outside temperature above 1°C. The manual start script sends an event through the same UV shutdown checks. The stop script calls the Pi cancellation endpoint.

## Template reference

The main automation reads four plan sensors and the readiness binary sensor. The sixth template reports water freshness to the dashboard. Helper names below omit the common `pond_control_` prefix.

| Template | Inputs |
| --- | --- |
| `binary_sensor.pond_control_uv_filtration_ready` | Mains, Pi, Nexus running and alarm |
| `sensor.pond_control_uv_plan` | uv_season, uv_start, uv_end, nexus_start_hold_until, uv_flow, uv_flow_age and filtration readiness |
| `sensor.pond_control_pump_plan` | temp_age, pump_start, pump_end, pump_cold, pump_warm, heavy_feed |
| `sensor.pond_control_air_plan` | temp_age, oxygen, air_do_off, air_do_on, air_warm, air_pre_dawn |
| `sensor.pond_control_waterfall_plan` | temp_age and environmental inputs |
| `sensor.pond_control_water_reading` | temp_age and the filter temperature sensor |

The automation directly uses live_uv, live_pump, live_air, live_fall, nexus_start_hold_until, pump_speed, pump_low, pump_normal, pump_boost and the shared last_action_run timestamp.

[MIT licence](LICENSE)
