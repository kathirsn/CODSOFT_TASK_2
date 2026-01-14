# 🎬 Movie Rating Prediction using Machine Learning

## 📌 Overview
This project builds a **Machine Learning regression model** to predict the **IMDb rating of a movie** based on important features such as **genre, director, actors, release year, and duration**.

The system analyzes historical movie data and learns patterns that influence movie ratings. It demonstrates a complete **end-to-end data science workflow**, from data preprocessing to prediction.

This project is ideal for:
- College Mini Project / Final Year Project
- Machine Learning Portfolio
- Resume & GitHub Showcase

---

## 👤 Author Information
- **Name:** Kathir S N  
- **Internship:** CodSoft  
- **Domain:** Data Science  
- **Task:** Task 2 – Movie rating prediction 
- **Batch:** December B70

---

## 🎯 Objective
The main objective of this project is to:
- Analyze historical IMDb movie data
- Identify key factors affecting movie ratings
- Build a regression model that predicts ratings for new movies

---

## 🧠 Methodology
The project follows these steps:

1. Data Collection  
2. Data Cleaning  
3. Feature Engineering  
4. Encoding Categorical Features  
5. Model Training using Regression  
6. Model Evaluation  
7. Prediction on New Data  

---

## 📂 Dataset
- **Dataset Name:** IMDb Movies India Dataset  
- **Source:** Kaggle  
- **Format:** CSV  
- **Target Variable:** `Rating`

### Features Used
| Feature | Description |
|-------|-------------|
| Genre | Movie genre |
| Director | Director name |
| Actor 1 | Lead actor |
| Actor 2 | Supporting actor |
| Actor 3 | Supporting actor |
| Year | Release year |
| Duration | Movie duration (minutes) |
| Rating | IMDb rating (target variable) |

---

## 🛠️ Technologies Used
- **Language:** Python  
- **Platform:** Google Colab / Jupyter Notebook  
- **Libraries:**
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scikit-learn

---

## ⚙️ Data Preprocessing
- Removed rows with missing ratings
- Converted `Rating`, `Year`, and `Duration` to numeric values
- Filled missing categorical values with `"Unknown"`
- Extracted numeric values using regular expressions
- Removed invalid and corrupted records

---

## 🧩 Feature Engineering
- Categorical features encoded using **One-Hot Encoding**
- Numerical features passed directly
- Used **Pipeline** to combine preprocessing and model training

---

## 🤖 Machine Learning Model
- **Algorithm:** Random Forest Regressor
- **Reason for Selection:**
  - Handles both categorical and numerical features
  - Reduces overfitting
  - Performs well on non-linear data

---

## 📊 Model Evaluation
The model performance was evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

These metrics measure prediction accuracy and reliability.

---

## 📈 Visualization
- Scatter plot of **Actual vs Predicted Ratings**
- Helps visualize model performance and prediction quality

---

## 🔮 Sample Prediction
**Input:**
- Genre: Drama  
- Director: Rajkumar Hirani  
- Actor 1: Aamir Khan  
- Actor 2: Kareena Kapoor  
- Actor 3: Unknown  
- Year: 2024  
- Duration: 150 minutes  

**Output:Predicted Movie Rating: 6.25**

---

## 🧪 How to Run
1. Open Google Colab or Jupyter Notebook
2. Upload `IMDb Movies India.csv`
3. Run the notebook cells sequentially
4. Train the model
5. Predict ratings for new movies

---

## 🚀 Future Enhancements
- Hyperparameter tuning
- Use Gradient Boosting / XGBoost
- Add user reviews and box office data
- Deploy as a web app using Streamlit or Flask
- Build a movie recommendation system

---

## 📜 Conclusion
This project successfully demonstrates how machine learning can be used to predict movie ratings using real-world data. It covers the complete ML pipeline and serves as a strong foundation project for aspiring data scientists.

⭐ If you like this project, consider starring the repository!

