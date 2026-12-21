# Result Visualisation: No Show Analysis Dashboard

This document details the interactive **Power BI Dashboard** built to visualize patient appointment attendance, validate lead-time impacts, monitor SMS reminder coverage, and track patient risk tiers.

## Executive KPI Summary

At the top of the dashboard, three high-level KPI cards provide an immediate snapshot of clinic operations:

| Metric | Value | Description | 
| ----- | ----- | ----- | 
| **Total Appointments** | **106.982K** | Total volume of scheduled medical appointments analyzed | 
| **Overall No-Show Rate** | **20.26%** | Percentage of all appointments missed by patients | 
| **Average Lead Time** | **10.17 days** | Average days elapsed between scheduling and appointment date | 

## Interactive Filtering (`risk_tier` Slicer)

A dynamic tile slicer on the top-left allows clinic managers to filter the entire dashboard by patient risk segment:

* **`High_Risk`**
* **`Low_Risk`**
* **`Mid_Risk`**
* **`New_patient--Monitor`**

## Dashboard Visuals & Key Insights

### 1. Patient-Level Action Table

* **Columns:** `appointmentid`, `lead_time_days`, `neighbourhood`, `prior_no_show`, `risk_tier`
* **Purpose:** Provides frontline staff with a sortable, filterable list of specific appointments requiring proactive outreach.
* **Highlight:** Surfaces high-priority repeat cases (e.g., appointments with **11 prior no-shows** in neighborhoods such as *Santa Tereza*, *Tabuazeiro*, and *Nova Palestina*) flagged as `High_Risk`.

### 2. No-Show Rate by Lead Time (`time_period_flag`)

A column chart comparing attendance rates across booking windows:

* **`long lead`:** Highest no-show rate (**>30%**).
* **`one week`:** Elevated no-show rate (**~25%**).
* **`1-3 Days`:** Moderate no-show rate (**~23%**).
* **`Same_Day`:** Lowest no-show rate (**<5%**).

> **Operational Insight:** Attendance drops sharply as booking lead time increases. Same-day appointments are over **6x more likely** to be attended than long-lead appointments.

### 3. Reminder Received (`sms_received` Gauge)

* Tracks total SMS reminder volume against the **106.98K** appointment pool (scale: `0.00K` – `213.96K`).
* Visualizes overall notification coverage across scheduled visits.

### 4. Neighbourhoods with Highest No-Show Rate

A horizontal bar chart ranking clinic neighborhoods by missed appointment rate:

* **Top Outlier:** *ILHAS OCEÂNICAS DE TRINDADE* (approaching **100%** no-show rate).
* **Other High-Risk Areas:** *Santos Dumont*, *Santa Cecília*, *Santa Clara*, *Itararé*, *Jesus de Nazareth*, *Ilha do Príncipe*, *Caratoíra*, and *Andorinhas*.

### 5. No-Show Rate by Day of Week (`DayName`)

A column chart tracking daily attendance patterns from Monday to Saturday:

* **Monday – Friday:** Consistently hovers around **20%**.
* **Saturday:** Experiences a noticeable uptick to the **highest weekly no-show rate (~23%)**, followed closely by Friday.

### 6. No-Show Distribution by Risk Tier (Donut Chart)

Displays the share of all **106.982K** appointments falling into each stratified risk tier:

| Risk Tier | Share of Total Appointments | 
| ----- | ----- | 
| **`New_patient--Monitor`** | **41.04%** | 
| **`High_Risk`** | **38.93%** | 
| **`Mid_Risk`** | **18.59%** | 
| **`Low_Risk`** | **1.44%** | 

## Diagnostic Drill-Through

To move from **what happened** (descriptive analytics) to **why it happened** (diagnostic analytics), the dashboard supports interactive **Drill-Through** workflows from any summary visual to a granular **Diagnostic Detail Page**.

### Configured Drill-Through Fields

Users can right-click any data point across the dashboard and drill through using:

* **`neighbourhood`** — Investigate localized access, transit, or clinic-capacity bottlenecks.
* **`risk_tier`** — Inspect behavioral drivers within a specific patient segment (e.g., `High_Risk` vs. `New_patient--Monitor`).
* **`time_period_flag`** — Diagnose booking-window friction and reminder timing effectiveness.
* **`DayName`** — Examine day-specific scheduling spikes (e.g., Saturday no-show surges).
* **`appointmentid`** — Audit an individual patient appointment record end-to-end.

### Diagnostic Drill-Through Workflow

```text
Summary Visual (e.g., High No-Show Neighbourhood / Saturday Spike / High_Risk Slice)
        │
        ▼  [Right-Click → Drill Through → Diagnostic Details]
Filtered Diagnostic View
   ├── 1. Patient History Breakdown (prior_appointment, prior_no_show, prior_no_show_rate)
   ├── 2. Lead-Time & Reminder Audit (lead_time_days vs. sms_received status)
   ├── 3. Demographic & Medical Context (age_group_bucket, gender_age, scholarship, disability_count)
   └── 4. Operational Action Log (Targeted phone confirmation, 1-click SMS reschedule, or overbooking flag)
```

### Key Diagnostic Use Cases

| Trigger Scenario | Drill-Through Target | Root-Cause Questions Answered |
| :--- | :--- | :--- |
| **Neighbourhood Outlier** (*e.g., Santos Dumont / Ilhas Oceânicas de Trindade*) | `neighbourhood` | Is the high no-show rate driven by small sample size, long lead times, missing SMS reminders, or repeat offenders? |
| **Weekend Dip** (*Saturday ~23% no-show rate*) | `DayName` | Which age cohorts and risk tiers are canceling on Saturdays, and were reminders sent 24–48 hours prior? |
| **Long-Lead Surge** (*>30% no-show rate*) | `time_period_flag` | Did patients with `long lead` bookings receive timely follow-ups, or are early automated SMS messages causing lead-time bias? |
| **Repeat Offenders** (*`prior_no_show` = 11*) | `risk_tier` / `appointmentid` | What is the exact historical attendance trajectory for this patient, and should they be flagged for manual confirmation? |