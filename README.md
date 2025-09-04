# Telecom Customer Churn Prediction

This project analyzes a telecom dataset to predict customer churn. By building a machine learning model, it identifies customers likely to cancel their service, enabling the company to implement targeted retention strategies. The final insights are presented in an interactive Power BI dashboard.



---
##  Tech Stack
* **Analysis & Modeling:** Python, Pandas, Scikit-learn, Jupyter Notebook
* **Data Visualization:** Matplotlib, Seaborn, Power BI

---
##  Key Features
* **Data Cleaning:** Processed a dataset of over 7,000 customers to handle missing values and format data for analysis.
* **Exploratory Data Analysis (EDA):** Uncovered key drivers of churn, such as contract type and internet service.
* **Machine Learning:** Trained and evaluated a Random Forest Classifier, achieving **79% accuracy** in predicting customer churn.
* **Interactive Dashboard:** Summarized findings in a Power BI dashboard to provide actionable insights for business stakeholders.

---
## How to Run
1.  Clone the repository:
    ```bash
    git clone [https://github.com/YourUsername/telecom-churn-prediction.git](https://github.com/YourUsername/telecom-churn-prediction.git)
    ```
2.  Navigate to the project directory:
    ```bash
    cd telecom-churn-prediction
    ```
3.  Install the required libraries:
    ```bash
    pip install pandas scikit-learn matplotlib seaborn jupyter
    ```
4.  Launch Jupyter Notebook:
    ```bash
    python -m notebook
    ```
5.  Open the `churn_analysis.ipynb` file located in the `notebooks` folder and run the cells.

---
##  Dashboard & Insights
The Power BI dashboard provides a high-level view of churn metrics. Key findings include:

* **Contract Duration is Key:** Customers on month-to-month contracts have a significantly higher churn rate.
* **Fiber Optic Service:** Customers with fiber optic internet are more likely to churn, suggesting potential issues with pricing or service stability.
* **Higher Monthly Charges:** Increased monthly fees correlate with a higher likelihood of churn.
