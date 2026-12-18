# Airline Revenue Management Using Big Data: A Case Study on Air India

<div align="center">

**End-to-End Big Data Engineering, Dynamic Pricing Analytics & Machine Learning Benchmark**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black)](https://colab.research.google.com/)
[![LightGBM](https://img.shields.io/badge/LightGBM-R%C2%B2%200.9271-02569B?style=for-the-badge)](https://lightgbm.readthedocs.io/)
[![XGBoost](https://img.shields.io/badge/XGBoost-100%25%20Acc-EB4223?style=for-the-badge)](https://xgboost.readthedocs.io/)
[![Keras](https://img.shields.io/badge/TensorFlow%2FKeras-MLP-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://keras.io/)

</div>

> **Academic Project Submission:** MBA (Data Science), Amity University Online — aligned with the **Qollabb / Adhiita Consultancy Services** industry charter under mentor **Mr. Vikas Kumar**.

---

## Executive Overview

Commercial aviation operates with fixed seat capacity, perishable inventory, and rapid price-elasticity shifts. This repository documents a reproducible Big Data and machine learning study on **Air India's international revenue management**, built on a **1,000,000-row synthetic booking dataset** (January 1 – October 27, 2026) across six flagship corridors and four cabin tiers.

Across the 300-day horizon, dynamic pricing (`1.20x` within 30 days, `1.45x` within 7 days, and a `+12%` weekend uplift) paired with ancillary add-ons generated **₹4,415.95 Crores** in gross passenger revenue (**+20.22%** mean uplift over static baselines; **50.84%** High Yield Profit share).

---

## Key Highlights & Metrics

| Pillar | Metric / Outcome | Engineering Context |
| :--- | :--- | :--- |
| **Dataset Scale** | **1,000,000 rows** × **25 features** | 18 raw columns + 7 engineered features, 0 nulls, 0 duplicates |
| **Memory Compression** | **592.60 MB → 194.56 MB (-67.17%)** | Categorical downcasting & schema hygiene in Google Colab |
| **Top Fare Regressor** | **LightGBM** (`R² = 0.9271`, MAE `₹8,303.14`) | Beat Random Forest, XGBoost, Keras MLP & Linear Regression |
| **Profitability Classifier** | **XGBoost Classifier** (**100.00%** holdout) | Zero misclassifications across 40,000 unseen test records |
| **Revenue Concentration** | **59.56%** from Business & First Class | From just **19.98%** of bookings (Economy: 60.06% vol, 22.29% rev) |
| **Growth Levers** | **39.99%** ancillary opt-out · **54.95%** Non-Member | High-ROI targets for digital bundles & checkout loyalty capture |

---

## Network & Pricing Scope

* **Flagship Routes (6):** `AI-101 (DEL-JFK)`, `AI-302 (BOM-LHR)`, `AI-504 (BLR-SIN)`, `AI-865 (DEL-DXB)`, `AI-671 (CCU-BKK)`, `AI-202 (HYD-LHR)`
* **Cabin Tiers (4):** Economy, Premium Economy, Business, First Class
* **Ancillary Catalog:** Extra Baggage, Seat Selection, In-Flight Meal & Lounge, Complete Bundle, and None
* **Distribution Channels:** Air India Website, Mobile App, OTAs (MakeMyTrip/Yatra), Corporate Travel Partners, and Travel Agents

---

## Machine Learning & Deep Learning Benchmark

Evaluated on a leak-free **200,000-row sample** (`160,000` train / `40,000` test, `32` pre-booking features; post-purchase revenue/gain columns strictly excluded):

| Rank | Model Architecture | MAE (INR) | RMSE (INR) | R² Score | Notes |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | **LightGBM Regressor** | ₹8,303.14 | ₹13,794.09 | **0.9271** | Best accuracy & fast retraining for live pricing |
| 2 | Random Forest Regressor | ₹8,311.85 | ₹13,813.48 | 0.9269 | Strong bagging baseline; heavier compute cost |
| 3 | XGBoost Regressor | ₹8,323.27 | ₹13,859.16 | 0.9265 | Competitive gradient boosted ensemble |
| 4 | Deep Learning (Keras MLP) | ₹8,491.11 | ₹14,125.86 | 0.9236 | BatchNorm + Dropout + EarlyStopping |
| 5 | Linear Regression | ₹8,992.17 | ₹15,347.58 | 0.9098 | Underfits multiplicative cabin & surge interactions |

---

## Pipeline Architecture

```text
1,000,000-Row Synthetic Bookings (6 Routes, 4 Cabins)
       │
       ▼
Audit & Memory Engineering (592.60 MB -> 194.56 MB, -67.17%)
       │
       ├──► EDA & Commercial Diagnostics (Cabins, Surge Curves, Channels, Loyalty)
       │
       └──► Leak-Free Split (160k Train / 40k Test, 32 Pre-Booking Features)
                  ├──► Regression Benchmark (LightGBM Winner: R² = 0.9271)
                  └──► XGBoost Profitability Classifier (High Yield vs. Standard Margin)
```

---

## Repository Contents

```text
├── README.md                          # Project overview & benchmark summary
├── Aryan Singh Project Report.pdf     # Full 8-chapter academic report (APA 7th)
├── notebooks/                         # Google Colab pipeline (.ipynb)
└── assets/                            # EDA charts, confusion matrix & Colab captures
```

---

## Strategic Recommendations (Summary)

1. **Dual-Model Production Scoring:** Pair **LightGBM** for fare estimation with **XGBoost** margin flags during checkout.
2. **Continuous Dynamic Pricing:** Smooth out hard 30-day/7-day cliffs using live seat availability and demand signals.
3. **Ancillary Merchandising:** Target the **39.99%** opt-out segment with route-aware baggage and bundle offers.
4. **Loyalty Conversion:** Convert the **54.95%** Non-Member base via one-click post-booking enrollment.
5. **Direct Channel Shift:** Grow Website & Mobile App share (currently **65.03%**) to reduce OTA commission drag.

---

## Author & Attribution

* **Author:** Aryan Singh (`A9920125001675(el)`)
* **Program:** Master of Business Administration (Data Science), Amity University Online
* **Mentor / Guide:** Mr. Vikas Kumar (Adhiita Consultancy Services / Qollabb)
```

Commit that into `README.md` and your GitHub repo header will match the project cleanly—just make sure your `.ipynb` and report PDF match the exact **Table 4.5** MLP figures (`MAE ₹8,491.11`, `R² = 0.9236`) if you update the notebook before final grading[cite: 23, 24, 44, 45, 47, 48, 52, 53, 55, 65, 69, 75, 76, 77, 90, 91].
