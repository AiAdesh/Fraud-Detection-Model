@'
# Bank Fraud Detection System
### Developed by Adesh

## 📌 Project Summary
I built this end-to-end machine learning project to solve the high-stakes problem of financial fraud detection. Using a massive transaction dataset with extreme class imbalance (only **0.13%** of cases were fraudulent), I developed a pipeline that prioritizes the identification of high-risk transactions while minimizing friction for legitimate customers.

### 📊 Performance Highlights
After rigorous feature engineering and threshold optimization, my final XGBoost model delivered:
*   **Fraud Recall:** **~90%** — I successfully caught 9 out of 10 fraudulent transactions.
*   **PR-AUC:** **0.88** — Proving the model is highly effective at distinguishing fraud in imbalanced data.
*   **Precision:** **~29%** — I strategically tuned the decision threshold to ensure 1 in 3 alerts is a confirmed fraud, significantly reducing "false alarms."
*   **Operational Scale:** The model correctly processed over **1.27 million** legitimate transactions.

---

## 🛠️ My Technical Approach

### 1. Advanced Feature Engineering
I didn't just use the raw data; I created new features to expose fraudster behavior:
*   **Balance-Difference Features:** I calculated the discrepancy between old and new balances to catch sudden, suspicious withdrawals.
*   **Risk Flags:** I engineered flags for high-amount transactions and transfers to non-merchant accounts.
*   **Temporal Analysis:** I analyzed transaction times to identify high-risk "after-hours" activity.

### 2. Model Selection & Tuning
I compared **Logistic Regression**, **Random Forest**, and **XGBoost**. 
*   **The Winner:** I chose **XGBoost** because it handled the non-linear patterns of fraud most effectively.
*   **Custom Thresholding:** Instead of using the default 0.5 threshold, I moved it to **0.01**. This was a critical decision I made to maximize the detection of rare fraud cases.

---

## 📂 Project Structure
*   `Analysis.ipynb`: My complete workspace, from initial data cleaning to final model evaluation.
*   `best_fraud_model_tuned.pkl`: The final, optimized model file.
*   `.gitignore`: Set up to keep the raw 470MB dataset out of the repo for optimal performance.

## 🔧 Skills & Tools
**Python** | **Pandas** | **XGBoost** | **Scikit-learn** | **Feature Engineering** | **Threshold Optimization**

---

### 📝 Note
*The dataset (`Fraud.csv`) is excluded due to file size limits. To replicate my results, the data must be placed in the root directory.*
'@ | Out-File -FilePath README.md -Encoding utf8
