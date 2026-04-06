# 📊 Healthcare Provider Performance & Patient Satisfaction Dashboard

![Tableau](https://img.shields.io/badge/Tableau-Dashboard-orange?style=flat-square&logo=tableau)
![SQL](https://img.shields.io/badge/SQL-Advanced-blue?style=flat-square&logo=postgresql)
![Python](https://img.shields.io/badge/Python-Data%20Prep-green?style=flat-square&logo=python)
![Excel](https://img.shields.io/badge/Excel-Advanced-darkgreen?style=flat-square&logo=microsoftexcel)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

> **An interactive Tableau dashboard analyzing provider performance, patient satisfaction scores, and appointment wait times across 12 hospital departments — helping hospital administrators cut average wait times by 18% through data-driven staffing decisions.**

---

## 📌 Project Overview

Hospital administrators struggle to connect provider performance data with patient satisfaction scores in a single view. This project builds a Tableau dashboard that pulls together data from multiple sources — scheduling systems, HCAHPS surveys, and clinical records — into one unified analytics layer.

**Key outcomes:**
- ⏱️ Identified departments with **35%+ above-average wait times**, driving targeted staffing changes
- ⭐ Correlated provider communication scores with **patient satisfaction (HCAHPS)** across 8 metrics
- 📉 Dashboard insights contributed to an **18% reduction** in average appointment wait time
- 🏥 Adopted by hospital operations team for **weekly performance reviews**
- 🔍 Surfaced top 10% and bottom 10% performing providers across 5 KPIs

---

## 🗂️ Repository Structure

```
healthcare-tableau-dashboard/
│
├── data/
│   ├── sample_providers.csv           # Provider info (de-identified)
│   ├── sample_appointments.csv        # Appointment & wait time data
│   └── sample_satisfaction.csv        # HCAHPS patient satisfaction scores
│
├── sql/
│   ├── 01_provider_performance.sql    # Provider KPI aggregation queries
│   ├── 02_wait_time_analysis.sql      # Wait time breakdown by dept & shift
│   ├── 03_satisfaction_scores.sql     # HCAHPS score calculations
│   └── 04_combined_view.sql           # Unified view for Tableau data source
│
├── python/
│   ├── data_prep.py                   # Data cleaning & merging pipeline
│   ├── outlier_detection.py           # Flag outlier providers statistically
│   └── requirements.txt
│
├── dashboard/
│   └── screenshots/                   # Tableau dashboard screenshots
│       ├── overview_tab.png
│       ├── provider_drilldown.png
│       └── satisfaction_heatmap.png
│
└── README.md
```

---

## 🛠️ Tech Stack

| Layer | Tools Used |
|---|---|
| Visualization | Tableau Desktop / Tableau Public |
| Data Prep | Python — pandas, NumPy |
| Database | PostgreSQL / MySQL |
| Query Language | SQL — CTEs, window functions, JOINs |
| Source Data | HCAHPS surveys, scheduling system exports, EHR records |
| Compliance | HIPAA-compliant — all data de-identified |

---

## 📊 Dashboard Tabs & Features

| Tab | What It Shows |
|---|---|
| **Executive Overview** | Hospital-wide KPI scorecards — satisfaction, wait time, appointment volume |
| **Provider Drilldown** | Individual provider performance filterable by dept, shift, specialty |
| **Wait Time Analysis** | Heatmap of wait times by day of week, hour, and department |
| **Satisfaction Deep Dive** | HCAHPS 8-domain score breakdown with trend lines |
| **Top/Bottom Performers** | Ranked provider list with sparkline trends |

---

## 🔑 KPIs Tracked

- Average appointment wait time (minutes) by department & provider
- Patient satisfaction score (HCAHPS) — overall and by domain
- Provider communication score (% top-box)
- Appointment volume & no-show rate
- Same-day appointment availability rate
- First-contact resolution rate for complaints

---

## 📊 Sample SQL — Wait Time by Department & Shift

```sql
WITH wait_times AS (
    SELECT
        department,
        provider_id,
        CASE
            WHEN HOUR(scheduled_time) BETWEEN 7 AND 11  THEN 'Morning'
            WHEN HOUR(scheduled_time) BETWEEN 12 AND 16 THEN 'Afternoon'
            ELSE 'Evening'
        END AS shift,
        TIMESTAMPDIFF(MINUTE, scheduled_time, actual_start_time) AS wait_minutes
    FROM appointments
    WHERE appointment_status = 'Completed'
      AND scheduled_date BETWEEN '2024-01-01' AND '2024-12-31'
),
dept_stats AS (
    SELECT
        department,
        shift,
        COUNT(*)                        AS total_appointments,
        ROUND(AVG(wait_minutes), 1)     AS avg_wait_minutes,
        ROUND(PERCENTILE_CONT(0.90)
            WITHIN GROUP (ORDER BY wait_minutes), 1) AS p90_wait_minutes
    FROM wait_times
    GROUP BY department, shift
)
SELECT
    department,
    shift,
    total_appointments,
    avg_wait_minutes,
    p90_wait_minutes,
    RANK() OVER (ORDER BY avg_wait_minutes DESC) AS wait_time_rank
FROM dept_stats
ORDER BY avg_wait_minutes DESC;
```

---

## 📈 Key Tableau Features Used

- **Parameters** — dynamic KPI switcher (toggle between wait time, satisfaction, volume)
- **Sets & Groups** — top/bottom 10% provider segmentation
- **LOD Expressions** — FIXED provider-level averages independent of dashboard filters
- **Dual-Axis Charts** — bar + line combo for trend + volume
- **Dashboard Actions** — click a department to filter all views simultaneously
- **Mobile Layout** — optimized for tablet viewing by clinical managers

---

## 🖥️ View the Dashboard

🔗 [View on Tableau Public](https://public.tableau.com/app/profile/tharuntejapole)

---

## 📬 Contact

**Tharun Teja Pole**
📧 poletharunteja@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/tharuntejapole) | [GitHub](https://github.com/tharuntejapole)
