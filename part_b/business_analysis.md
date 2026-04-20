B1. Problem Formulation

### (a)
In this scenario, our objective is to forecast the quantity of items that will be sold in a retail establishment during a promotional event.

Thus, the target variable is **items_sold**.

The input features may encompass factors such as the size of the store, the nature of the promotion, the location (whether urban or rural), the level of competition surrounding the store, and temporal features like the month or the occurrence of a festival.

This constitutes a **supervised learning regression problem** since we are estimating a numerical value (items sold) rather than categorizing it.

### (b)
Utilizing total revenue as a metric is not always advisable, as revenue figures can fluctuate due to factors such as pricing strategies, discounts, or high-cost products.

For instance, a retailer might generate substantial revenue by selling a limited number of high-priced items; however, this does not necessarily indicate that the promotional efforts were successful.

The quantity of items sold serves as a more accurate indicator, as it directly reflects the volume of products purchased by customers.

This highlights a crucial concept in machine learning:
it is essential to select a target variable that genuinely aligns with the business objectives.

---

### (c)
Utilizing a single model for all 50 stores may not yield optimal results, as various stores exhibit distinct behaviors.

For instance, urban stores and rural stores might react differently to identical promotions.

A more effective strategy is to categorize stores according to their attributes (such as location or size) and develop individual models, or to adequately incorporate these variations into the model.

This approach enhances accuracy and renders predictions more realistic.

---
## B2. Data and EDA Strategy

### (a)
The data is sourced from various tables, necessitating their integration.

We can merge them by utilizing shared columns such as store_id and date.

The resulting dataset ought to contain a single row for each store corresponding to each day or time frame.

Prior to modeling, we can compute valuable metrics such as total items sold daily, average basket size, or the number of visits.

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

### (b)
Prior to constructing the model, it is essential to examine the data.

Several key aspects to investigate include:

- Distribution of items_sold → to determine whether the data is balanced or skewed
- Effectiveness of various promotions → to identify which promotion yields better results
- Trends over time → to assess seasonality (such as festivals or weekends)
- Correlation among variables → to comprehend relationships

These procedures assist us in gaining a deeper understanding of the data and in identifying which features are significant.
### (c)
If most transactions (like 80%) happen without promotion, the data is imbalanced.

This can make the model ignore the effect of promotions.

To handle this, we can:
- Give more importance (weight) to promotion data  
- Analyze promotion and non-promotion separately  
- Use better sampling techniques  

---

## B3. Model Assessment and Implementation

### (a)
Given that this data is time-dependent, it is essential to partition the data according to time.

The older dataset is utilized for training purposes, while the more recent dataset is reserved for testing.

A random division is inappropriate as it may intermix historical and future data, which is not realistic.

For the purpose of evaluation, we can employ:
- RMSE → indicates the extent to which predictions deviate from actual values
- MAE → represents the average error

Lower values indicate superior performance.

---

### (b)
Feature importance aids in comprehending the rationale behind the model's decisions.

For instance, the model might suggest varying promotions in December and March due to seasonal variations or holidays.

We can clarify this to the marketing team by utilizing straightforward charts and illustrations, demonstrating which features impacted the decision.

### (c)
Upon completion of training, the model can be preserved utilizing tools such as pickle or joblib.

Every month, fresh data is organized in the identical format and fed into the model to obtain predictions.

It is also essential to oversee the model by assessing whether errors are escalating over time.

Should performance decline, we have the option to retrain the model with the new data.
