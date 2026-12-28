StayGuard: Hotel Booking Cancellation Prediction and Overbooking Optimisation

Predicts which hotel bookings are likely to be cancelled and uses those predictions to forecast daily cancellations, simulate overbooking policies and target reminder calls.

DATASET
Hotel Booking Demand (Antonio, de Almeida and Nunes, Data in Brief, Vol. 22, 2019).
Public copy: TidyTuesday, 11 Feb 2020 (github.com/rfordatascience/tidytuesday), also on Kaggle as "Hotel booking demand".
119,390 anonymised bookings from 2 hotels in Portugal, July 2015 to August 2017.

APPROACH
1. Clean the data and remove leakage columns (information only known after a cancellation).
2. Explore cancellation drivers: lead time, special requests, market segment, deposit type.
3. Compare Logistic Regression, Random Forest and Histogram Gradient Boosting on a time-based split (train to Aug 2016, validate Sep to Dec 2016, test Jan to Aug 2017).
4. Build a daily cancellation forecast, an overbooking simulation and a reminder watchlist.
5. Optionally generate plain-language explanations with the Gemini API.

RESULTS (UNSEEN 2017 DATA)
- Logistic Regression: ROC-AUC 0.852, PR-AUC 0.810
- 81% of bookings flagged as risky were actually cancelled
- Daily forecast error 38% lower than a flat-average baseline (5.68 vs 9.20 cancellations per day)
- Simulated overbooking and reminder policies show potential revenue gains; these depend on assumed costs (see notebook)

FILES
- StayGuard_Hotel_Cancellation.ipynb: full analysis notebook
- daily_cancellation_forecast.csv: actual vs predicted vs baseline cancellations per hotel per day
- high_risk_bookings_watchlist.csv: high-risk bookings sorted by expected loss
- monthly_revenue_at_risk.csv: expected vs actual lost revenue by hotel and month
- overbooking_policy_simulation.csv: overbooking levels with rooms recovered, guests turned away and net value

HOW TO RUN
Open the notebook in Google Colab or Jupyter and run all cells. The dataset downloads automatically; if the download fails, upload hotels.csv when prompted. For the optional Gemini section, store an API key as GEMINI_API_KEY in Colab Secrets.

TOOLS
Python, pandas, NumPy, scikit-learn, Matplotlib, Gemini API

LIMITATIONS
Two hotels in one country, pre-pandemic data. Revenue figures are simulations based on assumed costs.
