# Portugal Forest Fires — Machine Learning Prediction

Project developed for the Advanced Automation course at Instituto 
Superior Técnico (IST), Master's in Mechanical Engineering 
— Specialization in Systems, Robotics and AI.
Academic Year 2024/2025 — 1st Semester

## Contributors
- Pedro Vasques — [@Vasquez-505](https://github.com/Vasquez-505)
- José Contreras
- Aliya May Magno

## Project Overview

Machine learning models developed to predict annual forest fire 
burned area in Portugal using historical meteorological and 
environmental data — with direct implications for climate risk 
modelling and early warning systems.

In 2023 alone, 143,313 hectares burned in Portugal leaving 
9 people dead and 143 injured. Improving predictive models 
for fire risk is a critical environmental and public safety challenge.

## Dataset

- Annual Portuguese forest fire records spanning 1980–2000 
  and 2011–2020 (gap 2000–2011 due to data unavailability)
- Sources: IPMA Portal do Clima, Pordata, DGEG
- Features: maximum and average temperature, drought index 
  (Índice de Seca), days without precipitation, consecutive 
  days above 35°C, wind speed, humidity, vegetation data
- Outlier analysis via z-score method — identified 2014, 2015 
  and 2017 (Pedrógão Grande fire) as statistical outliers

## Models Implemented

**Linear Regression**
- Standard linear regression with 70/30 train/test split
- Ridge regularisation applied — no significant improvement
- Polynomial regression (degree 2) tested — severe overfitting
- Conclusion: linear relationships too weak for this dataset

**Support Vector Regression (SVR)**
- RBF kernel with grid search hyperparameter tuning
- Training R²: 0.60 | Testing R²: 0.024
- 2024 prediction: 97,824 ha (error: 33.29%)

**Decision Tree**
- Max depth 3, features: Drought Index + Days without precipitation
- Training R²: 0.90 | Testing R²: 0.11 (overfitting)
- 2024 prediction: 168,710 ha (error: 23.67% vs real 136,424 ha)

**Random Forest**
- 5-fold cross-validation grid search across 324 parameter combinations
- Feature importance analysis — top predictors identified
- Training R²: 0.91 | Testing R²: 0.11 (overfitting)
- 2024 prediction: 119,025 ha (error: 12.76% vs real 136,424 ha)

## Key Findings

- **Top predictors** of burned area: Days without precipitation, 
  Drought Index, Maximum Temperature, Average Temperature
- All models suffered from **overfitting** due to the limited 
  dataset size (31 annual observations after data gap removal)
- The 2000–2011 data gap is a critical limitation — these years 
  are essential context for predicting 2024 fire behaviour
- Some climate data from Portal do Clima was discovered to be 
  forecasted rather than historically recorded — a key data 
  quality issue identified during the project
- Random Forest achieved the best 2024 prediction (12.76% error) 
  despite poor generalisation on the test set
- Key conclusion: fire prediction is inherently difficult as 
  human factors (arson, forest maintenance) are not quantifiable

## Model Performance Summary

| Model | Train R² | Test R² | 2024 Prediction | Error |
|---|---|---|---|---|
| Linear Regression | 0.22 | -0.12 | 69,610 ha | 48.57% |
| SVR | 0.60 | 0.024 | 97,824 ha | 33.29% |
| Decision Tree | 0.90 | 0.11 | 168,710 ha | 23.67% |
| Random Forest | 0.91 | 0.11 | 119,025 ha | 12.76% |

Real 2024 burned area: **136,424 ha**

## Tech Stack
Python · scikit-learn · pandas · NumPy · Matplotlib · Jupyter Notebook
