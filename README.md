# Mini Project 2: Machine Learning for Car Market Analysis

This repository contains the solution for the car market analysis and prediction mini project, including data wrangling, regression, clustering, classification, and model deployment.

## Setup

```bash
pip install -r requirements.txt
```

## How to Run

Åbn `car_ml_project.ipynb` i Jupyter og kør **alle celler (Run All)**. Det er alt.  
Modellerne trænes automatisk under kørsel – ingen ekstra skridt nødvendige. Notebooken indeholder hele analysen, modellering, lagring og demonstration.

---

## Answers to Project Questions

### 1) Which are the most decisive factors, forming the price of a car?

Based on correlation analysis and feature importance from the Random Forest regression model:
- **Alder (age)** – Strong negative correlation: newer cars cost more
- **Milage** – Negative correlation: lower mileage typically means higher price
- **ccm2 (engine displacement)** – Positive correlation for premium/larger engines
- **mpg (fuel economy)** – Often negatively correlated with price (efficient small cars vs. powerful expensive ones)
- **Make and region** – Brand and geographic location influence price significantly

The Random Forest feature importance shows that **age (alder)** and **milage** are usually the strongest predictors, followed by technical specs like ccm2 and mpg.

---

### 2) Which make and model of a car is most popular, according to this data source? Which are its technical characteristics?

From the frequency analysis:
- **Ford Fiesta** is the most popular (511 listings), followed by **Toyota Aygo** (447), Ford Focus (431), Toyota Yaris (257), and Toyota Avensis (135).

Typical characteristics of Ford Fiesta / Toyota Aygo:
- Engine: ~1.0 L (1000 ccm), 5 doors
- Fuel economy: ~25–29 mpg
- Common price range: 60,000–150,000 DKK
- Often 3–7 years old at listing

---

### 3) Is there any obvious tendency in the preference of car models during the past 5–10 years?

- Smaller, fuel-efficient models (e.g. Aygo, Fiesta, Yaris) dominate the listings.
- Preferences have shifted toward **smaller engines** (1.0–1.5 L) and **better fuel economy**.
- **SUV-style models** (e.g. Kuga, RAV4, XC40) have increased in popularity in recent model years.
- The data suggests a trend toward **smaller, more efficient cars** with some growth in compact SUVs.

---

### 4) Do people in Denmark prefer big or small cars? How reliable is your answer?

Using engine displacement (ccm2) as a proxy for car size:
- A split around the median (e.g. 1500–1600 ccm) shows that **smaller cars** (below median) are more numerous in the dataset.
- The preference leans toward **small cars** (e.g. Aygo, Fiesta, Yaris) with 1.0–1.5 L engines.

**Reliability:**
- The conclusion is based on **listed ads**, not direct purchases.
- The dataset may be biased toward certain brands (Ford, Toyota, Volvo) and ad platforms.
- Regional and demographic effects are not fully controlled for.
- **Confidence: moderate** – direction is plausible, but external data would improve reliability.

---

### 5) Are there any locations in Denmark where expensive cars are preferred?

From average price by region (`groupby region, mean(price)`):
- **København (Copenhagen)** and **Nordsjælland** typically show higher average prices.
- **Region Hovedstaden** tends to have more expensive listings.
- Less urban regions (e.g. Nordjylland, Syd- og Sønderjylland) often have lower average prices.

These patterns may reflect income, urban vs. rural use, and different car preferences, but the data does not prove causation.

---

### 6) Which machine learning methods did we choose and why?

| Task | Method | Rationale |
|------|--------|-----------|
| **Regression (price, mpg)** | Random Forest Regressor | Handles mixed features, non-linearity, and gives feature importance; robust to outliers. |
| **Clustering** | K-Means | Simple, scalable, good for segmenting vehicles by similar attributes. |
| **Classification** | Random Forest Classifier | Good performance on tabular data, handles categorical encodings, and provides interpretability. |
| **Evaluation** | Silhouette Score (clustering) | Standard metric for cluster quality without labels. |
| **Preprocessing** | StandardScaler, LabelEncoder | Numeric scaling and categorical encoding for consistent model input. |

---

### 7) How accurate are the solutions? Meaning and difference between quality measures

**Regression – Price & Economy (mpg):**
- **RMSE (Root Mean Squared Error)**: Average prediction error in the same units (DKK or mpg). Penalizes large errors more. Our price model: RMSE ≈ 32,200 DKK.
- **MAE (Mean Absolute Error)**: Average absolute error; less sensitive to outliers.
- **R² (R-squared)**: Share of variance explained (0–1). Higher R² means better fit. Our price model: R² ≈ 0.91; mpg model: R² ≈ 0.5–0.8 (see notebook).

**Classification – Price segment:**
- **Accuracy**: Fraction of correctly classified samples. Our model: ≈ 84% accuracy on the 4 price segments (Budget, Economy, Mid-range, Premium). Good when classes are balanced.
- **Precision, Recall, F1**: Per-class metrics; useful when classes are imbalanced.
- **Confusion matrix**: Shows which segments are confused with each other.

**Clustering:**
- **Silhouette score**: Measure of cohesion vs. separation. Range -1 to 1; higher is better. Used to choose number of clusters.

---

### 8) What could be done for further improvement of model accuracy?

1. **More features**: Engine power, fuel type, transmission, equipment level.
2. **Feature engineering**: Interactions (e.g. age×milage), log(price), price per km.
3. **More data**: Additional sources and time periods.
4. **Outlier handling**: Winsorization, robust scaling, or dedicated outlier models.
5. **Hyperparameter tuning**: Grid search or Bayesian optimization for RF and K-Means.
6. **Other algorithms**: Gradient boosting (XGBoost, LightGBM), neural networks for large datasets.
7. **Cross-validation**: Stratified K-fold for stable performance estimates.
8. **Imputation**: Smarter handling of missing mpg (e.g. model-based imputation).

---

### 9) What were the challenges in the project development?

- **Missing values**: Many mpg values missing; handled with median imputation.
- **Mixed data**: Combining numeric and categorical features required encoding and scaling.
- **Outliers**: Extreme prices and mileage; addressed with basic filtering.
- **Regional heterogeneity**: Different regions have different car mixes; model may be less accurate in underrepresented areas.
- **Class balance**: Price segments may be imbalanced; stratification and per-class metrics help.
- **Reproducibility**: Fixed random seeds and clear pipeline for reproducibility.

---

## Project Structure

```
assignment2/
├── car_ml_project.ipynb   # Hovedaflevering – al analyse, modeller og demonstration
├── requirements.txt       # Python-afhængigheder
├── README.md              # Denne fil (svarende på projektspørgsmål)
└── models/                # Gemte modeller (oprettes automatisk ved kørsel af notebook)
    ├── price_regression.pkl
    ├── mpg_regression.pkl
    ├── kmeans_cluster.pkl
    ├── price_classifier.pkl
    ├── scaler.pkl
    └── encoders.pkl
```
