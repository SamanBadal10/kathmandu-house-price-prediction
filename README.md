# kathmandu-house-price-prediction
# 🇳🇵 Kathmandu Valley House Price Prediction (Linear Regression)

An end-to-end Machine Learning project that predicts residential property prices across the Kathmandu Valley (Kathmandu, Lalitpur, and Bhaktapur) using Multiple Linear Regression and an interactive `ipywidgets` prediction dashboard.

---

## 📌 Project Overview
Real estate pricing in the Kathmandu Valley depends heavily on land size (in *Aana*), road access width, neighborhood valuation, and structural features. This project combines multiple local housing datasets, performs data cleaning and outlier filtering, trains a Multiple Linear Regression model, and provides a live interactive UI for custom house price estimation.

---

## 📊 Dataset Summary
- **Source:** Kaggle (`gautamadhikarigsa/dataset-of-nepal-kathmandu-valley`)
- **Raw Files Merged:** `Datasets_for_DARA_1.csv` (2,749 rows) + `Datasets_for_DARA_2.csv` (1,172 rows)
- **Total Combined Records:** 3,921 rows (3,895 unique records after removing 26 duplicates)
- **Target Variable:** `Price` (in NPR)
- **Input Features (7):**
  - `Land Area` (in Aana)
  - `Floor` (number of floors)
  - `Bedrooms` (total bedrooms)
  - `Road Access` (road width in feet)
  - `Area_PriceCode` (numeric neighborhood price index)
  - `District_PriceCode` (numeric district price index)
  - `Facing_PriceCode` (numeric directional facing price index)

---

## 🛠️ Methodology & Workflow
1. **Data Merging & Deduplication:** Stacked both CSV files with `pandas.concat()` and removed 26 duplicate listings.
2. **Feature Selection:** Dropped raw categorical text columns (`Location`, `District`, `Area`, `Facing`) in favor of their pre-encoded numeric `PriceCode` equivalents.
3. **Train-Test Split:** Divided the dataset into **80% Training** (3,116 rows) and **20% Testing** (779 rows) with `random_state=42`.
4. **Outlier Filtering:** Filtered out the extreme bottom 2% and top 2% of property prices (luxury mansions up to NPR 50 Crore) so linear regression captures typical residential market trends accurately.
5. **Interactive Prediction & Visualization:** Built an `ipywidgets` interface with dropdowns and sliders that dynamically predicts prices and plots market comparisons alongside land-size sensitivity curves.

---

## 📈 Model Performance Results

| Model Version | R² Score | Variance Explained | Mean Absolute Error (MAE) |
| :--- | :---: | :---: | :---: |
| **Baseline Linear Regression** | `0.4774` | 47.74% | NPR 95.74 Lakh |
| **Outlier-Cleaned Model (2%–98%)** | **`0.6665`** | **66.65%** | **NPR 72.67 Lakh** |

### Key Takeaways from Model Coefficients
- **Land Area** is the strongest driver of house price, adding approximately **NPR 34.27 Lakh per Aana**.
- **Floor Count** adds roughly **NPR 15.91 Lakh per additional floor**.
- **Bedrooms** and **Road Access** add approximately **NPR 7.98 Lakh per bedroom** and **NPR 4.26 Lakh per foot** of road width.

---

## 💻 Technologies Used
- **Python 3**
- **Pandas & NumPy** (data merging, cleaning, and quantile filtering)
- **Scikit-Learn** (`train_test_split`, `LinearRegression`, evaluation metrics)
- **Matplotlib** (actual vs. predicted scatter plots, bar charts, and sensitivity curves)
- **IPyWidgets** (interactive sliders and dropdown UI)
- **Kaggle Notebooks & GitHub** (cloud execution and version control)

---

## 🚀 How to Run This Project
1. Open the `.ipynb` notebook in this repository to view the complete code, outputs, and charts directly on GitHub.
2. To run interactively, open the notebook in **Kaggle Notebooks** or **Google Colab**, attach the `dataset-of-nepal-kathmandu-valley` dataset, and run all cells from top to bottom.


