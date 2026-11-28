<div align="center">

# BlueStore
### E-commerce Experience & Sales Analytics Dashboard

**A bilingual storefront and data-driven administration dashboard**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20BlueStore-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://dani-labbafi.github.io/Ecommerce-Experience-and-Sales/)
[![Repository](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/dani-labbafi/Ecommerce-Experience-and-Sales)
[![Dataset](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/hendabdelnasser/e-commerce-data/suggestions)

**English · فارسی**

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Application Walkthrough](#application-walkthrough)
  - [1. Storefront](#1-storefront)
  - [2. Product Catalog](#2-product-catalog)
  - [3. Product Details](#3-product-details)
  - [4. Shopping Cart and Checkout](#4-shopping-cart-and-checkout)
  - [5. Order Tracking](#5-order-tracking)
  - [6. Admin Dashboard](#6-admin-dashboard)
  - [7. Analytics and Charts](#7-analytics-and-charts)
  - [8. Product Management](#8-product-management)
  - [9. Order Management](#9-order-management)
  - [10. Price Tier Analysis](#10-price-tier-analysis)
  - [11. Management Insights](#11-management-insights)
  - [12. System and Data Limitations](#12-system-and-data-limitations)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Data and Analytical Methods](#data-and-analytical-methods)
- [Run Locally](#run-locally)
- [Current Scope and Limitations](#current-scope-and-limitations)
- [Project Team](#project-team)
- [فارسی](#فارسی)

---

## Project Overview

**BlueStore** is a browser-based e-commerce demonstration project that combines a customer-facing online storefront with an administrative dashboard for exploring sales data.

The customer interface supports product discovery, product details, a shopping cart, checkout-form interaction, and order lookup. The administration interface provides product- and order-level views, interactive charts, price segmentation, and management-oriented summaries.

The project is designed to demonstrate how a lightweight web interface can bring together an online shopping flow and practical sales analytics in one application.

> **Important:** BlueStore is a front-end project. It does not currently use a remote application server or a shared database. Browser-created orders are stored locally in the browser.

**Live Demo:** [https://dani-labbafi.github.io/Ecommerce-Experience-and-Sales/](https://dani-labbafi.github.io/Ecommerce-Experience-and-Sales/)  
**Repository:** [https://github.com/dani-labbafi/Ecommerce-Experience-and-Sales](https://github.com/dani-labbafi/Ecommerce-Experience-and-Sales)  
**Dataset:** [E-commerce Data — Kaggle](https://www.kaggle.com/datasets/hendabdelnasser/e-commerce-data/suggestions)

## Key Features

| Area | Capabilities |
|---|---|
| Bilingual interface | English and Persian interface support |
| Storefront | Product browsing, search, sorting, and price filters |
| Product details | Product information, sales indicators, quantity selection |
| Shopping flow | Cart management and checkout form |
| Order lookup | Search for locally available order records |
| Admin dashboard | KPI overview and global filters |
| Sales analytics | Time trends, country breakdowns, distributions, comparisons |
| Product analysis | Product-level metrics, sorting, filtering, CSV export |
| Order analysis | Order search, source filtering, detail view, CSV export |
| Price segmentation | Four configurable price tiers and revenue-share analysis |
| Data handling | Local browser storage for orders created in the current browser |

---

# Application Walkthrough

The screenshots below are captured from the project interface. Add the corresponding image files to a `screenshots/` directory in the repository using the filenames shown in each section.

## 1. Storefront

**Purpose:** Introduce the store, provide access to the main shopping areas, and present a high-level snapshot of the available sales dataset.

![BlueStore storefront](screenshots/01-storefront-overview.png)

### What it includes

- **Brand and navigation:** Access to the storefront, order tracking, and administration area.
- **Language selection:** Switch between the English and Persian interface.
- **Store introduction:** A prominent introductory area that establishes the store identity.
- **Store statistics:** Summary indicators such as product count, units sold, orders, and countries represented in the available data.
- **Product discovery controls:** Search, sorting, and price-based filtering tools.

### How it works

The storefront loads the product catalogue in the browser and provides controls for narrowing and organizing the displayed products. The summary indicators are based on the project data rather than a live connection to a commercial sales platform.

### Why it matters

A clear storefront helps visitors understand the catalogue and find products efficiently. The summary indicators also provide context about the dataset before users explore individual products.

## 2. Product Catalog

**Purpose:** Help customers browse, search, sort, and compare products before opening a product page.

![BlueStore product catalog](screenshots/02-product-catalog.png)

### Main capabilities

- **Product search:** Search using a product name or product code.
- **Sorting:** Organize products using the available sorting options, including best-selling order.
- **Price filters:** Select a predefined price range or enter a custom minimum and maximum price.
- **Product cards:** View product images, names, prices, and available sales indicators.
- **Quick cart action:** Add a product to the shopping cart from the catalogue.
- **Interactive presentation:** Product cards include visual interaction effects.

### Business value

Search and filtering reduce the effort required to navigate a catalogue. Product-level sales indicators add context to the browsing experience by showing how products have performed in the available data.

## 3. Product Details

**Purpose:** Present a focused view of an individual product and provide the actions needed to add it to the cart.

![BlueStore product details](screenshots/03-product-details.png)

### Information and actions

- Product name and product code
- Product image and unit price
- Available product information
- Sales indicators, where available
- Quantity selection
- Add-to-cart action
- Buy-now action
- Similar-product suggestions

The page combines product information with a direct shopping action. Sales indicators are descriptive metrics from the dataset; they should not be interpreted as live inventory information.

## 4. Shopping Cart and Checkout

**Purpose:** Let customers review selected products, adjust quantities, and enter the information requested by the checkout form.

![BlueStore shopping cart and checkout](screenshots/04-cart-checkout.png)

### Cart management

- Review selected products.
- Increase or decrease product quantities.
- Remove products from the cart.
- Review item prices and the order subtotal.

### Checkout form

The form provides fields for customer details such as name and country, with additional optional contact and address information and an order-notes field.

### Order summary

The checkout view summarizes the selected items and the calculated order amount before the customer submits the form.

**Implementation note:** In the current front-end version, submitting an order does not send it to a remote server or payment provider. Browser-created order records are stored in the current browser's local storage.

## 5. Order Tracking

**Purpose:** Find and display an order record using its order code.

![BlueStore order tracking](screenshots/05-order-tracking.png)

When a matching order record is available to the current browser, the tracking page can display information such as:

- Order identifier and date
- Customer and destination information available in the record
- Order summary
- Products and quantities
- Unit prices and line totals

The tracking experience is limited to records available to the application in that browser. It is not connected to a carrier, warehouse, or remote order-management service.

> Before publishing screenshots publicly, remove or obscure personal information and example order identifiers.

## 6. Admin Dashboard

**Purpose:** Provide an overview of the available sales data and a common set of filters for the analytical sections.

![BlueStore admin dashboard overview](screenshots/06-admin-overview.png)

### Navigation

The administration area is organized into the following sections:

- **Overview**
- **Charts**
- **Products**
- **Orders**
- **Price Tiers**
- **Insights**
- **System & Limits**

### Global filters

The dashboard provides shared filters such as country and date range. It also includes an option to determine whether orders placed in the current browser should be included in the analysis.

### KPI overview

The overview presents high-level indicators, including:

- Number of orders
- Number of products
- Number of customers represented in the data
- Revenue
- Average order value
- Units sold
- Top product by units sold

The displayed figures depend on the selected filters and the data available to the application.

### Data scope and quality

The overview also communicates information about the selected data scope and highlights known data-quality considerations. This is important because analytical results are only as reliable as the underlying data.

## 7. Analytics and Charts

**Purpose:** Explore sales activity from different perspectives using interactive visualizations.

### 7.1 Sales trends and revenue

![Sales trends and revenue charts](screenshots/07-analytics-trends.png)

- **Sales Trend (Units & Orders):** Compare the number of units sold and orders over time.
- **Revenue Over Time:** Explore how recorded revenue changes across the available dates.

These charts help users inspect the time distribution of the recorded activity. They do not establish a long-term market trend beyond the coverage of the dataset.

### 7.2 Product and market analysis

![Product and market analytics](screenshots/08-analytics-products-markets.png)

- **Top Products:** Rank products using the selected sales metric.
- **Sales by Country:** Compare the contribution of countries using the selected measure.
- **Order Value Distribution:** Examine how order values are distributed across value ranges.

These views help identify products and markets that contribute more strongly to the observed sales activity.

### 7.3 Time and product comparison

![Hourly sales and product comparison charts](screenshots/09-analytics-time-comparison.png)

- **Sales by Hour of Day:** Inspect the distribution of orders or sales across hours.
- **Product Performance Comparison:** Compare a selection of products using metrics such as revenue, units, and orders.

The product comparison view supports comparison of multiple selected products. Where values are normalized for visual comparison, the chart should be read as a relative comparison; the tooltip provides the underlying values.

### Shared chart behavior

The charts respond to the dashboard's shared filters where applicable. Interactive tooltips provide additional detail when users inspect chart elements.

## 8. Product Management

**Purpose:** Explore product-level performance in a searchable, filterable table.

![BlueStore product management](screenshots/10-products-management.png)

### Search and filters

- Search by product name or stock code.
- Filter by minimum and maximum unit price.
- Filter by minimum and maximum units sold.
- Sort table records using available table controls.

### Product performance table

The table includes product-level measures such as:

- Product name and stock code
- Unit price
- Units sold
- Number of orders
- Revenue
- Units per order
- ABC classification

### ABC classification

Products are classified using their cumulative contribution to revenue:

- **Class A:** Products up to the 80% cumulative-revenue threshold.
- **Class B:** Products between the 80% and 95% cumulative-revenue thresholds.
- **Class C:** Remaining products.

This is a prioritization view based on revenue contribution. It is not, by itself, a measure of profitability, strategic importance, or inventory criticality.

### Export

Filtered product records can be exported as a CSV file for additional analysis.

## 9. Order Management

**Purpose:** Search and inspect order records and distinguish between the original dataset and orders created in the current browser.

![BlueStore order management](screenshots/11-orders-management.png)

### Main capabilities

- Search by invoice/order identifier and available customer or country information.
- Filter by order source.
- Review order date, customer, country, item count, units, and total value.
- Open an order to inspect its line items.
- Export order records in CSV format.

### Order sources

The interface distinguishes between:

- **Dataset:** Records originating from the supplied project dataset.
- **Placed in browser:** Orders created through the storefront in the current browser.

This distinction is important when interpreting totals because locally created orders and original dataset records have different origins.

## 10. Price Tier Analysis

**Purpose:** Group products into price segments and compare each segment's share of products and revenue.

![BlueStore price tier analysis](screenshots/12-price-tiers.png)

### Configurable price boundaries

Products are assigned to four price tiers using three boundaries. The initial boundaries are based on quartiles of the product-price distribution. Users can adjust the boundaries and restore the quartile-based defaults.

### Metrics by tier

For each price tier, the dashboard displays:

- Number and percentage of products
- Units sold
- Revenue
- Share of total revenue

### Comparative visualization

The chart compares each tier's share of the product catalogue with its contribution to total revenue.

### Management use

This view can support analysis of the product price mix and help users investigate how different price segments contribute to recorded revenue. It does not calculate margin or profit because product cost data is not available in the current project scope.

## 11. Management Insights

**Purpose:** Turn product and sales metrics into concise observations that can support further investigation and management discussion.

The Insights section includes analytical views such as:

- **ABC / Pareto analysis:** Classify products according to cumulative revenue contribution.
- **Best sellers:** Highlight leading products by units sold.
- **Low-selling products:** Identify products with relatively low recorded sales, subject to the available observation period.
- **Time patterns:** Summarize busy hours or days where the data supports this analysis.
- **Bulk demand:** Surface products or orders with higher unit quantities.
- **Manager attention:** Bring selected patterns or data limitations to the user's attention.

These are descriptive, rule-based insights from the available records. They should not be interpreted as predictive forecasts or as automated business recommendations.

## 12. System and Data Limitations

**Purpose:** Make the application's data handling and technical boundaries transparent.

The System & Limits section documents how order records are handled in the current browser and distinguishes original dataset records from locally created orders.

Current implementation notes include:

- Browser-created orders use `localStorage`.
- Local orders are not automatically synchronized across browsers or devices.
- Local order data can be exported as JSON.
- Locally stored order data can be reset from the system interface.
- The original dataset has limitations that affect which analyses can be performed.

A shared production system would require a backend service, persistent database, authentication, and appropriate server-side order processing. Those components are outside the current front-end implementation.

---


## Dataset Source and Preparation

The project is based on the **E-commerce Data** dataset published on Kaggle.

- **Dataset:** E-commerce Data
- **Source:** [Kaggle — E-commerce Data](https://www.kaggle.com/datasets/hendabdelnasser/e-commerce-data/suggestions)

The original dataset contains a large number of records. To keep the project dataset manageable for the scope of this implementation and to make browser-side processing, visualization, and interaction more practical, the team selected a subset of rows from the original dataset.

The selected records retain their original row-level structure; the preparation process was a **row selection/reduction**, not a claim that all records were aggregated or statistically summarized. Therefore, the dashboard operates on a reduced working subset rather than the complete original dataset. Any conclusions drawn from the dashboard should be interpreted in light of this reduced data coverage.

## Project Links

- **Live website:** [BlueStore — Live Demo](https://dani-labbafi.github.io/Ecommerce-Experience-and-Sales/)
- **GitHub repository:** [Ecommerce-Experience-and-Sales](https://github.com/dani-labbafi/Ecommerce-Experience-and-Sales)
- **Original dataset:** [E-commerce Data on Kaggle](https://www.kaggle.com/datasets/hendabdelnasser/e-commerce-data/suggestions)

## Team Contributions

BlueStore was developed collaboratively, with the following areas of responsibility:

| Team member | Main responsibility | Contribution |
|---|---|---|
| **Yasaman Serajeddin Mir Ghaed** (یاسمن سراج الدین میر قائد) | Page structure and visual design | Structure and appearance of the website interface |
| **Mahshid Bagheri** (مهشید باقری) | Data preparation and product table | Selecting/preparing the working data, displaying records in tables, and implementing search functionality |
| **Amir Ali Ghorbani** (امیر علی قربانی) | Charts and visualization | Developing the charts and visual representations used in the analytics dashboard |
| **Amir Mohammad Labbafi** (امیر محمد لبافی) | Documentation and project coordination | Project documentation, final testing, and coordination of the project report |

These responsibilities describe the team's primary areas of contribution and do not imply that members worked in complete isolation; integration and review were part of the collaborative project process.

## Analytical and Technical Review

### 1. DIKW: From Data to Management Decisions

The DIKW model describes how raw **Data** can be transformed into **Information**, interpreted to develop **Knowledge**, and then used to support **Wisdom** or informed decisions. BlueStore provides a practical example of this progression.

- **Data:** The starting point is the selected subset of e-commerce records. Individual records contain the available transaction and product attributes. At this stage, the records are observations, not yet management conclusions.
- **Information:** The application organizes and processes these records into understandable measures, including order counts, units sold, revenue, average order value, product-level performance, country breakdowns, and time-based summaries. Tables, filters, and charts make the data easier to interpret.
- **Knowledge:** By examining the information together, a user can recognize patterns within the selected records. Examples include products contributing a larger share of recorded revenue, differences between price tiers, variation in activity across countries, or concentrations of orders at particular hours. ABC/Pareto analysis and product comparisons help structure these observations.
- **Wisdom / decision support:** A manager may use these observations to decide which products deserve further investigation, which customer markets warrant closer review, or when more detailed operational data should be collected. The dashboard supports this reasoning; it does not make decisions automatically.

**Important interpretation boundary:** The dataset is a reduced subset selected from the original Kaggle collection. Consequently, the findings describe the records included in this project and should not automatically be generalized to the entire original dataset, a current business, or future sales. The available fields also do not support claims about profit, verified stock, or delivery performance.

### 2. Relational Database Design for a Larger-Scale System

The current application is a static front-end project and does not connect to a shared relational database. Nevertheless, if BlueStore were extended into a multi-user organizational system, a relational data model could separate customers, orders, products, and order line items. This would reduce unnecessary duplication and make transactional data easier to maintain.

A possible logical schema is:

| Table | Example fields | Purpose |
|---|---|---|
| **Customers** | `customer_id` (PK), `customer_name`, `email`, `country` | Stores customer-level information |
| **Products** | `product_id` (PK), `stock_code`, `product_name`, `unit_price` | Stores the product catalogue |
| **Orders** | `order_id` (PK), `customer_id` (FK), `order_date`, `order_status` | Stores one record per order |
| **OrderItems** | `order_item_id` (PK), `order_id` (FK), `product_id` (FK), `quantity`, `unit_price_at_order` | Stores the products and quantities belonging to each order |
| **Countries** (optional) | `country_id` (PK), `country_name` | Provides a consistent reference for country values |

**Relationships**

- One customer can place many orders: `Customers (1) → (N) Orders`.
- One order can contain many order items: `Orders (1) → (N) OrderItems`.
- One product can appear in many order items: `Products (1) → (N) OrderItems`.
- The `OrderItems` table resolves the many-to-many relationship between orders and products.

**Design considerations for scale**

Primary keys should uniquely identify records, while foreign keys preserve referential integrity. Frequently queried fields—such as order dates, customer references, product references, and order identifiers—may be indexed after reviewing actual query patterns. Historical unit price should be stored on the order line so that later product-price changes do not rewrite the value of an earlier transaction.

For larger datasets, the system could use pagination, carefully designed indexes, database transactions, backups, and monitoring. Analytical workloads could also be separated from operational transactions through reporting views or a data warehouse. These are proposed future-design considerations, not components currently implemented in BlueStore.

### 3. Organizational Network Infrastructure: Client–Server Architecture

The published BlueStore application currently runs as a static website through GitHub Pages. It does not have an application server or shared database. Therefore, orders stored in a browser's `localStorage` are local to that browser and are not automatically available to other users or devices.

For organizational use, a client–server architecture would be more appropriate:

1. **Client layer:** Employees or customers use a browser on a computer, tablet, or phone to access the storefront or dashboard.
2. **Web/application layer:** A web server delivers the interface, while an application/API server validates requests, applies business rules, checks permissions, and processes order operations.
3. **Database layer:** A central database stores customers, products, orders, and order items. The database should not be exposed directly to public clients.
4. **Network and security layer:** HTTPS protects data in transit. Firewalls, controlled network access, monitoring, backups, and secure administrative access help protect the service.

In this model, a browser sends a request to the application API. The application validates the request and the user's permissions, communicates with the database, and returns only the information the user is authorized to see. This enables multiple authorized users to work with a consistent source of data.

The architecture above is a proposed direction for future development. It should not be confused with the current GitHub Pages deployment, which is front-end only.

### 4. Security Risks and Data Privacy

An e-commerce application may process personal and transactional information. Even a student prototype should distinguish demonstration data from real customer data and avoid publishing sensitive information.

Key risks and suitable controls include:

- **Unauthorized access:** Use authentication, role-based authorization, strong password handling, and least-privilege permissions in a future server-backed version.
- **Exposure of personal information:** Collect only information needed for the service, restrict access to customer records, and avoid placing names, addresses, contact details, or identifiable order information in public screenshots or repository files.
- **Unsafe data transmission:** Use HTTPS for all client-server communication and avoid transmitting sensitive information through insecure channels.
- **Input and application attacks:** Validate and sanitize input on the server, use parameterized database queries, and apply protections against common web vulnerabilities such as cross-site scripting and injection.
- **Browser storage limitations:** `localStorage` is not a secure shared database. Data stored there is accessible to scripts running in the same origin and can be modified or cleared by the user. It should not be used to store secrets or sensitive payment information.
- **Data loss and integrity:** A production system needs controlled database transactions, backups, recovery procedures, logging, and monitoring.
- **Third-party and operational risks:** Dependencies, hosting configuration, administrator accounts, and exported files should be reviewed and protected.

For the current BlueStore prototype, the most relevant practical precautions are to use non-sensitive sample data, keep private information out of screenshots and commits, and remember that local browser storage is intended only for demonstration. A production deployment would require a security review, privacy policy, access controls, and appropriate data-retention practices.


## Technology Stack

| Technology | Role |
|---|---|
| HTML5 | Page structure and application views |
| CSS3 | Layout, styling, responsive presentation, and visual effects |
| JavaScript | Storefront behavior, dashboard logic, filtering, and interactions |
| Local Storage | Browser-local persistence for orders created in the current browser |
| CSV / JSON | Data export formats |
| GitHub Pages | Static project hosting |

## Project Structure

```text
.
├── index.html
├── product.html
├── cart.html
├── track.html
├── admin.html
├── css/
│   └── style.css
├── js/
│   ├── admin.js
│   ├── cart.js
│   ├── charts.js
│   ├── core.js
│   ├── i18n.js
│   ├── product.js
│   ├── shop.js
│   ├── track.js
│   └── ui.js
├── data.js
├── docs/
│   └── ARCHITECTURE.md
├── img/
│   └── products/
└── screenshots/
```

## Data and Analytical Methods

BlueStore uses a supplied sales/product dataset as the basis for its catalogue indicators and administrative analytics. The dashboard derives descriptive measures from the records available to the application.

Analytical methods and measures represented in the interface include:

- Aggregation of orders, units, and revenue
- Average order value
- Product-level sales and revenue summaries
- Sales and revenue trends over available dates
- Country-level sales breakdowns
- Order-value distribution
- Hour-of-day analysis
- Product comparison
- Quartile-based price segmentation
- ABC classification using cumulative revenue contribution

### Data interpretation

The source data does not provide every operational field that a real e-commerce or inventory system would require. In particular, the current application should not be presented as providing verified stock availability, product cost, profit, fulfillment status, or carrier shipment tracking.

Date coverage and data quality may also limit time-series and trend interpretations. The dashboard's outputs should therefore be understood as descriptive analysis of the supplied records, not as a complete representation of a live business.

## Run Locally

BlueStore is a static front-end project.

1. Clone or download the repository.
2. Open the project folder.
3. Start a local static server, or open `index.html` in a browser.
4. Open `admin.html` to access the administration dashboard.

For example, if Python is installed, run the following command from the project directory:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Current Scope and Limitations

BlueStore demonstrates a front-end shopping flow and descriptive sales analytics. It is not yet a production-ready commerce platform.

| Area | Current scope |
|---|---|
| Storefront | Browser-based product browsing and shopping interface |
| Orders | Browser-local order storage |
| Backend | Not currently implemented |
| Database | No shared remote database |
| Payments | No live payment gateway |
| Inventory | No verified real-time stock management |
| Shipping | No carrier integration or live shipment tracking |
| Analytics | Descriptive analysis of available dataset and local records |
| Authentication | No production-grade user authentication |

These limitations are documented to distinguish implemented functionality from possible future development.

## Project Team

BlueStore is a collaborative project developed by:

- **Amir Mohammad Labbafi** — امیر محمد لبافی — Documentation, final testing, and report coordination
- **Mahshid Bagheri** — مهشید باقری — Data preparation, tables, and search
- **Yasaman Serajeddin Mir Ghaed** — یاسمن سراج الدین میر قائد — Page structure and visual design
- **Amir Ali Ghorbani** — امیر علی قربانی — Charts and data visualization

---

# فارسی

## معرفی پروژه

**BlueStore** یک پروژه فروشگاهی تحت وب است که رابط کاربری فروشگاه اینترنتی را با یک داشبورد مدیریتی برای بررسی و تحلیل داده‌های فروش ترکیب می‌کند.

در بخش فروشگاه، کاربر می‌تواند محصولات را مشاهده و جست‌وجو کند، جزئیات محصول را ببیند، محصولات را به سبد خرید اضافه کند و فرم ثبت سفارش را تکمیل کند. در بخش مدیریت نیز ابزارهایی برای بررسی شاخص‌های فروش، تحلیل نموداری، ارزیابی عملکرد محصولات، مدیریت سفارش‌ها و گروه‌بندی قیمتی ارائه شده است.

هدف پروژه، نمایش کاربرد فناوری‌های تحت وب در کنار تحلیل داده‌های فروش و فراهم‌کردن دیدی مدیریتی از اطلاعات موجود است.

> **نکته مهم:** نسخه فعلی BlueStore یک پروژه Front-end است و به سرور یا پایگاه داده مشترک متصل نیست. سفارش‌هایی که از طریق فروشگاه ثبت می‌شوند، در حافظه محلی همان مرورگر ذخیره می‌شوند.


## منبع دیتاست و روش آماده‌سازی داده‌ها

داده‌های پروژه از دیتاست **E-commerce Data** منتشرشده در وب‌سایت Kaggle دریافت شده‌اند.

- **نام دیتاست:** E-commerce Data
- **منبع:** [دیتاست E-commerce Data در Kaggle](https://www.kaggle.com/datasets/hendabdelnasser/e-commerce-data/suggestions)

دیتاست اولیه شامل تعداد زیادی رکورد است. با توجه به حجم داده‌ها و محدوده اجرایی پروژه، تیم تعدادی از ردیف‌های دیتاست اصلی را انتخاب کرد و نسخه‌ای کوتاه‌تر را به‌عنوان دیتاست کاری پروژه مورد استفاده قرار داد.

رکوردهای انتخاب‌شده ساختار اصلی خود را حفظ کرده‌اند؛ بنابراین روش آماده‌سازی داده در این پروژه **انتخاب و کاهش تعداد ردیف‌ها** بوده است، نه تجمیع یا خلاصه‌سازی آماری رکوردها. در نتیجه، داشبورد بر اساس زیرمجموعه‌ای از دیتاست اصلی کار می‌کند و نه تمام رکوردهای منبع اولیه. تفسیر نتایج باید با در نظر گرفتن همین محدودیت انجام شود.

## لینک‌های پروژه

- **نسخه آنلاین سایت:** [مشاهده BlueStore](https://dani-labbafi.github.io/Ecommerce-Experience-and-Sales/)
- **مخزن GitHub:** [Ecommerce-Experience-and-Sales](https://github.com/dani-labbafi/Ecommerce-Experience-and-Sales)
- **دیتاست اصلی:** [E-commerce Data در Kaggle](https://www.kaggle.com/datasets/hendabdelnasser/e-commerce-data/suggestions)

## اعضای گروه و تقسیم وظایف

| عضو گروه | حوزه مسئولیت | شرح مشارکت |
|---|---|---|
| **یاسمن سراج الدین میر قائد** | ساختار و ظاهر صفحات | طراحی ساختار صفحات و ظاهر رابط کاربری سایت |
| **مهشید باقری** | آماده‌سازی داده و جدول محصولات | انتخاب و آماده‌سازی داده‌های مورد استفاده، نمایش اطلاعات در جدول و پیاده‌سازی قابلیت جست‌وجو |
| **امیر علی قربانی** | نمودارها و مصورسازی | توسعه نمودارها و نمایش‌های بصری مورد استفاده در داشبورد تحلیلی |
| **امیر محمد لبافی** | مستندسازی و هماهنگی پروژه | مستندسازی پروژه، آزمون نهایی و هماهنگی تهیه گزارش |

این تقسیم‌بندی حوزه‌های اصلی مسئولیت هر عضو را مشخص می‌کند؛ با این حال، یکپارچه‌سازی و بازبینی نهایی پروژه بخشی از همکاری گروهی بوده است.

## بررسی تحلیلی و فنی پروژه

### ۱. تحلیل زنجیره DIKW؛ از داده تا تصمیم مدیریتی

مدل DIKW نشان می‌دهد که چگونه **داده (Data)** می‌تواند به **اطلاعات (Information)** تبدیل شود، از تحلیل اطلاعات **دانش (Knowledge)** به دست آید و در نهایت این دانش برای تصمیم‌گیری آگاهانه یا **خرد (Wisdom)** به کار رود. پروژه BlueStore نمونه‌ای کاربردی از این مسیر را نشان می‌دهد.

- **داده (Data):** نقطه شروع پروژه، زیرمجموعه انتخاب‌شده از رکوردهای دیتاست تجارت الکترونیک است. هر رکورد مجموعه‌ای از ویژگی‌های تراکنش و محصول را در بر می‌گیرد. در این مرحله، رکوردها صرفاً مشاهدات خام هستند و هنوز به‌تنهایی نتیجه مدیریتی محسوب نمی‌شوند.
- **اطلاعات (Information):** برنامه داده‌ها را سازمان‌دهی و به شاخص‌های قابل فهم تبدیل می‌کند؛ از جمله تعداد سفارش‌ها، تعداد واحدهای فروخته‌شده، درآمد ثبت‌شده، میانگین ارزش سفارش، عملکرد محصولات، تفکیک کشورها و خلاصه‌های زمانی. جدول‌ها، فیلترها و نمودارها درک این اطلاعات را ساده‌تر می‌کنند.
- **دانش (Knowledge):** با بررسی هم‌زمان اطلاعات می‌توان الگوهایی را در رکوردهای انتخاب‌شده تشخیص داد؛ برای مثال محصولاتی که سهم بیشتری از درآمد ثبت‌شده دارند، تفاوت گروه‌های قیمتی، تفاوت فعالیت ثبت‌شده بین کشورها یا تمرکز سفارش‌ها در ساعت‌های خاص. تحلیل ABC و پارتو و مقایسه محصولات به ساختارمندشدن این شناخت کمک می‌کنند.
- **خرد و پشتیبانی تصمیم (Wisdom):** مدیر می‌تواند با استفاده از این مشاهدات تصمیم بگیرد کدام محصولات به بررسی بیشتر نیاز دارند، کدام بازارها باید دقیق‌تر مطالعه شوند یا برای تحلیل عملیاتی چه داده‌های تکمیلی باید جمع‌آوری شود. داشبورد از فرایند استدلال پشتیبانی می‌کند، اما به‌صورت خودکار تصمیم نمی‌گیرد.

**محدودیت مهم در تفسیر:** دیتاست پروژه زیرمجموعه‌ای انتخاب‌شده از مجموعه اصلی Kaggle است. بنابراین نتایج، توصیف‌کننده رکوردهای موجود در پروژه هستند و نباید بدون بررسی به کل دیتاست اصلی، یک کسب‌وکار واقعی یا فروش آینده تعمیم داده شوند. همچنین فیلدهای موجود برای نتیجه‌گیری درباره سود، موجودی تأییدشده یا عملکرد تحویل کافی نیستند.

### ۲. طراحی پایگاه داده رابطه‌ای برای توسعه در مقیاس بزرگ

نسخه فعلی برنامه یک پروژه Front-end استاتیک است و به پایگاه داده رابطه‌ای مشترک متصل نیست. با این حال، اگر BlueStore به یک سامانه سازمانی چندکاربره توسعه پیدا کند، می‌توان اطلاعات مشتریان، سفارش‌ها، محصولات و اقلام سفارش را در جدول‌های جداگانه نگهداری کرد. این تفکیک از تکرار غیرضروری اطلاعات جلوگیری می‌کند و نگهداری داده‌های تراکنشی را ساده‌تر می‌سازد.

یک طرح منطقی پیشنهادی می‌تواند شامل جدول‌های زیر باشد:

| جدول | نمونه فیلدها | کاربرد |
|---|---|---|
| **Customers** | `customer_id` (کلید اصلی)، `customer_name`، `email`، `country` | نگهداری اطلاعات مشتری |
| **Products** | `product_id` (کلید اصلی)، `stock_code`، `product_name`، `unit_price` | نگهداری کاتالوگ محصولات |
| **Orders** | `order_id` (کلید اصلی)، `customer_id` (کلید خارجی)، `order_date`، `order_status` | ثبت اطلاعات هر سفارش |
| **OrderItems** | `order_item_id` (کلید اصلی)، `order_id` (کلید خارجی)، `product_id` (کلید خارجی)، `quantity`، `unit_price_at_order` | نگهداری محصولات و تعداد هر محصول در سفارش |
| **Countries** (اختیاری) | `country_id` (کلید اصلی)، `country_name` | یکسان‌سازی مقادیر کشورها |

**روابط بین جدول‌ها**

- هر مشتری می‌تواند چند سفارش داشته باشد: رابطه یک به چند بین `Customers` و `Orders`.
- هر سفارش می‌تواند شامل چند قلم سفارش باشد: رابطه یک به چند بین `Orders` و `OrderItems`.
- هر محصول می‌تواند در اقلام سفارش متعددی ظاهر شود: رابطه یک به چند بین `Products` و `OrderItems`.
- جدول `OrderItems` رابطه چندبه‌چند میان سفارش‌ها و محصولات را مدیریت می‌کند.

**ملاحظات طراحی در مقیاس بزرگ**

کلیدهای اصلی باید هر رکورد را به‌صورت یکتا مشخص کنند و کلیدهای خارجی یکپارچگی ارجاعی را حفظ کنند. پس از بررسی الگوی واقعی پرس‌وجوها، می‌توان برای فیلدهایی مانند تاریخ سفارش، شناسه مشتری، شناسه محصول و شناسه سفارش ایندکس تعریف کرد. قیمت واحد در زمان ثبت سفارش نیز باید در ردیف سفارش ذخیره شود تا تغییر قیمت فعلی محصول، سوابق تراکنش‌های گذشته را تغییر ندهد.

برای حجم‌های بزرگ‌تر، صفحه‌بندی نتایج، ایندکس‌گذاری اصولی، تراکنش‌های پایگاه داده، پشتیبان‌گیری و پایش عملکرد اهمیت پیدا می‌کنند. همچنین می‌توان بار تحلیلی را با استفاده از نماهای گزارش‌گیری یا انبار داده از پردازش تراکنش‌های عملیاتی جدا کرد. این موارد پیشنهادهایی برای توسعه آینده‌اند و در نسخه فعلی BlueStore پیاده‌سازی نشده‌اند.

### ۳. زیرساخت شبکه‌ای سازمانی و معماری Client–Server

نسخه منتشرشده BlueStore در حال حاضر به‌صورت یک وب‌سایت استاتیک از طریق GitHub Pages اجرا می‌شود و سرور برنامه یا پایگاه داده مشترک ندارد. بنابراین سفارش‌هایی که در `localStorage` مرورگر ذخیره می‌شوند، مختص همان مرورگر هستند و به‌صورت خودکار در اختیار کاربران یا دستگاه‌های دیگر قرار نمی‌گیرند.

برای استفاده سازمانی، معماری کلاینت–سرور مناسب‌تر است:

۱. **لایه کلاینت:** کارکنان یا مشتریان از طریق مرورگر رایانه، تبلت یا تلفن همراه به فروشگاه یا داشبورد دسترسی پیدا می‌کنند.

۲. **لایه وب و برنامه:** وب‌سرور رابط کاربری را ارائه می‌دهد و سرور برنامه یا API درخواست‌ها را اعتبارسنجی می‌کند، قوانین کسب‌وکار را اجرا می‌کند، سطح دسترسی را می‌سنجد و عملیات سفارش را پردازش می‌کند.

۳. **لایه پایگاه داده:** پایگاه داده مرکزی اطلاعات مشتریان، محصولات، سفارش‌ها و اقلام سفارش را ذخیره می‌کند. پایگاه داده نباید مستقیماً در معرض دسترسی عمومی کلاینت‌ها قرار گیرد.

۴. **لایه شبکه و امنیت:** استفاده از HTTPS برای حفاظت از داده در مسیر انتقال، دیواره آتش، کنترل دسترسی شبکه، پایش، پشتیبان‌گیری و دسترسی امن مدیران به حفاظت از سامانه کمک می‌کند.

در این معماری، مرورگر درخواست را به API برنامه ارسال می‌کند. برنامه درخواست و مجوز کاربر را بررسی می‌کند، با پایگاه داده ارتباط می‌گیرد و فقط اطلاعاتی را برمی‌گرداند که کاربر مجاز به مشاهده آن است. به این ترتیب، چند کاربر مجاز می‌توانند با یک منبع داده یکپارچه کار کنند.

این معماری، مسیر پیشنهادی توسعه آینده است و نباید با وضعیت فعلی میزبانی BlueStore در GitHub Pages که صرفاً Front-end است، اشتباه گرفته شود.

### ۴. ریسک‌های امنیتی و حریم خصوصی داده‌ها

یک سامانه تجارت الکترونیک ممکن است اطلاعات شخصی و تراکنشی کاربران را پردازش کند. حتی در یک نمونه دانشگاهی نیز باید داده‌های نمایشی را از اطلاعات واقعی مشتریان تفکیک کرد و از انتشار اطلاعات حساس جلوگیری نمود.

مهم‌ترین ریسک‌ها و کنترل‌های پیشنهادی عبارت‌اند از:

- **دسترسی غیرمجاز:** در نسخه سرورمحور آینده باید احراز هویت، کنترل دسترسی مبتنی بر نقش، نگهداری امن گذرواژه و اصل حداقل سطح دسترسی پیاده‌سازی شود.
- **افشای اطلاعات شخصی:** فقط اطلاعات ضروری جمع‌آوری شود، دسترسی به سوابق مشتریان محدود باشد و نام، نشانی، اطلاعات تماس یا شناسه‌های قابل شناسایی سفارش در تصاویر عمومی و فایل‌های مخزن قرار نگیرند.
- **انتقال ناامن اطلاعات:** تمام ارتباطات کلاینت و سرور باید از HTTPS استفاده کنند و اطلاعات حساس نباید از مسیرهای ناامن منتقل شوند.
- **حملات از طریق ورودی‌ها و برنامه:** ورودی‌ها باید در سمت سرور اعتبارسنجی و پاک‌سازی شوند، پرس‌وجوهای پایگاه داده به‌صورت پارامتری اجرا شوند و در برابر آسیب‌پذیری‌هایی مانند XSS و تزریق کد محافظت صورت گیرد.
- **محدودیت ذخیره‌سازی مرورگر:** `localStorage` پایگاه داده امن و مشترک نیست. اسکریپت‌های همان مبدأ می‌توانند به داده‌های آن دسترسی داشته باشند و کاربر نیز می‌تواند داده‌ها را تغییر دهد یا پاک کند. بنابراین نباید اطلاعات محرمانه یا اطلاعات پرداخت در آن ذخیره شوند.
- **از دست رفتن یا تغییر داده:** سامانه عملیاتی به تراکنش‌های کنترل‌شده پایگاه داده، نسخه پشتیبان، روش بازیابی، ثبت رخدادها و پایش نیاز دارد.
- **ریسک‌های سرویس‌های جانبی و عملیات:** وابستگی‌های نرم‌افزاری، تنظیمات میزبانی، حساب‌های مدیران و فایل‌های خروجی باید بررسی و محافظت شوند.

برای نمونه فعلی BlueStore، اقدامات عملی مهم شامل استفاده از داده‌های غیرحساس و نمونه، جلوگیری از انتشار اطلاعات خصوصی در تصاویر و فایل‌های مخزن و درک محدودیت ذخیره‌سازی محلی مرورگر است. انتشار نسخه عملیاتی به بررسی امنیتی، سیاست حفظ حریم خصوصی، کنترل دسترسی و قواعد مناسب نگهداری داده نیاز خواهد داشت.

## دسترسی به نسخه آنلاین و مخزن پروژه

- **سایت:** [مشاهده BlueStore](https://dani-labbafi.github.io/Ecommerce-Experience-and-Sales/)
- **مخزن کد:** [مشاهده در GitHub](https://github.com/dani-labbafi/Ecommerce-Experience-and-Sales)
- **منبع داده:** [دیتاست در Kaggle](https://www.kaggle.com/datasets/hendabdelnasser/e-commerce-data/suggestions)


## قابلیت‌های اصلی

- رابط کاربری دوزبانه فارسی و انگلیسی
- جست‌وجو، مرتب‌سازی و فیلتر محصولات
- نمایش صفحه جزئیات هر محصول
- مدیریت سبد خرید و فرم ثبت سفارش
- جست‌وجوی سفارش با شناسه سفارش
- داشبورد مدیریتی و شاخص‌های کلیدی عملکرد
- نمودارهای روند فروش و درآمد
- تحلیل عملکرد محصولات و کشورها
- جدول مدیریتی محصولات و سفارش‌ها
- خروجی CSV از اطلاعات محصولات و سفارش‌ها
- طبقه‌بندی ABC بر اساس سهم تجمعی درآمد
- گروه‌بندی محصولات بر اساس چارک‌های قیمت
- ذخیره محلی سفارش‌های ثبت‌شده در مرورگر

## راهنمای بخش‌های پروژه

### ۱. صفحه اصلی فروشگاه

صفحه اصلی نقطه ورود کاربران به فروشگاه است. در این صفحه، هویت بصری فروشگاه، منوی اصلی، امکان تغییر زبان، آمار کلی داده‌ها و ابزارهای اولیه جست‌وجو و فیلتر در دسترس قرار دارند.

این صفحه به کاربر کمک می‌کند ساختار فروشگاه و نمای کلی محصولات را بشناسد و مسیر مناسبی برای پیدا کردن کالای موردنظر انتخاب کند.

### ۲. فهرست محصولات

در این بخش محصولات در قالب کارت نمایش داده می‌شوند. کاربر می‌تواند با نام یا کد محصول جست‌وجو کند، محصولات را مرتب کند، بازه قیمت را مشخص کند و محصولات موردنظر را به سبد خرید اضافه کند.

نمایش برخی شاخص‌های فروش در کنار اطلاعات محصول، امکان آشنایی بیشتر با عملکرد ثبت‌شده محصولات را فراهم می‌کند.

### ۳. جزئیات محصول

صفحه جزئیات محصول اطلاعاتی مانند نام، کد، تصویر، قیمت و شاخص‌های فروش موجود را نمایش می‌دهد. کاربر می‌تواند تعداد موردنظر را انتخاب کند و محصول را به سبد خرید اضافه کند یا از گزینه خرید مستقیم استفاده کند.

اطلاعات فروش نمایش‌داده‌شده از داده‌های پروژه استخراج می‌شوند و نباید با موجودی واقعی انبار اشتباه گرفته شوند.

### ۴. سبد خرید و ثبت سفارش

در سبد خرید، محصولات انتخاب‌شده، تعداد، قیمت و مبلغ سفارش نمایش داده می‌شوند. کاربر می‌تواند تعداد محصولات را تغییر دهد یا کالایی را حذف کند.

فرم ثبت سفارش اطلاعاتی مانند نام و کشور را دریافت می‌کند و فیلدهای تکمیلی تماس، نشانی و توضیحات سفارش نیز در رابط کاربری در نظر گرفته شده‌اند.

در نسخه فعلی، ثبت سفارش به سرور یا درگاه پرداخت متصل نیست و اطلاعات سفارش در LocalStorage مرورگر ذخیره می‌شود.

### ۵. رهگیری سفارش

کاربر می‌تواند با واردکردن شناسه سفارش، رکورد متناظر را جست‌وجو کند. در صورت وجود سفارش در داده‌های قابل دسترس مرورگر، اطلاعاتی مانند تاریخ، خلاصه سفارش، اقلام، تعداد و مبالغ نمایش داده می‌شوند.

این قابلیت به سامانه شرکت حمل‌ونقل یا سرویس رهگیری آنلاین متصل نیست.

### ۶. داشبورد مدیریتی

داشبورد مدیریتی نقطه ورود به ابزارهای تحلیل پروژه است. منوی کناری شامل بخش‌های نمای کلی، نمودارها، محصولات، سفارش‌ها، گروه‌بندی قیمت، تحلیل مدیریتی و اطلاعات سامانه است.

فیلترهای عمومی مانند کشور و بازه زمانی، محدوده داده‌های مورد بررسی را تعیین می‌کنند. همچنین گزینه‌ای برای لحاظ‌کردن سفارش‌های ثبت‌شده در مرورگر فعلی وجود دارد.

در نمای کلی، شاخص‌هایی مانند تعداد سفارش‌ها، محصولات، مشتریان، درآمد، میانگین ارزش سفارش و تعداد واحدهای فروخته‌شده نمایش داده می‌شوند.

### ۷. نمودارها و تحلیل فروش

بخش Charts داده‌های فروش را از چند زاویه بررسی می‌کند:

- روند تعداد واحدهای فروخته‌شده و سفارش‌ها در طول زمان
- تغییرات درآمد در تاریخ‌های موجود
- محصولات برتر بر اساس معیار انتخاب‌شده
- سهم کشورهای مختلف از فروش
- توزیع ارزش سفارش‌ها
- الگوی سفارش‌ها در ساعت‌های مختلف روز
- مقایسه عملکرد چند محصول بر اساس درآمد، تعداد واحد و تعداد سفارش

این نمودارها ابزارهایی برای تحلیل توصیفی داده‌ها هستند. محدودیت بازه زمانی دیتاست باید هنگام تفسیر روندها در نظر گرفته شود.

### ۸. مدیریت و تحلیل محصولات

در بخش Products، اطلاعات محصولات در قالب یک جدول قابل جست‌وجو و فیلتر نمایش داده می‌شود. امکان جست‌وجو بر اساس نام یا کد محصول، فیلتر قیمت و تعداد فروش، مرتب‌سازی و دریافت خروجی CSV وجود دارد.

شاخص‌هایی مانند قیمت واحد، تعداد واحدهای فروخته‌شده، تعداد سفارش‌ها، درآمد، میانگین واحد در هر سفارش و طبقه‌بندی ABC در این بخش استفاده می‌شوند.

طبقه‌بندی ABC بر اساس سهم تجمعی محصولات از درآمد انجام می‌شود: گروه A تا آستانه ۸۰ درصد، گروه B از ۸۰ تا ۹۵ درصد و گروه C شامل محصولات باقی‌مانده است.

### ۹. مدیریت سفارش‌ها

این بخش امکان جست‌وجو و بررسی سفارش‌ها را فراهم می‌کند. اطلاعاتی مانند شناسه فاکتور، تاریخ، مشتری، کشور، تعداد اقلام، مجموع واحدها و مبلغ سفارش در جدول نمایش داده می‌شوند.

همچنین سفارش‌های موجود در دیتاست اولیه از سفارش‌هایی که در مرورگر فعلی ثبت شده‌اند تفکیک می‌شوند. امکان مشاهده اقلام هر سفارش و دریافت خروجی CSV نیز وجود دارد.

### ۱۰. تحلیل گروه‌های قیمتی

در بخش Price Tiers، محصولات بر اساس قیمت واحد به چهار گروه تقسیم می‌شوند. مرزهای اولیه با استفاده از چارک‌های توزیع قیمت تعیین شده‌اند و کاربر می‌تواند آن‌ها را تغییر دهد یا به مقادیر پیش‌فرض بازگرداند.

برای هر گروه، تعداد و درصد محصولات، تعداد واحدهای فروخته‌شده، درآمد و سهم از درآمد کل نمایش داده می‌شود. نمودار مقایسه‌ای نیز سهم هر گروه از تعداد محصولات را با سهم آن از درآمد مقایسه می‌کند.

این تحلیل برای شناخت ترکیب قیمتی محصولات و بررسی مشارکت گروه‌های مختلف در درآمد فروش کاربرد دارد. به دلیل نبود اطلاعات بهای تمام‌شده، این بخش سود یا حاشیه سود را محاسبه نمی‌کند.

### ۱۱. تحلیل مدیریتی

بخش Insights مجموعه‌ای از تحلیل‌های توصیفی و شاخص‌های مدیریتی را ارائه می‌کند؛ از جمله تحلیل ABC و پارتو، محصولات پرفروش، محصولات با فروش پایین، الگوهای زمانی، تقاضای حجمی و موارد نیازمند توجه مدیر.

این خروجی‌ها بر اساس قواعد و داده‌های موجود تولید می‌شوند و نباید به‌عنوان پیش‌بینی قطعی یا پیشنهاد خودکار تصمیم‌گیری در نظر گرفته شوند.

### ۱۲. سامانه و محدودیت‌های داده

بخش System & Limits اطلاعات مربوط به نحوه ذخیره‌سازی سفارش‌ها، تفاوت داده‌های اولیه با سفارش‌های محلی و محدودیت‌های فنی برنامه را توضیح می‌دهد.

در نسخه فعلی:

- سفارش‌های ایجادشده در مرورگر با LocalStorage ذخیره می‌شوند.
- سفارش‌ها بین مرورگرها و دستگاه‌های مختلف همگام‌سازی نمی‌شوند.
- امکان خروجی گرفتن از سفارش‌های محلی در قالب JSON وجود دارد.
- داده‌های ذخیره‌شده محلی از طریق رابط سامانه قابل بازنشانی هستند.
- برای تبدیل پروژه به یک سامانه عملیاتی مشترک، توسعه Backend، پایگاه داده، احراز هویت و پردازش سمت سرور لازم است.

## فناوری‌های استفاده‌شده

- **HTML5:** ساختار صفحات
- **CSS3:** طراحی رابط کاربری، چیدمان و جلوه‌های بصری
- **JavaScript:** منطق فروشگاه، تعاملات، فیلترها و داشبورد
- **LocalStorage:** ذخیره محلی سفارش‌های ایجادشده در مرورگر
- **CSV و JSON:** قالب‌های خروجی داده
- **GitHub Pages:** میزبانی نسخه استاتیک پروژه

## اجرای پروژه

۱. مخزن پروژه را دریافت یا Clone کنید.

۲. وارد پوشه پروژه شوید.

۳. یک سرور محلی استاتیک اجرا کنید یا فایل `index.html` را در مرورگر باز کنید.

برای نمونه، با نصب بودن Python می‌توانید دستور زیر را در پوشه پروژه اجرا کنید:

```bash
python -m http.server 8000
```

سپس نشانی زیر را در مرورگر باز کنید:

```text
http://localhost:8000
```

برای ورود مستقیم به داشبورد مدیریت، فایل `admin.html` را باز کنید.

## محدودیت‌های نسخه فعلی

BlueStore در وضعیت فعلی یک نمونه Front-end برای نمایش فرایند خرید و تحلیل توصیفی داده‌های فروش است و هنوز یک پلتفرم تجارت الکترونیک آماده بهره‌برداری تجاری محسوب نمی‌شود.

- Backend و پایگاه داده مشترک ندارد.
- پرداخت آنلاین و درگاه بانکی پیاده‌سازی نشده است.
- موجودی واقعی انبار را کنترل نمی‌کند.
- به شرکت حمل‌ونقل یا سامانه رهگیری مرسوله متصل نیست.
- سفارش‌های جدید فقط در مرورگر فعلی ذخیره می‌شوند.
- تحلیل‌ها به پوشش و کیفیت داده‌های موجود وابسته‌اند.
- داده بهای تمام‌شده برای محاسبه سود در دسترس نیست.

## اعضای تیم پروژه

این پروژه به‌صورت گروهی توسط افراد زیر توسعه داده شده است:

- امیر محمد لبافی
- مهشید باقری
- یاسمن سراج الدین میر قائد
- امیر علی قربانی

---

<div align="center">

**BlueStore — Storefront meets Sales Analytics**

[Live Demo](https://dani-labbafi.github.io/Ecommerce-Experience-and-Sales/) · [GitHub Repository](https://github.com/dani-labbafi/Ecommerce-Experience-and-Sales)

</div>
