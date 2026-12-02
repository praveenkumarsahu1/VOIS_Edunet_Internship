# VOIS – Edunet Foundation | Data Analytics Internship Portfolio

![Python](https://img.shields.io/badge/Python-Data%20Analytics-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebooks-F9AB00?logo=googlecolab&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy)
![EDA](https://img.shields.io/badge/Focus-Exploratory%20Data%20Analysis-0d9488)

## Overview

This repository brings together data analytics exercises and projects associated with the VOIS–Edunet Foundation internship. It demonstrates the process of transforming raw datasets into meaningful insights through data cleaning, exploratory data analysis (EDA), feature engineering, statistical analysis and visualization.

The projects explore agriculture, healthcare, automobile markets and human resources, using Python and Google Colab/Jupyter notebooks.

## Objectives

- Understand dataset structure and assess data quality.
- Handle missing values, duplicate records and outliers appropriately.
- Apply descriptive statistics and feature engineering.
- Identify patterns and relationships using visualizations and statistical methods.
- Generate interpretable findings that support data-informed decisions.
- Document and communicate analytical results.

## Project portfolio

| Project | Domain | Dataset dimensions | Source |
|---|---|---|---|
| Seasonal Agriculture Performance Analysis | Agriculture | 4,000 × 28 | [Notebook](Seasonal_Agriculture_Performance_Analysis.ipynb) |
| Healthcare Analytics for Doctor Visits | Healthcare | 5,190 × 12 (cleaned) | [Notebook](Healthcare_Analytics_for_Doctor_Visits.ipynb) |
| Car Market Trends Analysis with Car Dekho Data | Automobile | 301 × 9 (raw) | [Notebook](Car_Market_Trends_Analysis_with_Car_Dekho_Data.ipynb) |
| Employee Attrition Analysis | Human resources | 1,480 × 38 (raw) | [Notebook](Attrition%20Analysis_DA%20%282%29.ipynb) |
| Crop Recommendation Analysis | Agriculture | 2,200 × 8 | [Python script](crop_recomondation_analysis_ipynb.py) |

### 1. Seasonal Agriculture Performance Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/praveenkumarsahu1/VOIS_Edunet_Internship/blob/main/Seasonal_Agriculture_Performance_Analysis.ipynb)

**Objective:** Analyze agricultural productivity, resource utilization and economic performance across seasons, crops and geographical regions.

**Analysis performed:**
- Data quality checks and feature engineering for water efficiency, land productivity, fertilizer efficiency and profitability.
- Seasonal yield and production comparisons, crop-by-season heatmaps and state-wise performance.
- Rainfall, temperature and yield relationships; irrigation and resource efficiency analysis.
- Revenue, cost, profit and correlation analysis; IQR outlier detection and one-way ANOVA.
- KPI summary and automated insight generation.

**Recorded findings:** Kharif had the highest average yield, average profit and water efficiency; sugarcane had the highest average yield and profit among crops; Punjab had the highest average yield among states. The seasonal yield ANOVA returned p = 0.2137, so the analysis did not establish a statistically significant difference at the 5% level.

**Dataset:** [Seasonal agriculture CSV](seasonal_agriculture_performance_dataset%20%282%29.csv)

### 2. Healthcare Analytics for Doctor Visits

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/praveenkumarsahu1/VOIS_Edunet_Internship/blob/main/Healthcare_Analytics_for_Doctor_Visits.ipynb)

**Objective:** Explore how demographic characteristics, illness, chronic conditions and healthcare coverage relate to recorded doctor visits.

**Analysis performed:** Visit distribution, gender and illness comparisons, chronic condition and insurance analysis, age/income quartiles, correlation heatmap, visit-status visualization and overall dashboard. The notebook also contains code to export cleaned data, Excel results, insights and presentation visualizations.

| KPI | Recorded result |
|---|---:|
| Analyzed records | 5,190 |
| Total doctor visits | 1,566 |
| Average visits per record | 0.302 |
| Records with zero visits | 79.79% |
| Female average visits | 0.362 |
| Male average visits | 0.236 |

Illness level 5 had the highest observed average visits (0.814). These are descriptive associations, not evidence of causation. The raw healthcare CSV is not included in this repository snapshot.

### 3. Car Market Trends Analysis with Car Dekho Data

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/praveenkumarsahu1/VOIS_Edunet_Internship/blob/main/Car_Market_Trends_Analysis_with_Car_Dekho_Data.ipynb)

**Objective:** Explore used-car market patterns and factors associated with selling prices.

**Analysis performed:** Duplicate removal (301 to 299 records), car age and depreciation feature engineering, model frequency, selling prices, mileage, fuel type, transmission, seller type, previous owners, year-wise trends and correlation analysis.

**Recorded findings:** Petrol, manual transmission and dealer listings were most common. City was the most frequently listed model; Land Cruiser had the highest average selling price by model. Diesel and automatic vehicles had the highest average prices in their respective comparisons.

The notebook uses 2026 as its reference year for car age. The original Car Dekho CSV is not included in this snapshot.

### 4. Employee Attrition Analysis

**Objective:** Explore employee departures and their distribution across demographic and employment characteristics.

**Analysis performed:** Missing-value imputation, IQR-based capping of monthly income and years at company, duplicate removal, binary attrition indicator and comparisons by gender, education, age group, salary, tenure and department.

