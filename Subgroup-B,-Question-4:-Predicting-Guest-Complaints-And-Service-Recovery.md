## Predicting Guest Complaints And Service Recovery

### Business Question

**How can we leverage review data to proactively detect and address guest complaints, improving satisfaction, protecting its online reputation, and driving repeat visits?**


### Data And Analysis 

Using 50,000+ TripAdvisor reviews, we classified complaints (1–2 stars) vs. non-complaints (3–5 stars) using TF-IDF and an SVM model. LDA was then applied to extract common themes from complaint reviews.

### Key Insights

The model achieved 94% accuracy, with strong precision and recall for non-complaints. Despite fewer complaint samples (792 vs. 9,389), it maintained reasonable performance in detecting complaints (precision: 0.62, recall: 0.64).

![](https://media-hosting.imagekit.io//c25fcdd1b8bf4a60/Screenshot%202025-03-25%20at%206.48.00%E2%80%AFAM.png?Expires=1837560529&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=Xyt7KJEpmEwZ5qgWzzqyVlMGphZNRw-Xafi~Erm1vlPQx4hnyt9-sHYTZ7~Iol9gTslrtK-hFDW0auA-eO~JeMiBdvAW3zuy-bQ4m420syI0bz8N74LmeU7FowsJR2vUFgf5KWTqxO5VdeirDfftgML2~8kx~bJtbb1cM9BJxO6KePgreSpjkmrQqDBIfBlG2mitifHE43Jr68mWU9GwmZoSd9GBVCrptGVBINpY9NTwT57ZOj~edEHOzGQz~~qVhXOJgS0BbyJY~PcA6rg4R-OAGmU7cyKzob3gqhvhsxIYnEB5Hy9-W1RKjB~dYncfJ0ynC4BZMAbbEOl3qSsDvg__)

Image 1: _TF-IDF word cloud of visitor complaints at Universal Park, highlighting wait times, pricing, crowds, and staff issues_

### Business Impact

Identifying dissatisfied guests through surveys enables early intervention and reduces negative reviews. Timely, thoughtful service recovery builds loyalty, while recurring feedback themes guide continuous improvement for a better overall guest experience


