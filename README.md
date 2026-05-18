# Car-Sales-Analytics-Dashboard
# 📌 Project Overview  
Car Sales Dashboard is a complete Power BI analytics dashboard developed to monitor, analyze, and visualize car sales performance across different regions, companies, body styles, and transmission types. This project transforms raw automotive sales data into meaningful business insights using interactive visuals, KPI cards, maps, charts, and dynamic filters. The dashboard helps stakeholders track sales growth, analyze customer preferences, identify top-performing dealers, and make data-driven business decisions.

# 🧠 What This Project Does  
This dashboard allows users to:

- Analyze total car sales performance (YTD & MTD)
- Track average selling price trends
- Monitor total cars sold across regions
- Identify best-performing car companies and models
- Compare sales by body style, color, engine, and transmission
- Visualize regional dealer performance using an interactive map
- Explore detailed transactional sales data dynamically

# 🛠️ Tools & Technologies Used  

- Power BI Desktop – Dashboard design, data modeling, and visualization  
- Microsoft Excel / CSV – Raw dataset storage and preprocessing  
- DAX (Data Analysis Expressions) –  
  - KPI calculations  
  - YTD & MTD sales measures  
  - Average price calculations  
  - Dynamic filtering and trend analysis  

# 📊 Dashboard Components & Implementation  

## 1. Sales KPI Cards  
Displays key business metrics including:

- YTD Total Sales  
- MTD Total Sales  
- Average Car Price  
- Total Cars Sold  
- Sales Growth Percentage  

These KPI cards dynamically update based on slicer selections and provide a quick business performance overview.

## 2. YTD Sales Weekly Trend (Line Chart)  
Shows weekly sales performance trends throughout the year.

### Features:
- Tracks sales fluctuations over time  
- Highlights peak and low-performing weeks  
- Helps analyze seasonal demand patterns  

## 3. Sales by Body Style (Donut Chart)  
Visualizes total sales distribution across car body types:

- SUV  
- Hatchback  
- Sedan  
- Passenger  
- Hardtop  

Helps identify the most preferred vehicle category among customers.

## 4. Sales by Car Color (Donut Chart)  
Displays customer purchasing preferences based on car colors.

### Key Insights:
- Most popular color choices  
- Color-wise revenue contribution  
- Market demand trends by color  

## 5. Dealer Region Analysis (Map Visualization)  
Interactive geographical map displaying dealer-wise sales performance across regions.

### Features:
- Bubble size represents sales volume  
- Helps identify top-performing regions  
- Enables regional sales comparison  

## 6. Company Wise Sales Trend (Table Visualization)  
Detailed company performance analysis including:

- Average Price  
- Cars Sold  
- Total Sales  
- Contribution Percentage  

Allows comparison between automotive brands and their market performance.

## 7. Detailed Sales Data Table  
The Details page contains complete transactional sales information:

- Car ID  
- Customer Name  
- Dealer Name  
- Company  
- Model  
- Color  
- Sales Amount  
- Date  

Useful for drill-down analysis and detailed reporting.

# 🎛️ Interactive Filters (Slicers)  

Users can dynamically filter dashboard data using:

- Body Style  
- Dealer Name  
- Transmission Type  
- Engine Type  

These slicers update all visuals instantly for interactive exploration.

# 🔍 Data Cleaning & Modeling  

Performed multiple preprocessing steps including:

- Removed null and duplicate records  
- Standardized company and model names  
- Created relationships between sales, dealers, and date tables  
- Built calculated measures using DAX for:
  - YTD Sales  
  - MTD Sales  
  - Avg Price  
  - Cars Sold  
  - Growth Percentage  

# 📈 Key Insights Found  

- SUVs generated the highest overall sales contribution  
- Certain dealer regions consistently outperformed others  
- Customer preference was higher for specific car colors  
- Premium brands achieved higher average selling prices  
- Weekly sales trends showed seasonal spikes during peak months  
- Some companies contributed significantly more to total revenue share
  
## 📷 Dashboard Screenshots
## 📷 Dashboard Screenshots

### Overview Dashboard
![Overview Dashboard](https://github.com/vsaur557/Car-Sales-Analytics-Dashboard/blob/main/Screenshot%202026-05-16%20151925(1).png?raw=true)

### Details Dashboard
![Details Dashboard](https://github.com/vsaur557/Car-Sales-Analytics-Dashboard/blob/main/Screenshot%202026-05-16%20151951(1).png?raw=true)
### Overview Dashboard
- KPI cards for sales overview  
- Weekly trend analysis  
- Sales by body style and color  
- Regional dealer map visualization  
- Company-wise sales performance table  

### Details Dashboard
- Complete transactional sales records  
- Dynamic filtering system  
- Dealer and model-level analysis  
- Detailed customer purchase insights
