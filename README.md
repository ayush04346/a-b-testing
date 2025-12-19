# Marketing A/B Testing Analysis

This project analyzes the effectiveness of a marketing ad campaign using A/B testing methodologies. By comparing a test group (users exposed to ads) against a control group (users exposed to Public Service Announcements - PSAs), we determine if the ads result in a statistically significant increase in user conversions.

## 🛠️ Tech Stack

- **Python 3**
- **Pandas**: Data manipulation and aggregation
- **Matplotlib & Seaborn**: Data visualization
- **Scipy**: Statistical hypothesis testing (Independent T-test)
- **NumPy**: Numerical operations and percentile calculation

## 📊 Project Overview

### Dataset

The analysis uses the `marketing_AB.csv` dataset containing marketing campaign data with the following key columns:
- `user id`: Unique user identifier
- `test group`: Assignment to either 'ad' (test group) or 'psa' (control group)
- `converted`: Binary indicator of conversion (0 or 1)
- `total ads`: Number of ads viewed by each user
- `most ads day`: Day of the week with highest ad exposure
- `most ads hour`: Hour of the day with highest ad exposure

## 📈 Analysis Workflow

### 1. Data Loading & Cleaning
- Loaded dataset and checked for structure and null values
- Performed **Outlier Detection** on the `total ads` column using the Interquartile Range (IQR) method
- Evaluated whether to remove outliers, considering that high-volume viewers may represent valuable engaged users

### 2. Exploratory Data Analysis (EDA)
- Analyzed the distribution of "Total Ads" viewed across users
- Visualized the count of users in Test (Ad) vs. Control (PSA) groups
- Examined conversion counts by day and hour
- Identified class imbalance between test and control groups
- Discovered heavy right-skew in ad exposure distribution

**Key EDA Findings:**
- Significant class imbalance with more users in the Test Group (Ad)
- Peak engagement times varied but volume was consistent
- Initial visual inspection suggested higher conversion rates for the Ad group

### 3. A/B Testing
- Split data into **Group A** (Ad) and **Group B** (PSA)
- Calculated conversion rates for both groups
- Conducted an **Independent T-test** (assuming unequal variance) to determine statistical significance
- Re-evaluated with full dataset to capture high-engagement users

## 📝 Hypothesis

### Null Hypothesis ($H_0$)
There is no difference in the conversion rate between the ad group and the PSA group.

### Alternative Hypothesis ($H_1$)
The ad group has a different conversion rate compared to the PSA group.

## 🔬 Results

### Conversion Rates Observed
- **Group A (Ad Campaign):** 2.55% conversion rate
- **Group B (PSA Control):** 1.79% conversion rate
- **Lift:** 0.76 percentage points improvement

### Statistical Testing (T-Test Results)
- **T-Statistic:** 8.657 (indicates a large difference between group means)
- **P-Value:** 5.10e-18 (< 0.0000001%)
- **Significance Level (α):** 0.05

### Statistical Decision
**REJECT the Null Hypothesis ($H_0$)**

Since p-value < α (5.10e-18 < 0.05), we have strong statistical evidence that the marketing ad campaign resulted in a significantly higher conversion rate compared to the control group.

## 💡 Business Interpretation

1. **Strong Statistical Significance**: The probability that this result occurred by random chance is virtually zero.

2. **Practical Impact**: The Ad group performed 0.76 percentage points better than the PSA group, representing a 42.5% relative improvement in conversion rate.

3. **Recommendation**: The marketing campaign is effective and statistically validated. It is recommended to **scale the ads** to a broader audience, as they drive significantly more conversions than the baseline PSA control.

## 📁 Project Structure

```
a_b_testing.ipynb          # Main analysis notebook
marketing_AB.csv.zip       # Dataset (compressed)
README.md                  # This file
```

## 🚀 How to Use

1. **Extract the data**: Unzip `marketing_AB.csv.zip` to access the dataset
2. **Run the notebook**: Open `a_b_testing.ipynb` in Jupyter Notebook or JupyterLab
3. **Execute cells**: Run cells sequentially to reproduce the analysis and visualizations

## 📊 Key Visualizations

The notebook includes several visualizations:
- Distribution of conversion counts
- Conversion rates by day of week
- Test vs. Control group size comparison
- Histogram of ad exposure (peak hours)
- Box plots showing ad distribution before/after outlier treatment
- Bar charts comparing conversion rates between groups

## 🎯 Conclusion

The A/B test conclusively demonstrates that the marketing ad campaign significantly outperforms the PSA control group. With a t-statistic of 8.657 and a p-value approaching zero, the evidence is overwhelming. Organizations should confidently scale this ad campaign to maximize conversions and revenue.

---

**Analysis Date:** December 2025  
**Analyst:** A/B Testing Analysis Project  
**Confidence Level:** 95% (α = 0.05)
