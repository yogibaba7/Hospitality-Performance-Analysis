# 🏨 Hospitality Performance Analytics Dashboard  

## 📌 Project Overview  
The **Hospitality Performance Analytics Dashboard** is an interactive Power BI dashboard designed to analyze and monitor hotel business performance.  
It provides deep insights into **revenue, occupancy, booking trends, customer ratings, and cancellations** by leveraging structured data models across multiple fact and dimension tables.  

This project demonstrates how **business intelligence (BI)** can help the hospitality industry make **data-driven decisions** to optimize revenue, track occupancy patterns, and improve customer satisfaction.  

---

## 📊 Dataset Information  
The project uses 5 datasets that form a **star schema model**:  

- **dim_date** → Calendar details for daily, weekly, and monthly analysis  
- **dim_hotels** → Information about hotels (city, property name, property type)  
- **dim_rooms** → Room categories (Luxury, Business, etc.)  
- **fact_bookings** → Detailed records of bookings and cancellations  
- **fact_aggregated_bookings** → Aggregated KPIs at daily and monthly levels  

---

## 📈 Key Metrics & KPIs  
The dashboard focuses on the following **performance indicators**:  

- **Revenue** → Total revenue generated across all properties  
- **ADR (Average Daily Rate)** → Avg. rate charged per sold room  
- **RevPAR (Revenue per Available Room)** → Revenue efficiency per available room  
- **DSRN (Daily Sellable Room Nights)** → Total rooms available to sell  
- **DBRN (Daily Booked Room Nights)** → Total rooms booked  
- **DURN (Daily Utilized Room Nights)** → Total rooms actually utilized  
- **Occupancy %** → Percentage of rooms occupied  
- **Realization %** → Ratio of successful bookings to total bookings  
- **Cancellation %** → Percentage of bookings canceled  
- **Average Guest Rating** → Customer feedback score  

---

## 📊 Dashboard Highlights  

1. **KPI Overview**  
   - Revenue, ADR, RevPAR, Occupancy %, Realization %, DSRN  

2. **Interactive Filters**  
   - Filter by **City**, **Room Category**, and **Date**  

3. **Occupancy Analysis**  
   - Occupancy rate comparison by **Business vs Luxury rooms**  

4. **Trend Analysis**  
   - Revenue, ADR, RevPAR, and Occupancy % over time (daily & monthly trends)  

5. **Property-wise Insights**  
   - City-wise & property-wise breakdown of **Revenue, ADR, RevPAR, Occupancy, Cancellations, and Ratings**  

6. **Booking Platform Insights**  
   - Realization % and ADR comparison across different platforms (Logtrip, Journey, Direct, MakeMyTrip, Tripster, etc.)  

---

## 🚀 Tools & Technologies  
- **Power BI** → Data modeling, measures (DAX), dashboard design & visualization  
- **Excel / CSV** → Source files for fact and dimension tables  
- **DAX (Data Analysis Expressions)** → Custom KPIs and calculated measures  

---

## 📌 Business Impact  
- Identified **high-performing properties and cities** driving maximum revenue  
- Tracked **occupancy patterns** across weekdays vs weekends and room categories  
- Monitored **cancellation trends** and their impact on revenue  
- Improved **revenue optimization** by analyzing ADR & RevPAR  
- Enhanced **decision-making** with data-backed insights for marketing & pricing strategies  

---

## 📷 Dashboard Preview  
![Dashboard Screenshot](./Dashboard_Screenshot.png)  

---

## 📂 Project Structure  
```
├── data/
│   ├── dim_date.xlsx
│   ├── dim_hotels.xlsx
│   ├── dim_rooms.xlsx
│   ├── fact_bookings.xlsx
│   ├── fact_aggregated_bookings.xlsx
├── dashboard/
│   ├── hospitality_dashboard.pbix
│   └── dashboard.png
└── README.md
```  

---

## 🙌 Acknowledgments  
This project is inspired by real-world **hospitality analytics use cases**, often applied by leading hotel chains like **OYO, Marriott, Hilton** to track KPIs and improve performance.  

---

## ✨ Author  
**Yogesh Chouhan**  
- 📍 Bhopal, India  
- 💼 Aspiring Data Analyst / Data Scientist  
 

---
