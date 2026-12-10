### Restaurant Order & Menu Analysis

![Restaurant Performance](Restaurant_Performance_Dashboard.png)
![Order & Peak Analysis](Orders_And_Peak_Analysis_Dashboard.png)

A data analysis of a Q1 (2023) restaurant order and menu dataset using SQL, Power BI, and Google BigQuery.

This project analyzes 5,343 customer orders (12,097 individual items sold) across 32 menu items from January to March 2023 to understand item-level demand, cuisine revenue and pricing efficiency, hourly/daily kitchen rush patterns, and high-spend order behavior.

---

#### Key analysis include:

- Overall Q1 business KPIs including total revenue, order volume, items sold, and average order value (AOV) across cuisines, days of the week, and parts of the day
- Best-selling and least-ordered menu items segmented by cuisine category (American, Asian, Italian, and Mexican)
- Total revenue and average dish price comparison across cuisines to identify menu expansion opportunities
- Hourly and weekday order volume patterns alongside revenue distribution across parts of the day (Lunch, Afternoon, and Dinner) shifts
- Itemized breakdown of the Top 10 highest-spend customer orders to uncover group ordering and upsell patterns

---

#### Key findings:

- **Overall Revenue & Basket Size:** Across 5,343 completed orders and 12,097 items sold, the restaurant generated **$159.22K** in total revenue with an **Average Order Value (AOV) of $29.80**, an average basket size of **2.26 items per order**, and **59.4 daily orders**.
- **Menu Winners vs. Underperformers:** American and Asian cuisines dominate the Top 5 most ordered items, led by **Hamburger (622 units)**, **Edamame (620)**, and **Korean Beef Bowl (588)**. On the other hand, Mexican cuisine accounts for 3 of the Bottom 5 least-ordered items, with **Chicken Tacos (123 units)** trailing all dishes.
- **Cuisine Revenue vs. Pricing Power:** **Italian ($49.46K)** and **Asian ($46.72K)** lead total sales driven by high average dish pricing per cuisine.
- **Peak Hours & Shift Distribution:** Order volume follows a clear double-peak curve, surging during **Lunch (12 PM–1 PM, peaking at 644 orders at 12 PM)** and **Dinner (5 PM–6 PM, reaching 618 and 595 orders)**, while dipping sharply at **3 PM (354 orders)**. By shift, **Lunch generates $63.16K (39.67%)**, **Dinner generates $58.25K (36.58%)**, and **Afternoon generates $37.81K (23.75%)**.
- **High-Spend Ticket Behavior:** The Top 10 highest-spend orders generate **$1,860.95** across **135 items** (13–14 items per ticket), led by **Order ID 440 ($192.15 across 14 items)**, showing strong group/catering-style demand.

---

#### Recommendations:

- **Trim or Revamp Bottom-Performing Menu Items:** Evaluate removing or reformulating low-volume dishes especially **Chicken Tacos (123 units)**, **Potstickers (205)**, and **Cheese Lasagna (207)**—to cut perishable ingredient waste and simplify kitchen prep.
- **Expand Asian & Italian Menu Offerings:** Develop new mid-to-premium dishes in **Asian** and **Italian** cuisines, which lead overall revenue and anchor high-spend group orders.
- **Align Staffing & Promotions to Rush Curves:** Schedule peak kitchen and server coverage for the **12 PM–1 PM** and **5 PM–6 PM** rushes, and introduce **Afternoon (2 PM–4 PM)** happy-hour combos or bundle deals around top sellers like **Hamburger** and **Edamame** to lift off-peak traffic and Average Order Value.

---

#### Tools used:

SQL, Power BI, Google BigQuery
