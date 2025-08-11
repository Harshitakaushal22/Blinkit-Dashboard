# Blinkit-Dashboard
BlinkIT Grocery Sales Dashboard – Power BI An interactive Power BI dashboard built from BlinkIT’s grocery dataset, providing insights into product performance, outlet distribution, and sales trends. 
# 📊 BlinkIT Grocery Sales Dashboard – Power BI

An interactive Power BI dashboard analyzing BlinkIT’s grocery sales data to uncover trends, product performance, and outlet insights.

## 📌 Overview
This project showcases a *data analytics workflow* using *Power BI* – from raw data to interactive visualization.  
It uses BlinkIT’s grocery dataset and follows a *star schema* model for clean and efficient analysis.

## 📂 Dataset
- *Source:* BlinkIT Grocery Data (Excel)
- *Key Fields:*
  - Item Identifier, Item Type, Item Fat Content, Item Weight
  - Outlet Identifier, Outlet Type, Outlet Size, Location Type, Establishment Year
  - Sales, Rating


## 🏗 Data Modeling
The dataset is organized into:
- *Products* (Dimension table)
- *Outlets* (Dimension table)
- *Sales Fact Table* (Main transactions)

Relationships:
- Products[Item Identifier] → Sales_Fact[Item Identifier]
- Outlets[Outlet Identifier] → Sales_Fact[Outlet Identifier]


## 📈 Key DAX Measures
- Total Sales
- Total Quantity Sold
- Average Item Price
- Total Items
- Total Outlets


## 🎨 Dashboard Features
- *KPIs:* Total Sales, Quantity Sold, Average Price, Outlets Count
- *Visuals:*
  - Sales by Item Type
  - Sales by Outlet Type
  - Sales by Location Type
  - Sales Trend by Establishment Year
  - Top 10 Items by Sales
- *Filters/Slicers:* Year, Item Type, Outlet Location

## 🚀 How to Use
1. Download the .pbix file from the repository
2. Open with *Power BI Desktop*
3. Ensure data file path matches or update source in *Power Query Editor*
4. Interact with filters and visuals


## 📷 Dashboard Preview
(Insert screenshot of your dashboard here)

## 🛠 Tools Used
- *Power BI Desktop* – Data modeling, DAX, visualization
- *Excel* – Data source
