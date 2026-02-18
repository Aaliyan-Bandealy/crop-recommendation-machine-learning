# How Machine Learning Helps Farmers Select the Best Crops

This project uses machine learning to recommend the most suitable crop for a field based on soil measurements. Because measuring soil metrics can be expensive and time-consuming, the project also identifies **which single soil feature** is most predictive—helping farmers prioritize what to measure under budget constraints.

---

##  Problem Statement

Farmers want to maximize crop yield, and soil condition is a key factor influencing crop growth. Each crop has ideal ranges of soil nutrients and pH.

Given soil measurements for a field, the goal is to:

1. **Predict the optimal crop** (multi-class classification).
2. Determine the **single most important soil feature** for predictive performance.

---

##  Dataset

The dataset (`soil_measures.csv`) contains:

* `N` — Nitrogen content ratio
* `P` — Phosphorous content ratio
* `K` — Potassium content ratio
* `pH` — Soil pH value
* `crop` — Target variable (optimal crop for that field)

Each row represents measurements for a field, and the crop label indicates the best crop choice for those conditions.

---

##  Approach

### Feature-wise Benchmarking (Budget-Aware)

To simulate real-world constraints (where not all metrics may be measured), the project trains **separate multi-class Logistic Regression models** using **one feature at a time**:

* Model using only `N`
* Model using only `P`
* Model using only `K`
* Model using only `pH`

Models are evaluated using **Weighted F1-score**, which is more informative than accuracy for multi-class classification when class frequencies vary.

---

##  Results (Single-Feature Models)

Weighted F1-score on the test set:

* **N:** 0.0946
* **P:** 0.1360
* **K:** **0.2511**
* **pH:** 0.0453

 **Most predictive single feature:** **K (Potassium)** with weighted F1-score **0.2511**
