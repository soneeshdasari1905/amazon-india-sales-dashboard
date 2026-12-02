# 🛒 Amazon India Sales Analytics Dashboard

An interactive, executive-grade Sales Intelligence and Operations Analytics Dashboard developed to analyse Amazon India marketplace data.

Built using **Python, Streamlit, Pandas, NumPy, Plotly, and OpenPyXL**, the application provides comprehensive insights into sales performance, profitability, product categories, order fulfilment, payment methods, and geographical distribution.

The dashboard features an Amazon-inspired user interface with interactive visualisations, dynamic global filters, KPI cards, and detailed analytical reports.

---

## 📌 1. Project Overview

The Amazon India Sales Analytics Dashboard is designed to transform raw e-commerce transaction data into meaningful business insights.

It enables users to monitor financial performance, identify top-performing products, evaluate order fulfilment efficiency, analyse customer payment preferences, and understand regional sales distribution.

The application is developed using a modular Python architecture, with separate modules for data processing, visualisation, formatting, and dashboard navigation.

## 🎯 2. Project Objectives

- Analyse overall sales and profitability.
- Identify high-performing product categories and individual products.
- Monitor order delivery, returns, and cancellations.
- Evaluate payment methods and fulfilment channels.
- Analyse state-wise sales and geographical performance.
- Provide interactive visualisations for business decision-making.
- Convert raw transaction data into actionable business insights.

---

## 📂 3. Dataset Description

**Dataset:** Amazon Sales Data India.xlsx

The dataset contains 10,000 transaction records covering the period from 1 January 2024 to 30 August 2026.

### Dataset Statistics

| Particular | Value |
|---|---:|
| Total Records | 10,000 |
| Total Original Columns | 13 |
| Unique Orders | 10,000 |
| Unique Products | 25 |
| Product Categories | 5 |
| Destination States | 10 |
| Missing Values | 0 |
| Duplicate Records | 0 |
| Duplicate Order IDs | 0 |

### Dataset Attributes

| Column | Description |
|---|---|
| Order_ID | Unique order identification |
| Order_Date | Transaction date |
| Category | Product category |
| Product | Product name |
| Quantity | Number of units ordered |
| Unit_Price_INR | Price per unit |
| Discount_Pct | Discount percentage |
| Total_Sales_INR | Total sales amount |
| Profit_INR | Profit generated |
| Payment_Method | Customer payment method |
| Fulfillment | Order fulfilment channel |
| Order_Status | Order delivery status |
| Ship_State | Destination state |

---

## 🧹 4. Data Cleaning and Preprocessing

The data preprocessing module is implemented in `data_loader.py`.

The following operations are performed:

1. **Excel Data Loading:** Reads the source Excel workbook using Pandas and OpenPyXL.
2. **Column Validation:** Checks whether all 13 required columns are available.
3. **String Cleaning:** Removes unnecessary leading and trailing spaces from text fields.
4. **Date Conversion:** Converts order dates into Pandas datetime format.
5. **Feature Engineering:** Creates additional Year, Month, Month_Name, Year_Month, Quarter, and Day_Name columns.
6. **Numeric Conversion:** Converts quantity, unit price, discount, sales, and profit into numeric data types.
7. **Profit Margin Calculation:** Calculates profit margin using sales and profit values.
8. **Data Caching:** Uses Streamlit caching to improve application performance.
9. **Dynamic Filtering:** Applies selected global filters before generating dashboard visualisations.

### Data Quality Results

The original dataset was checked for missing values, duplicate records, duplicate order IDs, and invalid dates.

No such issues were identified in the dataset used for this analysis.

---

## 📊 5. Dashboard Modules and Feature Breakdown

### 5.1 Sales Overview

Provides an executive-level summary of overall financial performance.

**Executive KPI Cards:**
- Total Sales
- Total Profit
- Total Orders
- Units Sold
- Average Order Value (AOV)
- Profit Margin (%)

**Visualisations and Analysis:**
- Monthly Sales and Profit Trajectory.
- Monthly Sales and Profit Trends.
- Category Revenue and Profit Share.
- Monthly Performance Breakdown.
- Peak Revenue Month.
- Average Monthly Sales Run-Rate.
- Recorded Transaction Period.

### 5.2 Product Analytics

Provides detailed insights into product and category performance.

