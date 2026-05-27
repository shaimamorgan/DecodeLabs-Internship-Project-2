# DecodeLabs Internship – Project 2: Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project applies **Exploratory Data Analysis** to a cleaned e‑commerce dataset (1,200 orders) to uncover hidden patterns, trends, outliers, and relationships. The goal is to transform static numbers into actionable business insights – following the IPO Framework (Input → Process → Output).

## 🛠️ Tools Used
- **Microsoft Excel** (PivotTables, formulas, charts)
- **Power Query** (for initial data cleaning – Project 1)
- **GitHub** (version control and submission)

## 📂 Files in this Repository
| File Name | Description |
|-----------|-------------|
| `Dataset for Data Analytics (Project 2) - Shaima Morgan - Cleaned.xlsx` | The cleaned dataset used for analysis. |
| `Project 2 - EDA Report.xlsx` | Main Excel workbook containing all analysis: descriptive stats, histograms, correlation, PivotTables, time series, and final summary. |
| `README.md` | This file – project documentation. |

## 🔍 What Was Analysed?

### 1. Descriptive Statistics
- Calculated mean, median, min, max, quartiles, IQR, and standard deviation for `Quantity`, `UnitPrice`, `TotalPrice`, `ItemsInCart`.

### 2. Distribution & Outliers
- **Histogram** of `TotalPrice` showed a right‑skewed distribution with most orders under $1,000.
- **IQR method** (Q3 + 1.5×IQR) identified outliers above $3,330 – only a handful of extreme high‑value orders.

### 3. Correlation Analysis (Bivariate)
- `UnitPrice` vs `TotalPrice`: **r = 0.717** (moderate‑strong positive)
- `Quantity` vs `TotalPrice`: **r = 0.615** (moderate positive)
- `ItemsInCart` vs `TotalPrice`: **r = 0.393** (weak positive)
- Higher unit price and larger quantity increase total order value; cart size has weak effect.

### 4. Categorical Analysis (PivotTables)
- **Product revenue** (normal orders): Chair ($192k), Printer ($189k), Laptop ($185k) – Phone lowest ($152k).
- **Order status** – Only 19% Delivered; 21% Cancelled, 21% Returned – critical operational issue.
- **Payment methods** – Balanced revenue shares; Credit Card highest, Debit Card lowest.
- **Referral source average order value** – Facebook and Instagram lead (~$1,055), all sources within $46 of each other.

### 5. Time Series – Monthly Sales Trend
- Highest month: **June 2024** ($68k). Lowest: **April 2023** ($27.8k).
- Seasonal peaks in May‑June; January consistently low. No strong long‑term growth.

## 🧠 Key Insights (The “So What?”)
- **Order fulfilment crisis** – Only 1 in 5 orders reaches “Delivered”. Investigate cancellations and returns.
- **Phone underperforms** – lowest revenue; consider promotions or bundling.
- **Payment methods** – Maintain all, but incentivise debit card usage.
- **Referral sources** – Social media gives slightly higher AOV; continue investment.
- **Seasonal opportunities** – Focus campaigns around May‑June; combat January dips.

## 📈 Visualisations Created
- Histogram of `TotalPrice`
- Scatter plots with trendlines (Quantity vs TotalPrice, etc.)
- Bar charts for product revenue, order status, payment methods
- Line chart for monthly sales trend

## 🏁 Conclusion
EDA revealed that while revenue is fairly balanced across products, **order cancellation and return rates are alarmingly high**. Only 19% of orders are delivered, representing a major operational weakness. The business should prioritise fixing fulfilment issues, then optimise product mix, payment method incentives, and seasonal campaigns.



