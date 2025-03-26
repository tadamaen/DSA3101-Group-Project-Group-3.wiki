## Predicting Guest Complaints And Service Recovery

### Business Question

**How can we leverage historical review data to proactively detect and address guest complaints, improving satisfaction, protecting its online reputation, and driving repeat visits?**


### Data And Analysis 

Using a dataset of over 50,000 TripAdvisor reviews for USS, we combined review text and titles to classify reviews as "complaints" (1–2 stars) or "non-complaints" (3–5 stars). A TF-IDF vectorizer paired with an SVM model was used for classification, and Latent Dirichlet Allocation (LDA) was applied to identify recurring themes within the complaints.

### Key Insights

The model performs well overall with a 94% accuracy and strong precision and recall for non-complaints. It also shows reasonable performance in identifying complaints, with a precision of 0.62 and recall of 0.64, which is notable given the smaller number of complaint samples (792 vs. 9389). 

![](https://media-hosting.imagekit.io//c25fcdd1b8bf4a60/Screenshot%202025-03-25%20at%206.48.00%E2%80%AFAM.png?Expires=1837560529&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=Xyt7KJEpmEwZ5qgWzzqyVlMGphZNRw-Xafi~Erm1vlPQx4hnyt9-sHYTZ7~Iol9gTslrtK-hFDW0auA-eO~JeMiBdvAW3zuy-bQ4m420syI0bz8N74LmeU7FowsJR2vUFgf5KWTqxO5VdeirDfftgML2~8kx~bJtbb1cM9BJxO6KePgreSpjkmrQqDBIfBlG2mitifHE43Jr68mWU9GwmZoSd9GBVCrptGVBINpY9NTwT57ZOj~edEHOzGQz~~qVhXOJgS0BbyJY~PcA6rg4R-OAGmU7cyKzob3gqhvhsxIYnEB5Hy9-W1RKjB~dYncfJ0ynC4BZMAbbEOl3qSsDvg__)

Image 1: _TF-IDF word cloud of visitor complaints at Universal Park, highlighting wait times, pricing, crowds, and staff issues_

### Business Impact

By identifying dissatisfied guests through post-visit surveys, we can address concerns early and reduce the chances of negative public reviews. When we respond quickly with thoughtful service recovery, like personal outreach or compensation, we have a better chance of turning the experience around and building loyalty. Over time, recurring themes in guest feedback help us spot areas for improvement and make smarter decisions about where to focus our efforts, ultimately creating a better experience for everyone.


