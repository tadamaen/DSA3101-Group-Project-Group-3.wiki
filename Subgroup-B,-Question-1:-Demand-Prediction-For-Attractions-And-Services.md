### Business Question 
How can we predict visitor demand for attractions and services using historical trends, weather, and events to optimize resources and enhance customer experience?
### Data and Analysis
We used historical average wait times from Thrill Seek, along with weather data (temperature, rainfall) from Meteorological Services Singapore. Event dates and public holidays were also included as external factors. Feature engineering was conducted to create variables like day of the week, ride type, and thrill level. To capture non-linear relationships, machine learning models such as XGBoost and RandomForest were explored for wait time prediction, with R² scores used for evaluation. ARIMA was also explored.
### Key Insights
XGBoost and RandomForest performed well for average wait times for each ride, but struggled with hourly predictions due to high variation.
### Business Impact
Accurate wait time predictions enable better staff allocation and allow visitors to plan rides, enhancing the overall park experience.