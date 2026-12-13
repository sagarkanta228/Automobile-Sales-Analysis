# 🚗 Automobile Sales Analysis using Power BI

## 📌 Project Overview

This project focuses on analyzing used automobile auction data using **Microsoft Power BI** to understand vehicle auction activity, selling price patterns, manufacturer performance and geographical distribution.

The project was completed as **Task 2 – Data Visualization and Storytelling** during my Data Analytics Internship.

The objective is to transform raw automobile auction data into meaningful insights through data cleaning, KPI development and interactive dashboard visualization.

## 🎯 Project Objectives

- Analyze overall automobile auction activity.
- Identify the most frequently auctioned car manufacturers.
- Explore auction record distribution across different states.
- Understand vehicle body type distribution.
- Compare average auction selling prices with Manheim Market Report (MMR) values.
- Analyze monthly auction activity trends.
- Present findings through an interactive Power BI dashboard.

## 🛠️ Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- GitHub

## 📂 Dataset Information

The dataset contains **558,837 automobile auction records and 16 columns**.

### Key Attributes

| Column | Description |
|---|---|
| year | Vehicle model year |
| make | Vehicle manufacturer |
| model | Vehicle model |
| trim | Vehicle trim |
| body | Vehicle body type |
| transmission | Transmission type |
| vin | Vehicle identification number |
| state | State associated with the auction record |
| condition | Vehicle condition score |
| odometer | Vehicle mileage |
| color | Exterior color |
| interior | Interior color |
| seller | Seller information |
| mmr | Manheim Market Report value |
| sellingprice | Auction selling price |
| saledate | Auction sale date |

The original dataset is included in the repository as a compressed ZIP file.

## 🧹 Data Cleaning and Preprocessing

Data cleaning and transformation were performed using **Power Query**.

Major preprocessing activities included:

- Handling missing and blank values.
- Removing unnecessary spaces and standardizing text values.
- Cleaning vehicle manufacturer and model names.
- Standardizing vehicle body type categories.
- Handling invalid transmission entries.
- Standardizing state codes and handling invalid state values.
- Converting numerical columns into appropriate data types.
- Converting auction sale dates into date format.
- Preserving records with missing values where appropriate.

The cleaned data was then loaded into Power BI for analysis.

## 📊 Key Performance Indicators (KPIs)

The dashboard includes five major KPIs:

| KPI | Value |
|---|---:|
| Total Auction Records | 558,837 |
| Records With Selling Price | 558,825 |
| Records Without Selling Price | 12 |
| Average Selling Price | $13,611 |
| Average MMR | $13,769 |

### DAX Measures

**1. Total Auction Records**
```dax
Total Auction Records = COUNTROWS(Automobile_Sales)
```

**2. Records With Selling Price**
```dax
Records With Selling Price = COUNT(Automobile_Sales[sellingprice])
```

**3. Average Selling Price**
```dax
Average Selling Price = AVERAGE(Automobile_Sales[sellingprice])
```

**4. Average MMR**
```dax
Average MMR = AVERAGE(Automobile_Sales[mmr])
```

**5. Records Without Selling Price**
```dax
Records Without Selling Price =
[Total Auction Records] - [Records With Selling Price]
```

## 📈 Dashboard Visualizations

The interactive dashboard contains the following visualizations:

1. **Monthly Auction Activity** – Displays monthly auction record trends over time.
2. **Top 10 Car Makes** – Identifies manufacturers with the highest number of auction records.
3. **Top 10 States** – Highlights the states with the highest auction activity.
4. **Vehicle Body Type Distribution** – Shows the distribution of vehicles by body type using a donut chart.
5. **Average Selling Price vs Average MMR by Make** – Compares average auction selling prices and MMR values across manufacturers.

### 🎛️ Interactive Filters

The dashboard includes three interactive slicers:

- Model Year
- Make
- State

These filters allow users to explore the data dynamically and compare different segments of automobile auction records.

## 🖥️ Dashboard Preview

<img width="1511" height="847" alt="Dashboard Screenshot" src="https://github.com/user-attachments/assets/8e6dce6b-f6f9-4558-a7ae-0431d56e93e6" />


## 🔍 Key Insights

- The dataset contains 558,837 automobile auction records.
- Selling price information is available for 558,825 records.
- Ford has the highest auction record count among the manufacturers displayed in the Top 10 chart.
- Florida has the highest auction record count among the states displayed in the Top 10 chart.
- Sedan is the most common vehicle body type, followed by SUV.
- The overall average auction selling price is approximately $13,611.
- The overall average MMR value is approximately $13,769.

**Note:** MMR represents a reference wholesale valuation. The difference between average selling price and average MMR should not be interpreted as profit or loss.

## 📚 Key Learning Outcomes

- Gained practical experience with Microsoft Power BI.
- Learned data cleaning and transformation using Power Query.
- Developed DAX measures for KPI calculations.
- Created interactive dashboard visualizations.
- Applied sorting, filtering and formatting techniques.
- Improved understanding of data storytelling and dashboard design.
- Learned to communicate analytical findings through visual reports.

## 📁 Project Files

| File | Description |
|---|---|
| `Automobile Sales.pbix` | Editable Power BI dashboard project |
| `Automobile Sales Analysis.pdf` | Exported PDF report |
| `Dashboard Screenshot.png` | Dashboard preview image |
| `automobile_sales.zip` | Original compressed dataset |
| `README.md` | Project documentation |

Sagar Kanta Gouda

Data Analytics Intern | Computer Science Engineering Student

## 🏁 Conclusion

This project demonstrates the practical application of Power BI in analyzing automobile auction data and transforming raw records into meaningful visual insights.

Through data cleaning, KPI development, interactive filtering and dashboard design, the project provides an overview of auction activity, manufacturer performance, geographical distribution and vehicle price comparisons.

It helped strengthen my practical skills in **Data Analytics, Power Query, DAX, Data Visualization and Storytelling**.

---

**Project Category:** Data Analytics | Data Visualization
