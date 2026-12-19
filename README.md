# Instacart Grocery Basket Analysis (Python)

## 1. Project Background & Business Objectives （改）
**Instacart** is an online grocery platform operating via a mobile app. While the company has strong overall sales, marketing and sales stakeholders want deeper visibility into purchasing patterns to transition from generic promotions to targeted, customer-segmented marketing strategies.

Using Python for end-to-end exploratory data analysis (EDA) and visualization, this project addresses key business questions:
1. How are customers distributed across brand loyalty tiers, and how do ordering habits differ by loyalty status?
2. Are there distinct ordering or spending patterns across geographic regions?
3. How do age, income, and family status relate to purchasing behavior and product preferences?
4. Which departments, price tiers, days of the week, and hours of the day drive the highest order volume?

---

## 2. Tech Stack & Analytical Workflow
* **Programming & Analysis:** Python (Jupyter Notebook), `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn` (Bar charts, Histograms, Line charts, Scatter plots, Heatmaps, Pie charts)
* **Reporting:** Microsoft Excel (`4.10 Final Report.xlsx`)
* **Workflow:**
  * Data importing, wrangling, subsetting & consistency checks (`4.2` – `4.5`)
  * Merging datasets & deriving new analytical variables (`4.6` – `4.8`)
  * Customer segmentation, demographic profiling & visualization (`4.9` – `4.10`)

---

## 3. Key Analytical Dimensions & Visual Outputs （改成insights & recommendations）
This repository highlights exploratory findings and visual assets across:
* **Ordering Behavior & Seasonality:** Order volume by day of week, hour of day, and spending trends over time (`bar_day_counts.png`, `hist_orders_hour_of_day.png`, `line_time_of_day_spend.png`)
* **Loyalty & Regional Insights:** Customer loyalty distribution and regional spending habits (`pie_loyalty_users.png`, `bar_ordering_habit_loyalty.png`, `region_spending_habit_2.png`)
* **Customer Profiling & Segmentation:** Age, income, and family status distributions across departments and price ranges (`bar_age_profiles.png`, `bar_income_profile.png`, `bar_family_profile.png`, `heatmap_customer_segmentation.png`)
* **Product & Department Performance:** Department popularity and top produce items (`department_popularity.png`, `bar_top_produce.png`, `stacked_top_5_produce.png`)

*(Tip: Insert 1–2 key charts here using `![Chart Name](visualizations/your_chart.png)` to showcase visuals directly on the homepage!)*

---

## 4. Repository Structure
```text
├── scripts/         # Jupyter Notebooks (.ipynb) covering EDA, cleaning, merging & visualization
├── visualizations/  # Exported PNG charts from Python analysis
├── reports/         # Final Excel report (4.10 Final Report.xlsx) & Project Brief (.pdf)
└── README.md        # Project overview, workflow, and repository guide
