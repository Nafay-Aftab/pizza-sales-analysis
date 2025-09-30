# 🍕 Pizza Sales Analysis – Power BI Dashboard

## 📌 Project Overview
This project analyzes pizza sales data using **Power BI**.  
The goal was to transform **raw transactional data** into meaningful **KPIs, visualizations, and insights** that can support business decision-making.

---

## 🔄 Data Flow
**Raw Data → Transformation (Power Query, DAX) → Dashboard → Insights**

---

## 📂 Dataset
The dataset includes order-level transactions with the following columns:
- **Order ID**  
- **Date**  
- **Pizza Category**  
- **Pizza Size**  
- **Quantity**  
- **Price**

---

## 🧮 Key Measures (DAX)
- **Total Revenue** = `SUM(Revenue)`  
- **Average Order Value** = `DIVIDE(Total Revenue, Total Orders)`  
- **Total Pizzas Sold** = `SUM(Quantity)`  
- **Total Orders** = `COUNT(Order ID)`  
- **Avg Pizza per Order** = `DIVIDE(Total Pizzas Sold, Total Orders)`

---

## 📊 Dashboard Pages
### 1️⃣ Sales Overview
- KPIs: Total Revenue, Orders, Average Order Value, Total Pizzas Sold  
- Trends: Orders per day & per month  
- Sales distribution: by Pizza Category and Pizza Size  
- Insights on best-performing days and months  

### 2️⃣ Best & Worst Sellers
- Top 5 pizzas by revenue, quantity, and orders  
- Bottom 5 pizzas by revenue, quantity, and orders  
- Highlights of best and worst-performing categories  

---

## 💡 Insights
- **Sales peak on weekends** (Friday/Saturday)  
- **January & July** record the highest number of orders  
- **Classic pizzas** dominate sales & orders  
- **Brie Carre** and a few others underperform significantly  

---

## 🛠️ Tools Used
- **Power BI Desktop**  
- **Power Query** (for data cleaning)  
- **DAX** (for calculated measures)  

---

## 📷 Dashboard Screenshots
### Sales Overview
![Sales Overview](sales.png)

### Best/Worst Sellers
![Best/Worst Sellers](best_worst.png)

---

## 🚀 Conclusion
This project demonstrates how raw data can be transformed into **interactive dashboards** that help identify sales trends, top-performing products, and areas for improvement.  

---

## 🔗 Connect
If you liked this project, feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/muhammad-nafay-aftab739/) 🚀  