**Recorded findings:** 237 departures among 1,470 cleaned records (16.12%). The notebook identifies the 26–35 age group, lower salary slab and Research and Development department as groups with higher departure counts. Counts are not necessarily group-specific attrition rates.

**Dataset:** [Attrition CSV](Attrition_Analytics%20%283%29.csv)

**Attribution:** The notebook identifies Narendra Eluri as its original author (05-09-2024). This credit is retained for the included learning material.

### 5. Crop Recommendation Analysis

**Objective:** Explore soil nutrients and environmental characteristics across crop labels.

**Analysis performed:** Descriptive statistics, missing-value checks, histograms, boxplots, IQR-based phosphorus capping, humidity–temperature scatterplot, soil pH violin plot and nutrient comparisons by crop.

**Dataset:** [Crop recommendation CSV](Crop_recommendation%20%282%29.csv), containing nitrogen, phosphorus, potassium, temperature, humidity, pH, rainfall and crop label.

This script performs exploratory analysis; it does not train or evaluate a crop recommendation model.

## Additional dataset

[Airbnb_Open_Data.xlsx](Airbnb_Open_Data.xlsx) contains listing, host, location, room type, price, review and availability information. It is available for future hospitality analytics; no dedicated Airbnb analysis notebook is included.

## Technologies used

| Technology | Purpose |
|---|---|
| Python | Analytical programming |
| Pandas | Cleaning, grouping, aggregation and tabular analysis |
| NumPy | Numerical operations and outlier capping |
| Matplotlib | Charts and static dashboards |
| Seaborn | Statistical visualizations and heatmaps |
| SciPy | One-way ANOVA |
| Plotly | Interactive visualization in the agriculture notebook |
| Google Colab / Jupyter | Notebook development and execution |
| OpenPyXL | Excel file support |

## Analytical workflow

```mermaid
flowchart LR
    A[Load dataset] --> B[Understand and validate data]
    B --> C[Clean and preprocess]
    C --> D[Feature engineering]
    D --> E[Exploratory analysis]
    E --> F[Visualization and statistics]
    F --> G[Insights and reporting]
```

## Repository structure

```text
VOIS_Edunet_Internship/
├── Airbnb_Open_Data.xlsx
├── Attrition Analysis_DA (2).ipynb
├── Attrition_Analytics (3).csv
├── Car_Market_Trends_Analysis_with_Car_Dekho_Data.ipynb
├── Crop_recommendation (2).csv
├── Healthcare_Analytics_for_Doctor_Visits.ipynb
├── Praveen_kumar_sahu(STU672b09b03ce211730873776).pptx
├── Seasonal_Agriculture_Performance_Analysis.ipynb
├── crop_recomondation_analysis_ipynb.py
├── seasonal_agriculture_performance_dataset (2).csv
└── README.md
```

## Getting started

### Option 1: Google Colab

1. Open a notebook using its link above, or upload the notebook to [Google Colab](https://colab.research.google.com/).
2. Upload the corresponding dataset to the runtime.
3. Adjust the dataset path in the loading cell if necessary.
4. Run cells in order.

### Option 2: Local setup

```bash
git clone https://github.com/praveenkumarsahu1/VOIS_Edunet_Internship.git
cd VOIS_Edunet_Internship
python -m pip install pandas numpy matplotlib seaborn scipy plotly openpyxl jupyter
jupyter notebook
```

**Dataset path adjustments:**

- Attrition notebook: change `Attrition_Analytics.csv` to `Attrition_Analytics (3).csv`.
- Crop script: change `/content/Crop_recommendation.csv` to the local path `Crop_recommendation (2).csv` (or the matching Colab path).
- Seasonal agriculture notebook: use `seasonal_agriculture_performance_dataset (2).csv`.
- Healthcare and Car Dekho notebooks: obtain the original CSV files separately. Update the Car Dekho hard-coded `/content/` path as needed.
- The healthcare notebook uses `google.colab.files`; use Colab or replace upload/download calls with local file operations when running locally.

Older notebook cells may require minor updates for newer library versions. The repository does not currently include a pinned requirements file.

## Visualizations and project presentation

The notebooks contain saved analytical outputs, including bar charts, scatterplots, histograms, boxplots, pie/donut charts, heatmaps and KPI summaries. The healthcare notebook includes an overall dashboard and individual PPT visualization export code.

[Seasonal Agriculture Performance Analysis – PowerPoint presentation](Praveen_kumar_sahu%28STU672b09b03ce211730873776%29.pptx)

## Skills demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis and descriptive statistics
- Feature engineering and outlier analysis
- Statistical hypothesis testing and correlation analysis
- Data visualization and dashboard design
- KPI development, insight generation and analytical reporting

## Future enhancements

- Add reproducible dataset references and a pinned dependency file.
- Develop interactive dashboards with Streamlit or Power BI.
- Explore validated predictive models for crop yield, vehicle pricing and employee attrition.
- Extend the portfolio with Airbnb listing and pricing analysis.
- Document dataset provenance, limitations and evaluation methods.

## Author

**Praveen Kumar Sahu**  
Methodist College of Engineering & Technology  
Data Analytics Internship Portfolio

[GitHub Profile](https://github.com/praveenkumarsahu1)

## Acknowledgements

VOIS and Edunet Foundation for the internship learning opportunity, and the original authors and providers of the learning materials and datasets. Dataset licensing and redistribution permissions should be verified before reuse; no repository license is included in this snapshot.

---

If you find this repository useful, consider giving it a star.
