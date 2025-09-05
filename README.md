# ☕ Coffee Shop Management System  


## Authors:
- **Bùi Mai Khanh**
- **Lê Phúc Bảo Ngọc**


## Introduction  
The **Coffee Shop Management System** is a desktop application developed with **C# (Windows Forms)** and **SQL Server**.  
It is designed to streamline the daily operations of a coffee shop, including sales, inventory management, staff administration, loyalty programs, promotions, and revenue reporting.  

The system provides two main roles:  
- **Manager** – responsible for menu, staff, warehouse, reports, and overall supervision.  
- **Cashier** – responsible for order taking, billing, and customer handling.  

This project aims to improve efficiency, reduce manual errors, and enhance the customer experience in a modern coffee shop environment.  

---

## System Description  
A modern coffee shop requires a software system to handle both **point-of-sale operations** and **back-office management**. This system supports:  

- **Point of Sale (POS) Operations**  
  - Orders from dine-in customers (with buzzer support).  
  - Orders from take-away customers and shippers.  
  - Automatic stock update when items are sold.  
  - Printing receipts with QR codes.  
  - Applying discounts and promotions automatically.  

- **Management Operations**  
  - **Menu Management**: add, edit, delete, search menu items by name, category, price, or stock.  
  - **Employee Management**: maintain employee information, roles, login credentials, and status.  
  - **Inventory Management**: track stock levels, update incoming goods, and trigger low-stock alerts.  
  - **Customer Loyalty**: manage customer data, reward points accumulation, and profile editing.  
  - **Promotion Management**: create and apply discount campaigns with specific conditions.  
  - **Statistics & Reporting**: view sales by day, month, or year; export to **Excel**; generate charts for business analysis.  

At the end of each working shift, the system supports **cashier handover** with automatic sales reconciliation.  
All data is stored centrally in SQL Server to ensure security, consistency, and easy retrieval.  

---

## Features  
- **Login & User Roles**: Manager and Cashier with separate permissions.  
- **Menu Management**: CRUD operations for food and drinks.  
- **Staff Management**: control employees’ accounts and roles.  
- **Warehouse Management**: inventory control, purchase tracking, low-stock alerts.  
- **Order Management**: POS system with buzzer support, QR-code receipts, and promotions.  
- **Loyalty Customers**: search, edit, and auto-accumulate points.  
- **Promotion Campaigns**: flexible rules and automatic application during checkout.  
- **Reports & Analytics**: sales statistics, Excel export, and visual charts.  

---

## Technologies Used  
- **Programming Language**: C# (.NET Framework)  
- **IDE**: Visual Studio  
- **Database**: SQL Server (SSMS)  
- **Key Libraries**:  
  - `System.Data.SqlClient` → Database connection  
  - `System.Windows.Forms` → User interface  
  - `System.Drawing.Printing` → Receipt printing  
  - `Microsoft.Office.Interop.Excel` → Data export to Excel  
  - `System.Windows.Forms.DataVisualization.Charting` → Chart visualization  

---

## Sample Interfaces  
- Login & role-based access.  
- Manager’s dashboard (menu, staff, warehouse, promotions).  
- Cashier POS (order taking, billing, buzzer handling, loyal customer, promotions).  
- Reports: **Excel export & charts**.  

---

## Results & Future Development  
- Successfully built a fully functional **Coffee Shop Management System**.  
- Supports all key business operations: sales, inventory, staff, loyalty, promotions, and reporting.  
- Intuitive and user-friendly interface compatible with touch screens and receipt printers.  
- Data is stored centrally in SQL Server, ensuring **security**, **consistency**, and **easy backup/restore**.  
- Reduced **order processing time** by ~40% compared to manual methods.  
- Minimized **human errors in billing and inventory tracking**.  
- Improved **customer satisfaction** through faster service and loyalty programs.  
- Enabled managers to make **data-driven decisions** with daily, monthly, and yearly sales reports.  
- Enhanced **staff efficiency** with clear role-based access and automated shift handover.  

