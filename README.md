# Flight Delay Analysis & Prediction

Predicts airline delays using ML (XGBoost, LightGBM, CatBoost). Includes:
- EDA (distribution, delay causes, temporal patterns if available)
- Regression: predict delay minutes (`arr_delay`)
- Classification: predict delay flag (delay > 15 min)
- **OAI** (Operational Adjustability Index) to emphasize controllable delays (`carrier_delay`, `late_aircraft_delay`)
- **SHAP** explainability, with OAI-weighted feature importance
- Confusion Matrix heatmaps and ROC curves auto-saved to `/images`

## Structure
```
flight-delay-prediction/
 ├── flight_delay_analysis.ipynb
 ├── Airline_Delay_Cause.csv        # (optional: include if license permits)
 ├── requirements.txt
 ├── README.md
 ├── LICENSE
 └── images/                        # auto-saved plots will appear here
```

## Quickstart
```bash
pip install -r requirements.txt
# open and run the notebook
```

## Notes
- Expected columns (lowercase): `arr_delay`, `carrier_delay`, `weather_delay`, `nas_delay`, `security_delay`, `late_aircraft_delay`
- You may add temporal fields (month, dow) if available for richer EDA.

## License
MIT
