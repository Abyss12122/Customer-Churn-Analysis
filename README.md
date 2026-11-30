# Telco Customer Churn Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

Exploratory data analysis, customer segmentation, and statistical hypothesis testing on **7,043 telecom customer records** to identify key drivers of customer churn and translate findings into retention-focused recommendations.

---

## 📊 Key Findings

- **Overall Churn Rate:** **26.54%** (**1,869** churned vs. **5,174** retained out of **7,043** customers).
- **Contract Type (Strongest Driver):** Month-to-month customers churn at **42.71%** (1,655 / 3,875), compared to **11.27%** for one-year and **2.83%** for two-year contracts.
- **Internet Service:** Fiber-optic users churn at **41.89%** (1,297 / 3,096), more than double DSL users (**18.96%**) and non-internet users (**7.40%**).
- **Payment Method:** Electronic-check payers show the highest churn at **45.29%** (1,071 / 2,365), compared to **15.24%–19.11%** for automatic credit card, bank transfer, and mailed check.

![Churn Rate by Key Segments](reports/churn_by_segment.png)

![Churn Rate by Tenure](reports/churn_by_tenure.png)

---

## 📈 Statistical Hypothesis Testing

![Top Churn Drivers by Cramer's V](reports/cramers_v_drivers.png)

### Categorical Associations (Chi-Square & Cramér's V)

| Variable | $\chi^2$ Statistic | p-value | df | Cramér's V |
|---|---:|---:|---:|---:|
| **Contract** | 1184.60 | `5.86e-258` | 2 | **0.410** |
| **OnlineSecurity** | 850.00 | `2.66e-185` | 2 | **0.347** |
| **TechSupport** | 828.20 | `1.44e-180` | 2 | **0.343** |
| **InternetService** | 732.31 | `9.57e-160` | 2 | **0.322** |
| **PaymentMethod** | 648.14 | `3.68e-140` | 3 | **0.303** |

### Numerical Distribution Test (Mann-Whitney U)
- **TotalCharges / MonthlyCharges vs. Churn:** $U = 6,288,982.0$, $p = 5.69 \times 10^{-83}$ — statistically significant difference between churned and retained customer spend.

---

## 💡 Retention Recommendations

1. **Incentivize Long-Term Contracts:** Offer targeted migration discounts or loyalty perks to move month-to-month customers onto 1-year or 2-year plans.
2. **Audit Fiber-Optic Experience:** Investigate pricing, onboarding, and service reliability for fiber-optic subscribers where churn reaches **41.89%**.
3. **Encourage Auto-Pay Adoption:** Provide small billing incentives to transition electronic-check users (**45.29%** churn) to automatic bank-transfer or credit-card payments (**15–17%** churn).
4. **Bundle Support & Security Add-Ons:** Both `OnlineSecurity` and `TechSupport` show strong statistical association with retention ($V > 0.34$).

---

## 🚀 How to Run

1. Clone the repository and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook notebooks/01_data_inspection.ipynb
   ```

---

## 📂 Project Structure

```text
├── data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv    # Raw dataset (7,043 rows)
│   └── telco_customer_churn_cleaned.csv        # Cleaned dataset exported by notebook
├── notebooks/
│   └── 01_data_inspection.ipynb                # Cleaning, EDA, segmentation & hypothesis tests
├── reports/
│   ├── churn_by_segment.png                    # Churn rate by Contract, Internet, Payment
│   ├── churn_by_tenure.png                     # Churn rate across customer tenure buckets
│   └── cramers_v_drivers.png                   # Effect size ranking (Cramér's V)
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 👤 Author

**Parag Sanjay Nashikkar**  
[LinkedIn](https://linkedin.com/in/parag-nashikkar) • [GitHub](https://github.com/Abyss12122) • paragnashikkar@gmail.com
