# Bike Sharing Demand — Exploratory Data Analysis & Interactive Dashboard

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Interactive%20Dashboard-FF4B4B?logo=streamlit&logoColor=white)

> **Live Dashboard:** [faturohmanw23.streamlit.app](https://faturohmanw23.streamlit.app/)

## Overview
An end-to-end **Data Analytics & Business Intelligence** project analyzing historical bike-sharing demand patterns. Built to help mobility operators optimize fleet allocation, staffing, and maintenance schedules based on temporal, seasonal, and weather drivers.

### Business Questions Answered
1. **Workday vs. Weekend Behavior:** Is bike utilization higher on working days compared to weekends/holidays?
2. **Seasonality:** Which seasons drive peak demand and require maximum fleet availability?
3. **Weather & Time Sensitivity:** How do weather conditions and commuting hours impact rental volume?
4. **Demand Segmentation:** How can daily rental intensity be clustered into actionable usage tiers (*Low*, *Medium*, *High*)?

---

## Key Insights & Business Recommendations

| Finding | Actionable Business Recommendation |
| :--- | :--- |
| **Higher Workday Utilization & Commute Peaks** (morning & evening rush hours) | Prioritize bike rebalancing at transit hubs and business districts before 07:00 and 16:30 on weekdays. |
| **Fall Season Peak Demand** | Schedule major fleet expansion and preventive maintenance *prior* to Fall to maximize uptime during peak revenue months. |
| **Strong Weather Sensitivity** (clear weather drives peak volume; rain/snow sharply reduces usage) | Shift routine fleet maintenance and battery/bike servicing to forecasted rainy/low-demand days to minimize lost rentals. |
| **Lower Weekend Baseline** | Introduce leisure-focused weekend passes or tourist route promotions to lift off-peak fleet utilization. |

---

## Dashboard Features

- **Interactive Filters:** Filter trends dynamically by date range and weather conditions.
- **4 Analytical Views:**
  1. **Overview** — Project scope, KPIs, and dataset context ([Bike Sharing Dataset](https://www.kaggle.com/c/bike-sharing-demand/data)).
  2. **Visualization** — Workday vs. weekend comparisons, seasonal trends, and weather impact charts.
  3. **Clustering** — Demand intensity segmentation into **Low**, **Medium**, and **High** usage days.
  4. **Conclusion** — Executive summary of key findings for decision-makers.

---

## Project Structure

```text
EDA_Bike_Explanatory/
├── Bike_Sharing_Dataset.ipynb   # Full EDA notebook (cleaning, statistical analysis, clustering)
├── dashboard/
│   └── dashboard.py             # Streamlit interactive dashboard application
├── data/                        # Historical bike-sharing dataset
├── requirements.txt             # Python dependencies
├── url.txt                      # Deployed Streamlit Cloud URL
└── README.md                    # Project documentation
```

---

## Tech Stack

- **Data Analysis:** Python, Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **BI / Web App:** Streamlit

---

## Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/CrxTan/EDA_Bike_Explanatory.git
cd EDA_Bike_Explanatory

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch the Streamlit dashboard
streamlit run dashboard/dashboard.py
```

Open **http://localhost:8501** in your browser, or view the live deployment at **[faturohmanw23.streamlit.app](https://faturohmanw23.streamlit.app/)**.
