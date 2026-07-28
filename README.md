# Customer Segmentation and Visualization using K-Means Clustering & PCA

## Objective
The primary objective of this project is to segment shopping mall customers into distinct groups based on their demographic attributes, annual income, and spending behavior. By leveraging unsupervised machine learning techniques—specifically **K-Means Clustering** and **Principal Component Analysis (PCA)**—the mall management can better understand customer archetypes, evaluate spending patterns, and execute data-driven targeted marketing campaigns to maximize customer engagement and revenue.

---

## Dataset
* **Dataset Name:** Mall Customers Dataset
* **Source / Link:** [Kaggle - Customer Segmentation Tutorial in Python](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
* **Attributes:**
  * `CustomerID`: Unique identifier for each customer (removed during preprocessing).
  * `Gender`: Categorical feature (Male/Female).
  * `Age`: Continuous numerical feature (18 to 70 years).
  * `Annual Income (k$)`: Continuous numerical feature ($15k to $137k).
  * `Spending Score (1-100)`: Numerical score assigned by the mall based on customer behavior and spending habits.

---

## Libraries Used
The analysis and model development were implemented using the following Python libraries:

* **Data Handling & Processing:**
  * `pandas`: For data loading, manipulation, and statistical summaries.
  * `numpy`: For numerical computations and matrix operations.
* **Data Preprocessing & Machine Learning:**
  * `scikit-learn` (`StandardScaler`): For standardizing numerical features to zero mean and unit variance.
  * `scikit-learn` (`LabelEncoder`): For converting categorical text data into numerical representations.
  * `scikit-learn` (`KMeans`): For unsupervised clustering and centroid optimization.
  * `scikit-learn` (`PCA`): For dimensionality reduction and 2D feature projection.
* **Data Visualization:**
  * `matplotlib`: For generating figure plots, axes formatting, and customization.
  * `seaborn`: For enhanced aesthetic visualization, color palettes, and scatter plots.

---

## Methodology

### Step 1: Data Understanding & Exploration
1. Loaded the dataset using Pandas and inspected the first 5 records.
2. Differentiated features into categorical (`Gender`) and numerical (`CustomerID`, `Age`, `Annual Income`, `Spending Score`).
3. Reviewed summary statistics (mean, min, max, standard deviation) and structural information (`info()`).

### Step 2: Data Preprocessing
1. Verified that there were zero missing values across all records.
2. Dropped non-informative identifier columns (`CustomerID`).
3. Encoded categorical variables (`Gender`) using binary numerical conversion (`LabelEncoder`).
4. Standardized all features using `StandardScaler` to ensure distance-based metrics in K-Means are not skewed by feature scales.

### Step 3: Model Development
1. Computed Within-Cluster Sum of Squares (WCSS/Inertia) across a range of $K = 1$ to $10$.
2. Determined the optimal number of clusters ($K = 5$) using the Elbow Method.
3. Trained the K-Means Clustering model with $K = 5$ (`init='k-means++'`, `random_state=42`).
4. Assigned cluster labels to each customer in the dataset.
5. Applied Principal Component Analysis (PCA) to reduce the 4-dimensional feature space into 2 principal components (`PCA1` and `PCA2`).

### Step 4: Visualization & Evaluation
1. Plotted the **Elbow Curve** to illustrate WCSS reduction.
2. Rendered a 2D scatter plot comparing **Annual Income vs. Spending Score** across assigned clusters.
3. Rendered a 2D scatter plot in **PCA Space (`PCA1` vs `PCA2`)** to evaluate cluster separation.

---

## Results

### Optimal Cluster Selection
The Elbow Curve demonstrated a clear inflection point (bend) at **$K = 5$**. Prior to $K = 5$, WCSS decreased rapidly ($800 
ightarrow 330$); beyond $K = 5$, the rate of decrease diminished significantly.

### Identified Customer Archetypes
The five customer segments revealed by the model are defined as follows:

| Cluster | Name | Characteristics | Marketing Strategy |
| :--- | :--- | :--- | :--- |
| **0** | **Target / High Spenders** | High Annual Income, High Spending Score | Exclusive VIP offers, luxury product showcases, loyalty rewards. |
| **1** | **Careful / Conservative** | High Annual Income, Low Spending Score | Targeted premium incentives, personalized promotions to encourage spending. |
| **2** | **Moderate / Average** | Medium Annual Income, Medium Spending Score | General sales promotions, seasonal discounts, steady retail campaigns. |
| **3** | **Careless / Impulsive** | Low Annual Income, High Spending Score | Trend-focused marketing, flash sales, limited-time discount deals. |
| **4** | **Frugal / Budget Shoppers** | Low Annual Income, Low Spending Score | Value-for-money offers, essential item discounts, clearance sales. |

### PCA Visual Utility
Reducing the 4-dimensional feature dataset (`Gender`, `Age`, `Annual Income`, `Spending Score`) to 2 principal components enabled direct 2D scatter plot visualization. The PCA projection confirmed that the five clusters remain distinct and well-separated in the reduced subspace while retaining the majority of original dataset variance.

---

## Conclusion
This customer segmentation study successfully grouped shopping mall visitors into five distinct behavioral segments using K-Means clustering and Principal Component Analysis. 

* **Key Findings:** Customer behavior in this dataset is strongly partitioned along income and spending dimensions, with age and gender providing secondary variance.
* **Business Applications:** Mall management can replace generic marketing with personalized, segment-specific strategies—improving promotional ROI and boosting customer retention.
* **K-Means Limitation:** K-Means assumes spherical, equal-variance clusters and is sensitive to initial centroid selection and extreme outliers.
* **PCA Advantage:** PCA effectively compresses multi-dimensional feature spaces into 2D orthogonal axes, eliminating multicollinearity and facilitating clear visual inspection while preserving maximum variance.
