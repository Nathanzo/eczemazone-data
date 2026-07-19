# EczemaZone Flare-Risk Dataset

A daily **eczema flare-risk snapshot for 5,000 US cities**, with the environmental driver behind each city's risk and the weather and air-quality conditions that produced it.

Maintained by [EczemaZone](https://eczemazone.app), a free daily eczema flare-risk forecast. See the [methodology](https://eczemazone.app/methodology) for how flare risk is scored.

## Files

### `cities-flare-risk.csv` (5,000 rows)

One row per city.

| Column | Description |
|---|---|
| `name`, `slug` | City name and the URL slug used on eczemazone.app |
| `state`, `state_name` | US state (postal code and full name) |
| `lat`, `lng` | City coordinate |
| `population` | Population |
| `flare_score` | Eczema flare-risk score for the snapshot day (higher = worse) |
| `primary_driver` | Dominant driver: `coldDry`, `hotHumid`, `pollution`, `pollen`, or `uv` |
| `temp_c` | Temperature (°C) |
| `relative_humidity` | Relative humidity (%) |
| `uv_index` | UV index |
| `pm25` | Fine particulate matter PM2.5 (µg/m³) |
| `snapshot_date` | Date of this snapshot |

The `flare_score`, `primary_driver`, condition, and `snapshot_date` columns are a **daily snapshot** and change over time; the identity columns (name, location, population) are stable.

## Sources & attribution

- **Weather, UV, and air quality:** Open-Meteo (CC BY 4.0).
- Place identifiers and geography derived from public sources.

The flare-risk score and the driver attribution are EczemaZone's own synthesis. This derived dataset is released under CC BY 4.0.

## License

Creative Commons Attribution 4.0 International (CC BY 4.0). See `LICENSE`.

## Citation

> EczemaZone (2026). EczemaZone Flare-Risk Dataset. https://eczemazone.app
