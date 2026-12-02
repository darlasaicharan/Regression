# 📈 Linear & Multilinear Regression

A collection of regression learning materials, Jupyter notebooks, datasets, and an interactive **House Price Prediction** web app built with **scikit-learn**, **Plotly**, and **Streamlit**.

## 📁 Repository Structure

```text
Regression/
├── house_price_app/                               # Interactive Streamlit app
│   ├── app.py                                     # Streamlit UI (Data Explorer, Model Performance, Predict Price)
│   ├── generate_data.py                           # Synthetic house-price dataset generator (1,000 rows)
│   ├── requirements.txt                           # Python package requirements
│   ├── README.md                                  # App-specific documentation
│   └── data/
│       └── house_prices.csv                       # Default synthetic dataset
├── house_price_regression.ipynb                   # Step-by-step house price linear regression notebook
├── ols_AND_Gradient_approach.ipynb                # OLS with NumPy & Gradient Descent examples
├── score (1).csv                                  # Hours vs. Scores sample dataset (25 rows)
└── Linear_Multilinear_Regression_Venkat_Naik.pptx # Presentation slides on Linear & Multilinear Regression
```

## 🚀 Running the Streamlit App (`house_price_app`)

### Using standard Python (`venv`)
```bat
cd house_price_app
python -m venv venv
venv\Scripts\activate.bat
pip install -r requirements.txt statsmodels
streamlit run app.py
```

### Using `uv` (Windows CMD)
```bat
cd house_price_app
uv venv
.venv\Scripts\activate.bat
uv pip install -r requirements.txt statsmodels
streamlit run app.py
```

*(Note: `statsmodels` is included for the OLS trendline in Plotly Express scatter plots.)*

## 📓 Running the Notebooks

Open `house_price_regression.ipynb` or `ols_AND_Gradient_approach.ipynb` in VS Code / Jupyter:

```bat
pip install jupyter matplotlib seaborn
jupyter notebook
```
