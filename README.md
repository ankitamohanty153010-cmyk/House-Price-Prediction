# 🏠 House Price Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-blue?logo=pandas)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

---

## 📌 Project Overview

This project predicts residential property prices using Machine Learning regression algorithms. The project includes data preprocessing, exploratory data analysis (EDA), model training, model evaluation, and model comparison to identify the most accurate algorithm.

---

## 🎯 Project Objective

- Predict residential property prices.
- Compare different regression algorithms.
- Evaluate models using standard performance metrics.
- Select the best-performing model.

---

## 🗂 Dataset

**Source:** Institute-provided academic dataset.

The dataset contains residential property information such as:

- Property Area
- Bedrooms
- Bathrooms
- Stories
- Parking
- Air Conditioning
- Furnishing Status
- Property Price (Target Variable)

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## 📊 Machine Learning Models

The following regression models were implemented:

- Linear Regression
- Decision Tree Regression
- Random Forest Regression

---

## 📈 Model Performance

| Model | MAE | RMSE | R² Score |
|------|------:|------:|------:|
| Linear Regression | 20,544.07 | 32,152.62 | 0.8652 |
| Decision Tree Regression | 28,615.80 | 42,993.49 | 0.7590 |
| Random Forest Regression | **17,428.05** | **28,571.96** | **0.8936** |

---

## 🏆 Best Model

✅ **Random Forest Regression**

Reasons:

- Highest R² Score (**89.36%**)
- Lowest Mean Absolute Error (MAE)
- Lowest Root Mean Squared Error (RMSE)
- Better prediction accuracy than other models

---

## 📁 Repository Structure

```text
House-Price-Prediction/
│
├── Capstone_project.ipynb
├── Property_data.csv
├── Professional_Capstone_Report_Ankita_Mohanty.pdf
├── Final_Capstone_Presentation_Ankita_Mohanty.pptx
└── README.md
```

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/ankitamohanty153010-cmyk/House-Price-Prediction.git
```

### Install Libraries

```bash
pip install pandas numpy matplotlib scikit-learn
```

### Run Notebook

```bash
jupyter notebook Capstone_project.ipynb
```

Run all notebook cells to reproduce the results.

---

## 📊 Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Train-Test Split
6. Linear Regression
7. Decision Tree Regression
8. Random Forest Regression
9. Model Evaluation
10. Model Comparison
11. Best Model Selection

---

## 📌 Results

- Successfully built three regression models.
- Compared performance using MAE, RMSE, and R² Score.
- Random Forest Regression achieved the best overall performance.

---

## 🔮 Future Scope

- Deploy the model using Flask or Streamlit.
- Improve prediction accuracy through hyperparameter tuning.
- Train the model on larger datasets.
- Develop a web application for real-time house price prediction.

---

## 👩‍💻 Author

**Ankita Mohanty**

Machine Learning Capstone Project

GitHub: https://github.com/ankitamohanty153010-cmyk

---

⭐ If you found this project useful, consider giving the repository a star.
