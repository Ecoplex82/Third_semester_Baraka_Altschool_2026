# AltSchool Africa — 3rd Semester Machine Learning & Data Science Portfolio

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.2%2B-F7931E.svg)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458.svg)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-0.12%2B-3776AB.svg)](https://seaborn.pydata.org/)
[![Status](https://img.shields.io/badge/Curriculum%20Progress-ML%20Viz%2C%20Diagnostics%20%26%20Time%20Series-brightgreen.svg)]()
[![Codebook](https://img.shields.io/badge/Data%20Dictionary-Verified-success.svg)](us_education_system_data_dictionary.md)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **Applied Machine Learning Pipelines, Diagnostic Model Auditing, Business-Valued Visualizations, Time Series Forecasting, and Executive Strategy for AltSchool Africa (3rd Semester — 2026).**

---

> [!IMPORTANT]
> ### ⚠️ Mandatory Educational Disclaimer & Caveat
> **The datasets and analytical findings in this repository are compiled strictly for educational, pedagogical, and coursework purposes within the AltSchool Africa Data Science & Machine Learning program.**  
> **Caveat**: The educational data utilized here (`us_education_system_dataset.csv`) is **NOT a reflection of the actual United States educational system**, the U.S. Department of Education, the National Center for Education Statistics (NCES), or any specific academic institution. All educational records, metrics, and relationships are simulated/synthetic, intended solely to train, evaluate, and demonstrate machine learning modeling, statistical analysis, and executive data translation workflows. Any resemblance to real institutions, living persons, or empirical government registries is purely coincidental. Weather observations (`nooa -1.csv`) are likewise utilized strictly for time-series coursework and forecasting demonstrations.

---

## 📌 Executive Summary & Portfolio Overview

Welcome to the **AltSchool Africa 3rd Semester Machine Learning & Data Science Portfolio** repository.

Modern machine learning initiatives often fail in production because technical teams deliver opaque, uninterpretable "black-box" models or apply standard i.i.d. assumptions to temporally dependent data. A model with high nominal accuracy offers zero strategic value if leadership cannot audit its error modes, identify actionable business levers, or trust its out-of-sample temporal generalization.

This portfolio documents a progressive, end-to-end data science and machine learning curriculum across two core tracks:
1. **Cross-Sectional ML Visualization, Diagnostics & Executive Strategy (Month 1)**: Bridging exploratory visualization, supervised classification (`RandomForestClassifier`), diagnostic confusion matrices, and PCA with executive decision-making (advising a state Department of Education on allocating a **$50 Million Intervention Fund**).
2. **Temporal Modeling & Time Series Forecasting (Month 2)**: Mastering chronological data integrity, sentinel cleaning, uniform calendar reindexing, leakage-safe lag/rolling feature engineering, and `Ridge` regression forecasting against naive persistence baselines.

```mermaid
flowchart TD
    subgraph Layer1["1. Ingestion & Foundations (Month 1 — Week 1)"]
        A["us_education_system_dataset.csv<br>(5,000 Institutions, 35 Features)"]
        B["Exploratory Data Analysis<br>(Distributions, Skewness, Outliers)"]
        A --> B
    end

    subgraph Layer2["2. Diagnostics & Unsupervised ML (Month 1 — Week 2)"]
        C["Correlation Heatmaps<br>(Linear Association Matrix)"]
        D["Supervised Random Forest<br>(Median Benchmark Classification)"]
        E["Diagnostic Confusion Matrix<br>(Error Cost Auditing)"]
        F["PCA Dimensionality Reduction<br>(Orthogonal Variance Projection)"]
        B --> C
        C --> D --> E
        C --> F
    end

    subgraph Layer3["3. Executive Translation & Business Value (Month 1 — Weeks 3 & 4)"]
        G["Executive Case Study:<br>$50M Intervention Fund Allocation"]
        H["Resource Allocation Audit<br>(Spending Skewness vs. Title I Tiers)"]
        I["Business Lever Discovery<br>(Economic Need vs. Academic ROI)"]
        J["Feature Redundancy Elimination<br>(Collinearity & Multicollinearity Auditing)"]
        E & F --> G
        G --> H & I & J
    end

    subgraph Layer4["4. Time Series Analysis & Forecasting (Month 2 — Weeks 3–5)"]
        L["nooa -1.csv<br>(1,000 Records, 33 Features)"]
        M["Sentinel Cleaning & Uniform Daily Grid<br>(9999 -> NaN, Reindex & Interpolation)"]
        N["Leakage-Safe Temporal Features<br>(Shifted Rolling Windows & Lags)"]
        O["Chronological Ridge Forecaster<br>(Holdout vs. Naive Baseline)"]
        L --> M --> N --> O
    end

    H & I & J --> P["Strategic Policy &<br>Actionable ML Insights"]
    O --> P
```

---

## 📅 Semester Curriculum & Activity Tracker

This repository methodically tracks and archives all learning milestones, code implementations, datasets, and project deliverables throughout the 3rd Semester:

| Module / Timeline | Core Focus Area & Technical Scope | Learning Outcomes & ML Concepts | Deliverables | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Month 1 — Week 1** | **ML Visualization & Exploratory Data Analysis (EDA)** | • Visualization as a cognitive & computational tool<br>• Matplotlib & Seaborn pipeline configuration<br>• Univariate distribution & skewness analysis<br>• Bivariate & multivariate interaction mapping | [`third_Semester_Wk1.ipynb`](third_Semester_Wk1.ipynb)<br>[`us_education_system_dataset.csv`](us_education_system_dataset.csv) | `COMPLETED` |
| **Month 1 — Week 2** | **Statistical Correlation, Model Diagnostics & Dimensionality Reduction** | • Multi-variable Pearson correlation heatmaps<br>• Supervised binary classification (Random Forest baseline)<br>• Diagnostic confusion matrix evaluation<br>• Unsupervised PCA (2D variance decomposition) | [`third_Semester_Week1_and_week_2.ipynb`](third_Semester_Week1_and_week_2.ipynb) | `COMPLETED` |
| **Month 1 — Weeks 3 & 4** | **Business Value of Data Visualization for Machine Learning** | • Executive framing: *"Why Leaders Don't Buy Black Boxes"*<br>• $50 Million State Intervention Fund Case Study<br>• Institutional resource allocation & spending skewness audit<br>• Business levers: Economic need vs. educational ROI<br>• Eliminating feature redundancy via diverging correlation heatmaps | [`wk3_and_wk4_semester_3_BUSINESS_VALUE_OF_DATA_VISUALIZATION_FOR_ML.ipynb`](wk3_and_wk4_semester_3_BUSINESS_VALUE_OF_DATA_VISUALIZATION_FOR_ML.ipynb) | `COMPLETED` |
| **Month 2 — Weeks 3–5** | **Time Series Analysis & Chronological Forecasting** | • Temporal dependency vs. i.i.d. tabular ML<br>• NOAA weather sentinel cleaning (`9999` → `NaN`)<br>• Uniform daily calendar grid reindexing & interpolation<br>• Rolling-window de-noising (7-day & 30-day moving averages)<br>• Leakage-safe lag & shifted rolling features<br>• Chronological train/holdout validation (`Ridge` vs. naive baseline) | [`sm3_wk3_wk4_wk5_mth2_Time_series.ipynb`](sm3_wk3_wk4_wk5_mth2_Time_series.ipynb)<br>[`nooa -1.csv`](nooa%20-1.csv) | `COMPLETED` |
| **Reference** | **Complete Codebook & Variable Dictionary** | • 35-feature technical documentation<br>• Structural missingness analysis (MNAR for secondary metrics)<br>• Compositional simplex constraints & collinearity mitigation | [`us_education_system_data_dictionary.md`](us_education_system_data_dictionary.md) | `COMPLETED` |
| **Capstone** | **End-to-End ML Pipeline Packaging & Deployment** | • Model serialization, inference pipelines, and serving interface | *Upcoming Milestone* | `PLANNED` |

---

## 🔬 In-Depth Activity Breakdown & Technical Methodology

### 📍 Month 1 — Week 1: Exploratory Data Analysis & Visualization Pipeline
* **Philosophy**: Data visualization in machine learning is not about aesthetic ornamentation; it is an intuitive computational lens to inspect distributions, detect anomalies, verify data integrity, and diagnose feature relationships.
* **Univariate Distribution & Skewness Analysis**:
  * Evaluated per-pupil expenditures (`per_pupil_expenditure_usd`) using Kernel Density Estimation (KDE) and histograms, uncovering moderate right-skewness and budgetary clustering.
  * Assessed academic performance distributions across Title I designations (`title_i_status`) using stratified box plots.
* **Multivariate Socioeconomic Mapping**:
  * Constructed high-dimensional scatter plots mapping student socioeconomic disadvantage (`percent_free_reduced_lunch`) against academic output (`math_proficiency_pct`).
  * Layered categorical institutional governance (`control`: Public, Charter, Private) via hue encoding, with circle radii scaled by per-pupil expenditure.

### 📍 Month 1 — Week 2: Statistical Correlation, Supervised Diagnostics & PCA
* **Intercorrelation & Multicollinearity Audit**:
  * Extracted 9 continuous performance indicators:
    `per_pupil_expenditure_usd`, `student_teacher_ratio`, `percent_free_reduced_lunch`, `special_education_pct`, `english_learner_pct`, `math_proficiency_pct`, `reading_proficiency_pct`, `graduation_rate_pct`, `chronic_absenteeism_pct`.
  * Generated Pearson correlation matrices and formatted annotated heatmaps (`cmap='Blues'`) to quantify linear dependencies and detect collinear feature pairs.
* **Supervised Machine Learning Diagnostic**:
  * Formulated a binary classification benchmark $y \in \{0, 1\}$ targeting high-performing institutions based on the population median math proficiency:
    $$y = \begin{cases} 1, & \text{if } \text{math\_proficiency\_pct} \ge \text{median}(\text{math\_proficiency\_pct}) \\ 0, & \text{otherwise} \end{cases}$$
  * Partitioned feature matrix $X$ and label vector $y$ into training and hold-out evaluation sets ($70\% / 30\%$, `random_state=42`).
  * Trained a baseline `RandomForestClassifier(n_estimators=100, random_state=42)`.
  * Visualized and audited the diagnostic confusion matrix via heatmap to quantify Type I (False Positive) and Type II (False Negative) error rates.
* **Unsupervised Dimensionality Reduction (PCA)**:
  * Standardized feature dimensions to zero mean and unit variance using `StandardScaler`.
  * Fitted Principal Component Analysis (`PCA(n_components=2)`) to capture maximal orthogonal variance across high-dimensional features.
  * Visualized 2D PCA latent representations color-coded by academic achievement tiers.

### 📍 Month 1 — Weeks 3 & 4: Business Value of Data Visualization for Machine Learning

#### 💼 Executive Case Study: Advising on a $50 Million Intervention Fund
This module simulated a high-stakes consulting engagement: advising a state Department of Education on how to optimally allocate a **$50,000,000 capital intervention fund** to drive student math proficiency.

```
                    ┌──────────────────────────────────────────────┐
                    │ $50M State Intervention Fund Allocation Need │
                    └──────────────────────┬───────────────────────┘
                                           │
                  ┌────────────────────────┴────────────────────────┐
                  ▼                                                 ▼
     [Resource Allocation Audit]                       [Business Lever Discovery]
  • How are funds distributed now?               • Does capital spending increase math ROI?
  • High expenditure skewness detected           • Economic hardship (SES) is the #1 driver
  • Title I schools receive baseline funding     • Spending yields diminishing returns if
    yet face systemic outcome disparities          socioeconomic headwinds are unaddressed
                  │                                                 │
                  └────────────────────────┬────────────────────────┘
                                           │
                                           ▼
                         [Feature Redundancy Elimination]
                      • Drop collinear indicators (r > 0.80)
                      • Target non-redundant predictive levers
                                           │
                                           ▼
                         [Data-Driven Capital Policy]
                      • Deploy funds toward community support,
                        targeted tutoring, and nutrition programs
```

* **Core Executive Takeaways**:
  1. **Phase 1 — Risk & Data Quality**: Unaudited, heavily skewed datasets produce unstable machine learning models. Visualizing financial distributions highlighted extreme spending outliers that would distort unregularized models.
  2. **Phase 2 — ROI & Lever Discovery**: Analyzing per-pupil spending versus math proficiency demonstrated that simply "throwing money at schools" without addressing underlying socioeconomic hardship (`percent_free_reduced_lunch`) yields diminishing returns. Interventions must prioritize high-poverty Title I cohorts.
  3. **Phase 3 — Model Auditing & Trust**: High statistical metrics must translate into tangible business decisions. Confusion matrices and error visualizations make the operational consequences of misclassifying at-risk institutions transparent to policymakers.
  4. **Phase 4 — Feature Redundancy Elimination**: Evaluated correlation coefficients across all primary indicators using diverging `coolwarm` heatmaps to eliminate redundant features, preventing model overfitting and ensuring parsimonious, interpretable models.

### 📍 Month 2 — Weeks 3–5: Time Series Analysis & Chronological Forecasting
* **Notebook**: [`sm3_wk3_wk4_wk5_mth2_Time_series.ipynb`](sm3_wk3_wk4_wk5_mth2_Time_series.ipynb) | **Dataset**: [`nooa -1.csv`](nooa%20-1.csv)
* **Temporal Paradigm & Decomposition**:
  * Contrasted standard i.i.d. tabular ML against sequential time-series modeling, where shuffling destroys causal order ($t - 2 \rightarrow t - 1 \rightarrow t$).
  * Framed time-series structure as $\text{Observed Series} = \text{Trend} + \text{Seasonality} + \text{Noise}$.
* **Data Cleaning, Frequency Standardization & Gap Imputation**:
  * Ingested **1,000 weather station observations across 33 attributes** (`nooa -1.csv`) spanning `2025-01-01` to `2025-08-23` (`232` recorded days aggregated across stations).
  * Converted `9999` sentinel codes to `NaN` across meteorological columns (`dewp`, `slp`, `stp`, `visib`, `wdsp`, `mxpsd`, `gust`, `prcp`, `sndp`).
  * Parsed chronological timestamps (`pd.to_datetime`), reindexed onto an unbroken daily calendar grid (`pd.date_range(..., freq='D')`), identified `3` missing calendar days, and interpolated temperature gaps.
* **De-Noising & Leakage-Safe Feature Engineering**:
  * Visualized raw daily temperature signals alongside **7-day (weekly)** and **30-day (monthly)** rolling averages to separate macro-trends from short-term weather volatility.
  * Engineered autoregressive lag features (`temp_lag_1`, `temp_lag_2`, `temp_lag_7`), leakage-safe shifted rolling averages (`temp.shift(1).rolling(7).mean()`), and calendar seasonality context (`day_of_year`).
* **Chronological Validation & Ridge Forecasting**:
  * Enforced strict chronological splitting at `2025-07-01` (training period: January–June 2025; out-of-sample holdout: July–August 2025) to prevent temporal data leakage.
  * Trained a regularized `Ridge(alpha=1.0)` forecasting model and benchmarked it against a naive persistence baseline (`temp_lag_1`, baseline RMSE = `7.05` °F).
  * Visualized out-of-sample forecasts against actual temperatures with shaded residual error bands (`plt.fill_between`).

---

## 📖 Datasets & Feature Architecture

### 1. Synthetic Education Portfolio Dataset ([`us_education_system_dataset.csv`](us_education_system_dataset.csv))
> *Reminder: Simulated dataset created strictly for educational coursework — **not** representative of real U.S. education data.*

Contains **5,000 institutional records across 35 features**, partitioned into 8 functional domains:

```mermaid
mindmap
  root((Simulated Education Dataset))
    Institutional Identity & Geography
      institution_id
      institution_name
      state_code
      state_name
      county
      nces_locale
    Governance & Structure
      level
      control
      title_i_status
    Staffing & Capacity
      total_enrollment
      number_of_teachers
      student_teacher_ratio
    Financial Architecture
      per_pupil_expenditure_usd
      federal_funding_pct
      state_funding_pct
      local_funding_pct
    Student Demographics & SES
      percent_free_reduced_lunch
      racial_white_pct
      racial_black_pct
      racial_hispanic_pct
      racial_asian_pct
      racial_native_pct
      racial_two_or_more_pct
      special_education_pct
      english_learner_pct
    Academic Outcomes
      math_proficiency_pct
      reading_proficiency_pct
      graduation_rate_pct
      chronic_absenteeism_pct
    College Readiness MNAR
      avg_sat_score
      avg_act_score
      ap_ib_participation_pct
      postsecondary_enrollment_pct
    Infrastructure & Tech
      stem_certified_flag
      broadband_access_pct
```

* **Compositional Simplex Constraints**:
  $$\sum \text{funding\_pct} = 100\% \quad \text{and} \quad \sum \text{racial\_pct} = 100\%$$
  * *ML Guidance*: Drop one column per simplex group when fitting linear or distance-based models to prevent multicollinearity.
* **Structural Missingness (MNAR)**:
  * College-readiness attributes (`avg_sat_score`, `avg_act_score`, `ap_ib_participation_pct`, `postsecondary_enrollment_pct`) are missing in $\sim 67\% - 71\%$ of records by design (elementary and middle schools).

> 📚 For comprehensive variable specifications, statistical ranges, and engineering notes, see [`us_education_system_data_dictionary.md`](us_education_system_data_dictionary.md).

### 2. NOAA Weather Observations Dataset ([`nooa -1.csv`](nooa%20-1.csv))
* **Dimensions**: `1,000` station-day records × `33` meteorological features (`stn`, `wban`, `date`, `temp`, `dewp`, `slp`, `stp`, `visib`, `wdsp`, `mxpsd`, `gust`, `max`, `min`, `prcp`, `sndp`, and binary weather event indicators).
* **Temporal Span**: `2025-01-01` through `2025-08-23` (`232` observed calendar days across weather stations).
* **Data Hygiene Note**: Contains NOAA sentinel placeholders (`999.9` / `9999.9` / `9999`) requiring explicit `NaN` replacement prior to aggregation and forecasting.

---

## 📁 Repository Directory Structure

```
Third_semester_Baraka_Altschool_2026/
├── README.md                                                                 # Professional portfolio documentation & curriculum tracker
├── us_education_system_data_dictionary.md                                    # Comprehensive 35-feature codebook & statistical dictionary
├── us_education_system_dataset.csv                                           # Simulated educational dataset (5,000 records, 35 features)
├── nooa -1.csv                                                               # NOAA weather station observations (1,000 records, 33 features)
├── third_Semester_Wk1.ipynb                                                  # Month 1, Week 1: Exploratory Data Analysis & Visualization Pipeline
├── third_Semester_Week1_and_week_2.ipynb                                     # Month 1, Weeks 1 & 2: Correlation, Random Forest Baseline & PCA
├── wk3_and_wk4_semester_3_BUSINESS_VALUE_OF_DATA_VISUALIZATION_FOR_ML.ipynb  # Month 1, Weeks 3 & 4: Business Value & $50M Allocation Case Study
└── sm3_wk3_wk4_wk5_mth2_Time_series.ipynb                                    # Month 2, Weeks 3–5: Time Series Analysis & Ridge Forecasting
```

---

## 🛠️ Technology Stack & Dependencies

| Category | Tools & Libraries |
| :--- | :--- |
| **Core Language** | Python 3.8+ |
| **Interactive Environments** | Jupyter Notebook, Visual Studio Code, Google Colab |
| **Data Ingestion & Time Series** | `pandas` (`to_datetime`, `DatetimeIndex`, `date_range`, `rolling`, `shift`, `interpolate`), `numpy` |
| **Data Visualization & Analytics** | `matplotlib`, `seaborn` |
| **Machine Learning & Evaluation** | `scikit-learn` (`RandomForestClassifier`, `Ridge`, `StandardScaler`, `PCA`, `confusion_matrix`, `mean_squared_error`, `mean_absolute_error`, `train_test_split`) |
| **Version Control & Collaboration** | Git, GitHub |

---

## 🚀 Getting Started & Replication

### 1. Clone the Repository
```bash
git clone https://github.com/Ecoplex82/Third_semester_Baraka_Altschool_2026.git
cd Third_semester_Baraka_Altschool_2026
```

### 2. Set Up Virtual Environment & Dependencies
```bash
# Create virtual environment
python -m venv venv

# Activate environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install required packages
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Verify Data & Environment Integrity
Run this quick verification check to ensure data and dependency integrity:
```python
import pandas as pd

# Load datasets
edu_df = pd.read_csv('us_education_system_dataset.csv')
noaa_df = pd.read_csv('nooa -1.csv')

print(f"Education dataset shape: {edu_df.shape}")
print(f"NOAA dataset shape: {noaa_df.shape}")

assert edu_df.shape == (5000, 35), "Education data shape validation failed!"
assert noaa_df.shape == (1000, 33), "NOAA data shape validation failed!"
print("Integrity check passed.")
```

### 4. Run Notebooks
```bash
# Launch Jupyter Notebook server
jupyter notebook

# Recommended execution order:
# 1. third_Semester_Wk1.ipynb
# 2. third_Semester_Week1_and_week_2.ipynb
# 3. wk3_and_wk4_semester_3_BUSINESS_VALUE_OF_DATA_VISUALIZATION_FOR_ML.ipynb
# 4. sm3_wk3_wk4_wk5_mth2_Time_series.ipynb
```

---

## 👤 Author & Academic Details

* **Author**: Emmanuel Bright Chetachi ([@Ecoplex82](https://github.com/Ecoplex82))
* **Program**: AltSchool Africa — Data Science & Machine Learning (3rd Semester)
* **Cohort**: Baraka 2026
* **Repository**: [`Third_semester_Baraka_Altschool_2026`](https://github.com/Ecoplex82/Third_semester_Baraka_Altschool_2026)
