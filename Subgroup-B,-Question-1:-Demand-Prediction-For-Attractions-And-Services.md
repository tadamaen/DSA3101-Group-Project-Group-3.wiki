### Business Question
How can we predict visitor demand for attractions and services using historical trends, weather, and events to optimize resources and enhance customer experience?

### Data and Analysis
Historical average wait times from Thrill Seek, along with weather data (temperature, rainfall) from Meteorological Services Singapore was used. Events and holidays (public, school)  were included as external factors. Feature engineering was conducted to create variables - day of the week, ride type, and thrill level. To capture non-linear relationships, machine learning models XGBoost and RandomForest were explored for wait time prediction. ARIMA was also explored.

### Key Insights
Across machine learning models, hourly wait time predictions for a single ride have lower R² due to greater variance, while aggregated average wait times show higher RMSE since averaging loses time-based patterns, reducing predictive accuracy.

<img src="https://media-hosting.imagekit.io//2b4e7ea8fb0544d5/Screenshot%202025-03-26%20at%204.04.18%E2%80%AFPM.png?Expires=1837584327&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=wfVRytUlo9iPJyuTmoccb6NGod1mUayjyJNSf3U0H8pjWC6sIIDJTit5iwM7Ny2FBDtiBScP635NihQGMDi0S8MZJBPQzy3oX7Pv0gjQz17gX9kqjTzBr7nzUlFUzujZP2RVkLqoqr2lyLm~KLHWJ8QvDCNmaaYlKIXGJnuJ667Nb96eHz28~148wfO6gSFaVlVme0JthMnGgX3NS9KvX1BwaD8Q3xJEoxRJJNoPeA8ekBEUhYR7aAz8DRkVYVdkjIFvUN0jB3L~jOuXVdQrROh-1bIkxnUYM9sXF2dzTFEW8zqyjGfMiP198GwCnXpe2N7cMjNTFH8~6LozlGPUTA__"       alt="Screenshot"       width="600">

Figure 1: Predictions of hourly wait times on 28 February 2025 for Accelerator Ride, using XGBoost

<img src="https://media-hosting.imagekit.io//b835a52a84df4f48/Screenshot%25202025-03-26%2520at%25204.04.07%25E2%2580%25AFPM.png?Expires=1837586131&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=06cy95c4pq8-CCPRT1kuotLytgYoEgQqcdI6z6~d-UlzTNJRyV4dGe1m~TqZ5~jKigOFAP6ReNsLCpoxsbdkS9BjA-UJI8hGV0VpjvY01oE5CU5oEbZPmIS4LZWWZF2Vf8X43JjWruEMKIJIcPhyLWOZmnFVntJ~mEbfkuJFc~kPPYIhZPf~AAtKIQFlXzxSMp7AVKl3lan1wXjg3idghhPX9Use1d6TtLj5oiEPqx6c6jx6dInVgl0Ro~gSEFBKHhtfNhQ7~HmRz3ZDw7OGOLgQiSlazbBxdkp6UWn6FUdoEmFdZ4couq-5MPl-Kxl50HRAKWQ15vmiAOsIlJZXew__" alt="Screenshot" width="600" />

Figure 2: Predictions of average wait times for each ride for February 2025, using XGBoost

### Business Impact
Accurate wait time predictions enable better staff allocation and allow visitors to plan rides, enhancing the overall park experience.