# Repository for team3
# MSBA 405 Final Project README 🚀
## NYC Taxi Demand Pipeline

---

## 1. Project Overview 📌

This project builds an end-to-end data pipeline that integrates multiple New York City public datasets, including taxi trip data, 311 service request data, weather data, and geographic data. The goal is to transform raw datasets into a unified, analysis-ready dataset for visualization and insights.

The final outputs include processed tables, a master dataset, and a Tableau dashboard that presents taxi demand patterns, borough-level trends, weather conditions, 311 activity, and geographic distributions across NYC.

The project uses cloud-based tools and data engineering workflows, including BigQuery, Google Cloud Storage (GCS), Dataproc, PySpark, Snowflake, SQL, and Tableau.

---

## 2. Project Goal 🎯

The goal of this project is to analyze how taxi demand varies across New York City and identify key factors that may influence these patterns, including weather conditions and 311 complaint activity. Multiple public datasets are integrated into a unified data pipeline to support efficient analysis and clear visualization.

The project aims to provide actionable insights for city planners and transportation agencies, enabling better resource allocation, improved transportation planning, and a more efficient travel experience across the city.


---

## 3. Data Sources 📂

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

## 4. Repository Structure
The GitHub repository contains the main pipeline script, supporting processing scripts, the project notebook, and the README documentation. Most of the project logic is stored in the `scripts/` folder, while the top-level files provide the main entry point and supporting materials.

The GitHub repository contains the main pipeline script, supporting processing scripts, the project notebook, and the README documentation. Most of the project logic is stored in the scripts/ folder, while the top-level files provide supporting materials for the project.

**Orchestration:**
- run_nyc_pipeline_final.sh, main entry point for the full pipeline. Orchestrates the overall workflow in the correct sequence across BigQuery, Dataproc, and GCS.

Key files in the repository include:
- README.md, which provides project documentation and reproduction instructions
- pipeline.sh, a top-level pipeline script stored in the repository
- data_processed.ipynb, a notebook used during processing and analysis
- scripts/reprocess_weather_v2_final.sql, which preprocesses weather data in BigQuery
- scripts/extract_weather_v2_final.sh, which exports cleaned weather data from BigQuery to GCS
- scripts/311_hourly_borough_final.py, which aggregates 311 service requests into hourly borough totals
- scripts/etl_taxi_hourly_zone_final.py, which processes raw taxi trip data
- scripts/etl_taxi_hourly_borough_final.py, which maps taxi zones to boroughs
- scripts/build_master_table_v2_final.py, which joins taxi, weather, and 311 data into the final master table


---

## 7. Snowflake ☁️

Snowflake was used to ingest, transform, and clean processed data before connecting final outputs to Tableau. In addition, time series analysis was performed in Python to capture temporal patterns in taxi demand.

### 7.1 Account Setup

Create a Snowflake account at: https://www.snowflake.com/  

Then create your own warehouse, database, and schema for the project.

---

### 7.2 Data Import to Snowflake ([data import to snowflake.sql](./data%20import%20to%20snowflake.sql))

We connected Snowflake to Google Cloud Storage (GCS) using an external stage and Parquet file format:

```sql
CREATE STAGE stg_master_hourly_borough
URL='gcs://msba405-nyc-project/Processed/master_hourly_borough_v2/'
FILE_FORMAT = (TYPE = PARQUET);
```

- **Final Data Cleaning and Output Table**  
  We removed duplicated columns and filtered out invalid records to ensure a clean and consistent dataset for downstream analysis and visualization.  
  **Output:** `nyc_hourly_borough_final`

---

### 7.3 Time Series Analysis

We used [time_series.ipynb](./time_series.ipynb)to analyze trends and patterns in taxi demand over time.

Main tasks include:
- Time-based aggregation  
- Trend and seasonality analysis  
- Visualization of temporal patterns  

---

### 7.4 Tableau-Ready View

Run [`data connect to tableau.sql`](./data%20connect%20to%20tableau.sql).

This script creates a Tableau-ready view by standardizing data types and selecting the fields required for visualization.

---

### 7.5 Location-Level Tableau View

Run [`(location) data connect to tableau.sql`](./(location)%20data%20connect%20to%20tableau.sql).

This script creates a more detailed dataset for spatial analysis, preparing location-based features and ensuring compatibility with Tableau.

---

## 8. Tableau Dashboard 🖥️

The final Tableau dashboard presents key findings through clear and intuitive visualizations. It highlights taxi demand patterns across NYC, borough-level differences, the impact of weather conditions, and the relationship between 311 complaints and demand. Map-based visualizations enhance geographic insights.

### Dashboard Links

- **Main Dashboard**  
  **Link:** https://public.tableau.com/views/maindashboard_17740469250420/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link  

- **Weather Impact Dashboard**  
  **Link:** https://public.tableau.com/views/WeatherImpactDashboard/finaldashboardforweatherimpact?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link  

- **311 Complaint Dashboard**  
  **Link:** https://public.tableau.com/views/311impactdashboard1/Dashboard?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link  
