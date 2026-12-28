# ⚡ Global EV Charging Stations (2025)  
**Author:** [Tarek Masryo](https://github.com/tarekmasryo) · [Kaggle](https://www.kaggle.com/datasets/tarekmasryo/global-ev-charging-stations)  

---

## TL;DR

> Global EV charging snapshot: **242,417 sites** across **121 countries**, with standardized columns for direct use.  
>  
> - Full global dataset (`data/charging_station.csv`)  
> - ML-ready compact file (`data/charging_station_ml.csv`)  
> - Country & world roll-ups (`data/country_summary.csv`, `data/world_summary.csv`)  
> - EV models companion file (`data/ev_models.csv`)  

---

## 🌍 Why this dataset exists
EV charging data is usually fragmented and inconsistent across sources.  
This dataset consolidates everything into a **single, clean, analysis-ready bundle** to explore coverage, ports, and fast-DC availability worldwide.

---

## 📦 What’s inside

### Main file — `data/charging_station.csv`  
One row per charging site (**11 columns**):  

- `id` (int): OCM unique site ID  
- `name` (str): site name  
- `city` (str) — may be “UNKNOWN”  
- `country_code` (ISO-2)  
- `state_province` (str) — may be “UNKNOWN”  
- `latitude`, `longitude` (float, WGS84)  
- `ports` (int): number of charging points  
- `power_kw` (float): maximum site power (kW)  
- `power_class` (str): derived from `power_kw` thresholds  
- `is_fast_dc` (bool): `true` if `power_kw ≥ 50`  

### ML-ready file — `data/charging_station_ml.csv`  
One row per city, state, and country (**58,642 rows × 17 columns**), with site and port counts, fast-charging shares, power stats, and fast/ultra flags.  

### Helper files
- `data/country_summary.csv` — per-country site and port counts, with fast-charging shares  
- `data/world_summary.csv` — per-country roll-up with extra power and fast/ultra counts  

### Companion file
- `data/ev_models.csv` — EV models (make, model, market regions, powertrain, first year, body style, origin country, age in 2025)  

---

## 🔎 Key Statistics

* **Fast-DC share (≥50 kW):** ~21% of sites  
* **Ports per site:** median **1**, mean **1.96**, max **503**  
* **Max power (kW):** median **11**, mean **31.0**, max **1,000** (without one invalid record, listed below)  
* **Top countries by site count:**  
  **US** 82,138 • **GB** 26,825 • **DE** 23,373 • **ES** 17,825 • **CA** 16,490 • **FR** 13,820 • **IT** 10,354 • **NL** 8,091 • **SE** 4,953 • **NO** 4,790  

---

## ⚠️ Known data issues

A few values need filtering before you compute port or power statistics:

- One site has a negative port count (`-4`) and 14 sites have zero ports.
- One site lists `power_kw` as 1,000,000 (`id` 311284). Without it, the mean is 31.0 kW and the maximum is 1,000 kW.
- `power_kw` is missing for 4,660 sites, which have `power_class` set to `UNKNOWN`.

---

## 🔧 How it was built
- Collected per-country via the **Open Charge Map API** (`/v3/poi`)  
- Deduplicated by unique `id`  
- Dropped rows with invalid coordinates; validated lat/lon ranges  
- Derived fields: `power_class`, `is_fast_dc`  
- Generated helper roll-ups for countries and global coverage  

---

## 🪪 License
Contains data © Open Charge Map contributors (CC BY 4.0).  
Processed and released by Tarek Masryo (© 2025) under CC BY 4.0 International.

 

---

## 💡 Inspiration / Use Cases
- Benchmark EV infrastructure by country or city  
- Map global coverage and fast-DC availability  
- Train clustering or forecasting models using ML-ready file  
- Build dashboards and visualizations (Streamlit, Plotly, Mapbox)  
- Combine with `data/ev_models.csv` to study **supply vs demand**  

---

## 🚀 Quick start (pandas)
```python
import pandas as pd

df = pd.read_csv("data/charging_station.csv")
print(df.shape)

# Top 15 countries by number of sites
top15 = (df.groupby("country_code")["id"].count()
           .sort_values(ascending=False).head(15))
print(top15)

# Share of fast-DC sites (≥50 kW)
fast_dc_share = (df["is_fast_dc"]).mean()
print("Fast-DC share:", round(fast_dc_share, 3))
```

---

## Related Repositories
- 📊 [EV Charging Dashboard](https://github.com/tarekmasryo/ev-charging-dashboard)

---

## ✅ Data integrity

Run these before you publish updates:

```bash
python scripts/validate_dataset.py --data-dir data
python scripts/make_checksums.py --check
```

If you modify any file under `data/`, refresh the checksum file:

```bash
python scripts/make_checksums.py
```

