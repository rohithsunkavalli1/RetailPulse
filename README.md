 1. Project Overview
**Sample Superstore Sales & EDA Dashboard** is an interactive web-based Exploratory Data Analysis (EDA) and business intelligence dashboard built with Python and Streamlit. It allows users to upload retail sales datasets (or use the built-in `Superstore.csv` dataset) and interactively explore sales, profit, and quantity metrics across time, geography, and product categories.

---

  2. Key Features & Usage
- **Flexible Data Ingestion**: Supports uploading custom `.csv`, `.txt`, `.xlsx`, or `.xls` files via a file uploader, with automatic fallback to the local `Superstore.csv` dataset.
- **Interactive Filtering**:
  - **Date Range Filter**: Start and end date pickers based on `Order Date` min/max values.
  - **Cascading Geographic Filters**: Sidebar multiselect filters for `Region`, `State`, and `City` that dynamically narrow down the dataset.
- **Visualizations**:
  - **Category-wise Sales**: Bar chart showing total sales per product category.
  - **Region-wise Sales**: Donut/pie chart showing sales distribution by region.
  - **Time Series Analysis**: Line chart tracking monthly sales trends 
  - **Hierarchical Sales View**: Interactive TreeMap breaking down sales by `Region` -> `Category` -> `Sub-Category`.
  - **Segment & Category Breakdown**: Side-by-side pie charts for `Segment` and `Category` sales.
- **Data Tables & Export**:
  - Expandable data views with gradient-styled tables  and a monthly sub-category sales pivot table.
  - One-click **CSV download buttons** for filtered Category, Region, and Time Series summaries.

---

 3. Tech Stack
- **Language**: Python
- **Web Framework**: Streamlit (`streamlit`)
- **Data Processing**: Pandas (`pandas`)
- **Data Visualization**: Plotly Express (`plotly.express`) & Plotly Figure Factory (`plotly.figure_factory`)
- **Styling / Table Formatting**: Matplotlib (`matplotlib`, used by Pandas `Styler.background_gradient`) & custom HTML/CSS via Streamlit markdown
- **Data Format**: CSV (`Superstore.csv`, `ISO-8859-1` encoding)

---
