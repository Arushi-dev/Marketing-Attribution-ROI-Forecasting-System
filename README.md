📈 Marketing Attribution & ROI Forecasting System

An end-to-end analytics project that combines marketing attribution, revenue forecasting, and scenario simulation, delivered through both interactive (Streamlit) and executive (Power BI) dashboards.

The project mirrors how modern analytics teams support decision-making across technical analysts, product teams, and business stakeholders.

🔍 Project Overview
What does this project do?

This system answers three core business questions:

What revenue do we expect in the next few weeks?
→ Weekly time-series revenue forecasting using lagged marketing spend features.

What happens if we reallocate marketing budgets?
→ Scenario simulation comparing baseline vs alternative spend allocations.

Which channels truly deserve credit for revenue?
→ Attribution analysis using First-Click, Last-Click, Linear, and Shapley models.

💡 Why this project?

Marketing teams often struggle with:

Over-reliance on last-click attribution

Budget decisions driven by intuition rather than evidence

Dashboards that show metrics but not decision-ready insight

This project demonstrates how an analyst can:

Combine forecasting + attribution into a single analytical workflow

Compare simplistic vs fair attribution assumptions

Deliver insights in formats suitable for both analysts and executives

🧠 System Architecture (High Level)
Raw Marketing Data
      ↓
Weekly Aggregation & Feature Engineering
      ↓
Revenue Forecasting (Ridge Regression)
      ↓
Scenario Simulation (Baseline vs Reallocation)
      ↓
Attribution Analysis (Linear & Shapley)
      ↓
┌───────────────────────────┐
│ Streamlit Dashboard       │  ← Interactive exploration
│ Power BI One-Pager        │  ← Executive summary
└───────────────────────────┘

📊 Data Used
1️⃣ Simulated Marketing Performance Data

File: data/simulated_marketing_data.csv

Contains:

Date

Channel

Spend

Revenue

Used for:

Weekly aggregation

Revenue forecasting

ROI and scenario simulation

2️⃣ Simulated User Journey Data

File: data/simulated_user_journeys.csv

Contains:

user_id

channel_sequence

conversion

revenue

Used for:

Multi-touch attribution

Shapley value computation

⚙️ Modeling Approach
🔹 Revenue Forecasting

Weekly aggregation

Lagged spend features (1–3 weeks)

Seasonality features (sin / cos)

Model: Ridge Regression
→ chosen for stability, speed, and interpretability on tabular data

Outputs:

Baseline forecast

Scenario forecast

Delta (Scenario − Baseline)

Confidence bands (via residual bootstrap)

🔹 Attribution Models

Implemented and compared:

Model	Description
First-Click	Credit assigned to first touchpoint
Last-Click	Credit assigned to final touchpoint
Linear	Equal credit across all touches
Shapley	Fair marginal contribution per channel

Shapley attribution is computed using a model-based value function with Monte Carlo permutations to approximate marginal contributions.

🖥️ Dashboards
🧪 Streamlit Dashboard (Interactive Layer)

Purpose:
Designed for analysts and marketers to explore scenarios and assumptions interactively.

Key features:

Budget reallocation sliders

Baseline vs scenario revenue forecasts

Confidence bands

Per-channel ROI

Linear vs Shapley attribution comparison

Model diagnostics

📁 Code: dashboards/spend_simulator_app.py

📊 Power BI One-Pager (Executive Layer)

Purpose:
A static, KPI-focused summary for leadership and non-technical stakeholders.

Includes:

Weekly baseline vs scenario revenue forecast

KPI: Sum of Δ revenue

Linear attribution share

Shapley attribution share

Executive summary table

📁 Files:

dashboards/powerbi/preview.png

dashboards/powerbi/onepager.pdf

⚠️ Note:
The Power BI view represents a status-quo (no-reallocation) snapshot, therefore Delta = €0.
Interactive reallocations and uncertainty analysis are available in the Streamlit dashboard.

📂 Repository Structure
Marketing-Attribution-ROI-Forecasting/
│
├── data/
│   ├── simulated_marketing_data.csv
│   └── simulated_user_journeys.csv
│
├── notebooks/
│   ├── 01_data_generation.ipynb
│   ├── 02_attribution_models.ipynb
│   ├── 03_visualize_attribution.ipynb
│   ├── 04_roi_forecasting.ipynb
│   └── 05_shapley_attribution.ipynb
│
├── dashboards/
│   ├── spend_simulator_app.py
│   └── powerbi/
│       ├── preview.png
│       └── onepager.pdf
│
├── exports/
│   ├── forecast_compare_baseline_vs_reallocation_8w.csv
│   ├── shapley_attribution.csv
│   ├── attribution_summary.csv
│   ├── ridge_metrics.json
│   └── ...
│
└── README.md


🚀 Future Enhancements

Causal uplift modeling (GeoLift / Double ML)

Budget optimization under channel constraints

Bayesian structural time-series

Automated retraining pipelines

Integration with real ad-platform data

🧾 Key Takeaway

This project demonstrates that analytics is not just modeling, but:

Asking the right business questions

Choosing the right attribution logic

Communicating results clearly to different audiences
