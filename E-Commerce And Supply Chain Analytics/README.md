# E-Commerce & Supply Chain Business Analytics

**Sales Performance | Customer Segmentation | Profitability | Order Fulfilment**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Charts-3F4F75?logo=plotly&logoColor=white)

## Project Overview

An end-to-end Python data analytics project that explores historical e-commerce and supply chain transactions to evaluate sales performance, customer purchasing behaviour, product profitability and order fulfilment efficiency. The project combines data cleaning, feature engineering, exploratory data analysis (EDA), static and interactive visualisations, and business recommendations.

**[View the analysis notebook](E_Commerce_Supply_Chain_Business_Analytics.ipynb)** · **[Read the SRS (PDF)](docs/software_requirements_specification.pdf)**

## Business Objectives

- Identify sales trends and leading product categories and regional markets.
- Compare purchasing behaviour and spending across existing customer segments.
- Evaluate recorded profit, profit margins and discount relationships.
- Assess shipping performance against scheduled shipping durations.
- Translate analytical findings into actionable business recommendations.

## Dataset

| Property | Details |
| --- | --- |
| Source | DataCo SMART Supply Chain for Big Data Analysis, Mendeley Data (Version 5) |
| File | `DataCoSupplyChainDataset.csv` |
| Raw dimensions | 180,519 rows × 53 columns |
| Cleaned dimensions | 180,519 rows × 45 columns |
| Unique orders | 65,752 |
| Unique customers | 20,652 |
| Product categories | 50 |
| Order date range | January 2015 – January 2018 |
| Dataset licence | CC BY 4.0 |

