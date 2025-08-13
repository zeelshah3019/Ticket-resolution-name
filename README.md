# Power BI Mini Project – Ticket Resolution Dashboard

## 📌 Project Overview
This project demonstrates how to build an interactive **Ticket Resolution Dashboard** in Power BI.  
It visualizes ticket resolution times, highlights overdue tickets, and tracks performance KPIs.

## 🛠 Tools & Technologies
- Power BI Desktop
- DAX (Data Analysis Expressions)
- Sample ticket resolution dataset (dummy data)

## 📊 Features
- **Interactive Slicers** to filter tickets by agent or priority.
- **Conditional Formatting** to highlight overdue tickets in red.
- **KPI Card** showing tickets resolved in ≤ 3 days.
- **Multiple Visuals**: bar charts, line charts, and tables.

## 📝 Key Steps
1. Imported sample dataset into Power BI.
2. Created visuals (bar chart, table, line chart) for ticket analysis.
3. Added slicers for quick filtering.
4. Applied conditional formatting to highlight overdue tickets.
5. Created a **DAX measure**:
    DAX
    Tickets Resolved Fast = COUNTROWS(FILTER('Sheet1', 'Sheet1'[Resolution Days] <= 3))
    
6. Displayed KPI in a **Card visual**.

## 📷 Dashboard Preview

<img width="1321" height="735" alt="PowerBi dashboard" src="https://github.com/user-attachments/assets/7c7be0aa-da4e-4005-a59b-e60b3c920425" />

## 🚀 How to Use
1. Download the `.pbix` file from this repo.
2. Open in Power BI Desktop.
3. Explore visuals and interact with slicers.

## 📌 Notes
- Data in this project is fictional for demonstration purposes.
- This project is meant for learning and portfolio building.

## 👩‍💻 Author
Zeel Shah  
www.linkedin.com/in/zeelshah30 | Portfolio url: https://github.com/zeelshah3019
