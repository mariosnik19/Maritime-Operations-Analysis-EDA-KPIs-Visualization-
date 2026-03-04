# Maritime Data Analysis & Visualization (Synthetic Shipping Ops)

Mini project για portfolio (GitHub) με **data analysis + visualization** πάνω σε *συνθετικά* (synthetic) ναυτιλιακά δεδομένα.
Ο στόχος είναι να δείξεις πρακτικά skills σε:
- data cleaning / EDA
- KPI definition (revenue, opex, margin)
- time series & route performance plots
- απλά insights για delays, weather, fuel costs & emissions

> Τα δεδομένα είναι **συνθετικά** για demo purposes (δεν είναι πραγματικά στοιχεία εταιρείας).

## Δομή φακέλων
```
maritime-data-analysis-project/
├─ Maritime_Operations_Analysis.ipynb
├─ requirements.txt
├─ README.md
└─ data/
   └─ maritime_operations.xlsx
```

## Setup
```bash
# (προαιρετικά) δημιουργία venv
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

pip install -r requirements.txt
```

## Run
Άνοιξε το notebook στο Jupyter / VS Code και κάνε **Run All**:
- φορτώνει το Excel (`data/maritime_operations.xlsx`)
- κάνει cleaning (missing values, types)
- φτιάχνει KPIs (fuel cost share, margin %, emissions per TEU)
- παράγει plots (time series, route ranking, correlations, distributions)

## Παραδοχές (για να είναι ρεαλιστικό)
- Revenue = TEU × Freight Rate
- Fuel cost = Fuel consumption × Fuel price
- Delay hours επηρεάζεται από weather_index (0–1)
- Emissions ~ fuel_consumption × 3.114 (illustrative factor)

## Ιδέες για επέκταση
- forecasting (π.χ. monthly revenue) με SARIMAX/Prophet
- anomaly detection σε delays ή margins
- dashboard σε Streamlit
- segmentation ανά vessel / route / seasonality
