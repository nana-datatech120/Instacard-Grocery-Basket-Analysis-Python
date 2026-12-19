# Instacart Grocery Basket Analysis (Python)

## 1. Project Background & Business Objectives
**Instacart** is an online grocery platform operating via a mobile app. While the company has strong overall sales, marketing and sales stakeholders want deeper visibility into purchasing patterns to transition from generic promotions to targeted, customer-segmented marketing strategies.

Using Python for **end-to-end exploratory data analysis (EDA) and visualization**, this project addresses **key business questions**:

1. The sales team needs to know what the busiest days of the week and hours of the day are (i.e., the days and times with the most orders) in order to schedule ads at times when there are fewer orders.
2. They also want to know whether there are particular times of the day when people spend the most money, as this might inform the type of products they advertise at these times.
3. Instacart has a lot of products with different price tags. Marketing and sales want to use simpler price range groupings to help direct their efforts.
4. Are there certain types of products that are more popular than others?
5. The marketing and sales teams want to know which departments have the highest frequency of product orders?
- 5a) What’s the distribution among users in regards to their brand loyalty (i.e., how often do they return to Instacart)?
- 5b) Are there differences in ordering habits based on a customer’s loyalty status?
- 5c) Are there differences in ordering habits based on a customer’s region?
- 5d) Is there a connection between age and family status in terms of ordering habits?
- 5e) What different classifications does the demographic information suggest? Age? Income? Certain types of goods? Family status?

 **Note** : 
      <img width="497" height="235" alt="orders_dow " src="https://github.com/user-attachments/assets/8f5b1312-fd47-4403-a96b-a44a1a008881" />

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

## 3. Key finding & insights (改tittle下的内容）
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
