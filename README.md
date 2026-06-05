# air-pollution-data-warehouse
Data Warehousing project analyzing global air pollution trends using PostgreSQL, ETL pipelines, dimensional modeling, and Tableau dashboards.
# The Global Air Pollution Crisis: Analyzing the Alarming Trends and Consequences of Deteriorating Air Quality

## ISM 6208 – Data Warehousing Project
### Group 11

**Team Members**
- Vasudhaa Chowdary Nekkanti (U6356-8266)
- Maha Lakshmi Nekkanti (U9802-4085)
- Geetha Sathyasri Reddi (U2830-3668)
- Deepak Phaneendra Teegala (U5231-8508)
- Bhargavi Guggulla (U9545-2497)

---

## Project Overview

Air pollution is a major global challenge affecting public health, ecosystems, and economic development. This project analyzes air quality trends and pollution levels using a data warehousing approach. By integrating multiple datasets, performing ETL processes, and visualizing insights through Tableau, the project identifies key pollution patterns, contributing factors, and potential impacts on society and the environment.

---

## Problem Statement

Air pollution has reached critical levels worldwide due to rapid urbanization, industrialization, transportation emissions, and environmental degradation. Pollutants such as PM2.5, PM10, NOx, SO₂, CO, and VOCs contribute to severe health risks and environmental damage.

This project aims to:

- Analyze global air pollution trends.
- Identify major contributors to poor air quality.
- Evaluate the impact of pollution on public health and the environment.
- Build a scalable data warehouse for air quality analytics.
- Create interactive dashboards for decision-making and policy recommendations.

---

## Objectives

- Collect air quality and pollution data from multiple sources.
- Design and implement a dimensional data warehouse model.
- Develop ETL pipelines for data integration and transformation.
- Store processed data in PostgreSQL.
- Create Tableau dashboards for exploratory and analytical reporting.
- Generate actionable insights and recommendations.

---

## Technology Stack

| Component | Technology |
|------------|------------|
| Database | PostgreSQL |
| ETL | Python, Pandas |
| Data Modeling | Star Schema |
| Visualization | Tableau |
| Version Control | Git & GitHub |
| Programming Language | Python |

---

## Data Sources

The project integrates data from publicly available air quality and pollution datasets, including:

- Air Quality Index (AQI) datasets
- Pollution monitoring station records
- Environmental and meteorological datasets
- Government and open-data environmental repositories

---

## Data Warehouse Architecture

### Fact Table

**Fact_Air_Quality**

Measures:
- AQI
- PM2.5
- PM10
- NO₂
- SO₂
- CO
- O₃

### Dimension Tables

#### Dim_Date
- Date Key
- Day
- Month
- Quarter
- Year

#### Dim_Location
- Location Key
- Country
- State
- City
- Latitude
- Longitude

#### Dim_Pollutant
- Pollutant Key
- Pollutant Name
- Category

#### Dim_Source
- Source Key
- Data Source
- Monitoring Agency

---

## ETL Process

### Extract
- Retrieve air quality data from source files and APIs.
- Collect environmental and geographic information.

### Transform
- Standardize column names and formats.
- Handle missing and duplicate records.
- Normalize pollutant measurements.
- Validate and clean data.

### Load
- Load transformed data into PostgreSQL.
- Populate fact and dimension tables.
- Verify data integrity and relationships.

---

## Database Setup

### Create Database

```sql
CREATE DATABASE air_quality_dw;
```

### Connect to Database

```sql
\c air_quality_dw;
```

### Run Schema Scripts

Execute the SQL scripts provided in the project to create:

- Fact tables
- Dimension tables
- Constraints
- Indexes

---

## Tableau Dashboard

The Tableau dashboard provides:

- AQI trend analysis
- Country and city-level pollution comparison
- Pollutant concentration visualization
- Time-series analysis
- Geographic pollution mapping
- Health risk indicators

---

## Key Findings

- PM2.5 remains one of the most harmful pollutants across multiple regions.
- Urban areas consistently report higher pollution levels than rural regions.
- Industrial emissions and transportation are major contributors to deteriorating air quality.
- Seasonal variations significantly impact pollution concentrations.
- Long-term exposure to poor air quality correlates with increased respiratory and cardiovascular diseases.

---

## Project Structure

```text
air-pollution-analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── sql/
│   ├── create_tables.sql
│   ├── fact_tables.sql
│   └── dimension_tables.sql
│
├── etl/
│   ├── extract.py
│   ├── transform.py
│   └── load.py
│
├── tableau/
│   └── dashboard.twb
│
├── docs/
│   └── Project_Report.pdf
│
├── README.md
└── requirements.txt
```

---

## Future Enhancements

- Integrate real-time air quality APIs.
- Develop predictive pollution forecasting models.
- Incorporate weather and climate variables.
- Deploy dashboards to cloud platforms.
- Implement machine learning models for pollution prediction.

---

## Conclusion

This project demonstrates how data warehousing techniques can be used to analyze large-scale environmental datasets and generate valuable insights into global air pollution trends. The resulting data warehouse and visualization platform support data-driven decision-making for policymakers, researchers, and environmental organizations.

---

## References

1. World Health Organization (WHO)
2. United States Environmental Protection Agency (EPA)
3. OpenAQ
4. Kaggle Air Quality Datasets
5. Tableau Documentation
6. PostgreSQL Documentation

---

## License

This project was developed as part of the **ISM 6208 Data Warehousing** course at the **University of South Florida** for academic purposes.
