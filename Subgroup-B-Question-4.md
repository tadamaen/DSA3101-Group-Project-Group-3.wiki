 **Business Question:**How can we leverage historical review data to proactively detect and address guest complaints, improving satisfaction, protecting its online reputation, and driving repeat visits?


**Data and Analysis:** Using a dataset of over 50,000 TripAdvisor reviews for USS, we combined review text and titles to classify reviews as "complaints" (1–2 stars) or "non-complaints" (3–5 stars). A TF-IDF vectorizer paired with an SVM model was used for classification, and Latent Dirichlet Allocation (LDA) was applied to identify recurring themes within the complaints.

**Key Insight:**The model accurately flags complaints. Common issues include long wait times, staff service, ride availability, and pricing.

![Screenshot 2025-03-24 214614](https://imagekit.io/tools/asset-public-link?detail=%7B%22name%22%3A%22Screenshot%202025-03-25%20at%206.48.00%E2%80%AFAM.png%22%2C%22type%22%3A%22image%2Fpng%22%2C%22signedurl_expire%22%3A%222028-03-25T01%3A28%3A48.549Z%22%2C%22signedUrl%22%3A%22https%3A%2F%2Fmedia-hosting.imagekit.io%2F%2Fc25fcdd1b8bf4a60%2FScreenshot%25202025-03-25%2520at%25206.48.00%25E2%2580%25AFAM.png%3FExpires%3D1837560529%26Key-Pair-Id%3DK2ZIVPTIP2VGHC%26Signature%3DXyt7KJEpmEwZ5qgWzzqyVlMGphZNRw-Xafi~Erm1vlPQx4hnyt9-sHYTZ7~Iol9gTslrtK-hFDW0auA-eO~JeMiBdvAW3zuy-bQ4m420syI0bz8N74LmeU7FowsJR2vUFgf5KWTqxO5VdeirDfftgML2~8kx~bJtbb1cM9BJxO6KePgreSpjkmrQqDBIfBlG2mitifHE43Jr68mWU9GwmZoSd9GBVCrptGVBINpY9NTwT57ZOj~edEHOzGQz~~qVhXOJgS0BbyJY~PcA6rg4R-OAGmU7cyKzob3gqhvhsxIYnEB5Hy9-W1RKjB~dYncfJ0ynC4BZMAbbEOl3qSsDvg__%22%7D)
_Top complaint themes: wait times, pricing, crowds, and staff issues at Universal Park_

**Business Impact:** Early detection of dissatisfied guests through post-visit surveys can help reduce negative public reviews. Timely service recovery, such as outreach or compensation, enhances satisfaction and loyalty. Insights from recurring complaint themes can guide operational improvements and optimise resource allocation to elevate the guest experience.
