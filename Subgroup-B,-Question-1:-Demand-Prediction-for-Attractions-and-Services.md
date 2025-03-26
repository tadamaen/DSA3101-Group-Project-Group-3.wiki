## Demand Prediction for Attractions and Services

### Business Question

How can we predict visitor demand for attractions and services using historical trends, weather, and events to optimize resources and enhance customer experience?

### Data and Analysis

Historical average wait times from Thrill Seek, along with weather data (temperature, rainfall) from Meteorological Services Singapore was used. Events and holidays (public, school)  were included as external factors. Feature engineering was conducted to create variables - day of the week, ride type, and thrill level. To capture non-linear relationships, machine learning models XGBoost and RandomForest were explored for wait time prediction. ARIMA was also explored.

### Key Insights

Across machine learning models, hourly wait time predictions for a single ride have lower R² due to greater variance, while aggregated average wait times show higher RMSE since averaging loses time-based patterns reduces predictive accuracy.

Image 1: Predictions of hourly wait times on 28 February 2025 for Accelerator Ride, using XGBoost

<img width="600" alt="Screenshot 2025-03-26 at 4 04 18 PM" src="https://github.com/user-attachments/assets/900c235f-ed1d-454a-8f89-bdcfdaf8fbcd" />

Image 2: Predictions of average wait times for each ride for February 2025, using XGBoost

<img width="600" alt="Screenshot 2025-03-26 at 4 04 07 PM" src="https://github.com/user-attachments/assets/72274ea5-a123-48cf-a641-ddbee6246c25" />

### Business Impact

Accurate wait time predictions enable better staff allocation and allow visitors to plan rides, enhancing the overall park experience.