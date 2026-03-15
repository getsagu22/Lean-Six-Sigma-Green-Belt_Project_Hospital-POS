# Lean-Six-Sigma-Green-Belt_Project_Hospital-POS collection Improvements

## 📌 Business Case
Holistic Health Systems (HHS) operates 39 hospital facilities and clinics. The executive team identified a need to improve **Point of Service (POS) Collections**, as hospitals were not receiving full payment at discharge.

## ❗ Problem Statement
At the time of discharge, hospitals are not receiving full payment, leading to bad debts and cash flow challenges.

## 🎯 Goal Statement
Improve **Point of Service (POS) Collections**.  
Benefits include:
- Reduced bad debts
- Improved cash position
- Lower expenses
- Increased patient satisfaction

---

## 📈 Process Stability
- **I-MR Charts** were used to assess stability.
- Findings:
  - POS performance is stable over time for both POS Payments and All Patient Payments.
  - MR Chart revealed out-of-control points (October, Feb-15, Dec-15).
  - December showed a sharp rise in average MR → requires investigation.

**Control Chart Type:** I-MR Chart (continuous data, subgroup size = 1).

---

## 🔍 Scope Opportunity
- Current performance: **35.6% POS**
- Target: **40.6% POS** (5% improvement)
- 7 facilities already above target → set as **control group (benchmark)**
- Investigate remaining facilities for improvement opportunities.
- Hypothesis testing conducted to check association between **centralized teams** and POS collections.

---

## 🧪 Hypothesis Testing
**Method:** One-way ANOVA (POS Payments vs Centralized Teams)  
- Null Hypothesis: All means are equal  
- Alternative Hypothesis: Not all means are equal  
- α = 0.05  

**Results:**
- F-value = 4.55, P-value = 0.040 → Statistically significant
- Pearson correlation (r = -0.331, p = 0.040) → Weak negative correlation
- Regression Equation:  
  `POS Payments = 2982668 - 873218 * Centralized Teams (Y=1, N=0)`

Interpretation: Facilities with centralized teams tend to have **lower POS collections**.

---

## 🛠️ Solution Categories
Affinity categories for key drivers impacting POS performance:
1. Patient Education  
2. Policies (Insurance, HHS, Government, etc.)  
3. POS Collection Method  

---

## 📊 Key Takeaways
- POS collections are stable but show specific months with out-of-control variations.
- Centralized teams negatively impact POS collections (statistically significant).
- Benchmarking high-performing facilities can guide improvement strategies.
- Focus areas: patient education, policy alignment, and collection methods.

---

## 👨‍💻 Author
**Sagar**  
Lean Six Sigma Green Belt Certified | Data-Driven Problem Solver | Healthcare Process Improvement Enthusiast
