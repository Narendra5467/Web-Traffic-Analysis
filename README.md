# Web Traffic Analytics --- Business Performance Dashboard

## 📊 Project Overview

This project analyzes website traffic and user behavior to understand
engagement, conversion performance, acquisition channels, and
purchase-funnel leakage.

The analysis covers the reporting period **1 June 2026 to 30 July
2026**, using session-level web analytics data representing a Google
Analytics-style export.

### Dataset Overview

-   **Total Sessions:** 6,000
-   **Total Pageviews:** 15,402
-   **Purchases:** 295
-   **Conversion Rate:** 4.92%
-   **Bounce Rate:** 28.1%
-   **Average Session Duration:** 129 seconds
-   **Average Pages per Session:** 2.57

## 🎯 Business Objective

The main objective is to identify how users move through the website,
understand where engagement decreases, evaluate acquisition-channel
performance, and identify opportunities to improve the overall purchase
conversion rate.

The project focuses on:

-   Website traffic analysis
-   User engagement analysis
-   Acquisition-channel performance
-   Device-level behavior
-   Purchase funnel analysis
-   Session and page-path analysis
-   Business KPI tracking
-   Data-driven recommendations

## 📈 Dashboard

The business performance dashboard presents the major findings through
interactive-style visual analysis, including:

-   Sessions by acquisition channel
-   Conversion rate by channel
-   Daily traffic and conversion trends
-   Purchase funnel and business leakage
-   Overall business KPIs

## 🔎 Key Insights

### Acquisition Channels

**Organic Search** generated the highest traffic with **2,063
sessions**.

**Email** delivered the strongest conversion performance at **6.4%** and
the longest average session duration at **137 seconds**, indicating
relatively high-intent traffic.

**Referral** traffic recorded the highest bounce rate at **31.9%**,
suggesting a possible mismatch between referring content and
landing-page expectations.

### Purchase Funnel

The biggest business leakage occurs between **Product Detail → Add to
Cart**, with a **61.8% drop-off**.

Other important funnel drop-offs include:

  Funnel Stage                          Drop-off
  ---------------------------------- -----------
  Visited Site → Product Listing           36.1%
  Product Listing → Product Detail         37.4%
  Product Detail → Add to Cart         **61.8%**
  Add to Cart → Checkout                   47.4%
  Checkout → Purchase                      38.9%

Only about **3.4% of sessions** followed the complete path from Home
through Products, Product Detail, Cart, Checkout, and Order
Confirmation.

### Device Analysis

Mobile represents approximately **40% of total sessions** but has a
slightly lower conversion rate than desktop. This makes mobile
experience and checkout usability an important area for further
investigation.

## 💡 Business Recommendations

Based on the analysis, the following actions are recommended:

1.  Improve product-detail pages with clearer pricing and product
    information.
2.  Add stronger trust signals such as reviews and guarantees.
3.  Make the **Add to Cart** call-to-action more prominent.
4.  Simplify the cart-to-checkout journey.
5.  Investigate mobile checkout usability and friction.
6.  Improve referral landing pages through targeted A/B testing.
7.  Invest further in high-performing Email campaigns.
8.  Improve homepage navigation and featured-product prompts to reduce
    browsing drop-off.

## 🛠️ Tools & Skills

-   **Python**
-   **Pandas**
-   **Data Analysis**
-   **Data Visualization**
-   **Power BI**
-   **DAX**
-   **Dashboard Design**
-   **KPI Development**
-   **Funnel Analysis**
-   **Business Intelligence**
-   **Business Storytelling**

## 📂 Project Files

``` text
Web-Traffic-Analytics/
│
├── Project3_Web_Traffic_Analytics.ipynb
├── Project3_Web_Traffic_Analytics_Report.docx
├── Project3_Web_Traffic_Dashboard.xlsx
├── Web_Traffic_Business_Analysis_DAX.txt
├── web_traffic_sessions.csv
├── Web_Traffic_Business_Dashboard.png
└── README.md
```

## 📊 DAX Measures

The project includes DAX measures for core business KPIs and funnel
analysis, including:

-   Total Sessions
-   Total Pageviews
-   Conversions
-   Conversion Rate
-   Bounce Rate
-   Average Session Duration
-   Average Pages per Session
-   Add to Cart Rate
-   Checkout Start Rate
-   Purchase Completion Rate
-   Browse to Purchase Rate

## 🚀 Project Outcome

This project demonstrates how raw web-traffic data can be transformed
into meaningful business insights. The analysis identifies the **Product
Detail → Add to Cart** transition as the highest-priority conversion
bottleneck and provides practical recommendations focused on UX, mobile
optimization, checkout improvements, and acquisition-channel strategy.

## 👤 Author

**K. Narendra**

B.Tech --- Artificial Intelligence & Data Science

Skills: Data Analytics \| Python \| SQL \| Power BI \| DAX \| Data
Visualization \| Business Intelligence

## ⭐ If you find this project useful

Feel free to explore the notebook, dashboard, DAX measures, and analysis
files. Feedback and suggestions are welcome.
