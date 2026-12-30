# Building Energy Efficiency Prediction (Heating & Cooling Load)

**ACE – AI & ML Winter series 2026 | Problem statement 8**

## 1. Project Overview
This project builds a Machine Learning regression pipeline to predict the **Heating Load (`Y1`)** and **Cooling Load (`Y2`)** of residential buildings based on 8 architectural and glazing parameters. 

## 2. Dataset
* **Source:** [UCI Machine Learning Repository – Energy Efficiency Dataset](https://uci.edu)
* **File Used:** `ENB2012_data.xlsx`
* **Size:** 768 simulated building configurations, 8 input features, and 2 continuous targets.
* **Features:** `Relative_Compactness`, `Surface_Area`, `Wall_Area`, `Roof_Area`, `Overall_Height`, `Orientation`, `Glazing_Area`, `Glazing_Area_Distribution` (plus engineered feature `Wall_to_Surface_Ratio`).

## 3. Workflow & Workshop Concepts Applied
1. **Data Cleaning & Outlier Detection (Modules 1 & 2):** Renamed columns, verified zero missing values and zero duplicates, and confirmed zero extreme outliers via the IQR rule and boxplots.
2. **Exploratory Data Analysis (Module 3):** Analyzed bimodal target distributions (driven by `3.5m` vs. `7.0m` building heights), glazing impact via barplots, and feature multicollinearity via a Pearson correlation heatmap.
3. **Preprocessing & Feature Engineering (Module 4):** Engineered `Wall_to_Surface_Ratio`, performed an 80/20 train-test split (`random_state=42`), and built a leak-free Scikit-Learn `ColumnTransformer` (`StandardScaler` for numerical features, `OneHotEncoder` for categorical features).
4. **Model Comparison & Hyperparameter Tuning (Modules 5, 6 & 7):** Evaluated Linear Regression, Ridge (L2), Lasso (L1), Decision Tree, and Random Forest separately for both targets, then tuned Random Forest using 5-Fold `GridSearchCV`.
5. **Explainability & Deployment (Module 7):** Visualized Actual vs. Predicted plots and Feature Importances, serialized the pipeline and models with `joblib`, and verified live inference on an unseen building record.

## 4. Final Tuned Model Results (Test Set)

| Target Variable | Best Model | MAE | RMSE | R² Score |
| :--- | :--- | :---: | :---: | :---: |
| **Heating Load (`Y1`)** | Tuned Random Forest | 0.3691 | 0.5353 | **0.9973** |
| **Cooling Load (`Y2`)** | Tuned Random Forest | 1.2206 | 1.7411 | **0.9673** |

## 5. Repository Structure
* `Building_Energy_Efficiency_Prediction.ipynb` – Complete Google Colab notebook with code, visualizations, and outputs.
* `energy_preprocessor.pkl` – Fitted Scikit-Learn `ColumnTransformer` preprocessing pipeline.
* `best_heating_model.pkl` – Tuned Random Forest Regressor for Heating Load (`Y1`).
* `best_cooling_model.pkl` – Tuned Random Forest Regressor for Cooling Load (`Y2`).
* `README.md` – Project documentation and results summary.

## 6. How to Run
1. Clone this repository or open `Building_Energy_Efficiency_Prediction.ipynb` in Google Colab / Jupyter Notebook.
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn openpyxl joblib`
3. Upload `ENB2012_data.xlsx` and run all cells top-to-bottom.

