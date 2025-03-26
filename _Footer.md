
**Business Question:** How can we leverage historical review data to proactively detect and address guest complaints, improving satisfaction, protecting its online reputation, and driving repeat visits?

**Data and Analysis:** Using a dataset of over 50,000 TripAdvisor reviews for USS, we combined review text and titles to classify reviews as "complaints" (1–2 stars) or "non-complaints" (3–5 stars). A TF-IDF vectorizer paired with an SVM model was used for classification, and Latent Dirichlet Allocation (LDA) was applied to identify recurring themes within the complaints.


**Key Insight:** The model accurately flags complaints. Common issues include long wait times, staff service, ride availability, and pricing. 



**Business Impact:** Early detection of dissatisfied guests through post-visit surveys can help reduce negative public reviews. Timely service recovery, such as outreach or compensation, enhances satisfaction and loyalty. Insights from recurring complaint themes can guide operational improvements and optimize resource allocation to elevate the guest experience.