# Sales Insight Dashboard (Power BI)

This project showcases a fully interactive **Sales Insight Dashboard**
built using **Power BI**.

------------------------------------------------------------------------

## 📊 Project Overview

The Sales Insight Dashboard provides a clear view of business
performance using key metrics, trends, and filters. The goal is to help
track sales performance and identify growth opportunities.

------------------------------------------------------------------------

## ✅ Features

-   Total sales, profit & growth trends\
-   Filter by Date Range, Region, Segment, Category\
-   Top-performing customers & products\
-   Regional sales map visualization\
-   Monthly & yearly trends\
-   Dynamic slicers for interactive analysis

------------------------------------------------------------------------

## 🧠 Tech Used

-   **Power BI Desktop**
-   **Excel (or CSV) Data Source**
-   DAX for calculated measures
-   Power Query for cleaning

------------------------------------------------------------------------

## 🧾 Steps to Build This Dashboard

### 1. Import Data

Go to Home → **Get Data** → Excel/CSV → Load

### 2. Data Cleaning

Use **Power Query** to: - Remove duplicates\
- Correct data types\
- Rename columns\
- Replace *Unknown* segment with *Store Outlets* (Transform → Replace
Values)

### 3. Data Modeling

-   Set relationships between tables\
-   Mark *Date Table*

### 4. Create Measures (DAX)

Examples:

    Total Sales = SUM(Sales[Sales])
    Total Profit = SUM(Sales[Profit])

### 5. Build Visuals

-   Cards for metrics\
-   Line chart for trends\
-   Bar/Column chart for product/category\
-   Map for regional insights\
-   Slicers for Filters

------------------------------------------------------------------------

## 🎥 Demo / Screenshots

(Add images or video link here)

------------------------------------------------------------------------

## 🏃‍♂️ How to Run

1.  Download `.pbix` file from repository\
2.  Open in **Power BI Desktop**\
3.  Explore dashboard using slicers

------------------------------------------------------------------------

## 📁 Folder Structure

    📦 Sales-Insight-Dashboard
     ┣ 📊 Dashboard.pbix
     ┣ 📂 Data
     ┣ 📄 README.md

------------------------------------------------------------------------

## 🤝 Contribution

Pull requests are welcome. Suggestions are appreciated!

------------------------------------------------------------------------

## 📬 Contact

Feel free to connect on LinkedIn or GitHub.

Happy Analyzing! 🎉
