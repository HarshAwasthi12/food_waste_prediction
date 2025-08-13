# 🍽 Food Waste Prediction in Restaurants

A machine learning-based system to help restaurants **predict ingredient waste in advance** and optimize purchase planning, thereby reducing both **costs** and **environmental impact**.

## 📌 Project Overview
Food waste is a major challenge in the restaurant industry, leading to financial losses and environmental harm. This project uses **historical sales, waste logs, and seasonal data** to forecast unused ingredients, enabling proactive inventory management.

The project also includes a **Streamlit dashboard** for real-time predictions, visualizations, and ingredient usage insights.

---

## 🚀 Features
- **Waste Prediction** – Predict unused ingredient quantities for upcoming days.
- **Ingredient Overview** – View ingredient usage, waste trends, and seasonal patterns.
- **Interactive Visualizations** – Dynamic charts and plots using Plotly, Matplotlib, and Seaborn.
- **User-Friendly Dashboard** – Pages for:
  - Home
  - About
  - Predictions
  - Ingredients Overview
  - Contact (EmailJS integration for feedback)
  
---

## ⚙️ Workflow
1. **Data Collection** – Restaurant sales & waste data.
2. **Preprocessing** – Cleaning, formatting dates, mapping dishes to ingredients.
3. **Feature Engineering** – Adding seasonal, holiday, and trend-based features.
4. **Model Training** – Using Random Forest Regressor with hyperparameter tuning.
5. **Evaluation** – Achieved high accuracy on unseen data.
6. **Deployment** – Streamlit dashboard for easy use.

---

## 🛠 Tech Stack
- **Programming:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Plotly, Joblib  
- **Framework:** Streamlit  
- **Integration:** EmailJS (Contact Form)

---

## 📂 Project Structure
📦 food-waste-prediction
│-- 📜 app.py # Streamlit app
│-- 📜 recipe_mapping.json # Dish-to-ingredient mapping
│-- 📜 model.pkl # Trained model
│-- 📜 requirements.txt # Dependencies
│-- 📜 README.md # Project documentation
│-- 📂 data # Dataset files
│ │-- sales_data.csv
│ │-- waste_data.csv
│ │-- calendar_data.csv
