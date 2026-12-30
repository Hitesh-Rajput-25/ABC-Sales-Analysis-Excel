# 📊 ABC Company Sales Analysis (2022) — Excel Dashboard

## 📌 Project Overview
An end-to-end Excel data analysis and interactive dashboard project examining **31,047 order line items** from ABC Company's 2022 Indian e-commerce sales dataset (`Dashboard store Data.xlsx`). The project covers data cleaning, KPI tracking, channel performance, customer demographics, regional demand, and fulfillment leakage[cite: 13].

## 🚀 Key Performance Indicators (KPIs)
* **Total Revenue:** ₹21,174,876.00 (~₹2.12 Crore)
* **Average Order Value (AOV):** ₹682.03
* **Unique Orders:** 28,471 | **Unique Customers:** 28,437
* **Total Order Line Items:** 31,047
* **Delivered Rate:** 92.2% (28,641 items delivered)[cite: 12, 13]

## 🔍 Key Insights
* **Top Sales Channels:** **Amazon** (35.5%), **Myntra** (23.4%), and **Flipkart** (21.6%) together drive over **80%** of order volume.
* **Fulfillment Leakage:** **7.8%** (2,406 items) did not convert—Returned (1,045), Cancelled (844), and Refunded (517).
* **Customer Profile:** Women account for **~69%** of orders (21,553 items) vs. Men at **~31%** (9,494 items). B2C represents **99.4%** of orders.
* **Top Categories:** **Set** and **Kurta** lead sales volume, followed by **Western Dress**.
* **Regional Hubs:** Top 5 states are Maharashtra, Karnataka, Uttar Pradesh, Tamil Nadu, and Telangana; leading cities include Bengaluru, Hyderabad, New Delhi, Chennai, and Mumbai.
* **Seasonality:** Monthly revenue peaks in **March**, dips in **June**, recovers briefly in **August**, and declines in **Q4**.[cite: 13]

## 🛠️ Data Cleaning Performed
* Standardized `Gender` labels (`"W"` → `"Women"`, `"M"` → `"Men"`).
* Converted text numbers in `Qty` (`"One"` → `1`, `"Two"` → `2`).
* Trimmed trailing space from the `"Channel "` header.
* Excluded 14 blank `Amount` rows from AOV/revenue calculations.
* Added helper columns for **Month**, **Quarter** (`QTR-1`–`QTR-4`), and **Age Group** (*Adults, Mid Age, Old Age, Seniors*).[cite: 13]

## 📂 Files Included
* `Dashboard store Data.xlsx` — Cleaned dataset, PivotTables & interactive Excel dashboard
* `ABC Sales Analysis.pdf` — Full project report & recommendations
* `abc-dashboard.png` — Dashboard preview screenshot[cite: 12, 13]
