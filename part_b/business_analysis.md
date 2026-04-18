## B1. Problem Formulation

### (a)
The target variable is **items_sold**.

The input features include store size, promotion type, location type, competition density, and time-based features such as month and festival indicators.

This is a **supervised regression problem** because the goal is to predict a continuous numerical value (number of items sold).

---

### (b)
Using total sales revenue as a target variable can be misleading because revenue depends on pricing, discounts, and product mix.

Items sold (sales volume) is a more reliable measure because it directly reflects customer demand and promotion effectiveness.

This illustrates the principle that the target variable should align closely with the business objective and should not be influenced by external or confounding factors.

---

### (c)
Instead of using a single global model, a better approach is to use **segmented models** based on store type or location (urban, semi-urban, rural).

Alternatively, a hierarchical or cluster-based modeling approach can be used.

This accounts for differences in customer behavior across stores and improves prediction accuracy.

## B2. Data and EDA Strategy

### (a)
The data from different tables should be joined using appropriate keys such as store_id, promotion_id, and date.

The final dataset should have one row per **store per day (or per transaction period)**.

Aggregations such as total items sold, average basket size, and total visits per period should be computed before modeling.

---

### (b)
EDA steps include:

1. **Distribution of items_sold**  
   To check skewness and outliers.

2. **Promotion-wise performance analysis**  
   To compare effectiveness of different promotions.

3. **Time-series trends**  
   To identify seasonality and trends.

4. **Correlation analysis**  
   To understand relationships between variables.

These insights help in feature engineering and model selection.

---

### (c)
If 80% of transactions have no promotion, the dataset is imbalanced.

This may cause the model to underestimate the effect of promotions.

To address this:
- Use stratified sampling or weighting
- Create separate models for promotion vs non-promotion
- Perform resampling techniques

## B3. Model Evaluation and Deployment

### (a)
The data should be split using a **time-based split**, where earlier data is used for training and recent data for testing.

A random split is inappropriate because it can leak future information into the training set.

Evaluation metrics:
- **RMSE**: Measures overall prediction error
- **MAE**: Measures average absolute error

Lower values indicate better performance.

---

### (b)
Feature importance can be used to identify which variables influenced the model’s prediction.

For example, seasonal features (month, festivals) may explain why different promotions are recommended at different times.

These insights can be communicated to the marketing team using charts and simple explanations.

---

### (c)
The trained model should be saved using tools like joblib or pickle.

New monthly data should be processed using the same pipeline and fed into the model to generate predictions.

Monitoring should include:
- Tracking prediction errors over time
- Detecting data drift
- Retraining the model when performance degrades