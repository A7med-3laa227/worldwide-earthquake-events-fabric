Suggested attachments: `dashboard/linkedin-cover.jpg` (main image) + `dashboard/system-architecture.png` (second slide, architecture)
GitHub repo: https://github.com/A7med-3laa227/worldwide-earthquake-events-fabric

---

🚨 Project Complete: Worldwide Earthquake Events Analytics Pipeline on Microsoft Fabric 🌍

I built an end-to-end data pipeline that turns raw earthquake data from the USGS API into an interactive Power BI dashboard.

🔧 Architecture — Medallion Pattern on Microsoft Fabric:
🥉 Bronze: Ingested raw GeoJSON data from the USGS Earthquake Catalog API into OneLake
🥈 Silver: Flattened and cleaned the GeoJSON with PySpark — extracting coordinates, magnitude, time, and significance fields, and converting timestamps
🥇 Gold: Enriched the data by adding country codes using a reverse-geocoder UDF, plus a significance classification (Low / Moderate / High)

The whole flow now runs fully automated every week through a Fabric data pipeline (Mondays 01:00 UTC) with idempotent, deduplicated loads and activity retries for trial-capacity limits. I modeled the gold layer in a semantic model with a scheduled refresh feeding the executive Power BI dashboard.

📊 Key insights from the dashboard:
• 6,428 earthquake events analyzed across 62 countries
• The United States dominates the dataset with over 5,000 events
• Magnitudes range up to 7.40, with an average of 1.91
• Local magnitude (ml) is by far the most common measurement type

🛠️ Tech stack: Microsoft Fabric | PySpark | OneLake Lakehouse | Data Pipelines | Semantic Models | Power BI | USGS API

💡 Biggest learnings: designing a proper Bronze/Silver/Gold pipeline, flattening nested GeoJSON in Spark, enriching geospatial data at scale inside a Fabric environment — and making the whole thing idempotent and self-healing under tight capacity limits.

Next steps: migrating the map visual to Azure Maps.

#DataEngineering #MicrosoftFabric #PowerBI #PySpark #Lakehouse #MedallionArchitecture #ETL #DataAnalytics
