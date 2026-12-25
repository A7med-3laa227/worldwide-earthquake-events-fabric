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
geospatial data, and visualizes the results in an interactive **Power BI dashboard** —
now running on a **fully automated weekly schedule**.

![Earthquake Dashboard](dashboard/Earthquake%20Dashboard.jpg)

</div>

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Automation: Weekly Pipeline](#automation-weekly-pipeline)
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
5. **Automate** the whole flow with a weekly scheduled data pipeline and semantic-model refresh.

## Architecture

```mermaid
flowchart LR
    T[Weekly trigger<br/>Monday 01:00 UTC] --> P[Earthquake_Pipeline]
    A[USGS Earthquake API - GeoJSON] --> B[01 Bronze Notebook]
    P --> B
    B --> C[(OneLake - earthquakes_lakehouse)]
    C --> D[02 Silver Notebook]
    D --> E[(earthquake_events_silver)]
    E --> F[03 Gold Notebook]
    F --> G[(earthquake_events_gold)]
    G --> H[model_gold Semantic Model]
    H -->|Refresh Mon 02:00 UTC| I[Power BI Dashboard]
```

![System architecture](dashboard/system-architecture.png)

## Automation: Weekly Pipeline

The **`Earthquake_Pipeline`** data pipeline runs the full medallion flow unattended:

| Item | Configuration |
| --- | --- |
| Schedule | **Weekly — Mondays 01:00 UTC** |
| Activities | Notebook activities **Bronze → Silver → Gold** (success dependencies, sequential) |
| Retry policy | Silver: 2 retries · Gold: 3 retries · **600 s interval** — absorbs Fabric trial-capacity `430 TooManyRequestsForCapacity` session limits |
| Spark session timeout (workspace) | **5 minutes** (Workspace settings → Spark settings → Jobs) — idle sessions release capacity quickly between activities |
| Window per run | `[today-7, today)` — computed inside the notebooks; explicit `start_date`/`end_date` pipeline parameters override the defaults, which also enables backfills |
| Idempotency | Silver and Gold **anti-join on event `id`** against the existing table before appending — re-runs and retries never duplicate events |
| Model refresh | `model_gold` scheduled refresh **Mondays 02:00 UTC**, right after the pipeline window |

> The retry + short-session-timeout combination is a practical workaround for the concurrent
> Spark session limits of trial capacities (F2): when a notebook activity fails with HTTP 430,
> the retry waits 10 minutes — by then the previous activities' sessions have expired and the
> retry succeeds. A larger paid SKU removes the need for this workaround.

## Fabric Workspace Structure

The `Earthquake Project` workspace is organized into three folders:

| Folder | Items |
| --- | --- |
| `01 - Processing` | `Earthquake_Pipeline` (Data Pipeline), `01 … Bronze Layer Processing` (Notebook), `02 … Silver Layer Processing` (Notebook), `03 … Gold Layer Processing` (Notebook), `earthquake_env` (Environment) |
| `02 - Data and Semantic Models` | `earthquakes_lakehouse` (Lakehouse + SQL analytics endpoint), `model_silver`, `model_gold` |
| `03 - Reporting` | `Earthquake Dashboard` (Report) |

## Notebooks

| # | Notebook | Purpose | Input → Output |
| --- | --- | --- | --- |
| 01 | Bronze Layer Processing | Fetches the last 7 days of events (`today-7` → `today`) from `https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson…` with `requests` (explicit `User-Agent`, status logging, fail-fast on error) and writes the raw `features` array to the lakehouse via `mssparkutils.fs.put` | USGS API → `Files/{start_date}_earthquake_data.json` in the lakehouse |
| 02 | Silver Layer Processing | Flattens the GeoJSON (`geometry.coordinates` → longitude / latitude / elevation, `properties.*` → title, place, sig, mag, magType, time, updated), converts epoch-millis `time`/`updated` columns to timestamps, then appends **only new event ids** (anti-join dedup) | Bronze JSON file → `earthquake_events_silver` table (append, deduplicated) |
| 03 | Gold Layer Processing | Enriches the silver data: adds `country_code` via a `reverse_geocoder` PySpark UDF (library installed in the `earthquake_env` Fabric environment) and `sig_class` — Low (`sig < 100`), Moderate (`100 ≤ sig < 500`), High (`sig ≥ 500`) — then appends **only new event ids** | `earthquake_events_silver` (`time >= start_date`) → `earthquake_events_gold` table (append, deduplicated) |

All three notebooks resolve `start_date`/`end_date` the same way: values passed by the pipeline
(or the notebook parameters) win; otherwise each notebook computes its own `[today-7, today)`
window — so manual runs, scheduled runs, and backfills all share the same code path.

## Dashboard and Key Insights

**Report:** `Earthquake Dashboard` · **Page:** `Earthquake Overview` (built on the `model_gold` semantic model)

| KPI | Value |
| --- | --- |
| Total earthquake events | **6,428** |
| Average magnitude | **1.91** |
| Maximum magnitude | **7.40** |
| Countries represented | **62** |

Key findings:

- **United States dominates** — with over 5,000 events, followed by Russia at a distance.
- **Local magnitude (`ml`) is the most common magnitude type by far**, followed by `md` and `mb`.
- The **scatter plot (magnitude over time, bubble size = significance)** shows most events are small; the largest stand out clearly on the right.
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
| Processing | PySpark notebooks, Fabric Environment, `reverse-geocoder`, `requests`, `mssparkutils` |
| Orchestration | Fabric Data Pipeline (weekly schedule, activity retries) |
| Modeling | Fabric Semantic Models (`model_silver`, `model_gold`) with scheduled refresh |
| Visualization | Power BI (map, bar, scatter, column, card visuals) |

> **Tenant note:** the classic Map/Filled Map visuals were enabled for this tenant
> (Fabric Admin portal → Tenant settings → Integration settings → *Map and filled map visuals*),
> which is required for the map visual to render in the Power BI service.

## How to Run

**Prerequisites:** a Microsoft Fabric workspace (trial capacity is enough), access to create a lakehouse, notebooks, an environment, a data pipeline, semantic models, and a Power BI report.

1. Create a Fabric workspace and a lakehouse named `earthquakes_lakehouse`.
2. Create an environment (`earthquake_env`) with the `reverse-geocoder` library installed, and attach it to the Gold notebook.
3. Import the three notebooks from [`notebooks/`](notebooks/) and attach the lakehouse to each one.
4. Create a data pipeline (`Earthquake_Pipeline`) with three sequential notebook activities (**Bronze → Silver → Gold**). No parameters are required — each notebook computes its `[today-7, today)` window by default; to backfill, pass explicit `start_date`/`end_date` base parameters on the activities.
5. Set **Retry count = 2 (Silver) / 3 (Gold)** with a **600-second** retry interval on the activities, and lower the workspace **Spark session timeout to 5 minutes** (Workspace settings → Spark settings → Jobs) — this absorbs trial-capacity session limits (`430`).
6. Enable a **Weekly (Monday 01:00 UTC)** schedule on the pipeline and **Publish** it.
7. Run the pipeline once manually to backfill the first week, then enable a **weekly scheduled refresh (Mondays 02:00 UTC)** on the `model_gold` semantic model.
8. Open the **Earthquake Dashboard** report to explore the results.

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
    ├── Earthquake Dashboard.jpg
    ├── linkedin-cover.jpg
    └── system-architecture.png
```

## Limitations and Next Steps

- **Backfills** are done by passing explicit `start_date`/`end_date` parameters for the desired window (deduplication makes overlapping backfills safe). Very long backfills should be chunked by week, respecting USGS API limits.
- **Map migration:** the classic Map visual is retiring; migrating to the **Azure Maps** visual (including the related tenant settings for regions outside US/EU) is the planned upgrade.
- **Capacity:** on trial/unpaid capacities the retry policy + short session timeout are a workaround for concurrent-session limits (HTTP 430). A larger paid SKU makes this unnecessary.

## Author

**Ahmed Alaa** — Data Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/)

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
