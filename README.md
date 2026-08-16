# Predicting Housing Pressure in HBCU Communities

This project develops a machine learning framework to measure and predict relative housing pressure in communities surrounding Historically Black Colleges and Universities (HBCUs).

Using socioeconomic data derived from the **Mastercard Inclusive Growth Score (IGS) Tool**, the study analyzes **100 HBCUs across the United States** and constructs a **Housing Pressure Index (HPI)** from Affordable Housing, Net Occupancy, and Residential Real Estate Value indicators.

Four predictive models are evaluated:

- Linear Regression
- Random Forest Regression
- Gradient Boosting Regression
- XGBoost

Models are compared using **R², MAE, and RMSE**, with **Random Forest** achieving the strongest overall predictive performance (R² = 0.5759).

The project also uses feature-importance analysis to identify the socioeconomic indicators that contribute most to housing-pressure predictions, providing insight into the broader economic, social, and community conditions associated with housing pressure in HBCU communities.

> **Research note:** The Housing Pressure Index is a constructed proxy for relative housing pressure and should not be interpreted as a direct observed measure of housing affordability, availability, or instability.
