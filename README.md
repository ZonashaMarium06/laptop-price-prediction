# 💻 Laptop Price Prediction

A machine learning web application that predicts laptop prices based on specifications such as brand, RAM, CPU, GPU, storage, display features, and operating system.

---

## 📸 Application Screenshots

### Home Page

![Homepage](assets/homepage.png)

### Feature Selection

![Selection](assets/selection.png)

### Prediction Result

![Result](assets/result.png)

---

## 🚀 How It Works

1. **Dataset** — Laptop Price Prediction Cleaned Dataset from Kaggle
2. **Data Preprocessing** — Missing values are handled and categorical features are encoded.
3. **Feature Engineering** — Important attributes such as CPU brand, GPU brand, storage, display quality, and RAM are used as model inputs.
4. **Model Training** — Multiple regression models are evaluated, including:

   * Linear Regression
   * Gradient Boosting Regressor
   * Random Forest Regressor
5. **Model Selection** — Random Forest achieved the best performance and was selected.
6. **Prediction** — The trained model predicts laptop prices based on user-selected specifications through a Streamlit interface.

---

## 📊 Model Analysis & Visualizations

### Price Distribution

![Price Distribution](assets/price_distribution.png)

### Price by Brand

![Price by Brand](assets/price_by_brand.png)

### RAM vs Price

![RAM vs Price](assets/ram_vs_price.png)

### Actual vs Predicted Prices

![Actual vs Predicted](assets/actual_vs_predicted.png)

### Feature Importance

![Feature Importance](assets/feature_importance.png)

These visualizations were generated during exploratory data analysis and model evaluation to better understand pricing patterns and model performance.

---

## 🛠️ Tech Stack

* Python 3.10+
* Scikit-learn
* Streamlit
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## 📁 Project Structure

```text
laptop-price-prediction/
├── app.py
├── notebook.ipynb
├── laptop_data_cleaned.csv
├── requirements.txt
├── README.md
├── model.pkl
├── encoders.pkl
├── columns.pkl
└── assets/
    ├── homepage.png
    ├── selection.png
    ├── result.png
    ├── price_distribution.png
    ├── price_by_brand.png
    ├── ram_vs_price.png
    ├── actual_vs_predicted.png
    └── feature_importance.png
```

---

## ▶️ Run Locally

```bash
git clone https://github.com/ZonashaMarium06/laptop-price-prediction.git

cd laptop-price-prediction

pip install -r requirements.txt

streamlit run app.py
```

---

## 📂 Dataset

Laptop Price Prediction – Cleaned Dataset (Kaggle)

https://www.kaggle.com/datasets/gyanprakashkushwaha/laptop-price-prediction-cleaned-dataset

---

## ✨ Key Features

* Interactive Streamlit web application
* Real-time laptop price prediction
* Random Forest regression model
* Feature engineering and preprocessing pipeline
* Model evaluation and visualization
* Saved model and encoders for instant inference
* Clean and user-friendly interface

---

## 👤 Author

**Zonasha Marium**

GitHub: https://github.com/ZonashaMarium06
