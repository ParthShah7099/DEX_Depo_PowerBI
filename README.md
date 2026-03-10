<div align="center">

# 📊 SALES INTELLIGENCE MATRIX
### Building a Complete Business Intelligence Model in Power BI

### 👑 A Data Modeling & Analytics Project by **THE PARTH SHAH**

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-yellow)
![DAX](https://img.shields.io/badge/Language-DAX-blue)
![Architecture](https://img.shields.io/badge/Architecture-Star%20Schema-green)
![Analytics](https://img.shields.io/badge/Domain-Business%20Intelligence-purple)

![Project Banner](images/banner.png)

</div>

---

# 🎬 THE STORY

Every business generates data.

Orders.  
Customers.  
Products.  
Returns.

But raw data alone **does not create intelligence.**

It must be **modeled, structured, and analyzed.**

This project transforms a raw dataset into a **fully structured Business Intelligence model using Power BI**, implementing professional **data modeling, DAX analytics, and interactive reporting techniques**.

What began as disconnected tables becomes a **data system capable of answering real business questions.**

This is not just a Power BI file.

This is **analytics architecture.**

---

# 🧩 THE CHALLENGE

Design a **complete BI model** capable of answering key business questions:

• How much total revenue is generated?  
• What is the total profit?  
• Which regions perform best?  
• What percentage of products are returned?  
• How does performance change month-to-month and year-to-year?  

To answer these questions the project implements:

✔ Star Schema Data Model  
✔ Power Query Transformations  
✔ DAX Measures  
✔ KPI Calculations  
✔ Matrix-based Analytical Reports  
✔ Interactive Slicers

---

# ⚡ BI PIPELINE OVERVIEW

![BI Architecture](images/architecture.png)

```
Raw Dataset
     ↓
Power Query (ETL)
     ↓
Data Cleaning & Structuring
     ↓
Star Schema Data Model
     ↓
DAX Business Metrics
     ↓
Interactive Power BI Report
```

---

# 🧠 DATA MODEL ARCHITECTURE

![Data Model](images/data_model.png)

The model follows the **Star Schema Architecture**, the industry standard for Business Intelligence systems.

| Table | Type | Purpose |
|------|------|--------|
| Sales_Fact | Fact Table | Stores transactional sales data |
| Returns_Fact | Fact Table | Tracks returned orders |
| Customer_Dim | Dimension | Customer attributes |
| Product_Dim | Dimension | Product hierarchy |
| Region_Dim | Dimension | Geographic segmentation |
| Date_Dim | Dimension | Time intelligence |

This design enables:

✔ Fast aggregation  
✔ Clean filter propagation  
✔ Scalable analytics

---

# ⚙️ POWER QUERY TRANSFORMATIONS

![Power Query](images/power_query.png)

Inside **Power Query**, the following transformations were implemented:

### Data Cleaning
• Removed null records  
• Corrected column data types  
• Standardized column naming

### Data Structuring
• Created clean dimension tables  
• Ensured unique primary keys  
• Validated foreign key relationships

### Data Preparation
• Prepared dataset for Star Schema modeling  
• Ensured model integrity before analysis

---

# 🔗 RELATIONSHIP DESIGN

![Relationships](images/relationships.png)

Relationships were created using **primary key → foreign key connections**.

| From Table | To Table | Relationship |
|------------|----------|--------------|
Sales_Fact | Customer_Dim | Many → One |
Sales_Fact | Product_Dim | Many → One |
Sales_Fact | Region_Dim | Many → One |
Sales_Fact | Date_Dim | Many → One |
Returns_Fact | Sales_Fact | Many → One |

This relationship structure allows:

✔ Accurate aggregations  
✔ Consistent filtering  
✔ Reliable analytical queries

---

# 📈 DAX MEASURES IMPLEMENTED

![DAX](images/dax.png)

Key business metrics were created using **DAX formulas**.

| Measure | Purpose |
|-------|-------|
| Total Sales | Overall revenue generated |
| Total Profit | Net profit from transactions |
| Return Rate | Percentage of returned products |
| Average Sale per Transaction | Average order value |
| Total Sales MoM % | Month-over-Month growth |
| Total Sales YoY % | Year-over-Year growth |

These measures convert raw data into **decision-ready insights**.

---

# 📊 REPORT VISUALIZATION

![Dashboard](images/dashboard.png)

The Power BI report includes:

### Matrix Visual
Region × Month performance comparison.

### KPI Cards
• Total Sales  
• Total Profit  
• Return Rate

### Interactive Filters
• Customer Segment  
• Year Selection  

The result is a **fully interactive analytical dashboard**.

---

# 🔍 KEY INSIGHTS

From the analysis:

📈 Total Sales reached **848K+ revenue**  
💰 Profit exceeded **162K**  
📦 Return Rate stabilized around **10%**  

Regional performance reveals strong contribution from specific regions, while MoM and YoY metrics allow monitoring **growth trends over time.**

---

## 📁 Project Structure

PowerBI-Sales-Intelligence-Matrix  
│  
├── README.md  
├── LICENSE  
├── .gitignore  
│  
├── PowerBI_Project  
│   └── DEX_Depo.pbix  
│  
├── Dataset  
│   └── Sample_Sales_Data.xlsx  
│  
├── Documentation  
│   └── Project_Report.pdf  
│  
├── images  
│   ├── data_pipeline.png  
│   ├── star_schema.png  
│   ├── dax_metrics.png  
│   └── dashboard_preview.png  
│  
└── assets  
    └── social_preview.png

---

# 🧠 SKILLS DEMONSTRATED

• Data Modeling  
• Star Schema Design  
• Power Query (ETL)  
• DAX Calculations  
• KPI Engineering  
• Interactive Dashboard Design  

---

# 🧠 Final Thoughts
This project demonstrates how raw data can be transformed into actionable insights using modern Business Intelligence tools.

From **data modeling → DAX calculations → interactive dashboards**, the goal was to build a structured analytics workflow that mirrors real-world BI development.

---

## 📊 Key Business Insights

• The West region generated the highest revenue contribution.  
• Return rates peaked in the South region during Q1.  
• Month-over-Month sales growth shows seasonal patterns.  
• Corporate segment dominates overall revenue.

## 🚀 Future Improvements

• Add forecasting using Power BI time intelligence  
• Integrate real-time data pipeline  
• Deploy dashboard to Power BI Service  
• Add row-level security for role-based access


# ✨ THE PARTH SHAH SIGNATURE

What makes this project different?

Because this is not just data analysis.

It is **data architecture.**

✔ Structured thinking  
✔ Elegant modeling  
✔ Analytical storytelling  
✔ Professional presentation

Because when **THE PARTH SHAH** builds analytics systems,

**data becomes intelligence.**

---

# 🤝 Connect With The Creator

> “Data is not just numbers on a screen.  
> It is a story waiting for someone bold enough to decode it.”  
> — **THE PARTH SHAH**

If you enjoyed exploring this project or would like to discuss **Data Analytics, AI, Psychology, or Business Intelligence**, feel free to connect.

<p align="center">

<a href="https://www.linkedin.com/in/parth-shah-28387532b/">
<img src="https://img.shields.io/badge/LinkedIn-THE%20PARTH%20SHAH-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

</p>

---

<p align="center">

⭐ If this project inspired you, consider giving it a star.  
It motivates creators to keep building.

</p>

<p align="center">

**Crafted with curiosity, discipline, and ambition.**

**THE PARTH SHAH**

</p>

---

# ⭐ SUPPORT THE PROJECT

If you found this project insightful:

⭐ Star the repository  
🍴 Fork it  
📢 Share it with fellow learners  

---

<div align="center">

### Built with discipline, curiosity, and analytical vision.

**THE PARTH SHAH**

</div>












