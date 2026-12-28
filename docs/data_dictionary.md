# Data Dictionary — EV Charging Stations (2025)

## charging_station.csv

One row per charging site.

| Column | Type | Description |
|---|---|---|
| id | int | Unique station ID (Open Charge Map) |
| name | str | Station name |
| city | str | City name (may be "UNKNOWN") |
| state_province | str | State or province (may be "UNKNOWN") |
| country_code | str | ISO-2 country code (uppercase) |
| latitude | float | WGS84 latitude |
| longitude | float | WGS84 longitude |
| ports | int | Number of charging points at the site |
| power_kw | float | Maximum charging power in kW (empty for 4,660 sites) |
| power_class | str | Class derived from `power_kw`: AC_L1, AC_L2, AC_HIGH, DC_FAST, DC_ULTRA, or UNKNOWN, with the range in the label |
| is_fast_dc | bool | True if `power_kw` >= 50 |

## charging_station_ml.csv

One row per city, state, and country.

| Column | Type | Description |
|---|---|---|
| country_code | str | ISO-2 country code (uppercase) |
| state_province | str | State or province (may be "UNKNOWN") |
| city | str | City name (may be "UNKNOWN") |
| latitude | float | Mean latitude of the sites |
| longitude | float | Mean longitude of the sites |
| station_count | int | Number of charging sites |
| port_count | int | Total number of ports |
| fast_station_count | int | Sites with `is_fast_dc` true |
| fast_port_count | int | Ports at those sites |
| fast_station_share | float | fast_station_count / station_count |
| fast_port_share | float | fast_port_count / port_count (empty when there are no ports) |
| max_power_kw | float | Highest `power_kw` among the sites (empty when no site reports power) |
| median_power_kw | float | Median `power_kw` of the sites (empty when no site reports power) |
| dc_fast_station_count | int | Sites with `power_kw` >= 50 |
| dc_ultra_station_count | int | Sites with `power_kw` >= 150 |
| has_fast_dc | int | 1 if dc_fast_station_count > 0, else 0 |
| has_ultra_dc | int | 1 if dc_ultra_station_count > 0, else 0 |

## country_summary.csv

One row per country.

| Column | Type | Description |
|---|---|---|
| country_code | str | ISO-2 country code (uppercase) |
| country | str | Country name |
| station_count | int | Number of charging sites |
| port_count | int | Total number of ports |
| fast_station_share | float | fast_station_count / station_count |
| fast_port_share | float | fast_port_count / port_count |

## world_summary.csv

One row per country, with extra power and fast-charging columns.

| Column | Type | Description |
|---|---|---|
| country_code | str | ISO-2 country code (uppercase) |
| country | str | Country name |
| station_count | int | Number of charging sites |
| port_count | int | Total number of ports |
| fast_station_count | int | Sites with `is_fast_dc` true |
| fast_port_count | int | Ports at those sites |
| fast_station_share | float | fast_station_count / station_count |
| fast_port_share | float | fast_port_count / port_count |
| max_power_kw | float | Highest `power_kw` among the sites |
| median_power_kw | float | Median `power_kw` of the sites |
| dc_fast_station_count | int | Sites with `power_kw` >= 50 |
| dc_ultra_station_count | int | Sites with `power_kw` >= 150 |

## ev_models.csv

One row per EV model.

| Column | Type | Description |
|---|---|---|
| make | str | Manufacturer |
| model | str | Model name |
| market_regions | str | Regions where the model is sold |
| powertrain | str | Powertrain type (BEV for every row) |
| first_year | int | First model year |
| body_style | str | Body style, such as Sedan or SUV |
| origin_country | str | Manufacturer country |
| age_2025 | int | 2025 minus first_year |
