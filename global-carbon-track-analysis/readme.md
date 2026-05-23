# 🌍 Global Carbon Track Analysis
### An Econometric Modeling of Carbon Intensity and Decoupling Trajectories

---

## 📌 About the Project

This project analyzes the relationship between economic growth (GDP) and 
carbon dioxide (CO2) emissions across 219 countries from 1950 to 2022.

The core question: **Does a country always have to pollute more to earn more?**

Using 48,000+ rows of real scientific data from Our World in Data (OWID), 
this project builds a complete data analytics pipeline — from raw CSV to 
relational database to statistical proof to interactive dashboard.

---

## 🔍 Key Finding

| Metric | Result |
|--------|--------|
| Pearson Correlation (r) | 0.93 (Very Strong) |
| P-value | ≈ 0 (H0 Rejected) |
| Regression R-squared | 0.81 |
| India 2035 CO2 Forecast | 2,269 Million Tonnes |
| Countries Analyzed | 219 |
| Years Covered | 1950 to 2022 |

> GDP and CO2 are strongly coupled globally.
> Germany and USA have achieved Strong Decoupling.
> India is still in the Coupling phase — coal at 63% is the main driver.

---

## 🗄️ Database Schema

5-table MySQL relational schema (carbon_track database):

| Table | Type | Description |
|-------|------|-------------|
| entities | Parent (PK) | Country, year, GDP, population |
| emissions | Child (FK) | CO2, cumulative CO2, per capita |
| energy_sources | Child (FK) | Coal, gas, oil, cement CO2 |
| carbon_intensity | Derived (FK) | CO2 per dollar of GDP |
| decoupling_index | Derived (FK) | Coupling classification per year |

> Tables 4 and 5 are original derived analytical tables 
> calculated using Python — not present in the original dataset.

ER Diagram is available in er_diagram.png

---

## 🧹 Data Cleaning — 7 Steps

| Step | Action | Reason |
|------|--------|--------|
| 1 | Filter year >= 1950 | Pre-1950 data is sparse |
| 2 | Remove OWID regional aggregates | Not real countries |
| 3 | Convert year to integer | For timeline plotting |
| 4 | Keep GDP nulls as NaN | GDP=0 is economically impossible |
| 5 | Fill energy nulls with 0 | No recorded use = truly zero |
| 6 | Fill CO2 nulls with 0 | No emissions = zero |
| 7 | Remove duplicates | Data integrity |

Raw: 48,058 rows → Clean: 15,984 rows | 219 countries

---

## 📊 Charts Generated

- GDP vs CO2 Time Series — Coupling Effect visualization
- CO2 Emissions Comparison — Total and per capita
- Fuel Source Breakdown — Coal, gas, oil, cement per country
- Decoupling Status Count — Strong/Weak Decoupling vs Coupling
- Correlation Heatmap — GDP vs CO2 = 0.93
- India Regression Forecast — 2023 to 2035 prediction

---

## 🛠️ Tools and Technologies

| Tool | Purpose |
|------|---------|
| MySQL 8.0 | 5-table relational database |
| Python 3.10 | Data cleaning and analysis |
| Pandas | Data manipulation |
| Scipy.stats | Pearson correlation and hypothesis testing |
| Scikit-learn | Linear regression model |
| Matplotlib and Seaborn | EDA charts |
| Power BI Desktop | Interactive dashboard |
| Visual Studio Code | Development environment |

---

## 📂 Repository Structure
📁 global-carbon-track-analysis
├── carbon_track_analysis.ipynb   → Main analysis notebook
├── er_diagram.png                → MySQL ER diagram (5 tables)
├── carbon_analysis_charts.png    → All EDA charts
├── table1_entities.csv           → Country, GDP, population
├── table2_emissions.csv          → CO2 emissions data
├── table3_energy_sources.csv     → Fuel source breakdown
├── table4_carbon_intensity.csv   → CO2 per GDP (derived)
├── table5_decoupling_index.csv   → Coupling status (derived)
└── README.md                     → This file

---

## 📈 Hypothesis Testing

- H0: No significant correlation between GDP and CO2
- H1: Significant positive correlation exists
- Method: Pearson Correlation (scipy.stats)
- Result: r = 0.93, p-value ≈ 0
- Decision: **REJECT H0**

---

## 🔮 Regression Model — India CO2 Forecast

- Model: Linear Regression (scikit-learn)
- Training data: 69 years of India data (1951 to 2022)
- R-squared: 0.81

| Year | Predicted CO2 |
|------|--------------|
| 2025 | 2,045 Mt |
| 2030 | 2,114 Mt |
| 2035 | 2,269 Mt |

---

## 🌱 Key Insight
India  → Classic Coupling  (coal = 63% of emissions)
China  → Coupling transitioning slowly
USA    → Strong Decoupling after 2007
Germany → Best performer — 9 years Strong Decoupling

Green growth is not just possible — it is proven.
Germany and USA have already done it.

---

## 📋 Dataset

- Source: Our World in Data (OWID)
- URL: https://ourworldindata.org/co2-emissions
- License: Creative Commons BY 4.0 (free to use with attribution)
- Raw size: 48,058 rows × 79 columns

> Note: The cleaned CSV tables in this repository are derived 
> from the OWID CO2 dataset (CC BY 4.0).
> Data cleaning and analytical tables created by Bokka Sowjanya,
> SVIT Bengaluru, 2025-26.

---

## 👩‍💻 Author

**Bokka Sowjanya**
Department of CSE (Artificial Intelligence and Machine Learning)
Sai Vidya Institute of Technology, Bengaluru

---

## 📚 References

- Our World in Data: https://ourworldindata.org
- IPCC Report: https://www.ipcc.ch/report/ar6/wg3/
- Pandas: https://pandas.pydata.org
- Scikit-learn: https://scikit-learn.org
- MySQL: https://dev.mysql.com

---

*"Green growth is not just possible — it is proven by data."*