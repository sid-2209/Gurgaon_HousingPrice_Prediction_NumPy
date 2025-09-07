# 🏠 Gurgaon Housing Price Predictor (from scratch with NumPy)

This project demonstrates how to build a **Linear Regression model from scratch** (using only NumPy) to predict housing prices in Gurgaon.  
It is intended as both a **learning resource** and a **mini-project** for practicing machine learning fundamentals.

---

## 📂 Repository Contents

- **`Gurgaon Housing Price Predictor - sector-specific.ipynb`**  
  The main Jupyter Notebook. Includes:
  - Data preparation (real + synthetic)
  - Exploratory Data Analysis (EDA)
  - Linear Regression with the Normal Equation
  - Model evaluation (MSE, RMSE, visualizations)
  - Synthetic data generation for Gurgaon-style houses
  - Sector-specific synthetic sampling functions

- **`synthetic_gurgaon_housing.csv`**  
  Example synthetic dataset (generated from the notebook).  
  Contains 2000 rows of Gurgaon-style housing data with features:
  - `Size_sqft`, `Bedrooms`, `Distance_km`, `Age_yrs`, `Price_Cr`

- **`gurgaon_assumptions.json`**  
  Metadata documenting assumptions used for synthetic data generation:
  - Coefficient vector (`theta`) from real listings
  - Noise level (in Crores)
  - Sector-specific feature distributions
  - Notes & caveats

---

## 🚀 Project Goals

- Practice **NumPy linear algebra** for ML.  
- Show how **linear regression** works under the hood.  
- Simulate a **realistic ML workflow**:
  1. Collect & clean small real dataset (12 Gurgaon listings).  
  2. Fit regression with Normal Equation.  
  3. Evaluate performance (MSE, plots).  
  4. Scale experiments using **synthetic data**.  
  5. Explore **sector-specific heterogeneity** in Gurgaon.

---

## 📊 Model Details

Linear regression assumes:

$$
\text{Price} \approx \beta_0 + \beta_1 \cdot \text{Size} + \beta_2 \cdot \text{Bedrooms} + \beta_3 \cdot \text{Distance} + \beta_4 \cdot \text{Age}
$$

- Parameters ($\beta$) are learned using the **Normal Equation**:

$$
\theta = (X^T X)^{-1} X^T y
$$

- Evaluation metrics:
  - **MSE** (Mean Squared Error)
  - **RMSE** (Root Mean Squared Error)
  - Visual check: Actual vs Predicted plots

---

## ⚠️ Caveats

- The coefficients ($\beta$) are estimated from only **12 real listings**, so they are **unstable and not market-accurate**.  
- Synthetic data is for **practice and experimentation**, not real estate valuation.  
- Outliers, omitted variables (e.g., builder, amenities, exact sector micro-location), and non-linear effects are not captured.  

---

## 🛠️ How to Run

1. Clone this repo:

   ```bash
   git clone https://github.com/your-username/gurgaon-housing-predictor.git
   cd gurgaon-housing-predictor

2. Install dependencies:

    ```bash
    pip install numpy pandas matplotlib

3. Open the notebook:
    
    ```bash
    jupyter notebook "Gurgaon Housing Price Predictor - sector-specific.ipynb"