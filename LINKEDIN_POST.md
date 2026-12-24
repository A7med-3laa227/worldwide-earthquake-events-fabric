Suggested attachment: `dashboard/Earthquake Dashboard.jpg`
Suggested link (optional): add your GitHub repository URL for this folder before posting.

---

🚨 Project Complete: Worldwide Earthquake Events Analytics Pipeline on Microsoft Fabric 🌍

I built an end-to-end data pipeline that turns raw earthquake data from the USGS API into an interactive Power BI dashboard.

🔧 Architecture — Medallion Pattern on Microsoft Fabric:
🥉 Bronze: Ingested raw GeoJSON data from the USGS Earthquake Catalog API into OneLake
🥈 Silver: Flattened and cleaned the GeoJSON with PySpark — extracting coordinates, magnitude, time, and significance fields, and converting timestamps
🥇 Gold: Enriched the data by adding country codes using a reverse-geocoder UDF, plus a significance classification (Low / Moderate / High)

Then I modeled the gold layer in a semantic model and built an executive Power BI dashboard on top of it.

📊 Key insights from the dashboard:
• 4,588 earthquake events analyzed across 40 countries
• The United States accounts for 3,732 events (~81% of the total)
• Magnitudes range up to 7.40, with an average of 1.92
• Local magnitude (ml) is the most common measurement type — 3,312 events

🛠️ Tech stack: Microsoft Fabric | PySpark | OneLake Lakehouse | Semantic Models | Power BI | USGS API

💡 Biggest learnings: designing a proper Bronze/Silver/Gold pipeline, flattening nested GeoJSON in Spark, and enriching geospatial data at scale inside a Fabric environment.

Next steps: migrating the map visual to Azure Maps, and adding scheduled orchestration with deduplication on event ID.

#DataEngineering #MicrosoftFabric #PowerBI #PySpark #Lakehouse #MedallionArchitecture #ETL #DataAnalytics
