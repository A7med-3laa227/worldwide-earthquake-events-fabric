<div align="center">

# Worldwide Earthquake Events API — Microsoft Fabric Medallion Pipeline & Power BI Dashboard

![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-0078D4?style=flat-square)
![PySpark](https://img.shields.io/badge/PySpark-EC6603?style=flat-square)
![Power_BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square)
![USGS_API](https://img.shields.io/badge/USGS_API-GeoJSON-blue?style=flat-square)
![License_MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

An end-to-end data engineering project that ingests worldwide earthquake events from the
**USGS Earthquake Catalog API** into **Microsoft Fabric**, processes them through a
**Bronze → Silver → Gold medallion architecture** with PySpark notebooks, enriches them with
geospatial data, and visualizes the results in an interactive **Power BI dashboard**.

![Earthquake Dashboard](dashboard/Earthquake%20Dashboard.jpg)

</div>

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Fabric Workspace Structure](#fabric-workspace-structure)
- [Notebooks](#notebooks)
- [Dashboard and Key Insights](#dashboard-and-key-insights)
- [Tech Stack](#tech-stack)
- [How to Run](#how-to-run)
- [Project Structure](#project-structure)
- [Limitations and Next Steps](#limitations-and-next-steps)
- [Author](#author)

## Overview

Every day, the USGS publishes thousands of earthquake events worldwide in GeoJSON format.
This project builds a complete analytics pipeline around that feed:

1. **Ingest** raw GeoJSON events from the USGS API (Bronze).
2. **Clean and flatten** the nested GeoJSON into a typed table (Silver).
3. **Enrich** the data with country codes (reverse geocoding) and a significance classification (Gold).
4. **Model and visualize** the gold layer in Power BI — KPIs, a world map, and distribution charts.

## Architecture

```mermaid
flowchart LR
    A[USGS Earthquake API - GeoJSON] --> B[01 Bronze Notebook]
    B --> C[(OneLake - earthquakes_lakehouse)]
    C --> D[02 Silver Notebook]
    D --> E[(earthquake_events_silver)]
    E --> F[03 Gold Notebook - reverse-geocoder UDF]
    F --> G[(earthquake_events_gold)]
    G --> H[model_gold Semantic Model]
    H --> I[Power BI Dashboard - Earthquake Overview]
```

## Fabric Workspace Structure

The `Earthquake Project` workspace is organized into three folders:

| Folder | Items |
| --- | --- |
| `01 - Processing` | `01 … Bronze Layer Processing` (Notebook), `02 … Silver Layer Processing` (Notebook), `03 … Gold Layer Processing` (Notebook), `earthquake_env` (Environment) |
| `02 - Data and Semantic Models` | `earthquakes_lakehouse` (Lakehouse + SQL analytics endpoint), `model_silver`, `model_gold` |
| `03 - Reporting` | `Earthquake Dashboard` (Report) |

## Notebooks

| # | Notebook | Purpose | Input → Output |
| --- | --- | --- | --- |
| 01 | Bronze Layer Processing | Fetches the last 7 days of events (`today-7` → `today-1`) from `https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson…` with `requests` and saves the raw `features` array as JSON | USGS API → `Files/{start_date}_earthquake_data.json` in the lakehouse |
| 02 | Silver Layer Processing | Flattens the GeoJSON (`geometry.coordinates` → longitude / latitude / elevation, `properties.*` → title, place, sig, mag, magType, time, updated) and converts epoch-millis `time`/`updated` columns to timestamps | Bronze JSON file → `earthquake_events_silver` table (append) |
| 03 | Gold Layer Processing | Enriches the silver data: adds `country_code` via a `reverse_geocoder` PySpark UDF (library installed in the `earthquake_env` Fabric environment) and `sig_class` — Low (`sig < 100`), Moderate (`100 ≤ sig < 500`), High (`sig ≥ 500`) | `earthquake_events_silver` (`time > start_date`) → `earthquake_events_gold` table (append) |

> The notebook copies in this repository have cell outputs stripped; the processing code is unchanged from the notebooks executed in Microsoft Fabric.

## Dashboard and Key Insights

**Report:** `Earthquake Dashboard` · **Page:** `Earthquake Overview` (built on the `model_gold` semantic model)

| KPI | Value |
| --- | --- |
| Total earthquake events | **4,588** |
| Average magnitude | **1.92** |
| Maximum magnitude | **7.40** |
| Countries represented | **40** |

Key findings:

- **United States dominates** — 3,732 of the 4,588 events (~81%), followed by Russia (498).
- **Local magnitude (`ml`) is the most common magnitude type**, with 3,312 events (~72%), followed by `md` (872) and `mb` (332).
- The **scatter plot (magnitude over time, bubble size = significance)** shows most events are small, with a few large-magnitude outliers standing out clearly.
- The **map** sizes each country bubble by its event count, making global seismic activity clusters (Ring of Fire, Himalayas, Mediterranean) immediately visible.

Visuals on the page:

- **KPI cards** — total events, average magnitude, maximum magnitude, countries represented
- **World map** — events by country (bubble size = event count)
- **Bar chart** — number of earthquakes by country
- **Scatter chart** — magnitude over time (bubble size = significance `sig`)
- **Column chart** — number of earthquakes by magnitude type

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Source | USGS Earthquake Catalog API (GeoJSON) |
| Storage | Microsoft Fabric Lakehouse (OneLake), SQL analytics endpoint |
| Processing | PySpark notebooks, Fabric Environment, `reverse-geocoder`, `requests` |
| Modeling | Fabric Semantic Models (`model_silver`, `model_gold`) |
| Visualization | Power BI (map, bar, scatter, column, card visuals) |

> **Tenant note:** the classic Map/Filled Map visuals were enabled for this tenant
> (Fabric Admin portal → Tenant settings → Integration settings → *Map and filled map visuals*),
> which is required for the map visual to render in the Power BI service.

## How to Run

**Prerequisites:** a Microsoft Fabric workspace (trial capacity is enough), access to create a lakehouse, notebooks, an environment, semantic models, and a Power BI report.

1. Create a Fabric workspace and a lakehouse named `earthquakes_lakehouse`.
2. Create an environment (`earthquake_env`) with the `reverse-geocoder` library installed, and attach it to the Gold notebook.
3. Import the three notebooks from [`notebooks/`](notebooks/) and attach the lakehouse to each one.
4. Run **01 — Bronze**: it computes the 7-day window itself (`today-7` → `today-1`) and writes `Files/{start_date}_earthquake_data.json` to the lakehouse.
5. Run **02 — Silver** and **03 — Gold** passing the same `start_date` value used by the Bronze run.
6. Create semantic models over the `earthquake_events_silver` and `earthquake_events_gold` tables (`model_silver` / `model_gold`) and open the **Earthquake Dashboard** report.

## Project Structure

```
worldwide-earthquake-events-fabric/
├── README.md
├── LICENSE
├── LINKEDIN_POST.md
├── notebooks/
│   ├── 01 Worldwide Earthquake Events API - Bronze Layer Processing.ipynb
│   ├── 02 Worldwide Earthquake Events API - Silver Layer Processing.ipynb
│   └── 03 Worldwide Earthquake Events API - Gold Layer Processing.ipynb
└── dashboard/
    └── Earthquake Dashboard.jpg
```

## Limitations and Next Steps

- **Append-only writes:** Silver and Gold currently append — re-running the same date can duplicate events. Next step: merge/deduplication on the event `id`.
- **Orchestration:** a Fabric pipeline that runs 01 → 02 → 03 on a schedule with a shared `start_date` parameter is planned.
- **Map migration:** the classic Map visual is retiring; migrating to the **Azure Maps** visual (including the related tenant settings for regions outside US/EU) is the planned upgrade.

## Author

**Ahmed Alaa** — Data Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/)

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
