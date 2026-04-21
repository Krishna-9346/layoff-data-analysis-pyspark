# 🚀 Layoff Data Engineering Pipeline (PySpark | Databricks)

## 📌 Project Overview
This project focuses on building an end-to-end ETL pipeline using PySpark to process and analyze global layoff data.  

The goal is to handle real-world messy data, ensure data quality, and transform raw data into an analytics-ready format for deriving insights.

---

## ⚙️ Data Pipeline Architecture

### 1. Data Ingestion
- Loaded raw CSV data into Databricks
- Defined schema explicitly to avoid incorrect data types
- Ensured proper data loading without relying on inferSchema

---

### 2. Data Cleaning
- Handled multiple date formats using `try_to_date` and `coalesce`
- Managed null values carefully without changing data meaning
- Identified inconsistent records (e.g., `total_laid_off = 0` with percentage present)
- Standardized column formats for consistency

---

### 3. Data Transformation
- Extracted **year** and **month** from date columns
- Created derived columns for analysis
- Used `coalesce` to safely handle null values during computations
- Applied efficient transformations using PySpark

---

### 4. Data Quality Checks
- Validated null values across all columns
- Differentiated between **NULL vs 0** to avoid incorrect assumptions
- Ensured consistency between related columns (count vs percentage)

---

### 5. Data Analysis (Validation Layer)
- Year-wise layoff trends
- Company-wise and country-wise aggregations
- Top companies with highest layoffs
- Used window functions to calculate percentage change and detect spikes

---

### 6. Output & Storage
- Generated cleaned and transformed dataset
- Ready for downstream analytics or reporting
- (Optional) Can be stored in Parquet/Delta format for scalability

---

## 📊 Key Insights
- Layoffs peaked significantly in **2022**
- Gradual decline observed in later years
- Certain industries and countries were more impacted

---

## 🛠️ Tools & Technologies
- PySpark  
- Databricks  
- Python  

---

## 💡 Key Learnings
- Handling real-world messy datasets  
- Importance of **data quality validation**  
- Difference between **NULL vs 0** in business logic  
- Writing scalable ETL transformations using PySpark  

---

## 🎯 Project Highlights
- Built an **end-to-end ETL pipeline**  
- Applied **data engineering best practices**  
- Focused on **data correctness over assumptions**  
- Designed transformations for scalability  

---

## 🔗 Future Improvements
- Store data in Delta tables with partitioning  
- Add automated pipeline scheduling  
- Build dashboard for visualization  

---

## 📬 Author
**G Krishna Sumasree**  
Aspiring Data Engineer | Python | SQL | PySpark  
