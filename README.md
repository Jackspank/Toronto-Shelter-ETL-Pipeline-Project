# Toronto Shelter Occupancy ETL pipeline with Geospatial & API Integration

*Created By: Roan Picard-Diaz*

*Date: August 8, 2025*

Immigration, Refugees, and Citizenship Canada (IRCC) is planning to end funding for asylum seeker hotel accommodations on September 30, 2025. This policy change will likely affect shelter usage patterns and availability across Toronto. Asylum seekers who relied on hotel accomodations may need to enter the already strained municipal shelter system, creating heightened demands during peak usage periods, particularly in colder months. This sudden jump may also dispropotionately impact neighbourhoods with higher concentrations of shelters, leading to further strain on social services.

It is clear that there is a need for an analysis-ready dataset that can allow for broad analysis on how these social and environmental factors may influence shelter strain. Using a combination of data from the Toronto Open Data Portal, Statistics Canada neighbourhood profiles, and Open-Meteo historical weather data, the goal is to create a unified resource for policy-analysis, forecasting, and operational planning.


## Methodology

This project implements a fully automated Extract–Transform–Load (ETL) pipeline to integrate, clean, and normalize heterogeneous public datasets for downstream analytical workflows.


### Data Extraction

- Shelter Data: Retrieved via the City of Toronto’s CKAN API from the Daily Shelter Overnight Service Occupancy and Capacity datasets (2017–2020, 2021–present). API requests are parameterized to ensure schema-consistent retrieval across annual resource files.

- Neighbourhood Profiles: Downloaded from Toronto Open Data in XLSX format (2016, 2021), containing demographic and socioeconomic indicators at the neighbourhood level.

- Weather Data: Pulled from the Open-Meteo Historical Weather API, configured for Toronto (lat/lon) and queried at hourly granularity, with variables including temperature, precipitation, snowfall, humidity, wind speed, and cloud cover.

### Data Transformation

- Schema Standardization: Harmonized pre-2021 and post-2021 shelter schemas using a column rename mapping and a normalized base_columns specification.

- Temporal Normalization: Converted all date fields to ISO 8601 (YYYY-MM-DDTHH:MM:SSZ) format with time-zone alignment (America/Toronto) and derived temporal features (month, day, weekday, is_weekend).

- Geospatial Enrichment: Geocoded shelter addresses via the Google Maps Geocoding API with a persistent cache layer to minimize API calls. Applied spatial joins with official City of Toronto neighbourhood boundary shapefiles (EPSG:4326) using GeoPandas to append neighbourhood identifiers.

- Data Imputation: Filled missing shelter names, addresses, cities, and postal codes through program–shelter and shelter–address mapping dictionaries derived from known values.

- Feature Engineering: Calculated combined capacity and occupancy rates (occupancy_rate_combined) by merging room-based and bed-based figures.

- Census Data Reshaping: Transposed raw XLSX indicator tables into a long-form normalized structure, retaining selected demographic variables (e.g., median income, age distribution, household size, low-income prevalence).

- Weather Data Cleaning: Removed unused variables (e.g., visibility), imputed missing snow depth values to zero, and dropped incomplete records.

### Data Loading

- Final processed datasets (shelter_occupancy_processed.csv, neighbourhood_census_2016_2021.csv, weather_since_2017.csv) are persisted locally and ingested into Google BigQuery for scalable querying.

- Dataset schemas in BigQuery enforce strict typing (DATE, STRING, FLOAT64, BOOLEAN), with table partitioning on date fields for optimized query performance.


## Project Structure


```
.
├── data/
│   ├── raw/                # downloaded raw files
│   ├── cache/              # cached data (specifically geocoding data)
│   └── processed/          # fully cleaned and processed data
├── src/
│   ├── extract.py          # CKAN/Open‑Meteo fetchers, I/O helpers
│   ├── transform.py        # cleaning, feature engineering, geojoins
│   └── load.py             # warehouse/BI loaders (e.g., BigQuery)
├── main.py                 # entrypoint / orchestration & logging
├── config.py               # settings, directories, constants
├── .env.example            # example env variables
└── README.md
```


