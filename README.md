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

## 3. Key Findings & Insights

* **Peak Ordering Days & Hours (`bar_day_counts`, `hist_ords_hours_of_day`):** Weekends (Saturday and Sunday) generate the highest order volume. Most orders are placed between late morning and early afternoon (**10 AM – 2 PM**), while late-night and early-morning hours (**1 AM – 5 AM**) see minimal activity.
* **Spending by Hour of Day (`line_time_of_day_spend`):** Average spending per hour remains relatively stable overall, with a noticeable peak in the early morning (**around 4 AM – 5 AM**) and a dip in mid-morning (**around 9 AM – 10 AM**).
* **Product Price Ranges (`bar_price_range`):** Most items fall into the **mid-range ($5 – $15)** tier; high-range products (**over $15**) make up a small portion of total sales.
* **Department & Product Popularity (`department_popularity`):** **Produce** is the most popular department overall, supported by a breakdown of the top 10 most ordered produce items.
* **Customer Loyalty Distribution (`pie_loyalty_users`):** **Regular customers** represent the largest user segment.
* **Spending by Loyalty Status (`bar_ordering_habit_loyalty`):** Across all loyalty groups, **low spenders** make up the majority of customers; because **regular customers** form the largest segment, they present a strong opportunity for targeted promotions.
* **Regional Spending Habits (`region_spending_habit_2`):** Low spenders consistently outnumber high spenders in every region, though the **Midwest, South, and West** show slightly higher shares of high spenders compared to the **Northeast**.
* **Age & Family Status (`customer_segmentation`):** Spending behavior is consistently dominated by low spenders across all demographic groups. **Middle-aged customers** (both with large families and without dependents) are slightly more likely to be high spenders, while **senior customers** and **young adults** display similar ordering patterns.
* **Additional Demographic Classifications (Task 4.10):** Dietary/eating habits and **income levels** also reveal distinct ordering patterns across the days of the week.



**Visualizations Examples**

      ![pie_loyalty_users](<img width="640" height="480" alt="pie_loyalty_users" src="https://github.com/user-attachments/assets/3623f2b0-dc23-44a1-a82f-44e33de74a80" />)
      ![bar_top_produce] (<img width="640" height="480" alt="bar_top_produce" src="https://github.com/user-attachments/assets/4f1be104-b41a-45eb-930a-5596eea3a17d" /> )



---

## 4. Repository Structure
```text
├── scripts/         # Jupyter Notebooks (.ipynb) covering EDA, cleaning, merging & visualization
├── visualizations/  # Exported PNG charts from Python analysis
├── reports/         # Final Excel report (4.10 Final Report.xlsx)
└── README.md        # Project overview, workflow, and insights
