# 🏠 U.S. Housing Market Analysis  
### *Exploring what drives home prices across America using data science & visualization*

---

## 📘 Project Overview  
This project analyzes **over 2.2 million property listings** across the United States to uncover what drives housing prices.  
Through a mix of **Python-based analytics** and **Tableau dashboards**, it quantifies how features like **home size, bedrooms, bathrooms, and location** impact market value — and how these relationships vary by region and state.

---

## 🎯 Objectives  
- Identify **key drivers** of housing price variation.  
- Compare **regional affordability patterns** across U.S. states.  
- Apply **statistical & machine learning models** to validate relationships.  
- Visualize insights through **interactive Tableau storytelling**.  

---

## 🧠 Methodology  

| **Stage** | **Process** | **Techniques & Methods** |
|------------|--------------|---------------------------|
| **1. Data Wrangling** | Cleaned, structured, and validated listing data | Missing value handling, deduplication, datatype correction |
| **2. Exploratory Data Analysis** | Examined distributions & feature correlations | Descriptive stats, boxplots, correlation matrices |
| **3. Modeling** | Quantified relationships between home features & price | Linear Regression (supervised), K-Means Clustering (unsupervised) |
| **4. Time-Series Analysis** | Explored population growth trends in Texas | Decomposition, ACF/PACF, stationarity testing |
| **5. Visualization** | Combined Python & Tableau visuals for storytelling | Scatterplots, choropleths, dashboards, regression overlays |

---

## 🧰 Tools & Libraries  

| **Category** | **Tools / Libraries** | **Purpose** |
|---------------|-----------------------|--------------|
| **Data Wrangling** | `pandas`, `numpy`, `os` | Data cleaning & transformation |
| **EDA & Visualization** | `matplotlib`, `seaborn`, `folium` | Statistical & geospatial visualization |
| **Modeling** | `scikit-learn`, `statsmodels` | Regression, clustering |
| **Time-Series** | `statsmodels.tsa`, `adfuller`, `plot_acf` | Trend analysis, decomposition |
| **API / Data Pulls** | `beaapi`, `json`, `requests` | U.S. Bureau of Economic Analysis API |
| **Dashboarding** | **Tableau Public** | Interactive data storytelling |

---

## 📊 Key Insights  
- **Home size** explains ~40% of price variation — the strongest single predictor.  
- **Regional patterns** show West & Northeast dominate the high-price spectrum.  
- **Clustering** identifies three natural affordability tiers (low, mid, high).  
- **Population growth** in Texas aligns closely with rising property values.  

---

## 🌎 Dashboards  
Explore the interactive story on **[Tableau Public →](https://public.tableau.com/)**  
*(link your published Tableau project here)*  

---

## 📂 Repository Structure  

- ├── data/ # Raw & cleaned datasets
- ├── notebooks/
- │ ├── 01_data_cleaning.ipynb
- │ ├── 02_eda.ipynb
- │ ├── 03_regression.ipynb
- │ ├── 04_clustering.ipynb
- │ └── 05_time_series.ipynb
- ├── visuals/ # Exported figures & charts
- ├── tableau/ # Packaged Tableau dashboards
- └── README.md


---

## 📈 Results Summary  
- **R² = 0.40** — Linear regression shows strong explanatory power for size → price.  
- **K-Means (k=3)** — Segmented markets into affordable, mid-tier, and luxury zones.  
- **ADF test:** Texas population growth series non-stationary; differencing achieved stability.  

---

## 🚀 Future Work  
- Integrate **median income & demographics** for socioeconomic context.  
- Develop **regional predictive models** (e.g., Texas price forecasting).  
- Automate **API refresh pipelines** for continuous housing-market monitoring.  

---

## 🧩 Author  
**Yuliia Fliorko**  
📍 *Data Analyst | M.S. Data Science @ Boston University*  
💼 [LinkedIn](https://public.tableau.com/app/profile/yuliia.fliorko/viz/Story_17629093650820/WhatMakesHousePrice) | [Tableau Story Board](https://www.linkedin.com/in/yuliia-fliorko/) | [Portfolio](#)
