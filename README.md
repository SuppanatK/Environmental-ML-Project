# Environmental Machine Learning Project: Predicting Municipal Solid Waste Generation in Bangkok

## 1. Project Overview

This project applies Machine Learning techniques to analyze and predict municipal solid waste generation across the 50 districts of Bangkok, Thailand.

The study investigates the relationship between district population and daily waste generation using environmental and demographic data from 2025 (B.E. 2568).

The main objective is to develop and compare different Machine Learning regression models to identify an appropriate model for estimating daily municipal waste generation.

## 2. Environmental Problem

Municipal solid waste management is one of the major environmental challenges in urban areas. Rapid urbanization and population growth can increase waste generation, creating pressure on waste collection, transportation, treatment, and disposal systems.

Bangkok consists of 50 districts with different population sizes and urban characteristics. Understanding the relationship between population and waste generation can help provide insights into waste management demands across districts.

This project therefore explores how population data can be used to estimate daily waste generation and support more effective urban waste management planning.

## 3. Dataset Source

The dataset used in this project is `Bangkok_trash_index.csv`.

**Dataset characteristics:**
- Location: Bangkok, Thailand
- Year: 2025 (B.E. 2568)
- Geographic coverage: 50 districts
- Original dataset: 1,000 rows and 7 columns
- Cleaned dataset: 50 rows and 7 columns

**Main variables:**

| Variable | Description |
|---|---|
| population_2568 | District population in 2025 |
| annual_waste_tons | Annual waste generation |
| daily_average_waste_tons | Average daily waste generation |
| waste_per_capita_kg_day | Calculated waste generation per capita |
| rank | District ranking |
| score | District score |

Dataset file: `data/Bangkok_trash_index.csv`

Original dataset source: [Insert original dataset URL or source organization here]

## 4. Research Questions

This project addresses the following research questions:

1. Is there a relationship between district population and daily municipal waste generation in Bangkok?
2. How accurately can Machine Learning models predict daily waste generation using population data?
3. Which Machine Learning model provides the best predictive performance?
4. What can the model results tell us about population and municipal waste management?

## 5. Methods

The project follows a Machine Learning workflow consisting of the following steps:

### 5.1 Data Preprocessing

- Removed empty rows and irrelevant records.
- Checked and converted data types.
- Checked for duplicate records.
- Selected relevant variables for analysis.
- Examined outliers while retaining valid district-level observations.

The original dataset was reduced from 1,000 rows to 50 district-level observations.

### 5.2 Feature Selection

The target variable was defined as:

- **Target (y):** `daily_average_waste_tons`

The input feature was:

- **Feature (X):** `population_2568`

Other variables were excluded to avoid data leakage, derived-variable duplication, or the use of variables with unclear definitions.

### 5.3 Feature Engineering

The project used the existing population variable as the main predictor without introducing additional engineered features.

### 5.4 Model Development

Five regression algorithms were developed and compared:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Support Vector Regression (SVR)

All models were developed using the same target variable and input feature to ensure a consistent comparison.

### 5.5 Hyperparameter Tuning

Random Forest was selected for further hyperparameter tuning.

The parameters explored included:

- `n_estimators`
- `max_depth`
- `min_samples_split`
- `min_samples_leaf`

The tuned model was subsequently evaluated against the original Random Forest model.

### 5.6 Model Evaluation

Model performance was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)

These metrics were used to compare prediction errors and the explanatory performance of each model.

## 6. Main Results

The initial model comparison produced the following R² scores:

| Model | R² Score |
|---|---:|
| Random Forest | 0.5777 |
| Linear Regression | 0.4533 |
| Gradient Boosting | 0.3281 |
| Decision Tree | 0.2560 |
| SVR | -0.0561 |

The Random Forest model achieved the highest R² score among the five models.

Its initial evaluation results were:

- MAE: 41.06 tons/day
- RMSE: 49.18 tons/day
- R²: 0.5777

These results indicate that Random Forest provided the strongest predictive performance among the evaluated models.

## 7. Best Model

**Random Forest Regressor** was identified as the best-performing model based on the initial model comparison.

However, hyperparameter tuning did not improve its performance.

The tuned Random Forest model produced:

- RMSE: 55.67 tons/day
- R²: 0.4589

Compared with the initial model, the tuned model showed a decrease in predictive performance.

Therefore, the original Random Forest model was retained as the best-performing model for this study.

## 8. Feature Importance

The Random Forest model used one input feature:

| Feature | Importance |
|---|---:|
| population_2568 | 1.00 (100%) |

Population was the only predictor included in the model. Therefore, it accounts for all of the model's feature importance.

This result reflects the model design rather than proving that population is the only factor influencing waste generation.

## 9. Environmental Interpretation

The analysis identified a positive relationship between district population and waste generation.

The correlation between population and daily average waste generation was approximately 0.5612, indicating a moderate positive relationship.

This suggests that districts with larger populations tend to generate more municipal solid waste.

However, population alone cannot fully explain differences in waste generation between districts. Other factors, such as commercial activities, tourism, consumption patterns, land use, and waste management practices, may also influence waste generation.

From an environmental management perspective, these findings highlight the importance of considering population distribution when planning waste collection and management services.

Future studies could incorporate additional socioeconomic, land-use, and environmental variables to improve prediction accuracy and provide a more comprehensive understanding of urban waste generation.

---

## 10. Project Structure

```text
Environmental-ML-Project/
│
├── README.md
├── data/
│   └── Bangkok_trash_index.csv
├── notebooks/
│   └── ML_analysis.ipynb
├── figures/
│   ├── model_comparison.png
│   └── feature_importance.png
└── requirements.txt
```

## 11. Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

