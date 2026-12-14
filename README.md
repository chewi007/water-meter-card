# Water Meter Card

Early preview **v0.3.0** — a compact, manufacturer-independent Home Assistant dashboard card for water meters. It complements the Energy Dashboard rather than replacing it.

## Features

- Scalable SVG meter, optional animated flow, forward and reverse direction
- Total, daily, monthly and yearly consumption; battery and temperature readings
- Optional collapsible diagnostics and manual refresh
- German and English, theme-aware card, no external dependencies
- Conservative freshness handling: no animation when report time is unknown or stale

## Install via HACS

Add this repository as a custom repository, category Dashboard, then download the card and reload the browser. The repository must be published first. Alternatively copy `water-meter-card.js` to `/config/www/` and register `/local/water-meter-card.js?v=0.3.0` as a JavaScript module under Settings → Dashboards → Resources.

Add a manual dashboard card:

```yaml
type: custom:water-meter-card
entity: sensor.water_usage
```

See [Qalcosonic example](examples/qalcosonic.yaml) for all 14 diagnostic entities. Replace entity IDs with your own.

## Configuration

Only `entity` is required (total volume in m³, L or US gal). Optional keys: `title`, `subtitle`, `flow` (m³/h, L/min, L/h, m³/min), `today`, `month`, `year`, `battery`, `water_temperature`, `external_temperature`, `refresh` (button), `poll_interval` (seconds, default 300), `animation` (default true), `last_report` (ISO timestamp sensor), `alarms` (list of `entity`, `label`, `label_en`). Consumption periods require existing sensors. Click measurements to open Home Assistant details.

## Data freshness

A report timestamp must represent a successful meter reading. Prefer a dedicated timestamp sensor from the reader. If absent, the card attempts to use `last_reported` on the flow state, which may not be exposed or updated in the frontend. The card deliberately does not substitute `last_updated`, which may remain unchanged across identical readings. Unknown timestamps disable animation and prevent a confirmed green status. Reports older than twice the configured interval are stale. A flow report does not independently prove freshness of every diagnostic sensor; the configured timestamp should represent a full successful read. This card is not a safety system or real-time leak alarm. Manual refresh requests a read but does not confirm success.

## Status / roadmap

Preview, not yet tested on a live Home Assistant instance. YAML configuration only. Visual editor, automatic discovery, optional statistics and cost modules are planned. No default HACS listing yet.
