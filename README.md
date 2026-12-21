# Smart Campus Delivery Analytics Dashboard

## Project Overview

The **Smart Campus Delivery Analytics Dashboard** is a data analytics project designed to explore delivery performance and understand how different operational factors relate to delivery time.

The dataset was cleaned and prepared using **Google Colab**, then used in **Microsoft Power BI** to create a single-page interactive dashboard. The dashboard presents key performance indicators (KPIs), charts, and slicers that help users explore delivery patterns.

> This project focuses only on the Delivery Analytics Dashboard (Page 1). It does not include a separate machine learning model evaluation dashboard.

## Project Objectives

- Analyze delivery time and order-related data.
- Summarize delivery performance using KPI cards.
- Explore delivery time across traffic levels, weather conditions, vehicle types, and time of day.
- Examine the relationship between delivery distance and delivery time.
- Explore the relationship between courier experience and delivery time.
- Enable interactive filtering through Power BI slicers.
- Present the cleaned data in a clear and professional dashboard.

## Tools and Technologies

- **Google Colab** — data cleaning and preparation
- **Python / Pandas** — data manipulation during preprocessing
- **CSV** — cleaned dataset format
- **Microsoft Power BI Desktop** — dashboard development, DAX measures, and visualizations

## Dataset

The cleaned dataset used for the dashboard is:

`Smart_Campus_Cleaned_Data (4).csv`

### Dataset Fields

| Column | Description |
|---|---|
| `Order_ID` | Identifier for an order |
| `Distance_km` | Delivery distance in kilometers |
| `Weather` | Weather condition during delivery |
| `Traffic_Level` | Traffic category |
| `Time_of_Day` | Time period of the day |
| `Vehicle_Type` | Delivery vehicle category |
| `Preparation_Time_min` | Order preparation time in minutes |
| `Courier_Experience_yrs` | Courier experience in years |
| `Delivery_Time_min` | Delivery time in minutes |

The dataset contains **1,000 records and 9 columns**, based on the supplied cleaned CSV.

## Project Workflow

1. Obtain the delivery dataset.
2. Clean and prepare the data in Google Colab.
3. Export the cleaned dataset as a CSV file.
4. Import the CSV file into Power BI Desktop.
5. Create DAX measures for the dashboard KPIs.
6. Build charts to analyze delivery performance.
7. Add slicers for interactive filtering.
8. Format and arrange the visuals into a single dashboard page.

## Dashboard Contents

### KPI Cards

The dashboard includes the following summary measures:

- **Total Orders** — distinct count of order IDs
- **Average Delivery Time** — average delivery duration in minutes
- **Average Distance** — average delivery distance in kilometers
- **Average Preparation Time** — average preparation duration in minutes

### Visualizations

| Visualization | Fields / Analysis |
|---|---|
| Delivery Time by Traffic | Traffic level compared with average delivery time |
| Delivery Time by Weather | Weather category compared with average delivery time |
| Delivery Time by Vehicle | Vehicle type compared with average delivery time |
| Delivery Time by Time of Day | Time period compared with average delivery time |
| Distance vs Delivery Time | Scatter chart exploring the relationship between distance and delivery duration |
| Courier Experience vs Delivery Time | Scatter chart exploring the relationship between courier experience and delivery duration |

### Interactive Slicers

The dashboard provides slicers for:

- Weather
- Traffic Level
- Vehicle Type

Selecting a slicer value filters the dashboard visuals, allowing users to explore specific categories.

## DAX Measures

Use the actual table name shown in Power BI. The examples below assume the table is named `Smart_Campus_Cleaned_Data (4)`.

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT('Smart_Campus_Cleaned_Data (4)'[Order_ID])
```

### Average Delivery Time

```dax
Avg Delivery Time =
AVERAGE('Smart_Campus_Cleaned_Data (4)'[Delivery_Time_min])
```

### Average Distance

```dax
Avg Distance =
AVERAGE('Smart_Campus_Cleaned_Data (4)'[Distance_km])
```

### Average Preparation Time

```dax
Avg Preparation Time =
AVERAGE('Smart_Campus_Cleaned_Data (4)'[Preparation_Time_min])
```

## Dashboard Design

The dashboard is designed as a single-page, 16:9 report with:

- A clear dashboard title and subtitle
- KPI cards across the top
- Delivery performance charts in the central area
- Relationship scatter charts in the lower area
- Slicers for interactive exploration
- A consistent navy, blue, and teal color palette
- Clear titles, labels, and readable chart formatting

## How to Use the Dashboard

1. Open the Power BI report in Power BI Desktop.
2. Review the KPI cards for an overall summary of delivery data.
3. Explore the charts to compare delivery time across different categories.
4. Use the Weather, Traffic Level, and Vehicle Type slicers to filter the report.
5. Observe how the KPI values and charts update with the selected filters.
6. Hover over chart elements to view additional information when tooltips are configured.

## Key Analysis Questions

The dashboard is intended to help explore questions such as:

- What is the average delivery time across the dataset?
- How does average delivery time differ across traffic categories?
- How does delivery time vary by weather condition?
- How do delivery times compare across vehicle types?
- Does delivery time differ across time-of-day categories?
- How does delivery distance relate to delivery time?
- Is courier experience associated with differences in delivery time?

The dashboard supports descriptive analysis. Observed relationships do not, by themselves, prove causation.

## Repository Structure

A suggested project structure:

```text
Smart-Campus-Delivery-Analytics/
│
├── data/
│   └── Smart_Campus_Cleaned_Data (4).csv
│
├── notebooks/
│   └── Data_Cleaning.ipynb
│
├── dashboard/
│   └── Smart_Campus_Delivery_Analytics.pbix
│
├── images/
│   └── dashboard_screenshot.png
│
└── README.md
```

Update the filenames and folders to match the files included in your repository. Only include files that you actually have and are permitted to share.

## Future Improvements

- Add more detailed delivery performance comparisons.
- Improve report navigation and tooltip details.
- Add additional measures or filters based on project requirements.
- Refresh the dashboard when updated delivery data becomes available.

## Conclusion

The Smart Campus Delivery Analytics Dashboard transforms a cleaned delivery dataset into an interactive Power BI report. It provides a visual summary of delivery performance and enables users to explore how delivery time varies across operational categories and numeric factors.

---

**Project:** Smart Campus Delivery Analytics Dashboard  
**Data Preparation:** Google Colab  
**Visualization Tool:** Microsoft Power BI Desktop  
**Dashboard Scope:** Single-page Delivery Analytics
