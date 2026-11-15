# Cardiovascular Disease Prediction with Artificial Intelligence

*Este projeto também está disponível em [Português](README.md).*

This project was developed during the **Data Science Course** at **EBAC** (British School of Creative Arts and Technology). The goal is to apply data analysis and machine learning to identify risk factors related to heart health.

---

### The Problem This Project Solves

Cardiovascular diseases are among the leading causes of death worldwide. The objective of this project is to build an intelligent system capable of **analyzing a patient's history and habits** (such as age, weight, height, cholesterol, glucose, and physical activity) to **predict the likelihood of developing heart disease**.

This approach helps support preventive medical diagnoses and encourages patients to adjust their lifestyle habits before conditions worsen.

---

### How the Project Was Built (Step by Step)

To transform a spreadsheet of 10,000 patients into a reliable predictive model, the project followed five main steps:

* **Data Cleaning and Preparation:** Fixing number formatting (such as patient weight) and removing unrealistic records or likely typos — for example, adult heights of 70 cm or 2.50 m. After filtering, **9,422 consistent records** remained.
* **Exploratory Analysis (Pattern Discovery):** Cross-referencing patient information to understand what truly impacts heart health. It was clear, for instance, that patients with high cholesterol have a much higher tendency to develop heart issues, whereas glucose levels or isolated exercise habits did not stand out as decisive factors on their own.
* **Data Splitting and Balance:** The data was divided into a study set (75% for the system to learn) and a final exam set (25% to test on unseen patients). Since the dataset was already naturally balanced (50.27% of patients with heart conditions and 49.73% healthy), there was no need to generate synthetic data.
* **Scale Standardization:** Because features had vastly different measurement scales (cholesterol levels range from 1 to 3, while height exceeds 190 cm), all numbers were placed on the same mathematical scale so the system wouldn't give disproportionate weight to larger numbers.
* **Training with Logistic Regression:** Using a classic and highly efficient statistical algorithm for "Yes or No" problems (whether or not a patient is prone to the disease), calculating risk probability based on historical data.

---

### Key Data Insights

While analyzing patient records, certain patterns stood out:

* **The Impact of Cholesterol:** Among healthy patients, 83% had normal cholesterol levels. Among patients with heart disease, high cholesterol was more than three times as common (17% compared to just 4% in healthy individuals).

---

### Model Results and Performance

When tested on unseen patients, the model showed very consistent behavior (without overfitting to the training data) and delivered the following results:

* **63% Overall Accuracy:** The system correctly predicted the diagnosis in nearly two-thirds of the evaluated cases.
* **Risk Identification (Recall):** The model correctly identified **59% of patients who actually had heart disease** and **68% of healthy patients**. Whenever it flagged a patient as having cardiac risk, it was right **67% of the time** (Precision).
* **Separation Capability (64% ROC Curve):** Indicates an intermediate ability to distinguish a healthy patient from an at-risk patient — an expected outcome given medical complexity and the absence of deeper clinical exams in the dataset.
