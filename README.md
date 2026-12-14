# Water Meter Card

Early preview **v0.6.0** — a compact, manufacturer-independent Home Assistant dashboard card for water meters. It complements the Energy Dashboard rather than replacing it.

## Preview

<p align="center">
  <img src="docs/card-dark.png" width="310" alt="Water Meter Card, dark theme, measured flow" />
  <img src="docs/card-light.png" width="310" alt="Water Meter Card, light theme, no flow" />
</p>

Screenshots are rendered from the actual card in a standalone browser fixture with demonstration readings, not captured from a live Home Assistant instance.

Expanded diagnostics: 

<img src="docs/card-diagnostics.png" width="310" alt="All fourteen diagnostic states" />

## Project background — Qalcosonic W1

Developed by [Matthias Schneiders](https://matthias-schneiders.com/) for his own Qalcosonic W1 setup using an ESP32 and PN5180 NFC reader with ESPHome. The card itself is manufacturer-independent.

- [Qalcosonic W1: ESPHome, NFC, electronics and Home Assistant integration (German)](https://matthias-schneiders.com/qalcosonic-w1-wasserzaehler-home-assistant/)
- [Custom 3D-printed enclosure: FreeCAD, PETG, assembly and print files (German)](https://matthias-schneiders.com/qalcosonic-w1-gehaeuse-3d-druck/)

## Features

- Scalable SVG meter, optional animated flow, forward and reverse direction
- Total, daily, monthly and yearly consumption; battery and temperature readings
- Optional collapsible diagnostics and manual refresh
- German and English, theme-aware card, no external dependencies
- Visual configuration editor with entity selection and individual diagnostic sensors
- Optional variable water and wastewater costs; optional display sections
- Conservative freshness handling: no animation when report time is unknown or stale

## Install via HACS

Add this repository as a custom repository, category Dashboard, then download the card and reload the browser. The repository must be published first. Alternatively copy `water-meter-card.js` to `/config/www/` and register `/local/water-meter-card.js?v=0.5.0` as a JavaScript module under Settings → Dashboards → Resources.

Edit your dashboard → Add card → search for **Water Meter Card**. Select the total water meter sensor. Related sensors on the same registered device are automatically suggested when unambiguous. Use Auto-fill sensors to fill missing fields on an existing card. Existing manually configured values are preserved. Period helpers on other devices can be selected manually. Existing YAML configurations remain supported.

### Visual editor

The editor now uses native Home Assistant entity pickers with search and type filtering. Native expansion panels and form fields organize the editor, with the meter selector first. A live editor screenshot is still pending.

The editor provides sections for general settings, measurements, display and freshness, diagnostics and optional costs. All eligible same-device alarm sensors are automatically included by default, including all 14 Qalcosonic diagnostics. Removing a sensor disables automatic inclusion so the selection is respected. Known Qalcosonic alarms have German and English labels; custom labels can be edited in YAML. No YAML is required for these settings.

Minimal manual configuration:

```yaml
type: custom:water-meter-card
entity: sensor.water_usage
```

See [Qalcosonic example](examples/qalcosonic.yaml) for all 14 diagnostic entities. Replace entity IDs with your own.

## Configuration

Only `entity` is required (total volume in m³, L or US gal). Optional keys: `title`, `subtitle`, `flow` (m³/h, L/min, L/h, m³/min), `today`, `month`, `year`, `battery`, `water_temperature`, `external_temperature`, `refresh` (button), `poll_interval` (seconds, default 300), `animation` (default true), `last_report` (ISO timestamp sensor), `alarms` (list of `entity`, `label`, `label_en`). Consumption periods require existing sensors. Click measurements to open Home Assistant details.

## Diagnostic states

Home Assistant problem binary sensors report `off` (OK), `on` (ALARM), or unknown/unavailable (Unknown). The card shows the last reported state, not a guarantee of current safety. Four key Qalcosonic indicators are visible in the compact view; expand diagnostics for all sensors. Missing or stale data cannot produce a confirmed green overall status. Set `auto_diagnostics: false` to use only explicitly configured alarms.

## Data freshness

A report timestamp must represent a successful meter reading. Prefer a dedicated timestamp sensor from the reader. If absent, the card attempts to use `last_reported` on the flow state, which may not be exposed or updated in the frontend. The card deliberately does not substitute `last_updated`, which may remain unchanged across identical readings. Unknown timestamps disable animation and prevent a confirmed green status. Reports older than twice the configured interval are stale. A flow report does not independently prove freshness of every diagnostic sensor; the configured timestamp should represent a full successful read. This card is not a safety system or real-time leak alarm. Manual refresh requests a read but does not confirm success.

## Optional display and costs

Set `show_temperatures`, `show_battery`, `show_timestamp`, `show_refresh`, or `show_diagnostics` to `false` to hide the corresponding section. Active configured alarms remain visible even if normal diagnostics are hidden. `show_costs` defaults to `false`; set `water_price` and `sewer_price` per cubic metre to calculate variable costs in EUR, excluding fixed charges. Existing Home Assistant Utility Meter helpers can supply the daily, monthly and yearly sensors. The card does not replace the Energy Dashboard.

## Status / roadmap

Pre-release. Previous browser fixture tests cover card rendering. v0.6.0 adds native picker integration and registry-based discovery; live frontend verification is pending. Live Home Assistant editor integration and update through HACS still need testing. Broader device discovery, optional historical charts and further design refinements remain planned. Not in the default HACS listing.