[Download the original dataset](https://data.mendeley.com/datasets/8gx2fvg2k6/5). The raw CSV is not distributed in this repository to avoid republishing potentially identifying customer information. See [dataset instructions](data/README.md).

## Tools & Technologies

| Tool | Application |
| --- | --- |
| Python | Data analysis and analytical workflow |
| Pandas | Cleaning, transformation, grouping and aggregation |
| NumPy | Numerical operations and financial validation |
| Matplotlib | Static charts and visualisation |
| Seaborn | Statistical visualisation and correlation heatmaps |
| Plotly | Interactive line, bubble and donut charts |
| Jupyter Notebook | Reproducible analysis and documentation |
| LaTeX | Software Requirements Specification (SRS) |

## Analytical Workflow

| Stage | Activities |
| --- | --- |
| 1. Problem Definition | Business objectives, dataset selection and initial inspection |
| 2. Data Cleaning & Preprocessing | Missing-value handling, exact duplicate checks, redundant field removal, date conversion, feature engineering, IQR outlier assessment and data validation |
| 3. Exploratory Data Analysis | Univariate, bivariate and multivariate analysis, plus customer segment, category profitability and shipping performance analysis |
| 4. Documentation & Presentation | Executive summary, KPI summary, key findings, recommendations, limitations and conclusion |

The original order-item granularity is retained. Distinct order and customer IDs are used for order-level and customer-level metrics to avoid double counting. Business-relevant outliers are retained rather than removed arbitrarily.

## Key Performance Indicators

| KPI | Value |
| --- | ---: |
| Recorded gross sales | 36.78M |
| Recorded net sales | 33.05M |
| Recorded profit | 3.97M |
| Overall profit margin | 12.00% |
| Unique orders | 65,752 |
| Unique customers | 20,652 |
| Recorded item quantity | 384,079 |
| Average gross sales per order | 559.45 |

*Financial values are in the dataset's monetary units. Financial analysis includes all recorded order statuses unless stated otherwise; these figures are not necessarily realised revenue or profit. Profit margin is total recorded profit divided by net sales.*

## Key Business Insights

1. **Sales performance:** Fishing contributes 18.84% of gross sales, making it the leading product category.
2. **Monthly trends:** Recorded monthly gross sales peaked at approximately 1.14M in September 2017 before declining. From November 2017, all recorded orders contain a single item with quantity one; the cause of this change requires investigation.
3. **Customer segments:** Consumer contributes 51.91% of gross sales, followed by Corporate (30.36%) and Home Office (17.73%).
4. **Market performance:** Europe contributes 29.56% of gross sales, followed by LATAM (27.94%) and Pacific Asia (22.49%).
5. **Profitability:** Fishing generates 756.22K in recorded profit. Fishing, Cleats and Camping & Hiking together contribute approximately 42.31% of total recorded profit.
6. **Margin opportunities:** Golf Bags & Carts records a 19.25% profit margin despite relatively low recorded sales volume.
7. **Discount analysis:** Discount rates show a negligible overall correlation with item profit ratios; this does not establish a causal relationship.
8. **Shipping performance:** After excluding cancelled orders or shipments, First Class and Second Class record late-order rates of 100% and 79.99%, respectively. Standard Class has the lowest late-order rate (39.85%).

## Visualisation Highlights

### Sales by Product Category

![Top product categories by sales](images/category_sales.png)

### Customer Segment Performance

![Customer segment sales contribution](images/customer_segments.png)

### Product Category Profitability

![Top ten product categories by recorded profit](images/category_profitability.png)

### Shipping Performance

![Shipping performance by mode for non-cancelled orders](images/shipping_performance.png)

These static previews illustrate selected notebook outputs. Run the notebook locally to explore the interactive Plotly charts.

## Business Recommendations

- Maintain inventory availability for major sales and profit contributors such as Fishing and Cleats.
- Develop targeted engagement for Consumer customers and retention strategies for Corporate customers.
- Evaluate growth opportunities in high-margin, low-volume product categories before expanding inventory.
- Review actual versus scheduled shipping durations in First Class and Second Class and investigate the unusual delay rates.
- Investigate the late-2017 shift in purchasing quantities and dataset coverage before drawing demand or forecasting conclusions.

## Repository Structure

```text
ecommerce-supply-chain-analytics/
├── README.md
├── ecommerce_supply_chain_analytics.ipynb
├── requirements.txt
├── .gitignore
├── docs/
│   ├── software_requirements_specification.pdf
│   └── software_requirements_specification.tex
├── data/
│   └── README.md
└── images/
    ├── category_sales.png
    ├── customer_segments.png
    ├── category_profitability.png
    └── shipping_performance.png
```

## Getting Started

1. Download or clone this repository using GitHub's **Code** menu and open the project folder in a terminal.
2. Install the Python dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Download `DataCoSupplyChainDataset.csv` from the [official dataset page](https://data.mendeley.com/datasets/8gx2fvg2k6/5). Place it in the repository root, next to the notebook. The CSV is excluded from Git tracking.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `ecommerce_supply_chain_analytics.ipynb`, restart the kernel and run all cells in sequence. The dataset is read using Latin-1 encoding.

## Project Documentation

The [Software Requirements Specification (SRS)](docs/software_requirements_specification.pdf), Version 1.0, documents the project's scope, logical architecture, data requirements, functional and non-functional requirements, and expected acceptance criteria. The editable [LaTeX source](docs/software_requirements_specification.tex) is included for reproducibility.

## Limitations

- Historical records may not reflect current market conditions.
- Recorded sales and profit include non-final order statuses unless explicitly filtered.
- Shipping delays are assessed using recorded actual and scheduled durations; root causes are not established.
- Existing customer segment labels are analysed; no clustering or predictive model is trained.
- Exploratory correlations identify associations, not causation.

## Author

**Midhun Saji**  
B.Tech in Artificial Intelligence and Machine Learning  
Data Analytics Portfolio Project

## Dataset Attribution

Constante, F., Silva, F., & Pereira, A. (2019). *DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS*. Mendeley Data, Version 5. [https://doi.org/10.17632/8gx2fvg2k6.5](https://doi.org/10.17632/8gx2fvg2k6.5). Dataset licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
