# FIFA Player Market Value Predictor ⚽🤖

A Machine Learning project designed to analyze football players' data and build a predictive model to estimate their market value based on their current skills, age, and potential.

---

## 📖 Project Overview & Problem Statement

In modern football, setting the right price tag on a player is a massive challenge for clubs and scouts. Overpaying for an aging player or underestimating a young talent can cost teams millions. 

This project solves this problem by using data science. By analyzing a dataset of over **19,000 players**, the goal is to uncover hidden patterns (like how a player's age interacts with their future potential) and build an automated pipeline that accurately predicts a player's valuation (`Value Per M$`).

### Key Questions This Project Answers:
1. **The Age Factor:** At what age does a player's market value peak?
2. **Current vs. Future:** Does a player's *Future Potential* impact their price tag more than their *Overall Rating*?
3. **Skill Patterns:** How does the total accumulated stats score (`Total_Stats Score`) correlate with different pitch positions?

---

## 📌 Project Workflow

1. **Exploratory Data Analysis (EDA):** Using `matplotlib` and `seaborn` to visualize distributions, detect outliers (like ultra-expensive players), and check correlations.
2. **Data Preprocessing:** * Dropping non-predictive identifiers (like player names).
   * Handling text columns like `Position` using **One-Hot Encoding** so the model can understand them.
   * Scaling numerical ranges using **StandardScaler** to ensure all features contribute equally to the model.
3. **Feature Engineering:** Utilizing `PolynomialFeatures` to capture non-linear relationships (e.g., age usually has a curved relationship with value—players grow in value, peak, then drop).
4. **Model Training & Evaluation:** Splitting data into Training/Testing sets to evaluate our regressor using $R^2$ Score and RMSE metrics.

---

## 🛠️ Tech Stack

* **Language:** Python 🐍
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn

---

## 📁 Dataset Features

* `Name` / `Country` / `Team`: Personal and club metadata.
* `Position`: The tactical role on the pitch (e.g., GK, CB, LW, CAM).
* `Age`: Current age of the player.
* `Overall_Rating`: Current skill level (out of 100).
* `Future Potential`: The maximum rating the player is expected to reach.
* `Total_Stats Score`: The sum of all in-game technical and physical attributes.
* **Target variable:** `Value Per M$` (Market value in Millions of Dollars).

