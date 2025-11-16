
---

## 📊 Dataset Summary

- **Rows:** 1,000  
- **Columns:** 14  
- **No missing values**  
- Includes demographics, financial metrics, loan attributes, and a binary default target.

### Key Columns
- `age`, `gender`, `marital_status`, `dependents`
- `income`, `employment_status`, `credit_score`, `debt_to_income_ratio`
- `loan_amount`, `loan_tenure_months`, `interest_rate`, `loan_purpose`
- `defaulted` (0 = repaid, 1 = defaulted)

---

## 🔍 Key Findings (Summary)

### **1. Default Rate**
- Overall default rate: **31%**

### **2. High-Risk Indicators**
- Low credit score  
- High DTI ratio  
- High loan amount  
- Business loan purpose  
- Unemployment / unstable income  

### **3. Strongest Correlations**
- `credit_score` → negative correlation with default  
- `debt_to_income_ratio` → positive correlation  
- `loan_amount` → positive correlation  

---

## 📈 Visualizations Included
- Age distribution  
- Income distribution  
- Credit score distribution  
- Loan amount distribution  
- Default by employment status  
- Default by loan purpose  
- Correlation heatmap  

All plots are stored in `/reports/visuals/`.

---

## 🧠 Recommendations

- Tighten credit score thresholds for large loans  
- Apply stricter evaluation for business loans  
- Limit loans for customers with high DTI  
- Offer lower-interest incentives for low-risk borrowers  
- Implement automated early-warning alerts  

---

## 🛠️ Tools & Technologies

- **Python**
- **Pandas**, **NumPy**
- **Matplotlib**
- **Jupyter Notebook**
- **Excel**
- **Git/GitHub**

---

## ▶️ How to Run the Project

1. Clone the repo:


