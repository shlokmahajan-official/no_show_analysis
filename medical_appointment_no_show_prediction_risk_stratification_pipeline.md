# Medical Appointment No-Show Prediction & Risk Stratification Pipeline

An end-to-end machine learning and statistical analysis pipeline designed to predict patient appointment no-shows, validate key behavioral drivers through hypothesis testing, and segment patients into actionable risk tiers to optimize healthcare scheduling and resource allocation.

## Project Overview

Missed medical appointments lead to significant revenue loss, reduced clinic efficiency, and delayed patient care. This project analyzes historical appointment data (106,982+ appointments) to uncover the root causes of no-shows and build a predictive system that empowers clinics to proactively intervene.

### Key Highlights

* **Statistical Validation:** Performed Chi-Square ($\chi^2$) tests of independence and Cramér's $V$ effect size calculations to rigorously test behavioral and demographic hypotheses.

* **Custom Feature Engineering:** Engineered patient-level historical tracking (`prior_appointment`, `prior_no_show`, `prior_no_show_rate`), temporal features (`lead_time_days`), and combined demographic cohorts (`gender_age`).

* **Business-Ready Risk Tiering:** Built a rule-based stratification engine (`High_Risk`, `Mid_Risk`, `Low_Risk`, `New_patient--Monitor`) using historical behavior and appointment lead time.

* **Model Benchmarking:** Evaluated four classification models using ROC AUC, with **XGBoost** achieving the top performance (**0.725 ROC AUC**).

## End-to-End Pipeline Architecture

```
Raw Appointment Data
        │
        ▼
1. Data Cleaning & Preprocessing
   • Date parsing, missing value handling, and label encoding
        │
        ▼
2. Exploratory Data Analysis & Hypothesis Testing
   • Chi-Square Tests (SMS, Alcoholism, Gender-Age)
   • Demographic & SMS reminder rate breakdowns
        │
        ▼
3. Feature Engineering
   • Lead time calculation (lead_time_days)
   • Patient history aggregations (prior_no_show_rate)
   • Demographic bucketing (age_group_bucket, gender_age)
        │
        ▼
4. Risk Stratification Engine
   • Segmenting patients into 4 actionable operational tiers
        │
        ▼
5. Predictive Modeling & Evaluation
   • Logistic Regression | Decision Tree | Random Forest | XGBoost
   • Evaluation Metric: ROC AUC Score
   • Feature Importance Extraction

```

## Exploratory Data Analysis & Statistical Findings

### 1. Hypothesis Testing ($\alpha = 0.05$)

* **SMS Reminders (`sms_received` vs. `no_show`):**

  * $H_0$: `sms_received` and `no_show` are independent.

  * **Decision:** Reject $H_0$ (Cramér's $V \approx 0.127$). There is statistically significant evidence of an association.

  * **The Paradoxical Insight:** Patients who received an SMS reminder actually had a higher no-show rate (**27.67%**) compared to those who did not (**16.72%**). This is largely driven by *lead time bias*—appointments booked far in advance are more likely to trigger automated SMS reminders and are inherently more prone to cancellations/no-shows.

* **Gender & Age Cohorts (`gender_age` vs. `no_show`):**

  * $H_0$: `gender_age` and `no_show` are independent.

  * **Decision:** Reject $H_0$. Demographics significantly impact attendance patterns.

* **Alcoholism (`alcoholism` vs. `no_show`):**

  * $H_0$: `alcoholism` and `no_show` are independent.

  * **Decision:** Fail to reject $H_0$. There is insufficient evidence of a statistically significant association.

### 2. SMS Reminder Breakdown

| SMS Received | Total Appointments | No-Shows | No-Show Rate (%) | 
| ----- | ----- | ----- | ----- | 
| **NO** | 72,397 | 12,107 | **16.72%** | 
| **YES** | 34,585 | 9,568 | **27.67%** | 

### 3. Demographic Breakdown (`age_group_bucket`)

| Age Group | Total Appointments | No-Shows | No-Show Rate (%) | Share of Total | 
| ----- | ----- | ----- | ----- | ----- | 
| **young** | 7,830 | 2,040 | **26.05%** | 25.0% | 
| **young_adult** | 30,412 | 7,071 | **23.25%** | 22.3% | 
| **child** | 17,496 | 3,667 | **20.96%** | 20.1% | 
| **adult** | 31,483 | 5,892 | **18.71%** | 18.0% | 
| **old** | 19,761 | 3,005 | **15.21%** | 14.6% | 

## Feature Engineering & Risk Stratification

To move beyond raw predictions and provide immediate operational value, a patient history matrix (`v_patient`) was constructed using:

* `lead_time_days`: Days elapsed between scheduling and the actual appointment.

* `prior_appointment`: Count of a patient's previous visits.

* `prior_no_show` & `prior_no_show_rate`: Historical reliability metrics per patient.

* `disability_count`: Aggregated medical condition/disability indicators.

Using `np.select`, every appointment is categorized into one of four **Risk Tiers**:

1. **`High_Risk`**: Highest volume of missed appointments; requires proactive phone confirmation or strategic overbooking.

2. **`New_patient--Monitor`**: First-time patients lacking historical records; requires onboarding reminders.

3. **`Mid_Risk`**: Moderate likelihood of missing; suitable for multi-channel automated SMS/email follow-ups.

4. **`Low_Risk`**: Highly reliable patients; requires standard confirmation only.

## Model Benchmarking & Results

Four supervised classification models were trained and evaluated on their ability to rank no-show risk using the **ROC AUC** metric:

| Model | ROC AUC Score | Status | 
| ----- | ----- | ----- | 
| **XGBoost** | **0.7249** | **Best Performing Model** | 
| **Random Forest** | 0.7102 | Strong Runner-Up | 
| **Logistic Regression** | 0.6725 | Interpretable Baseline | 
| **Decision Tree** | 0.5694 | Baseline | 

### Top Predictive Features

Based on Logistic Regression coefficient analysis, the strongest drivers of appointment no-shows are:

1. `lead_time_days` (Strongest positive driver of no-shows)

2. `sms_received`

3. `neighbourhood`

4. `gender_age_F_18-30`

5. `gender_age_F_31-60`

6. `gender_age_F_13-17` & `gender_age_M_13-17`

7. `scholarship` & `gender`

## Tech Stack

* **Language:** Python 3.x

* **Data Manipulation & Analysis:** Pandas, NumPy

* **Statistical Testing:** SciPy (`chi2_contingency`)

* **Visualization:** Matplotlib, Seaborn

* **Machine Learning:** Scikit-Learn, XGBoost

## 

## Actionable Business Recommendations

* **Target Long Lead Times:** Since `lead_time_days` is the #1 predictor of no-shows, send reminders 24–48 hours prior to the visit rather than relying on a single early notification.

* **Differentiated Outreach by Risk Tier:** Reallocate staff call time away from `Low_Risk` patients and concentrate manual confirmation calls on `High_Risk` and `New_patient--Monitor` cohorts.

* **Demographic Tailoring:** Prioritize flexible rescheduling options (e.g., 1-click SMS rescheduling) for the `young` (26.05% no-show rate) and `young_adult` (23.25% no-show rate) demographics.