**Category Performance Diagnostics:**
- Category-wise Sales.
- Category-wise Profit and Margins.
- Category-wise Units Sold.
- Category Metrics Matrix.

**Product Performance:**
- Top 10 Products by Sales.
- Product Revenue Rankings.
- Product Performance Comparison.
- Category-based Product Drill-Down.
- Product Pricing and Discount Analysis.

**Export Functionality:**

Allows users to export product performance records in CSV format.

### 5.3 Order Analytics

Provides operational insights into order fulfilment, delivery performance, returns, and cancellations.

**Order Lifecycle KPIs:**
- Delivered Orders.
- Shipped Orders.
- Returned Orders.
- Cancelled Orders.
- Return Rate.
- Cancellation Rate.

**Visual Diagnostics:**
- Order Status Distribution.
- Fulfilment Channel vs Order Status.
- Category-wise Returns and Cancellations.
- Return and Cancellation Rate by Category.
- Fulfilment Channel Efficiency Analysis.

### 5.4 Payment and Geographic Analytics

Provides insights into payment preferences, fulfilment performance, and regional sales distribution.

**Payment Method Analytics:**
- Sales and Profit by Payment Method.
- UPI Performance.
- Credit/Debit Card Performance.
- Cash on Delivery.
- Net Banking.
- Amazon Pay Later.
- Payment Performance Comparison Table.

**Fulfilment Method Analytics:**
- Amazon Fulfilment (FBA).
- Seller Flex.
- Merchant Fulfilment (FBM).
- Sales and Profit Comparison.

**Geographic Analytics:**
- India Geographic Bubble Map.
- State-wise Sales.
- State-wise Profit.
- State-wise Order Distribution.
- State Performance Comparison.
- Regional Contribution Analysis.

---

## 🎛️ 6. Global Filters

All dashboard modules support dynamic global filtering.

The sidebar provides the following filters:

1. **Order Date Range:** Select the transaction period.
2. **Product Category:** Filter specific product categories.
3. **Fulfilment Channel:** Select Amazon FBA, Seller Flex, or Merchant FBM.
4. **Order Status:** Filter Delivered, Shipped, Returned, or Cancelled orders.
5. **Destination State:** Analyse specific geographical regions.
6. **Payment Method:** Filter transactions by payment type.
7. **Reset All Filters:** Provides a dashboard filter reset control.

All analytical pages use the filtered dataset to generate their respective KPIs and visualisations.

---

## 📐 7. KPI Calculation Reference

| Metric | Formula |
|---|---|
| Total Sales | SUM(Total_Sales_INR) |
| Total Profit | SUM(Profit_INR) |
| Total Orders | COUNT(Order_ID) |
| Total Units Sold | SUM(Quantity) |
| Average Order Value | Total Sales / Total Orders |
| Profit Margin | (Total Profit / Total Sales) × 100 |
| Delivered Rate | (Delivered Orders / Total Orders) × 100 |
| Return Rate | (Returned Orders / Total Orders) × 100 |
| Cancellation Rate | (Cancelled Orders / Total Orders) × 100 |

---

## 📈 8. Key Business Findings

Based on the analysed dataset, the following business insights were identified.

**1. Category Performance**

Electronics & Mobiles is the dominant revenue-generating category, contributing approximately 79.32% of total sales.

**2. Product Performance**

Laptop Backpack is the highest-revenue-generating product, with approximately ₹2.65 crore in sales.

**3. Geographical Performance**

Maharashtra is the leading destination state, generating approximately ₹2.96 crore in sales.

**4. Order Performance**

Out of 10,000 orders, 8,147 were successfully delivered, representing an 81.47% delivery rate.

**5. Payment Performance**

UPI is the most frequently used payment method, accounting for 4,972 orders or 49.72% of total orders.

### Verified Financial Performance

| KPI | Value |
|---|---:|
| Total Sales | ₹15,57,89,893.89 |
| Total Profit | ₹3,31,67,008.49 |
| Total Orders | 10,000 |
| Total Units Sold | 24,926 |
| Average Order Value | ₹15,578.99 |
| Profit Margin | 21.29% |

---

## 💡 9. Business Recommendations

Based on the analytical findings, the following recommendations can help improve business performance.

**1. Strengthen High-Performing Categories**

Focus on inventory planning and demand monitoring for Electronics & Mobiles because of its significant contribution to overall revenue.

**2. Improve Regional Sales Strategies**

