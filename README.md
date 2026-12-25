# SALES-PERFOM-ANALYSIS-
Excel Sales Analysis Dashboard 
# Sales Performance & Profitability Analysis (Excel)

## 📌 Business Problem
Leadership needed a clear, interactive view of sales performance across **4 Nigerian cities** (Lagos, Kano, Port Harcourt, and Abuja) from **January to May 2025** to answer four core questions:
1. Which **products** drive the most profit?
2. Which **sales representatives** generate the highest revenue?
3. How do **Cost of Goods Sold (COGS)** compare across cities?
4. Which **month** saw the weakest customer/order volume?

To solve this, I audited the dataset (**2,098 records, zero missing values, zero duplicates**), calculated key financial metrics, built Pivot Tables, and designed an interactive Excel dashboard with **Region** as slicer.

---

## 📊 Key Performance Indicators (KPIs)
| Metric | Value |
| :--- | :--- |
| **Total Revenue** | ₦2,328,370,000 |
| **Total COGS** | ₦1,862,696,000 |
| **Total Profit** | ₦465,674,000 |
| **Profit Margin** | 20.00% |
| **Total Orders / Customers** | 2,098 |

---

## 💡 Key Insights Generated

### 1. Most Profitable Products
* **Laptop A13** is the #1 profit driver, generating **₦105.34M** in profit (22.6% of total profit) from 1,254 units sold.
* **Sofa Classic** (**₦69.25M**) and **Desktop PC D21** (**₦68.64M**) round out the top three.
* **Blender B10** sells in high volume (1,145 units) but yields the lowest profit (**₦6.87M**) due to its low unit price.

### 2. Top-Performing Sales Representatives
* **Peter** leads the team with **₦434.81M** in revenue (**₦86.96M** profit across 2,086 units).
* **Musa** is second at **₦397.67M** (**₦79.53M** profit).
* Performance across the rest of the team is tightly clustered: David (**₦378.66M**), Aisha (**₦378.04M**), Chidinma (**₦371.37M**), and Grace (**₦367.84M**).

### 3. Cost of Goods Sold (COGS) by City
* **Lagos** incurred the highest COGS (**₦493.81M**), closely followed by **Kano** (**₦486.79M**), **Port Harcourt** (**₦458.78M**), and **Abuja** (**₦423.31M**).
* While Lagos has the highest COGS, **Kano** actually moved the highest total unit volume (**3,151 units** vs. 2,926 in Lagos).

### 4. Monthly Customer / Order Volume
* Among complete months (**Jan–Apr 2025**), **April** had the highest order count (**536 orders**), while **March** generated the highest revenue (**₦633.44M**).
* **February** was the weakest complete month by order count (**499 orders**, likely impacted by having 28 days).
* *Data Note:* **May 2025** shows only **18 orders**, because the dataset ends on **May 1, 2025**. It should be flagged as an incomplete month rather than a performance drop.

---

## 🛠️ Recommendations
* **Prioritize high-margin stock:** Keep consistent inventory and marketing focus on **Laptop A13**, **Sofa Classic**, and **Desktop PC D21**.
* **Replicate top sales habits:** Have **Peter** share his closing approach with the rest of the team, especially around high-ticket Electronics and Furniture bundles.
* **Bundle low-profit items:** Pair **Blender B10** and **Microwave M20** with larger Home Appliances to boost average order value.
* **Plan for February dips:** Run targeted promotions in February to offset shorter-month order declines.

---

## 📂 Files in This Repository
* `Excel Sales_Analysis_Project.xlsx` — Raw data, calculations, Pivot Tables, and interactive dashboard.
* *(Optional)* `dashboard_preview.png` — Screenshot of the final Excel dashboard.

## 🧰 Tools Used
* **Microsoft Excel** (Formulas,Power query, <img width="1550" height="628" alt="3a12af30-dcd8-4209-804f-b76de19f3bdf" src="https://github.com/user-attachments/assets/682ff059-92d4-4395-87fc-f2a176648b52" />
 Pivot Tables, Slicers, Data Visualization)
