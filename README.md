# Repository for team3
# MSBA 405 Final Project README  
## NYC Taxi, 311 Complaints, Weather, and Geographic Data Pipeline

---

## 1. Project Overview

This project builds an end-to-end data pipeline that integrates multiple New York City public datasets, including taxi trip data, 311 service request data, weather data, and geographic data. The goal is to transform raw datasets into a unified, analysis-ready dataset for visualization and insights.

The final outputs include processed tables, a master dataset, and a Tableau dashboard that presents taxi demand patterns, borough-level trends, weather conditions, 311 activity, and geographic distributions across NYC.

This project leverages cloud-based data engineering tools and workflows, including:
- BigQuery  
- Google Cloud Storage (GCS)  
- Dataproc  
- PySpark  
- Snowflake  
- SQL  
- Tableau  

---

## 2. Project Goal

The goal of this project is to analyze how taxi demand varies across New York City and identify key factors that may influence these patterns, including weather conditions and 311 complaint activity. Multiple public datasets are integrated into a unified data pipeline to support efficient analysis and clear visualization.

The project aims to provide actionable insights for city planners and transportation agencies, enabling better resource allocation, improved transportation planning, and a more efficient travel experience across the city.


---

## 3. Data Sources

This project uses publicly available datasets from official sources.

### 3.1 NYC Taxi Trip Data  
**Source:** NYC Taxi and Limousine Commission (TLC)  
**Link:** https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page  

This dataset provides raw taxi trip records used to construct hourly taxi activity metrics, including trip counts, trip duration, distance, and fare-related variables.

---

### 3.2 NYC 311 Service Request Data  
**Source:** NYC Open Data  
**Link:** https://opendata.cityofnewyork.us  

This dataset contains 311 complaint and service request records, which are used to construct hourly and borough-level complaint measures.

---

### 3.3 Weather Data  
**Source:** NOAA National Centers for Environmental Information (NCEI), Integrated Surface Database  
**Link:** https://www.ncei.noaa.gov/products/land-based-station/integrated-surface-database  

This dataset provides hourly weather information such as temperature, precipitation, wind, and other variables used to analyze the relationship between weather conditions and taxi demand.

---

### 3.4 Geographic Data  
**Source:** Taxi Zone Shapefile  
**Link:** https://d37ci6vzurychx.cloudfront.net/misc/taxi_zones.zip  

Geographic data is used to support spatial mapping and borough/zone-level visualization in Tableau. It plays a key role in enabling map-based analysis in the final dashboard.