Study the performance of leading states such as Maharashtra, Karnataka, and Delhi to identify opportunities for regional growth.

**3. Improve Order Fulfilment Efficiency**

Monitor cancelled and returned orders to identify operational issues and opportunities to improve customer satisfaction.

**4. Monitor Payment Preferences**

Continue monitoring UPI adoption and payment performance to understand changing customer transaction preferences.

---

## ⚠️ 10. Limitations and Future Scope

### Current Limitations

- The analysis depends on the availability and quality of the supplied dataset.
- The dashboard provides historical transaction analysis rather than real-time Amazon marketplace data.
- Customer-level demographic information is not available in the dataset.
- Predictive forecasting and automated demand prediction are not currently implemented.

### Future Enhancements

- Integrate real-time sales data through APIs.
- Implement machine learning-based sales forecasting.
- Develop product demand prediction models.
- Introduce automated anomaly detection.
- Add customer segmentation and purchasing behaviour analysis.
- Implement advanced inventory optimisation.
- Generate downloadable PDF analytical reports.

---

## 📁 11. Project Structure

```text
amazon-india-sales-dashboard/
│
├── .streamlit/
│   └── config.toml
│
├── Amazon_India_Sales_Dashboard/
│
├── utils/
│   ├── __init__.py
│   ├── formatting.py
│   └── charts.py
│
├── views/
│   ├── __init__.py
│   ├── sales_overview.py
│   ├── product_analytics.py
│   ├── order_analytics.py
│   └── payment_geo.py
│
├── .gitignore
├── app.py
├── data_loader.py
├── styles.py
├── requirements.txt
├── run_dashboard.bat
├── README.md
└── Amazon Sales Data India.xlsx
```

---

## 🎨 12. Theme and Palette Reference

The dashboard uses an Amazon-inspired colour palette.

| Colour | Hex Code | Purpose |
|---|---|---|
| Dark Navy | `#131921` | Main branding |
| Squid Ink | `#232F3E` | Sidebar and navigation |
| Amazon Orange | `#FF9900` | Primary highlights |
| Amazon Blue | `#146EB4` | Secondary highlights |
| Amazon Teal | `#007185` | Informational accents |
| Delivered Green | `#067D62` | Successful orders |
| Cancelled Red | `#C40000` | Cancelled orders |

---

## 🚀 13. Live Dashboard

The application is deployed using Streamlit Community Cloud.

🌐 **[Click Here to Open the Live Dashboard](https://amazon-india-sales-dashboard-o8ywwm7fvgoazveypkaaapp.streamlit.app/)**

### Dashboard Features

- Interactive Sales Overview.
- Product and Category Analytics.
- Order Status and Fulfilment Analysis.
- Payment Method Analytics.
- State-wise Geographic Analysis.
- Dynamic Global Filters.

### Source Code

**GitHub Repository:**

https://github.com/soneeshdasari1905/amazon-india-sales-dashboard

---

## 🛠️ 14. Technologies Used

| Technology | Application |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive dashboard development |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Plotly | Interactive data visualisation |
| OpenPyXL | Excel file processing |
| GitHub | Version control and source code hosting |
| Streamlit Community Cloud | Application deployment |

---

## ⚙️ 15. Installation and Execution

### Requirements

- Python 3.10 or higher.
- pip package manager.
- Required dependencies from `requirements.txt`.

### Step 1: Clone the Repository

```bash
git clone https://github.com/soneeshdasari1905/amazon-india-sales-dashboard.git
```

### Step 2: Navigate to the Project Directory

```bash
cd amazon-india-sales-dashboard
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Launch the Dashboard

**Option A: Windows Batch Script**

```cmd
run_dashboard.bat
```

**Option B: Streamlit CLI**

```bash
streamlit run app.py
```

Alternatively:

```bash
python -m streamlit run app.py
```

### Step 5: Open the Application

The dashboard will be available locally at:

```text
http://localhost:8501
```

---

## 👨‍💻 Project Information

**Project Name:** Amazon India Sales Analytics Dashboard

**Domain:** Data Analytics and Business Intelligence

**Framework:** Streamlit

**Deployment:** Streamlit Community Cloud

**Source Code:** GitHub

**Developer:** Dasari Soneesh

---

*Developed as a data analytics project focused on transforming e-commerce transaction data into meaningful business insights.*
